# Distributed Build

> Status as of 2026-10-23: rewritten for the current CLI. The SSH/rsync helper script this page used to describe (`.scripts/gpk-build-distributed.sh`) is not in the repository, and `genopack merge` has no `-t` option. The maintained version of this workflow is in [Getting Started → Distributed build](https://genomewalker.github.io/genopack/getting-started/#distributed-build).

---

## When to use a distributed build

Single-node builds with `genopack build --parallel N` are sufficient for archives up to a few hundred thousand genomes. Distribute the build when:

- the full genome collection does not fit on one node's local scratch disk;
- build time must be cut by spreading FASTA decompression and sketching across many nodes;
- input FASTA files are already on an NFS mount that every node can read.

The canonical use case is GTDB + MAG collections in the millions of genomes.

---

## Shared NFS: partition, build parts, query the parts directory

Partition by genus so every genus lands whole in one part, build each part on its own node, then use the parts directory directly. No merge or coordinator is needed.

```bash
# 1. Normalize and partition into N balanced parts (LPT bin-packing by genus)
genopack taxonomy normalize -i genomes.tsv -o genomes.norm.tsv
genopack taxonomy partition -i genomes.norm.tsv -n 6 -o parts/ -r g
#    optional: --contiguous --cap <N> keeps sibling taxa together and splits taxon groups larger than N genomes

# 2. Build each part on a separate node (sbatch / pdsh / ssh), in parallel
genopack build -i parts/part_0.tsv -o parts/part_0.gpk -p 16 -t 8
genopack build -i parts/part_1.tsv -o parts/part_1.gpk -p 16 -t 8
# ...

# 3. Every command that takes an archive also accepts the parts directory
genopack stat parts/
genopack extract parts/ --accession GCA_000008085.1 -o one.fa
```

Because each genus is whole in one part, per-genus sections (GSTX, GCOV, PCORE) are built from complete membership.

---

## Disconnected nodes with local scratch: the coordinator

When workers cannot write to the shared output, run an NFS manifest coordinator. It creates the output `.gpk`, allocates write offsets and writes the unified TOC; workers build to local scratch and transfer sections through the manifest directory.

```bash
# Coordinator (one process)
genopack coordinator -o /nfs/output.gpk --nfs-dir /nfs/manifest/ --workers 4

# Each worker
genopack build -i part_N.tsv -o /scratch/part_N.gpk -t 24 -z 6 \
    --coordinator /nfs/manifest/:/nfs/output.gpk
```

---

## Producing one merged archive

```bash
genopack merge -l <(ls parts/*.gpk) -o merged.gpk
```

`merge` copies the inputs concurrently, one task per part, and has no thread option. Use `--tmpdir` to place SKCH spill files on fast local disk. Merging drops the derived per-genus and quality sections (GSTX, GCOV, FCOV, FMHR, CORE, PCORE, QUAL/QCOL/XQAL/CQAL, …) and sets a stale-stats header flag. `genopack reindex merged.gpk --gcov` rebuilds GCOV/FCOV/FMHR (and GSTX unless `--no-gstx`) and clears the flag once GSTX and GCOV exist; rebuild PCORE with `genopack pcore` and quality with `genopack check`.
