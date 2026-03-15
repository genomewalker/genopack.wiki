# CLI Reference

Complete reference for all `genopack` subcommands. Run `genopack --help` or `genopack <command> --help` for inline usage.

---

## Global Options

| Flag | Description |
|---|---|
| `--version` | Print version string and exit |
| `--help` | Print top-level help |
| `-v`, `--verbose` | Increase log verbosity (repeatable: `-vv` for debug) |

---

## Input TSV Format

Several commands (`build`, `add`) accept a TSV file describing the genomes to ingest. Column order is fixed; the header row is required.

| Column | Required | Description |
|---|---|---|
| `accession` | Yes | Unique accession string (e.g. `GCA_000001405.29`) |
| `file_path` | Yes | Path to FASTA file. Accepted extensions: `.fa`, `.fna`, `.fa.gz`, `.fna.gz` |
| `completeness` | No | CheckM completeness (0–100). Stored as `completeness_x10` (× 10, uint16). Defaults to 0. |
| `contamination` | No | CheckM contamination (0–100). Stored as `contamination_x10`. Defaults to 0. |
| `taxonomy` | No | Full GTDB lineage string (`d__;p__;c__;o__;f__;g__;s__`). Indexed in TAXN section. |
| `*` (extra columns) | No | Any additional columns are preserved verbatim in a `meta.tsv` sidecar stored alongside the `.gpk` file. |

Example TSV:

```tsv
accession	file_path	completeness	contamination	taxonomy
GCA_000001405.29	/data/GCA_000001405.29.fna.gz	98.5	0.3	d__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Enterobacterales;f__Enterobacteriaceae;g__Escherichia;s__Escherichia coli
GCA_000008865.2	/data/GCA_000008865.2.fna.gz	97.1	1.1	d__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;o__Enterobacterales;f__Enterobacteriaceae;g__Salmonella;s__Salmonella enterica
```

Extra columns beyond `taxonomy` are written to `<output>.meta.tsv` with `accession` as the join key.

---

## build

Constructs a new `.gpk` archive from a genome TSV.

```
genopack build -i INPUT.tsv -o OUTPUT.gpk [options]
```

### Options

| Flag | Default | Description |
|---|---|---|
| `-i`, `--input` | (required) | Path to input TSV file |
| `-o`, `--output` | (required) | Path to output `.gpk` archive |
| `-t`, `--threads` | `4` | I/O and compression worker threads |
| `-z`, `--zstd-level` | `3` | Zstd compression level for SHRD and CATL sections (1–22) |
| `-p`, `--parallel` | `1` | Number of parallel build workers. When > 1, the input TSV is split into `--parallel` slices, each built independently, then automatically merged. Requires sufficient disk space for intermediate `.gpk` parts. |
| `-v`, `--verbose` | off | Enable progress logging to stderr |

### Notes

- FASTA files are read concurrently up to `--threads` at a time. Compressed (`.gz`) inputs are decompressed on-the-fly.
- Shard size is determined automatically based on total genome count (target: ≤ 50 000 genomes per shard).
- OPH fingerprints are computed using a 64-bit MinHash sketch over canonical k=16-mers. Genomes are sorted by OPH within each shard before compression.
- KMRX profiles are computed in parallel during the build pass; a separate scan is not needed.
- The `--parallel` flag is suitable for single-node multi-socket builds. For multi-node builds see [Distributed Build](Distributed-Build).

### Example

```bash
genopack build \
  -i gtdb_r226.tsv \
  -o gtdb_r226.gpk \
  -t 24 \
  -z 3 \
  -p 4 \
  -v
```

---

## stat

Prints a summary of a `.gpk` archive without decompressing sequence data.

```
genopack stat ARCHIVE.gpk [--verify]
```

### Output fields

| Field | Description |
|---|---|
| Genome count | Total live (non-tombstoned) genomes |
| Shard count | Number of SHRD sections |
| Compression ratio | Uncompressed FASTA size / on-disk `.gpk` size |
| Total size | On-disk file size |
| Sections present | Comma-separated list of section type codes present |
| Generation | Current write generation from TailLocator |
| File UUID | UUID from FileHeader |
| Format version | major.minor |

### Options

| Flag | Description |
|---|---|
| `--verify` | Decompress all sections and verify XXH3-128 checksums. Slow but thorough. |

### Example output

