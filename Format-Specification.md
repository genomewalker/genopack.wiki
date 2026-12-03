# GPK Binary Format Specification

> The current format is **GPK3** (`FORMAT_MAJOR` 3, `FORMAT_MINOR` 0, `include/genopack/format.hpp`). The full, maintained specification is the docs page [Binary Format](https://genomewalker.github.io/genopack/format/). The GPK2 text further down is kept for reference only and is **superseded**: its header, descriptor and footer sizes are wrong for current archives.

## GPK3 summary

A `.gpk` is a single file: `FileHeader`, appended sections, a MetaBundle directory, the TOC, and a `TailLocator` at end of file. Multipart sets are directories of `part_*.gpk` files.

| Structure | Size | Notes |
|---|---|---|
| `FileHeader` | 256 B | magic `GPK3` (`0x334B5047`); offsets 0..39 match GPK2; adds ABI tag, build-params hash, generation, shard-set UUID, directory back-anchor |
| `SectionDesc` | 112 B | GPK2's 80 B plus `derivation_hash`, `semantic_schema_hash`, `header_size` |
| `TocHeader` | 128 B | magic `TOCB` |
| `TailLocator` | 128 B | magic `GPKT` (`0x544B5047`); holds TOC offset/size and MetaBundle offset/size; adds file UUID and directory hash |
| `MetaHeader` / `MetaTrailer` | 128 B / 32 B | magic `GMET`; one read returns the whole section directory |

Section types: SHRD, CATL, GIDX, ACCX, CIDX, TAXN, TXDB, SKCH, KMRX, TOMB, TOCB, BPRM, GSTX, GCOV, FCOV, FMHR, CORE, PCOR, GAMI, QCOL, XQAL, CQAL, PROF, QCTG, and legacy QUAL. The docs page describes each one.

---

## Historical: GPK2 layout (superseded)


This document describes the on-disk layout of `.gpk` (GenomePack v2) archive files. The format is designed for efficient random access, incremental updates, and parallel I/O on large-scale genome collections.

---

### Design Principles

- **Self-describing**: every section carries its own magic, version, and checksum; no external manifest needed.
- **Append-friendly**: new sections are appended; the TOC at the tail always reflects the live view.
- **OPH-ordered shards**: genomes are sorted by Optimal Prefix Hash (OPH) fingerprint within each shard, enabling near-neighbour lookups without a full scan.
- **Parquet-style tail locator**: the last 64 bytes of the file are a fixed-size struct pointing to the TOC. Readers seek to EOF−64, validate the magic, then seek to `toc_offset`.

---

### File Layout

A well-formed `.gpk` file is structured as follows:

```
┌─────────────────────────────┐  offset 0
│       FileHeader (128B)     │
├─────────────────────────────┤
│       SHRD section 0        │
│       SHRD section 1        │
│       …                     │
├─────────────────────────────┤
│       CATL section          │
├─────────────────────────────┤
│       GIDX section          │
├─────────────────────────────┤
│       ACCX section          │
├─────────────────────────────┤
│       TAXN section          │
├─────────────────────────────┤
│       TXDB section          │
├─────────────────────────────┤
│       KMRX section          │
├─────────────────────────────┤
│       TOCB section          │
├─────────────────────────────┤
│       TailLocator (64B)     │  offset EOF−64
└─────────────────────────────┘
```

Sections may appear in any order; the TOC is authoritative. The layout above reflects the canonical build order and is optimised for linear read-through during merge.

---

### TailLocator

The last 64 bytes of every `.gpk` file are a `TailLocator`. This mirrors the Parquet footer approach: a reader needs only two seeks (EOF−64 then `toc_offset`) to fully parse the file.

| Field | Type | Offset | Description |
|---|---|---|---|
| `magic` | `uint64_t` | 0 | `0x47504B32544C4F43` (`"GPK2TLOC"` LE) |
| `toc_offset` | `uint64_t` | 8 | Byte offset of the live TOC section |
| `toc_size` | `uint64_t` | 16 | Byte size of the TOC section (compressed+header) |
| `generation` | `uint32_t` | 24 | Monotonically increasing write generation |
| `checksum` | `uint32_t` | 28 | CRC32 of bytes 0–27 of this struct |
| `_reserved` | `uint8_t[32]` | 32 | Zero-padded; reserved for future use |

Total: **64 bytes**.

---

### FileHeader

Starts at byte offset 0. Fixed size: **128 bytes**.

| Field | Type | Offset | Description |
|---|---|---|---|
| `magic` | `uint64_t` | 0 | `GPK2_MAGIC` = `0x47504B320000002` |
| `version_major` | `uint16_t` | 8 | Breaking format version |
| `version_minor` | `uint16_t` | 10 | Non-breaking additions |
| `_pad` | `uint32_t` | 12 | Alignment padding |
| `file_uuid_lo` | `uint64_t` | 16 | Low 64 bits of random file UUID |
| `file_uuid_hi` | `uint64_t` | 24 | High 64 bits of random file UUID |
| `created_at_unix` | `int64_t` | 32 | Creation time (Unix seconds) |
| `flags` | `uint64_t` | 40 | Bitfield; bit 0 = read-only snapshot |
| `_reserved` | `uint8_t[80]` | 48 | Zero-padded |

Total: **128 bytes**.

The UUID is generated at build time and survives merges (merged archives retain the UUID of the primary input). It is used to detect accidental double-merges.

---

### Section Descriptor (SectionDesc)

Every entry in the TOC is a `SectionDesc`. Sections themselves begin with an identical in-band copy of their descriptor (the first 80 bytes of each section equal its TOC entry), allowing consistency cross-checks.

| Field | Type | Size | Description |
|---|---|---|---|
| `type` | `char[4]` | 4 | Four-character section magic (e.g. `SHRD`, `CATL`) |
| `version` | `uint16_t` | 2 | Section schema version |
| `flags` | `uint16_t` | 2 | Bit 0 = compressed; bit 1 = tombstoned (soft-deleted) |
| `section_id` | `uint32_t` | 4 | Unique monotone ID within file |
| `_pad` | `uint32_t` | 4 | Alignment |
| `file_offset` | `uint64_t` | 8 | Absolute byte offset of section start |
| `compressed_size` | `uint64_t` | 8 | On-disk size of section payload |
| `uncompressed_size` | `uint64_t` | 8 | Size after decompression (= compressed_size if uncompressed) |
| `item_count` | `uint64_t` | 8 | Semantic item count (genomes, rows, nodes…) |
| `aux0` | `uint64_t` | 8 | Section-specific auxiliary field |
| `aux1` | `uint64_t` | 8 | Section-specific auxiliary field |
| `checksum` | `uint8_t[16]` | 16 | XXH3-128 of the uncompressed section payload |

Total: **80 bytes** per descriptor.

---

### SHRD — Genome Shard Section

**Type magic**: `SHRD`

Each SHRD section contains a contiguous block of genome FASTA sequences, zstd-compressed as a single stream. Genomes within a shard are sorted by OPH fingerprint, which approximates MinHash similarity ordering and clusters related genomes together for efficient neighbourhood queries.

#### ShardHeader

Located immediately after the SectionDesc (at `file_offset + 80`):

| Field | Type | Description |
|---|---|---|
| `shard_index` | `uint32_t` | 0-based index of this shard |
| `genome_count` | `uint32_t` | Number of genomes in shard |
| `min_oph` | `uint64_t` | Minimum OPH fingerprint in shard |
| `max_oph` | `uint64_t` | Maximum OPH fingerprint in shard |
| `_reserved` | `uint8_t[16]` | Zero-padded |

#### Genome Directory

Immediately after `ShardHeader` is an array of `genome_count` directory entries, sorted by `oph_fingerprint`:

| Field | Type | Description |
|---|---|---|
| `genome_id` | `uint64_t` | Global genome identifier |
| `oph_fingerprint` | `uint64_t` | OPH fingerprint (sort key) |
| `offset` | `uint32_t` | Byte offset within decompressed shard payload |
| `size` | `uint32_t` | Byte size of FASTA data within decompressed payload |

#### FASTA Frames

The compressed payload (after the directory) contains FASTA records concatenated without padding. Each record is standard multi-line FASTA. The `offset`/`size` fields in the directory index into the decompressed byte stream.

**SectionDesc aux fields for SHRD**:
- `aux0`: `shard_index`
- `aux1`: `genome_count`

---

### CATL — Genome Catalog Section

**Type magic**: `CATL`

Columnar metadata for every genome in the archive. Stored as zstd-compressed row groups of `GenomeMeta` structs. All numeric quality metrics use integer-scaled fixed-point to avoid floating-point portability issues.

#### GenomeMeta (per-row record)

| Field | Type | Description |
|---|---|---|
| `genome_id` | `uint64_t` | Global genome identifier |
| `shard_id` | `uint32_t` | Which SHRD section contains the sequence |
| `genome_length` | `uint64_t` | Total assembly length (bp) |
| `n_contigs` | `uint32_t` | Number of contigs/scaffolds |
| `gc_pct_x100` | `uint16_t` | GC% × 100 (e.g. 5123 = 51.23%) |
| `completeness_x10` | `uint16_t` | CheckM completeness × 10 (0–1000) |
| `contamination_x10` | `uint16_t` | CheckM contamination × 10 |
| `_pad` | `uint16_t` | Alignment |
| `oph_fingerprint` | `uint64_t` | OPH fingerprint (matches SHRD directory) |
| `date_added` | `int64_t` | Unix timestamp when genome was added |
| `flags` | `uint32_t` | Bit 0 = tombstoned; bit 1 = representative |

Row group size is configurable at build time (default: 65536 rows per group). The CATL section enables efficient filtered scans (e.g. `--min-completeness`, `--max-contamination`) without decompressing any SHRD data.

---

### GIDX — Genome Index Section

**Type magic**: `GIDX`

Provides O(1) lookup of a genome given its `genome_id`. Implemented as a sorted array of fixed-size records enabling binary search.

#### GidxRecord

| Field | Type | Description |
|---|---|---|
| `genome_id` | `uint64_t` | Global genome identifier (sort key) |
| `section_id` | `uint32_t` | `section_id` of the SHRD containing this genome |
| `dir_index` | `uint32_t` | Index into that shard's genome directory |
| `catl_row` | `uint64_t` | Row index in CATL for metadata lookup |

The array is stored uncompressed to enable direct binary search by `genome_id` without full decompression. `item_count` in SectionDesc gives the array length.

---

### ACCX — Accession Index Section

**Type magic**: `ACCX`

Maps accession strings (e.g. `GCA_000001405.29`) to `genome_id` values. Implemented as an FNV-1a open-addressing hash table stored as a flat byte array.

#### Layout

```
AccxHeader (32B)
  magic:        uint64_t  ("ACCX____")
  bucket_count: uint64_t  (power of two)
  entry_count:  uint64_t  (live entries)
  _reserved:    uint64_t

AccxBucket[bucket_count]
  key_offset:   uint32_t  (offset into string pool; 0 = empty bucket)
  key_len:      uint16_t
  _pad:         uint16_t
  genome_id:    uint64_t

string_pool (null-terminated accession strings, packed)
```

Hash function: FNV-1a 64-bit over the accession bytes. Load factor is capped at 0.7 at build time; the table is rebuilt on merge if load exceeds 0.75. The entire section is zstd-compressed.

---

### TAXN — Accession Taxonomy Section

**Type magic**: `TAXN`

Maps accession strings to full GTDB-style lineage strings. Uses the same FNV-1a open-addressing layout as ACCX, with lineage strings stored in a separate pool.

#### Layout

```
TaxnHeader (32B)  — identical layout to AccxHeader
TaxnBucket[bucket_count]
  key_offset:     uint32_t  (offset into accession pool)
  key_len:        uint16_t
  val_offset:     uint32_t  (offset into lineage pool)
  val_len:        uint16_t
  _pad:           uint32_t

accession_pool  (null-terminated strings)
lineage_pool    (null-terminated lineage strings)
```

Lineage format: `d__{domain};p__{phylum};c__{class};o__{order};f__{family};g__{genus};s__{species}`. Empty ranks are represented as `d__` (two trailing underscores with no value).

The entire section is zstd-compressed as a single stream.

---

### TXDB — Taxonomy Tree Section

**Type magic**: `TXDB`

Full taxonomy tree with named nodes and parent–child relationships. Supports subtree enumeration and rank-based queries.

#### TxdbHeader (80 bytes)

| Field | Type | Description |
|---|---|---|
| `magic` | `uint64_t` | `"TXDB____"` |
| `node_count` | `uint32_t` | Total number of tax nodes |
| `root_taxid` | `uint32_t` | Taxid of the tree root (typically 1) |
| `name_pool_offset` | `uint64_t` | Byte offset of name pool relative to section payload start |
| `name_pool_size` | `uint64_t` | Size of name pool in bytes |
| `hash_table_offset` | `uint64_t` | Byte offset of accession→taxid hash table |
| `hash_table_size` | `uint64_t` | Size of hash table in bytes |
| `_reserved` | `uint8_t[24]` | Zero-padded |

#### TaxRank Enum

```c
enum TaxRank : uint8_t {
    RANK_NO_RANK  = 0,
    RANK_DOMAIN   = 1,
    RANK_PHYLUM   = 2,
    RANK_CLASS    = 3,
    RANK_ORDER    = 4,
    RANK_FAMILY   = 5,
    RANK_GENUS    = 6,
    RANK_SPECIES  = 7,
};
```

#### TaxNodeRecord (16 bytes)

| Field | Type | Description |
|---|---|---|
| `taxid` | `uint32_t` | Numeric taxid |
| `parent_taxid` | `uint32_t` | Parent taxid (root points to itself) |
| `name_offset` | `uint32_t` | Offset into name pool for null-terminated name |
| `rank` | `TaxRank` | Rank enum value |
| `flags` | `uint8_t` | Bit 0 = has genomes in this archive |
| `_pad` | `uint16_t` | Alignment |

Nodes are stored sorted by `taxid`. The accession→taxid hash table follows the same FNV-1a open-addressing scheme as ACCX. The entire section payload (header + nodes + name pool + hash table) is zstd-compressed.

---

### KMRX — K-mer Profile Section

**Type magic**: `KMRX`

Stores L2-normalised canonical tetranucleotide (k=4) frequency profiles for all genomes. Used by the `similar` command for cosine-similarity search. Profiles are intentionally stored **uncompressed** because float32 arrays compress poorly with general-purpose codecs and the access pattern is random.

#### KmrxHeader (32 bytes)

| Field | Type | Description |
|---|---|---|
| `magic` | `uint64_t` | `"KMRX____"` |
| `genome_count` | `uint64_t` | Number of profiles |
| `profile_dim` | `uint32_t` | Feature dimension (136 for canonical k=4) |
| `k` | `uint8_t` | k-mer length (always 4) |
| `_reserved` | `uint8_t[7]` | Zero-padded |

#### Data Layout

Immediately after `KmrxHeader`:

```
uint64_t genome_ids[genome_count]        // sorted ascending
float    profiles[genome_count × 136]    // row-major, L2-normalised
```

Lookup: binary search `genome_ids` for target `genome_id` to obtain index `i`; profile is at `profiles[i * 136]`. Cosine similarity reduces to a dot product because all profiles are L2-normalised.

The 136-dimensional feature space covers all canonical 4-mers (256 4-mers collapsed to 136 canonical forms under reverse-complement equivalence).

---

### TOCB — Table of Contents Section

**Type magic**: `TOCB`

The authoritative index of all live sections in the file. Always the last full section before `TailLocator`. On incremental update, a new TOCB is appended and `TailLocator.toc_offset` is updated (the previous TOCB remains in the file but is superseded).

#### TocHeader

| Field | Type | Description |
|---|---|---|
| `magic` | `uint64_t` | `"TOCB____"` |
| `generation` | `uint32_t` | Must match `TailLocator.generation` |
| `live_count` | `uint32_t` | Number of live SectionDesc entries that follow |
| `total_count` | `uint32_t` | Total entries including superseded TOCs |
| `_pad` | `uint32_t` | Alignment |
| `prev_toc_offset` | `uint64_t` | Offset of previous TOCB (0 if none) |
| `catalog_root_section_id` | `uint32_t` | `section_id` of the active CATL |
| `accession_root_section_id` | `uint32_t` | `section_id` of the active ACCX |
| `tombstone_root_section_id` | `uint32_t` | `section_id` of the active TOMB (0 if none) |
| `_reserved` | `uint8_t[20]` | Zero-padded |

Immediately following `TocHeader`: an array of `live_count` `SectionDesc` entries describing all live sections (including the TOCB itself as the last entry).

---

### TOMB — Tombstone Section

**Type magic**: `TOMB`

A compact bitset recording soft-deleted genome IDs. Bit `i` is set if `genome_id = i` has been tombstoned via `genopack rm`. Tombstoned genomes remain physically in their SHRD section but are excluded from all query results. `genopack dedup` and `genopack merge` honour tombstones and do not copy tombstoned genomes to output archives.

The bitset is zstd-compressed. Capacity is rounded up to the next multiple of 64 bits. `item_count` in SectionDesc gives the number of set (tombstoned) bits.

---

### Checksums and Integrity

- Each `SectionDesc.checksum[16]` is an XXH3-128 hash of the **uncompressed** section payload, computed before compression.
- `TailLocator.checksum` is a CRC32 of the first 28 bytes of the TailLocator struct.
- `genopack stat` verifies checksums for all sections. Pass `--verify` to force full decompression and re-hash.

---

### SSIG and SCAL — source sequence identity

`SSIG` records a genome's SHA-256 signature over its contig sequences. Headers, wrapping, and contig order do not affect the signature. Repeated contigs retain their multiplicity, and strand orientation is significant.

`SCAL` records the canonical accession and part for each source genome. A map can point into another part of the archive set. See the [format specification](https://genomewalker.github.io/genopack/format/) for the layout and the [CLI reference](https://genomewalker.github.io/genopack/cli/) for the export, import, and readback commands.

### Versioning

`version_major` in `FileHeader` is incremented on breaking changes. Readers must reject files where `version_major` exceeds their supported maximum. `version_minor` additions are backward-compatible; older readers silently ignore unknown section types.

Current version: **major=2, minor=0**.
