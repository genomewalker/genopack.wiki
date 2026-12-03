# Geodesic Integration

> geodesic's own documentation is authoritative for its internals.

This page describes how [geodesic](https://github.com/genomewalker/geodesic), the dereplication and diversity-estimation pipeline, uses genopack `.gpk` archives as its genome sequence, sketch and taxonomy source.

---

## Overview

Without genopack, a GTDB-scale run opens one FASTA file per genome, and NFS metadata operations dominate wall time. With genopack, the collection is one memory-mapped `.gpk` file, or a directory of `part_*.gpk` files, so each run opens a handful of files regardless of dataset size.

---

## Exact source aliases

Genopack can record that two accessions have identical contig sequences. The archive keeps both accessions. Geodesic reads the canonical map before clustering and counts the canonical genome once. Pass the whole pack directory when a canonical accession is in a different part.

In a dereplication run, `<prefix>_source_aliases.tsv` links each requested alias to its canonical accession. In a scatter run, the corresponding file is `source_aliases.tsv` in the scatter directory. Use the canonical accession to look up the cluster assignment. [Geodesic output tables](https://github.com/genomewalker/geodesic/wiki/Derep-Output)

## Invoking geodesic with a pack

`--pack` is required for `geodesic derep`, `update`, `scatter`, `ani`, `validate-ani` and `check`; there is no per-file fallback.

```bash
geodesic derep \
  --pack /nfs/archives/gtdb_r232_reps/ \
  --ani-threshold 0.95 \
  --threads 32 \
  -o derep_output/
```

`--pack` accepts a single `.gpk` file or a directory of `part_*.gpk` files. `--emit-gpd` writes the derep result as a `.gpd` archive, which genopack reads with `DerepView` (format: `DEREP_FORMAT.md` in the genopack repository).

---

## How geodesic reads the pack

- **Opening:** a path ending in `.gpk` is opened with `genopack::ArchiveReader` (default-constructed, then `open(path)`) and wrapped in `SinglePackReader`; any other path is opened as a directory of parts by `MultiPackReader` (`src/pipeline.cpp`).
- **Taxonomy:** `taxonomy_for_accession(acc)` reads the TAXN section; no taxonomy TSV is needed.
- **Sketches:** `build_index_from_gpk_sketches` reads the stored OPH sketches from the SKCH section in parallel batches (`sketch_for_ids`), so geodesic does not re-sketch genomes.
- **Sequences:** `visit_shard_batches` streams the needed genomes shard by shard, so each shard is decompressed once.

Opening an archive reads the `TailLocator` and the MetaBundle section directory and bounds-checks every section descriptor. It does not decompress shards or verify per-section content checksums; `genopack verify` does that.

---

## Build system

geodesic links genopack's static library. Point CMake at it explicitly, or keep genopack as a sibling checkout with a `build/` directory and it is found automatically:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release \
  -DGENOPACK_INCLUDE_DIR=/path/to/genopack/include \
  -DGENOPACK_LIBRARY=/path/to/genopack/build/libgenopack_lib.a
cmake --build build --parallel
```

Configuration fails if genopack is not found; there is no build without it.

---

## Performance comparison

Historical measurement from 2026-03 (GTDB r226, 317,000 genomes, 95% ANI, 32 threads, 10 GbE NFS). It was not re-run against current code.

| Mode | NFS file opens | Wall time (index phase) | Wall time (total) |
|---|---|---|---|
| Per-file (removed) | 317 000 | ~18 min | ~4.2 h |
| genopack (`--pack`) | 1 | ~45 s | ~2.1 h |

---

## Limitations

- **KMRX is not used by geodesic.** genopack has no `similar` CLI subcommand (removed in v1.0.0) and no built-in top-k search; KMRX k=4 profiles are read with `ArchiveReader::kmer_profile*` and compared with `cosine_similarity`. Geodesic's ANI-based dereplication uses OPH sketches instead.