```
Archive:       gtdb_r226.gpk
Genomes:       317 542 (live) / 317 542 (total)
Shards:        7
Compression:   3.27x (raw FASTA: 1.24 TiB → .gpk: 388 GiB)
Sections:      SHRD×7, CATL, GIDX, ACCX, TAXN, TXDB, KMRX, TOCB, TOMB
Generation:    3
UUID:          7f3a1c2d-8b4e-4f91-a3d7-0e2c5f6b9a1e
Format:        2.0
```

---

## extract

Extracts genome sequences from an archive to FASTA format.

```
genopack extract ARCHIVE.gpk [options]
```

By default, output goes to stdout. Multiple selection criteria are ANDed together.

### Options

| Flag | Default | Description |
|---|---|---|
| `--accession ACC` | — | Extract a single accession. Repeatable: `--accession GCA_1 --accession GCA_2`. |
| `--accessions-file FILE` | — | Path to a file with one accession per line. Combined with any `--accession` values. |
| `--min-completeness FLOAT` | `0.0` | Only extract genomes with completeness ≥ this value (0–100). |
| `--max-contamination FLOAT` | `100.0` | Only extract genomes with contamination ≤ this value (0–100). |
| `-o`, `--out FILE` | stdout | Write output FASTA to this file instead of stdout. |
| `-t`, `--threads` | `4` | Parallel decompression workers. |

### Notes

- Accession-based extraction uses the ACCX hash table for O(1) lookup, then GIDX to locate the shard and directory entry. Only the relevant shard is decompressed.
- Completeness/contamination filters scan the CATL section row groups; no SHRD decompression occurs for rejected genomes.
- When extracting a large fraction of the archive, streaming the entire SHRD sequence is faster than random access. The implementation switches strategy automatically above a threshold (default: > 30% of genomes in a shard).

### Examples

```bash
# Extract two specific genomes to stdout
genopack extract gtdb_r226.gpk \
  --accession GCA_000001405.29 \
  --accession GCA_000008865.2

# Extract high-quality MAGs to a file
genopack extract mags.gpk \
  --min-completeness 90 \
  --max-contamination 5 \
  -o hq_mags.fna

# Extract a batch list
genopack extract gtdb_r226.gpk \
  --accessions-file my_accessions.txt \
  -o subset.fna
```

---

## merge

Merges two or more `.gpk` archives into a single output archive. Tombstones from all inputs are honoured; tombstoned genomes are not written to the output.

```
genopack merge [INPUTS...] -o OUTPUT.gpk [options]
```

### Options

| Flag | Default | Description |
|---|---|---|
| `INPUTS` (positional) | — | One or more input `.gpk` paths |
| `-l`, `--list FILE` | — | Text file with one `.gpk` path per line. Combined with positional inputs. |
| `-o`, `--output` | (required) | Output archive path |
| `-t`, `--threads` | `4` | I/O threads per input archive |
| `-z`, `--zstd-level` | `3` | Compression level for merged SHRD sections |

### Merge strategy

Merge reads all input TOCs, deduplicates by `genome_id` (first-seen wins), and streams shards to the output in OPH-sorted order. One thread per input archive reads shards sequentially; output writes use `pwrite` to pre-calculated non-overlapping offsets, enabling parallel I/O on the output file. CATL, GIDX, ACCX, TAXN, TXDB, and KMRX sections are rebuilt from scratch in the merged output.

Duplicate genomes (same `genome_id`) from multiple inputs are deduplicated at the GIDX level; the copy with the higher completeness score is retained.

### Example

```bash
genopack merge part_0.gpk part_1.gpk part_2.gpk \
  -o merged.gpk \
  -t 8

# Or with a list file
genopack merge -l parts.txt -o merged.gpk -t 8
```

---

## add

Appends new genomes to an existing archive. Equivalent to building a small temporary archive and merging, but operates in-place (appends sections, rewrites TOC).

```
genopack add ARCHIVE.gpk -i INPUT.tsv [options]
```

### Options

| Flag | Default | Description |
|---|---|---|
| `ARCHIVE` (positional) | (required) | Path to the archive to update |
| `-i`, `--input` | (required) | TSV of genomes to add (same format as `build`) |
| `-t`, `--threads` | `4` | I/O and compression worker threads |
| `-z`, `--zstd-level` | `3` | Compression level for new SHRD sections |

