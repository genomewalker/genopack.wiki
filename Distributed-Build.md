# Distributed Build

This page describes how to build large `.gpk` archives across multiple compute nodes using the provided helper script. The approach splits the input TSV into per-node slices, runs `genopack build` on each node in parallel, then merges the resulting partial archives into a single output.

---

## When to Use Distributed Build

Single-node builds with `genopack build --parallel N` are sufficient for archives up to a few hundred thousand genomes. Distributed builds are appropriate when:

- The full genome collection does not fit on a single node's local scratch disk.
- Build time must be minimised by distributing FASTA decompression and OPH computation across many CPU-hours.
- Input FASTA files are already distributed across an NFS mount accessible from all nodes.

The canonical use case is GTDB + MAG collections in the millions of genomes (e.g. GTDB r226 + HQ MAGs ≈ 5.2M genomes).

---

## Requirements

- **Passwordless SSH** from the coordinating node to each compute node. Keys must be in `~/.ssh/authorized_keys` on each target.
- **Shared NFS mount** readable from all nodes at the same path. Input FASTA files and the final output `.gpk` must be accessible here.
- **Local `/scratch`** on each compute node for writing partial archives. If a node lacks `/scratch`, it falls back to writing its part directly to NFS (slower; see [Nodes Without /scratch](#nodes-without-scratch)).
- `genopack` installed and on `$PATH` on every compute node (same version).
- `rsync` available on all nodes.

---

## The Script

The script lives at `.scripts/gpk-build-distributed.sh` in the genopack repository. Copy it to a directory on `$PATH` or invoke it with its full path.

### Usage

```bash
.scripts/gpk-build-distributed.sh <tsv> <output.gpk> [-z level] [-t threads] <host1> [host2 ...]
```

| Argument | Description |
|---|---|
| `<tsv>` | Path to the full input TSV (on shared NFS) |
| `<output.gpk>` | Desired output path (on shared NFS) |
| `-z level` | Zstd compression level passed to each `genopack build` (default: `3`) |
| `-t threads` | `--threads` value passed to each `genopack build` (default: `4`) |
| `<host1> [host2 ...]` | Space-separated list of SSH hostnames for compute nodes |

### What the Script Does

1. **Split**: The input TSV is split into N equal-line-count slices (one per host), written to `<output>_dist_work/part_N.tsv` on NFS. The header row is duplicated into each slice.

2. **Launch**: For each host, an SSH command is issued in the background:
   ```bash
   ssh hostN "genopack build -i /nfs/.../part_N.tsv -o /scratch/part_N.gpk -t <threads> -z <level> -v \
              >> /nfs/.../dist_logs/part_N.log 2>&1"
   ```
   All SSH invocations are backgrounded; the script then waits for all of them.

3. **Rsync**: Once each host's SSH job exits successfully, the script rsyncs `/scratch/part_N.gpk` back to `<output>_dist_work/part_N.gpk` on NFS:
   ```bash
   rsync -a --progress hostN:/scratch/part_N.gpk <output>_dist_work/part_N.gpk
   ```

4. **Merge**: After all parts are confirmed present on NFS, the script runs:
   ```bash
   genopack merge -l <output>_dist_work/parts.txt -o <output.gpk> -t <threads>
   ```
   on the coordinating node.

5. **Cleanup**: `<output>_dist_work/` is left in place (not deleted) so that partial parts can be reused if the merge step needs to be re-run.

---

## Monitoring Progress

Log files are written to `<output>_dist_logs/` (on NFS). Tail any node's log to watch progress:

```bash
tail -f my_archive_dist_logs/part_2.log
```

A successfully completed build writes the line:

```
genopack v2 archive written: /scratch/part_2.gpk (N genomes, M shards)
```

To check all nodes at once from the coordinating node:

```bash
grep -l "archive written" my_archive_dist_logs/part_*.log
```

This lists which parts have finished. Parts whose log files do not yet contain this string are still running or have failed.

---

## Merge Parallelism

The `genopack merge` step is designed for parallel I/O and benefits from fast NFS:

- One reader thread is assigned per input archive. Each thread reads its archive's SHRD sections sequentially, which is NFS readahead-friendly.
- Genome metadata from all inputs is merged into a unified CATL, GIDX, ACCX, TAXN, and KMRX section built in a single pass.
- Output SHRD writes use `pwrite` to pre-calculated non-overlapping byte offsets so multiple threads can write different shards to the output file simultaneously without locking.
- Effective I/O utilisation scales nearly linearly with the number of input parts up to the NFS bandwidth limit.

For 5–10 input parts over a 10 GbE NFS mount, expect merge throughput of roughly 2–4 GiB/s uncompressed FASTA equivalent, translating to 20–40 minutes for a 5M-genome archive.

---

## Nodes Without /scratch

If a compute node does not have a fast local disk at `/scratch`, the script detects this (checks whether `/scratch` is a local filesystem via `stat -f --format=%T /scratch`) and falls back to writing the partial archive directly to NFS:

```bash
ssh hostN "genopack build -i /nfs/.../part_N.tsv -o /nfs/.../part_N.gpk ..."
```

This is slower because concurrent FASTA reads and `.gpk` writes compete for NFS bandwidth. Options:

- Accept the bottleneck and let that node complete more slowly than the others.
- Exclude that node from the host list and redistribute its TSV slice to nodes that do have local scratch.

---

## Example: GTDB r226 + MAGs (5.2M Genomes)

A reference build used at EMBL:

```bash
.scripts/gpk-build-distributed.sh \
  /nfs/data/gtdb_r226_mags.tsv \
  /nfs/archives/gtdb_r226_mags.gpk \
  -z 3 \
  -t 24 \
  node01 node02 node03
```

Configuration:
- 3 nodes, ~1.73M genomes per node
- 24 I/O threads per node (`-t 24`)
- Zstd level 3 (`-z 3`)
- Input: FASTA files on NFS, mix of `.fna.gz` (GTDB) and `.fna` (MAG assemblies)
- `/scratch` on each node: 4 TiB NVMe

Results:
- Per-node build time: ~6 hours
- Merge time: ~20 minutes
- Final archive size: ~1.1 TiB (3.3x compression vs raw FASTA)
- Total wall time: ~6h 20min vs ~18h for a single-node sequential build

---

## Failure Recovery

If one node fails mid-build:

1. Check the relevant log: `cat my_archive_dist_logs/part_N.log`
2. Fix the issue (disk space, FASTA corruption, SSH timeout).
3. Re-run only that node manually:
   ```bash
   ssh nodeN "genopack build -i /nfs/.../part_N.tsv -o /scratch/part_N.gpk -t 24 -z 3 -v"
   rsync -a nodeN:/scratch/part_N.gpk my_archive_dist_work/part_N.gpk
   ```
4. Once all `part_N.gpk` files are present in `<output>_dist_work/`, re-run the merge:
   ```bash
   genopack merge -l my_archive_dist_work/parts.txt -o my_archive.gpk -t 24
   ```

The merge step is idempotent; re-running it with the same inputs produces the same output.

---

## Disk Space Planning

| Component | Space Required |
|---|---|
| Input FASTA (NFS) | Existing; no copy made |
| TSV slices | Negligible (text) |
| Per-node `/scratch` partial archive | ~(total archive size) / N + 20% headroom |
| NFS working directory (post-rsync) | ~total archive size |
| Final output | ~total archive size |

Peak NFS usage is approximately **2× the final archive size** during the merge step (parts + output). After a successful merge the `<output>_dist_work/` directory may be deleted to reclaim space.
