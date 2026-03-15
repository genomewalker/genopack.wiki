# Geodesic Integration

This page describes how [geodesic](https://github.com/genomewalker/geodesic), the dereplication and diversity-estimation pipeline, uses genopack `.gpk` archives as its genome sequence and taxonomy source.

---

## Overview

Without genopack, geodesic opens one FASTA file per genome per species cluster — commonly 130 000+ individual NFS file opens per run on GTDB-scale datasets. At that scale, NFS metadata operations (open, stat, close) dominate wall time and saturate the metadata server.

With genopack, the entire genome collection is a single memory-mapped `.gpk` file. geodesic calls `genopack::ArchiveReader` to fetch sequences and taxonomy by accession, reducing NFS metadata pressure to a single file open regardless of dataset size.

---

## Invoking geodesic with a .gpk Archive

Pass the archive path via `--pack`:

```bash
geodesic derep \
  --pack /nfs/archives/gtdb_r226_mags.gpk \
  --ani-threshold 0.95 \
  --threads 32 \
  --output derep_output/
```

geodesic detects the `.gpk` extension automatically and activates the archive code path. No separate FASTA directory or taxonomy TSV is required; both are read from the archive.

For commands that do not include `--pack`, geodesic falls back to its legacy per-file mode and expects `--fasta-dir` and `--taxonomy-tsv` as before. Both modes are supported in the same binary.

---

## Internal Integration Points

### pipeline.cpp — Archive Initialisation

`pipeline.cpp` is the entry point for `geodesic derep`. The relevant section (abbreviated):

```cpp
// Detect .gpk extension and open ArchiveReader
if (ends_with(opts.pack_path, ".gpk")) {
    pipeline.archive = std::make_unique<genopack::ArchiveReader>(opts.pack_path);
    pipeline.use_pack = true;
    log::info("Opened genopack archive: {} ({} genomes)",
              opts.pack_path, pipeline.archive->genome_count());
}
```

The `ArchiveReader` constructor memory-maps the file, parses the `TailLocator`, loads the TOC, and validates section checksums. It does not decompress any SHRD or CATL data at open time.

### taxon_processor.cpp — Taxonomy Index

`TaxonProcessor::build_index_from_gpk` replaces the legacy `build_index_from_tsv` when a pack is present:

```cpp
void TaxonProcessor::build_index_from_gpk(const genopack::ArchiveReader& reader) {
    // Iterates CATL row groups; for each live genome calls reader.taxonomy_for_accession()
    // which queries the TAXN section hash table — no file I/O beyond the mmap'd archive.
    for (auto& row : reader.catl_rows()) {
        auto lineage = reader.taxonomy_for_accession(row.accession);
        index_.emplace(row.accession, parse_lineage(lineage));
    }
}
```

The TAXN section hash table fits in L3 cache for typical archives (~50 MB for 300k genomes), so taxonomy lookups during dereplication are effectively in-memory.

### taxon_processor.hpp — Interface

`TaxonProcessor` exposes two build paths declared in the header:

```cpp
// Legacy: reads taxonomy from an external TSV
void build_index_from_tsv(const std::filesystem::path& tsv_path);

// Pack: reads from TAXN section of an open ArchiveReader
void build_index_from_gpk(const genopack::ArchiveReader& reader);
```

The pipeline selects the appropriate overload based on `pipeline.use_pack`.

### Sequence Fetch

During the ANI computation phase, geodesic fetches genome sequences by accession:

```cpp
std::string fasta = pipeline.archive->fetch_by_accession(accession);
```

`fetch_by_accession` performs:
1. Hash lookup in ACCX → `genome_id`
2. Binary search in GIDX → `(section_id, dir_index)`
3. Decompress only the single genome's FASTA frame from the relevant SHRD section

Steps 1 and 2 are pure in-memory operations on already-mapped data. Step 3 decompresses a zstd stream; the decompressor is re-used across calls within a thread to amortise context allocation.

---

## Build System

### CMakeLists.txt

geodesic's `CMakeLists.txt` expects genopack to be available as a sibling directory or via `CMAKE_PREFIX_PATH`:

```cmake
find_package(genopack REQUIRED)

target_link_libraries(geodesic_lib
    PRIVATE
        genopack::genopack_lib
)

target_include_directories(geodesic_lib
    PRIVATE
        ${genopack_INCLUDE_DIRS}   # expands to genopack/include
)
```

The `genopack_lib` target is defined in genopack's own `CMakeLists.txt` and links against `libzstd` and `libxxhash` (both bundled as genopack submodule dependencies).

### Building with genopack support

```bash
cmake -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH=/path/to/genopack/install \
  ..
cmake --build build --parallel
```

To build without genopack support (legacy mode only):

```bash
cmake -B build -DGEODESIC_WITH_GENOPACK=OFF ..
```

When `GEODESIC_WITH_GENOPACK=OFF`, the `--pack` flag is unavailable and all archive-related code is compiled out.

---

## Performance Comparison

The following figures are from a GTDB r226 dereplication run (317 000 genomes, 95% ANI threshold, 32 threads, 10 GbE NFS):

| Mode | NFS file opens | Wall time (index phase) | Wall time (total) |
|---|---|---|---|
| Legacy (per-file) | 317 000 | ~18 min | ~4.2 h |
| genopack (`--pack`) | 1 | ~45 s | ~2.1 h |

The index phase speedup (~24×) comes entirely from eliminating NFS metadata operations. ANI computation itself is identical between modes; the remaining wall time reduction reflects fewer cache misses from sequential SHRD reads vs scattered per-file reads.

---

## Limitations and Known Issues

- **KMRX not used by geodesic**: The `similar` subcommand in the genopack CLI uses KMRX profiles for tetranucleotide-similarity search, but geodesic's ANI-based dereplication does not. Future versions of geodesic may use KMRX for pre-filtering ANI candidate pairs.
- **In-memory TAXN**: The full TAXN section is loaded into a hash map in `build_index_from_gpk`. For archives with > 5M genomes this can use several hundred MB of RAM. Future work will allow lazy lookup directly from the mmap'd TAXN table.
- **Single archive per run**: geodesic currently accepts only one `--pack` path. If your collection spans multiple `.gpk` files, merge them first with `genopack merge`.