### Notes

- New genomes are added in a fresh SHRD section appended to the file; existing shards are not rewritten.
- GIDX, ACCX, TAXN, KMRX, and CATL sections are rebuilt and appended; old sections are superseded (marked with the tombstone flag in their SectionDesc) in the new TOC.
- The file is never truncated during `add`; partial writes leave the original file intact.

---

## rm

Soft-deletes genomes by accession. Tombstoned genomes remain on disk but are excluded from all queries. Use `merge` to compact and physically remove them.

```
genopack rm ARCHIVE.gpk ACCESSION [ACCESSION...] [options]
```

### Options

| Flag | Description |
|---|---|
| `ACCESSION` (positional, repeatable) | Accession strings to tombstone |
| `--accessions-file FILE` | File with one accession per line |
| `--dry-run` | Print which genomes would be tombstoned without modifying the file |

### Example

```bash
genopack rm gtdb_r226.gpk GCA_000001405.29 GCA_000008865.2
```

---

## dedup

Removes sequence duplicates from an archive. Two genomes are considered duplicates if they share the same OPH fingerprint **and** the same `genome_length`. Among duplicates, the genome with the highest `completeness_x10` is retained; ties are broken by lowest `contamination_x10`, then by earliest `date_added`.

```
genopack dedup ARCHIVE.gpk [options]
```

### Options

| Flag | Default | Description |
|---|---|---|
| `-o`, `--output FILE` | — | Write deduplicated archive here instead of modifying in place |
| `-t`, `--threads` | `4` | Worker threads |

Without `--output`, dedup operates in-place by tombstoning duplicates (no compaction). With `--output`, a new compacted archive is written.

### Example

```bash
# In-place dedup (tombstones duplicates, original size unchanged)
genopack dedup mags.gpk

# Deduplicate and compact to a new file
genopack dedup mags.gpk -o mags_dedup.gpk
```

---

## taxonomy

Queries taxonomy information from the TAXN and TXDB sections.

```
genopack taxonomy ARCHIVE.gpk [--accession ACC]
```

Without `--accession`, prints a tree summary: total nodes, depth, genome counts per rank.

With `--accession ACC`, prints the full lineage string for that accession.

### Example

```bash
# Lineage for a specific genome
genopack taxonomy gtdb_r226.gpk --accession GCA_000001405.29
# Output: d__Bacteria;p__Proteobacteria;c__Gammaproteobacteria;...

# Archive-wide taxonomy summary
genopack taxonomy gtdb_r226.gpk
```

---

## similar

Finds genomes with similar tetranucleotide composition to a query genome using cosine similarity over KMRX profiles.

```
genopack similar ARCHIVE.gpk ACCESSION [options]
```

### Options

| Flag | Default | Description |
|---|---|---|
| `ACCESSION` (positional) | (required) | Query genome accession |
| `-k`, `--top-k` | `10` | Return the top-k most similar genomes |
| `--min-sim` | `0.0` | Minimum cosine similarity threshold (0.0–1.0) |
| `-t`, `--threads` | `4` | Parallel scoring threads |

### Output

Tab-separated table: `rank`, `accession`, `genome_id`, `cosine_similarity`, `taxonomy`.

### Notes

All profiles are L2-normalised at build time, so cosine similarity is a dot product. The full profile matrix is scanned linearly; for archives with > 500k genomes this takes a few seconds. Future versions may support HNSW approximate search using the KMRX section.

### Example

```bash
genopack similar gtdb_r226.gpk GCA_000001405.29 -k 20 --min-sim 0.85
```

---

## reindex

Rebuilds missing or corrupted index sections (GIDX, ACCX) by scanning SHRD and CATL sections. Useful for recovering from interrupted writes or for archives created by third-party tools.

```
genopack reindex ARCHIVE.gpk [options]
```

### Options

| Flag | Description |
|---|---|
| `--force` | Rebuild index sections even if they appear present and valid |
| `-v`, `--verbose` | Log progress |

Reindex appends new GIDX and ACCX sections and updates the TOC. It does not rewrite SHRD or CATL data.

### Example

```bash
genopack reindex corrupted.gpk --force -v
```

---

## Exit Codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | General error (see stderr) |
| 2 | Usage / argument error |
| 3 | Archive format error or checksum failure |
| 4 | Accession not found |
| 5 | Disk full or write error |
