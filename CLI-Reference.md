# CLI Reference

> Generated verbatim from `genopack <command> --help`. Explanations, code-resolved defaults and examples are in the [docs CLI reference](https://genomewalker.github.io/genopack/cli/).

## Commands

- [`genopack build`](#genopack-build)
- [`genopack enrich`](#genopack-enrich)
- [`genopack extract`](#genopack-extract)
- [`genopack source-directory-sha256`](#genopack-source-directory-sha256)
- [`genopack source-signatures`](#genopack-source-signatures)
- [`genopack add-source-signatures`](#genopack-add-source-signatures)
- [`genopack source-canonicals`](#genopack-source-canonicals)
- [`genopack slice`](#genopack-slice)
- [`genopack stat`](#genopack-stat)
- [`genopack neighbors`](#genopack-neighbors)
- [`genopack inspect`](#genopack-inspect)
- [`genopack merge`](#genopack-merge)
- [`genopack add`](#genopack-add)
- [`genopack dedup`](#genopack-dedup)
- [`genopack rm`](#genopack-rm)
- [`genopack taxonomy`](#genopack-taxonomy)
- [`genopack taxonomy show`](#genopack-taxonomy-show)
- [`genopack taxonomy normalize`](#genopack-taxonomy-normalize)
- [`genopack taxonomy partition`](#genopack-taxonomy-partition)
- [`genopack taxonomy assign-taxids`](#genopack-taxonomy-assign-taxids)
- [`genopack taxonomy diff`](#genopack-taxonomy-diff)
- [`genopack taxonomy patch`](#genopack-taxonomy-patch)
- [`genopack taxonomy unify`](#genopack-taxonomy-unify)
- [`genopack taxdump`](#genopack-taxdump)
- [`genopack reindex`](#genopack-reindex)
- [`genopack subset`](#genopack-subset)
- [`genopack repack`](#genopack-repack)
- [`genopack coordinator`](#genopack-coordinator)
- [`genopack verify`](#genopack-verify)
- [`genopack check`](#genopack-check)
- [`genopack ingest`](#genopack-ingest)
- [`genopack report`](#genopack-report)
- [`genopack profile`](#genopack-profile)
- [`genopack profile add`](#genopack-profile-add)
- [`genopack profile list`](#genopack-profile-list)
- [`genopack qcontig`](#genopack-qcontig)
- [`genopack decontaminate`](#genopack-decontaminate)
- [`genopack gcov`](#genopack-gcov)
- [`genopack pcore`](#genopack-pcore)
- [`genopack gami`](#genopack-gami)
- [`genopack gami build`](#genopack-gami-build)
- [`genopack tier`](#genopack-tier)
- [`genopack tier merge`](#genopack-tier-merge)
- [`genopack tier stamp`](#genopack-tier-stamp)
- [`genopack calibrate`](#genopack-calibrate)
- [`genopack cladesplit`](#genopack-cladesplit)
- [`genopack cladesplit build`](#genopack-cladesplit-build)
- [`genopack cladesplit score`](#genopack-cladesplit-score)
- [`genopack cladesplit aamers`](#genopack-cladesplit-aamers)
- [`genopack bench-grid`](#genopack-bench-grid)
- [`genopack sim`](#genopack-sim)
- [`genopack markers`](#genopack-markers)
- [`genopack markers build`](#genopack-markers-build)
- [`genopack markers remerge`](#genopack-markers-remerge)
- [`genopack markers score`](#genopack-markers-score)

## `genopack`

```text
genopack — genome archive
Usage: genopack [OPTIONS] SUBCOMMAND

Options:
  -h,--help                   Print this help message and exit

Subcommands:
  source-directory-sha256     Print the SHA-256 of the current archive directory and tail
  source-signatures           Export live source contig multiset signatures as TSV
  source-canonicals           Export live source-to-global canonical mappings as TSV
  add-source-signatures       Attach verified live-source signatures and global canonical mappings to a staged GPK
  build                       Build a new archive from a genome TSV (default codec mode auto-selects plain vs delta)
  enrich                      Rebuild a thin archive produced by `build --thin` into a new archive with GSTX/GCOV, reading sequences locally from the thin .gpk (no NFS opens). GSTX, and so GCOV, need --taxon-group and a multi-k --sketch-kmers (e.g. 16,21,31), both off by default. PCORE needs --pcore. Enrich writes no CORE or GAMI; run `genopack gami build` for GAMI.
  extract                     Extract genomes by quality or accession
  slice                       Extract a subsequence by accession and sequence coordinates
  stat                        Show archive statistics
  neighbors                   A priori nearest-in-DB member per query accession from the derep .gpd cluster structure (cluster rep = nearest representative-DB member, no alignment). For ancient-metasim absent-taxon placement.
  inspect                     Report sketch layout and preload memory cost for a .gpk archive or directory of parts
  merge                       Merge multiple .gpk archives into one
  add                         Append genomes to an existing archive. Updates CATL/ACCX/GIDX/TAXN/TXDB/CIDX/KMRX immediately.
  dedup                       Tombstone genomes whose sequence equals another's, within and across parts: candidates share sketch fingerprint and length, removal needs equal contig sets; the kept copy is chosen by accession prefix (--prefer, then any other name, then --demote), then the smallest accession
  rm                          Tombstone (delete) genomes by accession
  taxonomy                    Taxonomy utilities: lookup from archive, normalize TSV, partition for distributed build
  taxdump                     Export taxonomy as NCBI taxdump or high-performance columnar binary
  reindex                     Append or rebuild GIDX/TXDB/CIDX/SKCH sections on an existing archive
  subset                      Subset an archive to a set of accessions by COPYING the kept genomes' sections (sequences, sketches, QUAL, taxonomy, KMRX) directly -- no source FASTA, no re-sketching, original QUAL preserved. For a multipart directory, subsets each part_*.gpk. Genome IDs are preserved (sparse); corpus-derived sections (GSTX/CIDX/HNSW) are dropped.
  repack                      Re-shard an archive by taxonomy (genus by default) for fast per-taxon access on NFS. Scans shard directories first, then decompresses the source in one sequential pass; genome IDs are preserved.
  coordinator                 Start an NFS manifest coordinator. Workers connect via 'genopack build --coordinator'. Creates the output .gpk file, allocates write offsets for workers, writes unified TOC.
  verify                      Verify XXH128 checksums of all shards and TOC. Exits 0 if all pass.
  check                       Compute per-genome quality scores (completeness, contamination) and write QUAL section.
  ingest                      Ingest external quality (CheckM2/anvi'o) into the archive as provenance-carrying XQAL columns.
  report                      Emit a unified per-genome quality table resolved through a named profile. Each axis is sourced from exactly one column (built-in rule or stored policy) and the report carries that column's provenance (tool/method) — fusion is explicit, never silent.
  profile                     Manage named reporting/fusion profiles stored in the archive (SEC_PROF).
  qcontig                     Dump the per-contig quality overlay: one row per (genome, contig) with offset/length/TNF/leakage, so you can see which contigs drive a genome's contamination.
  decontaminate               Iteratively remove contaminated genomes (per-contig CCO above a threshold), rebuilding genus/family models from the survivors each round so the DB and its consensus stay clean.
  gcov                        Build (or rebuild) the GCOV per-genus covariance section in an existing .gpk archive.
  pcore                       Build SEC_PCORE: the unified dense per-genus aamer reference (every aamer + prevalence). Dense enough to detect SMALL foreign contigs (the conserved-only CORE is too sparse for 1-2kb).
  gami                        SEC_GAMI tools: precomputed global aamer multiplicity index.
  tier                        IDF tier table tools: merge per-part .ptier files into a global .gtier, then stamp tier bytes into PCORE sections producing PCORE v2.
  calibrate                   Calibrate intrinsic completeness (aamer genus-core) against ground truth and write a CQAL section of calibrated per-genome columns. Ground truth: --checkm2 TSV, or the ingested XQAL if omitted. Also writes an isotonic+OLS JSON model and prints RMSE.
  cladesplit                  Protein-aamer clade-split contamination tier (GUNC-style, fast). Build a panel of genus-diagnostic aamers from clean genomes, then score genomes by lineage-split.
  bench-grid                  Heterogeneous spike-fraction × ANI-distance benchmark from a manifest TSV
  sim                         Generate synthetic fragmented/contaminated genomes for completeness/contamination benchmarking (CheckM2-compatible 20kb chunk fragmentation).
  markers                     Build or manage the SCG marker aamer panel (.mrk sidecar)
```

## `genopack build`

```text
Build a new archive from a genome TSV (default codec mode auto-selects plain vs delta)
Usage: genopack build [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT             Input TSV (accession, file_path, ...). Not required with --from-gpk.
  -o,--output TEXT REQUIRED   Output archive directory (.gpk)
  -t,--threads INT            I/O threads (decompression + compression)
  -z,--zstd-level INT         zstd compression level (1-22)
  -p,--parallel INT           Number of parallel build workers (auto-merge)
  --no-dict                   Disable shared dictionary training
  --ref-dict                  Use first genome in each shard as reference content dictionary
  --delta                     Compress non-reference blobs against first genome using zstd prefix
  --mem-delta,--no-mem-delta{false}
                              MEM-delta k-mer exact-match encoding (default: on; --no-mem-delta to disable)
  --no-cidx,--cidx{false}     Skip CIDX contig index (default: on; --cidx to build it)
  --no-gstx,--gstx{false}     Skip GSTX genus-stats index (default: on; --no-gstx to disable)
  --micro-genus-threshold UINT [0] 
                              Min genomes for a genus to get its own shard + GSTX/GCOV/FMHR consensus model; smaller genera are bin-packed and unmodeled. 0 = auto (scales with corpus: 4 if <=50k genomes, 8 if <=500k, 16 if <=2M, else 32). Lower = more genera modeled, more shards (default: auto)
  --2bit,--no-2bit{false}     2-bit sequence packing before zstd (default: on; --no-2bit to disable)
  --kmer-sort,--no-kmer-sort{false}
                              Sort genomes within each shard by kmer4_profile NN chain (default: on; --no-kmer-sort to disable)
  --taxon-group,--no-taxon-group{false}
                              Group genomes into per-taxon shards (default: on; --no-taxon-group to disable; requires taxonomy column)
  --taxon-rank TEXT           Taxonomy rank for grouping: g=genus (default), f=family
  --sketch,--no-sketch{false} Compute OPH sketches (default: on; use --no-sketch to disable)
  --tier                      Emit a .ptier side-channel file alongside the .gpk for later use by `genopack tier merge`. Records every (aamer_hash, genus_hash) pair so a global IDF tier table can be computed across all parts. Implies --pcore.
  --pcore-frac UINT [100]     FMH subsampling factor N for PCORE aamer extraction (keep 1/N aamers). Default: 100. Overridden by GENOPACK_AAMER_FRAC env var or a --markers panel. Lower = denser reference (better recall, more disk/RAM). 1 = keep all.
  --pcore,--no-pcore{false}   Build the dense PCORE small-contig reference inline (default: ON — small-contig contamination needs the dense per-genus union). The union is ~10-50x CORE and is the dominant cost; memory is bounded (spilled to $GENOPACK_SPILL_DIR) but on-disk size is large. Use --no-pcore to disable.
  --sketch-kmer INT           OPH sketch k-mer size (default: 16)
  --sketch-kmers TEXT         Comma-separated k-mer sizes: several give a multi-k SKCH, one value sets k (default: 16,21,31; pass '' to use --sketch-kmer)
  --sketch-size INT           Number of OPH bins (default: 10000)
  --sketch-syncmer INT        Open syncmer prefilter s (0=disabled, -1=auto: s=k/3; default: auto)
  -v,--verbose                Verbose progress
  --markers TEXT              Path to markers.mrk; build-time marker completeness scoring. If omitted, auto-resolved from $GENOPACK_DATA/markers.mrk or the install share dir.
  --ncbi-taxdump TEXT         Path to an NCBI taxdump dir (nodes.dmp + names.dmp). When set, lineage taxa whose scientific name is unambiguous in NCBI keep their native NCBI taxid (bit63=0, recognizable across tools); GTDB/other-only taxa stay synthetic concept_ids (bit63=1). Gives NCBI precedence — Bacteria/Archaea/Viruses share NCBI taxids 2/2157/10239 across sources.
  --contam-panel TEXT         Path to contamination .csp panel; build-time intra-genome duplication scoring. If omitted, auto-resolved from $GENOPACK_DATA/contamination.csp or the install share dir; absent → axis skipped.
  --from-gpk TEXT             Rebuild from an existing .gpk: stream decoded sequence from its shards (sequential reads) instead of opening per-genome FASTA files on NFS. -i not required.
  --tmpdir TEXT               Directory for PCORE/SKCH spill files (default: /scratch if present, else /tmp). Use a fast local NVMe path to avoid filling /tmp.
  --thin                      Ingest-only preset: skip GSTX and GCOV, deferred to `genopack enrich`; PCORE and GAMI still follow --pcore. --taxon-group stays on by default; pass --no-taxon-group so shards flush by size, not genus.
  --coordinator TEXT          NFS manifest coordinator: manifest_dir:/path/to/output.gpk. Build to a temp file then transfer sections via NFS manifest protocol. The legacy 'nfs:' prefix is accepted and stripped for backward compatibility.
```

## `genopack enrich`

```text
Rebuild a thin archive produced by `build --thin` into a new archive with GSTX/GCOV, reading sequences locally from the thin .gpk (no NFS opens). GSTX, and so GCOV, need --taxon-group and a multi-k --sketch-kmers (e.g. 16,21,31), both off by default. PCORE needs --pcore. Enrich writes no CORE or GAMI; run `genopack gami build` for GAMI.
Usage: genopack enrich [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT REQUIRED    Thin source archive (.gpk)
  -o,--output TEXT REQUIRED   Output enriched archive (.gpk)
  -t,--threads INT            Worker threads (default: 16)
  --taxon-group               Group genomes by genus for GSTX/GCOV computation (required for GCOV)
  --taxon-rank TEXT           Taxonomy rank for grouping: g=genus (default), f=family
  --markers TEXT              Path to markers.mrk; marker completeness scoring during the GCOV pass. If omitted, auto-resolved from $GENOPACK_DATA/markers.mrk or the install share dir.
  --contam-panel TEXT         Contamination panel (.csp) for duplication scoring
  --sketch-kmers TEXT         Comma-separated k-mer sizes: several give a multi-k SKCH, one value sets k (default: unset = single-k SKCH with k=16)
  --sketch-size INT           OPH bins (default: 10000)
  --sketch-syncmer INT        Syncmer s (default: auto)
  --pcore                     Also build PCORE. GAMI is not built; run `genopack gami build` afterwards
  --tmpdir TEXT               Directory for PCORE/SKCH spill files (default: /scratch if present, else /tmp)
```

## `genopack extract`

```text
Extract genomes by quality or accession
Usage: genopack extract [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Archive directory

Options:
  -h,--help                   Print this help message and exit
  --accession TEXT ...        Accession to extract (repeatable)
  --accessions-file TEXT      File with one accession per line
  --min-completeness FLOAT    Minimum completeness %
  --max-contamination FLOAT   Maximum contamination %
  -o,--out TEXT               Output FASTA (default: stdout)
  --output-dir TEXT           Write one {accession}.fa per genome to this directory
  --concat-contigs            Emit one record per genome: contigs joined by N-runs, header = accession
  --nmask                     With --concat-contigs and -o: also write <out>.nmask (per-ref effective len + N-intervals for kaiku)
  --concat-ns INT             N-run length between contigs (default 300; must exceed the longest read)
  -t,--threads INT            Threads for shard reads, decompression and file writes (default 8; NFS output scales to ~32)
  --unordered                 With -o: write genomes as they are decoded instead of in accession-list order (FASTA payload is not buffered; the default holds every genome until the end)
  --not-found TEXT            Write accessions that were not extracted, with the reason, as TSV
  --manifest TEXT             Write per-genome property TSV (bp, n_contigs, gc, completeness, contamination, oph_fingerprint, taxonomy) for the accession set, or the full catalog when no accessions are given. Metadata-only (no sequence decompression): use WITHOUT -o for a fast catalog scan to drive bp-balanced / similarity-aware partitioning; use WITH -o to emit it in the same pass as the FASTA.
```

## `genopack source-directory-sha256`

```text
Print the SHA-256 of the current archive directory and tail
Usage: genopack source-directory-sha256 [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED

Options:
  -h,--help                   Print this help message and exit
```

## `genopack source-signatures`

```text
Export live source contig multiset signatures as TSV
Usage: genopack source-signatures [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED

Options:
  -h,--help                   Print this help message and exit
  -o,--output TEXT            Output TSV (default stdout)
```

## `genopack add-source-signatures`

```text
Attach verified live-source signatures and global canonical mappings to a staged GPK
Usage: genopack add-source-signatures [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED

Options:
  -h,--help                   Print this help message and exit
  --input TEXT REQUIRED       Source signature TSV
  --canonical-map TEXT REQUIRED
                              Global canonical TSV for this part
  --part UINT REQUIRED        Source part ordinal
  --expect-directory-sha256 TEXT REQUIRED
                              SHA256 of source active TOC plus tail
```

## `genopack source-canonicals`

```text
Export live source-to-global canonical mappings as TSV
Usage: genopack source-canonicals [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED

Options:
  -h,--help                   Print this help message and exit
  -o,--output TEXT            Output TSV (default stdout)
```

## `genopack slice`

```text
Extract a subsequence by accession and sequence coordinates
Usage: genopack slice [OPTIONS] archive accession

Positionals:
  archive TEXT REQUIRED       Archive directory
  accession TEXT REQUIRED     Accession to slice

Options:
  -h,--help                   Print this help message and exit
  --start UINT REQUIRED       0-based sequence start
  --length UINT REQUIRED      Number of bases to extract
  --fasta                     Emit a FASTA-style header
```

## `genopack stat`

```text
Show archive statistics
Usage: genopack stat [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Archive directory

Options:
  -h,--help                   Print this help message and exit
  --json                      Output JSON
```

## `genopack neighbors`

```text
A priori nearest-in-DB member per query accession from the derep .gpd cluster structure (cluster rep = nearest representative-DB member, no alignment). For ancient-metasim absent-taxon placement.
Usage: genopack neighbors [OPTIONS] derep

Positionals:
  derep TEXT REQUIRED         Derep .gpd file or directory of .gpd parts

Options:
  -h,--help                   Print this help message and exit
  --accessions-file TEXT REQUIRED
                              Query accessions, one per line
  -o,--output TEXT            Output TSV (default: stdout)
```

## `genopack inspect`

```text
Report sketch layout and preload memory cost for a .gpk archive or directory of parts
Usage: genopack inspect [OPTIONS] path

Positionals:
  path TEXT REQUIRED          Archive (.gpk) or directory containing one or more .gpk parts

Options:
  -h,--help                   Print this help message and exit
  --json                      Output JSON
```

## `genopack merge`

```text
Merge multiple .gpk archives into one
Usage: genopack merge [OPTIONS] [inputs...]

Positionals:
  inputs TEXT ...             Input .gpk archives

Options:
  -h,--help                   Print this help message and exit
  -l,--list TEXT              File with one .gpk path per line
  -o,--output TEXT REQUIRED   Output .gpk archive
  --tmpdir TEXT               Directory for SKCH spill files during merge (default: $GENOPACK_SKETCH_SPILL_DIR / $GENOPACK_SPILL_DIR / /scratch / /tmp).
  --ncbi-taxdump TEXT         Unify the merged taxonomy against an NCBI taxdump dir (nodes.dmp+names.dmp): taxa whose scientific name is unambiguous in NCBI keep native NCBI taxids (NCBI precedence — Bacteria/Archaea/Viruses = 2/2157/10239 across GTDB & NCBI packs); source-only taxa stay synthetic concept_ids. Detects NCBI vs other automatically.
```

## `genopack add`

```text
Append genomes to an existing archive. Updates CATL/ACCX/GIDX/TAXN/TXDB/CIDX/KMRX immediately.
Usage: genopack add [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Archive directory

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT REQUIRED    Input TSV
```

## `genopack dedup`

```text
Tombstone genomes whose sequence equals another's, within and across parts: candidates share sketch fingerprint and length, removal needs equal contig sets; the kept copy is chosen by accession prefix (--prefer, then any other name, then --demote), then the smallest accession
Usage: genopack dedup [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Path to .gpk archive or a directory of part_*.gpk

Options:
  -h,--help                   Print this help message and exit
  --dry-run                   Write the groups TSV without tombstoning
  --groups TEXT [dedup_groups.tsv]
                              Group-to-accession TSV: every candidate genome with its part, sequence hash and action (keep/remove/distinct)
  -t,--threads INT [1]        Parts hashed in parallel
  --prefer TEXT [[GCF_,GCA_]]  ...
                              Accession prefixes kept first, in this order
  --demote TEXT ...           Accession prefixes kept only when no other copy exists, in this order
```

## `genopack rm`

```text
Tombstone (delete) genomes by accession
Usage: genopack rm [OPTIONS] archive genome-ids...

Positionals:
  archive TEXT REQUIRED       Archive directory
  genome-ids TEXT ... REQUIRED
                              Accessions to remove

Options:
  -h,--help                   Print this help message and exit
```

## `genopack taxonomy`

```text
Taxonomy utilities: lookup from archive, normalize TSV, partition for distributed build
Usage: genopack taxonomy [OPTIONS] SUBCOMMAND

Options:
  -h,--help                   Print this help message and exit

Subcommands:
  show                        Show taxonomy lineage for an accession or archive summary
  normalize                   Normalize TSV taxonomy to canonical 10-rank format (d,l,k,p,c,o,f,g,s,S). GTDB prokaryotes (d__-prefixed) are normalized by rank propagation. Eukaryotes and viruses are resolved from their taxonomy string via NCBI taxdump when --ncbi-taxdump is provided.
  partition                   Partition TSV into N taxonomy-balanced parts using LPT bin-packing. All genomes of the same rank taxon (genus by default) land in the same part, sorted by taxonomy within each part.
  assign-taxids               Assign stable GTDB concept_ids to every unique canonical path in a normalized taxonomy TSV. Concept_ids are FNV-64(canonical_path) | (1<<63) — deterministic, no central counter needed. Produces a registry TSV (path→concept_id) consumed by workers and embedded in the final GPK.
  diff                        Diff current genome set against a new GTDB release. Classifies each genome as unchanged, taxonomy_changed, needs_gtdbtk, dropped_from_gtdb, or new_in_release. Accepts either the full input TSV (accession/taxonomy/file) or the genopack meta TSV (accession/genome_id/taxonomy/representative).
  patch                       Patch taxonomy strings in a .gpk archive and/or flat input TSV. Accepts three patch formats: simple 2-col (accession TAB new_taxonomy), taxonomy_changed.tsv from 'taxonomy diff' (3-col, uses col 2), or GTDB-Tk classify summary (--gtdbtk). Normalizes 7-rank GTDB strings to 10-rank automatically. Archive: rewrites TAXN + TXDB sections in-place (multipart-aware). TSV: atomic rename via temp file.
  unify                       Unify the taxonomies of several INDEPENDENT .gpk packs into one common taxdump WITHOUT merging sequence data. Reads only TAXN lineage strings, rebuilds one tree (NCBI-reconciled with --ncbi-taxdump), and writes a single nodes/names/acc2taxid covering every accession — so per-pack bowtie2 references share one taxid space for kaiku.
```

## `genopack taxonomy show`

```text
Show taxonomy lineage for an accession or archive summary
Usage: genopack taxonomy show [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Archive directory

Options:
  -h,--help                   Print this help message and exit
  --accession TEXT            Accession to look up
  --json                      Output JSON
```

## `genopack taxonomy normalize`

```text
Normalize TSV taxonomy to canonical 10-rank format (d,l,k,p,c,o,f,g,s,S). GTDB prokaryotes (d__-prefixed) are normalized by rank propagation. Eukaryotes and viruses are resolved from their taxonomy string via NCBI taxdump when --ncbi-taxdump is provided.
Usage: genopack taxonomy normalize [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT:FILE REQUIRED
                              Input TSV (accession TAB taxonomy TAB file_path)
  -o,--output TEXT REQUIRED   Output normalized TSV
  --ncbi-taxdump TEXT         Directory containing NCBI nodes.dmp + names.dmp. Downloaded automatically if absent or older than 30 days. Enables resolution of eukaryote/virus taxonomy by matching names against the NCBI tree.
  --dup-manifest TEXT         Optional path to write a TSV manifest of accession collisions resolved (accession, file_path, resolved_accession, action, content_hash)
```

## `genopack taxonomy partition`

```text
Partition TSV into N taxonomy-balanced parts using LPT bin-packing. All genomes of the same rank taxon (genus by default) land in the same part, sorted by taxonomy within each part.
Usage: genopack taxonomy partition [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT:FILE REQUIRED
                              Input TSV (accession TAB taxonomy TAB file_path)
  -n,--parts INT REQUIRED     Number of output parts
  -o,--output-dir TEXT REQUIRED
                              Output directory for part_0.tsv ... part_N-1.tsv
  -r,--rank TEXT [g]          Rank to partition by: g=genus (default), f=family
  --contiguous                Pack parts by taxonomy-contiguous fill (sibling taxa land adjacent → a read's relatives cluster in ~1 part → much lower read fan-out for downstream routing) instead of size-only LPT. Recommended with --cap.
  --cap INT [0]               Max genomes per taxon group; larger groups are split into <=cap contiguous chunks so no part grossly exceeds total/parts (bounds mega-taxon imbalance under --contiguous). 0 = no cap.
```

## `genopack taxonomy assign-taxids`

```text
Assign stable GTDB concept_ids to every unique canonical path in a normalized taxonomy TSV. Concept_ids are FNV-64(canonical_path) | (1<<63) — deterministic, no central counter needed. Produces a registry TSV (path→concept_id) consumed by workers and embedded in the final GPK.
Usage: genopack taxonomy assign-taxids [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT:FILE REQUIRED
                              Normalized TSV (accession TAB taxonomy ...)
  -o,--registry TEXT REQUIRED Output registry TSV: canonical_path TAB concept_id (sorted by path)
  --acc-map TEXT              Optional: output per-accession TSV: accession TAB concept_id TAB taxonomy
```

## `genopack taxonomy diff`

```text
Diff current genome set against a new GTDB release. Classifies each genome as unchanged, taxonomy_changed, needs_gtdbtk, dropped_from_gtdb, or new_in_release. Accepts either the full input TSV (accession/taxonomy/file) or the genopack meta TSV (accession/genome_id/taxonomy/representative).
Usage: genopack taxonomy diff [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  --current TEXT:FILE REQUIRED
                              Current genome set TSV. Accepts the original input TSV (accession TAB taxonomy TAB file) or the genopack meta TSV (accession TAB genome_id TAB taxonomy TAB representative).
  --gtdb TEXT REQUIRED        New GTDB release taxonomy TSV(s). Pass bac120_taxonomy.tsv and ar53_taxonomy.tsv separately, or a pre-merged file. Repeatable.
  -o,--output-dir TEXT REQUIRED
                              Output directory for per-category TSV files and summary.txt
  --write-unchanged           Also write unchanged.tsv (can be very large for full GTDB sets)
```

## `genopack taxonomy patch`

```text
Patch taxonomy strings in a .gpk archive and/or flat input TSV. Accepts three patch formats: simple 2-col (accession TAB new_taxonomy), taxonomy_changed.tsv from 'taxonomy diff' (3-col, uses col 2), or GTDB-Tk classify summary (--gtdbtk). Normalizes 7-rank GTDB strings to 10-rank automatically. Archive: rewrites TAXN + TXDB sections in-place (multipart-aware). TSV: atomic rename via temp file.
Usage: genopack taxonomy patch [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  --patch TEXT:FILE REQUIRED  Patch TSV. Formats: (1) accession TAB new_taxonomy, (2) taxonomy_changed.tsv (accession/old_taxonomy/new_taxonomy — uses col 2), (3) GTDB-Tk summary with --gtdbtk flag.
  --archive TEXT              Archive to patch: single .gpk file or multipart directory. Rewrites TAXN and TXDB sections; all other sections preserved.
  --tsv TEXT:FILE             Flat input TSV to patch (accession/taxonomy[/file]). Written atomically via temp file.
  --tsv-out TEXT              Output path for patched TSV (default: overwrite --tsv in-place).
  --gtdbtk                    Parse GTDB-Tk classify summary format (user_genome/classification/... — skips N/A entries).
  --no-normalize{false}       Normalize 7-rank GTDB strings to 10-rank (default: on). Pass --no-normalize to skip if patch file is already normalized.
```

## `genopack taxonomy unify`

```text
Unify the taxonomies of several INDEPENDENT .gpk packs into one common taxdump WITHOUT merging sequence data. Reads only TAXN lineage strings, rebuilds one tree (NCBI-reconciled with --ncbi-taxdump), and writes a single nodes/names/acc2taxid covering every accession — so per-pack bowtie2 references share one taxid space for kaiku.
Usage: genopack taxonomy unify [OPTIONS] inputs...

Positionals:
  inputs TEXT ... REQUIRED    Input .gpk packs (any number)

Options:
  -h,--help                   Print this help message and exit
  --ncbi-taxdump TEXT         NCBI taxdump dir (nodes.dmp+names.dmp): shared taxa keep native NCBI taxids (NCBI precedence); source-only taxa stay synthetic concept_ids. Auto-detects NCBI vs GTDB/other.
  -o,--output TEXT REQUIRED   Output directory
  -f,--format TEXT            Output format: 'taxdump' (NCBI names/nodes/acc2taxid.dmp, default) or 'columnar' (binary + TSV)
  --lineage-overrides TEXT    Two-column accession TAB lineage TSV: replace pack TAXN lineages at read time. GTDB 7-rank lineages are normalized as in taxonomy patch; 10-rank lineages are retained. Duplicate or absent accessions are errors.
  --preserve-taxids TEXT      TSV of accession -> authoritative NCBI taxid (2-col, or headered accession/taxid|host_taxid). Those accessions PRESERVE the given taxid (importing its real NCBI lineage, incl strain leaf) instead of re-deriving by name — e.g. organelle host taxids. Requires --ncbi-taxdump; stale ids are remapped via merged.dmp.
  --ncbi-backbone             Fold the ENTIRE NCBI tree in as backbone nodes (real taxids), so NCBI taxa without a reference genome still exist in the scaffold. Requires --ncbi-taxdump.
  --gtdb-replaces-prok        With --ncbi-backbone: EXCISE NCBI's own Bacteria(2)/Archaea(2157) descendants (anchors kept) so GTDB stays authoritative for prokaryotes and NCBI+GTDB bacteria aren't double-counted.
  --stable-taxids-from TEXT   A prior unify output's columnar taxonomy.tsv. Synthetic nodes whose full (rank, name) path exists there keep that taxid; new nodes are numbered above its maximum taxid.
```

## `genopack taxdump`

```text
Export taxonomy as NCBI taxdump or high-performance columnar binary
Usage: genopack taxdump [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Archive path

Options:
  -h,--help                   Print this help message and exit
  -f,--format TEXT            Output format: 'taxdump' (NCBI names/nodes/acc2taxid.dmp) or 'columnar' (binary + TSV, default)
  -o,--output TEXT REQUIRED   Output directory
```

## `genopack reindex`

```text
Append or rebuild GIDX/TXDB/CIDX/SKCH sections on an existing archive
Usage: genopack reindex [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Path to .gpk archive

Options:
  -h,--help                   Print this help message and exit
  --force                     Rebuild indexes even if already present
  --no-gidx                   Skip GIDX build
  --no-gstx                   Skip GSTX genus-stats index build
  --no-qual                   Skip QUAL per-genome quality score build
  --gcov                      Rebuild per-genus covariance (GCOV/FCOV/FMHR) — full shard rescan
  --txdb                      Build taxonomy tree (TXDB) from TAXN lineage strings
  --cidx TEXT                 Build contig accession index (CIDX) from build TSV (accession<TAB>taxonomy<TAB>file_path)
  --cidx-threads INT          Threads for parallel FASTA decompression (default: 8)
  --skch                      Rewrite all OPH sketches into a single coalesced SKCH section (drops any pre-existing SKCH sections)
  --skch-threads INT          Threads for parallel sketch computation (default: 8)
  --sketch-kmer INT           OPH k-mer size for single-k SKCH section (default: inherit from existing or 16)
  --sketch-kmers TEXT         Comma-separated k-mer sizes: several give a multi-k v2 SKCH section (e.g. 16,21,31), one value sets k. Takes precedence over --sketch-kmer.
  --sketch-size INT           OPH sketch size for new SKCH section (default: inherit from existing or 10000)
  --sketch-syncmer INT        Syncmer s for new SKCH section (0=disabled, -1=auto: max(2, k/3) with k the smallest --sketch-kmers value, else the resolved single k (--sketch-kmer, else inherited from the existing SKCH, else 16); default: auto, s itself is never inherited)
```

## `genopack subset`

```text
Subset an archive to a set of accessions by COPYING the kept genomes' sections (sequences, sketches, QUAL, taxonomy, KMRX) directly -- no source FASTA, no re-sketching, original QUAL preserved. For a multipart directory, subsets each part_*.gpk. Genome IDs are preserved (sparse); corpus-derived sections (GSTX/CIDX/HNSW) are dropped.
Usage: genopack subset [OPTIONS] input output

Positionals:
  input TEXT REQUIRED         Source .gpk archive or multipart directory
  output TEXT REQUIRED        Output .gpk (or directory, for a multipart source)

Options:
  -h,--help                   Print this help message and exit
  --accessions-file TEXT REQUIRED
                              File of accessions to keep: one per line, or a TSV with an 'accession'/'name' column
  -t,--threads INT [1]        Threads for shard decompression
```

## `genopack repack`

```text
Re-shard an archive by taxonomy (genus by default) for fast per-taxon access on NFS. Scans shard directories first, then decompresses the source in one sequential pass; genome IDs are preserved.
Usage: genopack repack [OPTIONS] input output

Positionals:
  input TEXT REQUIRED         Source .gpk archive
  output TEXT REQUIRED        Output .gpk archive

Options:
  -h,--help                   Print this help message and exit
  -z,--zstd-level INT [6]     zstd compression level (1-22)
  -t,--threads INT [1]        Threads for parallel decompression within each shard
  -m,--max-memory INT [32]    Max total bucket memory in GB before forcing a flush of all buckets (default: 32)
  --taxonomy-rank TEXT [g]    Rank for shard grouping: g=genus (default), f=family
  -v,--verbose                Log progress every 2000 shards
```

## `genopack coordinator`

```text
Start an NFS manifest coordinator. Workers connect via 'genopack build --coordinator'. Creates the output .gpk file, allocates write offsets for workers, writes unified TOC.
Usage: genopack coordinator [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -o,--output TEXT REQUIRED   Output .gpk file path
  --workers INT REQUIRED      Expected number of workers
  --nfs-dir TEXT REQUIRED     NFS manifest directory for coordination. Workers use '--coordinator this_dir:/output.gpk'.
```

## `genopack verify`

```text
Verify XXH128 checksums of all shards and TOC. Exits 0 if all pass.
Usage: genopack verify [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Path to .gpk archive or part directory

Options:
  -h,--help                   Print this help message and exit
  -v,--verbose                Print OK lines for every shard
  --strict                    Treat sections without a content checksum (index/metadata or >512MB) as failures
  --coverage-only             Only run the section-coverage cross-check vs the catalog (skip byte-level checksums; seconds)
```

## `genopack check`

```text
Compute per-genome quality scores (completeness, contamination) and write QUAL section.
Usage: genopack check [OPTIONS] pack

Positionals:
  pack TEXT REQUIRED          Path to .gpk archive or directory of parts

Options:
  -h,--help                   Print this help message and exit
  -g,--genomes TEXT           Optional accession list (one per line); default: all in pack
  -o,--output TEXT            TSV output path for quality table
  -t,--threads INT            Threads (default: 8)
  --min-genus-size INT        Min genus members for saturated tier (default: 3)
  --leakage-threshold FLOAT   Containment leakage threshold (default: 0.05)
  --recompute                 Ignore existing QUAL section and force full rescan
  --scan-all                  Force every genome through FASTA-level analysis (intrinsic completeness for all, not just flagged). Implied when --markers is given; use this to scan all without a marker panel (post-decontam/aamer only).
  --markers TEXT              Path to markers .mrk DB; enables marker-based completeness/redundancy scoring
  --cross-genus-margin FLOAT  log-LR margin a foreign genus must beat the host by for cross_genus to flag a contig. 0 (default) flags on ANY foreign LL > host LL -- an uncorrected max over ~52 candidate genera, which saturates the statistic at 1.0. Raise to correct the multiple comparison.
  --dup-restore TEXT          Re-inject the build-time core_dup axis from a quality TSV (contamination_duplication/core_dup_mass) or a `cladesplit score` TSV (core_dup/core_dup_mass). core_dup lives in the .csp panel, not the pack, so check cannot recompute it -- if a prior run overwrote QUAL without it, this is the way back short of a full rebuild.
```

## `genopack ingest`

```text
Ingest external quality (CheckM2/anvi'o) into the archive as provenance-carrying XQAL columns.
Usage: genopack ingest [OPTIONS] pack

Positionals:
  pack TEXT REQUIRED          Path to .gpk archive or directory of parts

Options:
  -h,--help                   Print this help message and exit
  --checkm2 TEXT              CheckM2 quality_report.tsv (Name/Completeness/Contamination)
  --anvio TEXT                anvi'o completeness TSV (bin name/% completion/% redundancy)
```

## `genopack report`

```text
Emit a unified per-genome quality table resolved through a named profile. Each axis is sourced from exactly one column (built-in rule or stored policy) and the report carries that column's provenance (tool/method) — fusion is explicit, never silent.
Usage: genopack report [OPTIONS] pack

Positionals:
  pack TEXT REQUIRED          Path to .gpk archive or directory of parts

Options:
  -h,--help                   Print this help message and exit
  -p,--profile TEXT           Profile name: built-in {intrinsic,external,calibrated,best} or a stored profile (default: best)
  -o,--output TEXT            TSV output path (default: stdout)
  --list                      List built-in + stored profiles and the available provenance columns, then exit
```

## `genopack profile`

```text
Manage named reporting/fusion profiles stored in the archive (SEC_PROF).
Usage: genopack profile [OPTIONS] SUBCOMMAND

Options:
  -h,--help                   Print this help message and exit

Subcommands:
  add                         Author a named profile pinning each axis to an exact column identity present in the archive.
  list                        List stored profiles and available columns.
```

## `genopack profile add`

```text
Author a named profile pinning each axis to an exact column identity present in the archive.
Usage: genopack profile add [OPTIONS] pack

Positionals:
  pack TEXT REQUIRED          Path to .gpk archive or directory of parts

Options:
  -h,--help                   Print this help message and exit
  --name TEXT REQUIRED        Profile name (must not be a built-in name)
  --description TEXT          Human-facing description (cosmetic; excluded from policy hash)
  -s,--select TEXT ... REQUIRED
                              Axis selector axis=tool:method[@cal][/tool:method[@cal]] (repeatable); the optional /… is a fallback
```

## `genopack profile list`

```text
List stored profiles and available columns.
Usage: genopack profile list [OPTIONS] pack

Positionals:
  pack TEXT REQUIRED          Path to .gpk archive or directory of parts

Options:
  -h,--help                   Print this help message and exit
```

## `genopack qcontig`

```text
Dump the per-contig quality overlay: one row per (genome, contig) with offset/length/TNF/leakage, so you can see which contigs drive a genome's contamination.
Usage: genopack qcontig [OPTIONS] pack

Positionals:
  pack TEXT REQUIRED          Path to .gpk archive or directory of parts

Options:
  -h,--help                   Print this help message and exit
  -a,--accession TEXT         Restrict to one genome accession (default: all)
  -o,--output TEXT            TSV output path (default: stdout)
  --min-outlier FLOAT         TNF channel (LONG contigs): emit contigs whose GCOV T² or SPE percentile >= this (e.g. 0.99)
  --min-foreign FLOAT         Protein-aamer channel (SMALL contigs): emit contigs whose foreign_fraction >= this (e.g. 0.30)
  --min-lr FLOAT              Protein-aamer channel: also require foreign log-LR >= this (default 0; pair with --min-foreign, e.g. 3.0)
  --min-leakage FLOAT         Also flag contigs with containment-leakage score >= this
```

## `genopack decontaminate`

```text
Iteratively remove contaminated genomes (per-contig CCO above a threshold), rebuilding genus/family models from the survivors each round so the DB and its consensus stay clean.
Usage: genopack decontaminate [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Path to .gpk archive

Options:
  -h,--help                   Print this help message and exit
  --max-fmh-z FLOAT           Remove genomes whose per-genus FMH-minority z (delta-from-genus-baseline, robust median+MAD) exceeds this — the genus-band signal, fragmentation-robust (default: 5.0)
  --min-delta FLOAT           Also require fmh_minority to exceed the genus baseline by this absolute amount (guards tight-baseline genera from z blow-up; default: 0.02)
  --max-cco FLOAT             Remove genomes whose CCO contamination %% (per-contig T²∪SPE TNF-outlier bp vs the genus GCOV covariance) exceeds this — the distant-band signal (family/order/phylum), reference-internal so native rRNA/plasmids are not flagged (the genus covariance carries them). Clean genomes cap ~0.7%%; absolute (a per-genus z poisons when a genus is majority-contaminated). Needs contigs ≥20kb (default: 1.5)
  --max-iters INT             Max decontamination rounds (default: 5)
  -t,--threads INT            Threads (default: 8)
  --dry-run                   Report what would be removed (with fmh_z/cco per axis) without modifying the archive
```

## `genopack gcov`

```text
Build (or rebuild) the GCOV per-genus covariance section in an existing .gpk archive.
Usage: genopack gcov [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Path to .gpk archive

Options:
  -h,--help                   Print this help message and exit
  -t,--threads INT            Parallel shard readers (default: 8)
```

## `genopack pcore`

```text
Build SEC_PCORE: the unified dense per-genus aamer reference (every aamer + prevalence). Dense enough to detect SMALL foreign contigs (the conserved-only CORE is too sparse for 1-2kb).
Usage: genopack pcore [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Path to .gpk archive or directory of parts

Options:
  -h,--help                   Print this help message and exit
  -t,--threads INT            Parallel shard readers (default: 8)
  --members TEXT              Reference accession list (one per line); only these genomes build the reference. Default: all live
  --theta FLOAT               Prevalence threshold for the conserved core, used only when the archive has no SEC_CORE (default: 0.90)
  --min-seg-aa UINT           Min inter-stop AA segment length at extraction, used only when no SEC_CORE (default: 8 = k)
  --frac-max-hash UINT        FracMinHash max hash at extraction, used only when no SEC_CORE (default: UINT64_MAX = dense, no subsampling)
```

## `genopack gami`

```text
SEC_GAMI tools: precomputed global aamer multiplicity index.
Usage: genopack gami [OPTIONS] SUBCOMMAND

Options:
  -h,--help                   Print this help message and exit

Subcommands:
  build                       Build and append SEC_GAMI v2 to a .gpk archive. Decodes PCORE/CORE once, serialises the global multiplicity index (exact sorted pairs, zstd), eliminating the 10-30 min GMI rebuild at each `genopack check` run.
```

## `genopack gami build`

```text
Build and append SEC_GAMI v2 to a .gpk archive. Decodes PCORE/CORE once, serialises the global multiplicity index (exact sorted pairs, zstd), eliminating the 10-30 min GMI rebuild at each `genopack check` run.
Usage: genopack gami build [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Path to .gpk or directory of parts

Options:
  -h,--help                   Print this help message and exit
  -t,--threads INT            Parallel decode threads (default: 8)
```

## `genopack tier`

```text
IDF tier table tools: merge per-part .ptier files into a global .gtier, then stamp tier bytes into PCORE sections producing PCORE v2.
Usage: genopack tier [OPTIONS] SUBCOMMAND

Options:
  -h,--help                   Print this help message and exit

Subcommands:
  merge                       Merge .ptier side-channel files from multi-part builds into a global .gtier IDF table.
  stamp                       Stamp per-aamer tier bytes from a global .gtier into a PCORE section, rewriting PCORE v1 → v2 in-place.
```

## `genopack tier merge`

```text
Merge .ptier side-channel files from multi-part builds into a global .gtier IDF table.
Usage: genopack tier merge [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT ... REQUIRED
                              Input .ptier files (one per build part)
  -o,--output TEXT REQUIRED   Output global .gtier table
```

## `genopack tier stamp`

```text
Stamp per-aamer tier bytes from a global .gtier into a PCORE section, rewriting PCORE v1 → v2 in-place.
Usage: genopack tier stamp [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT REQUIRED    Input .gpk archive
  --table TEXT REQUIRED       Global .gtier table from `genopack tier merge`
  -o,--output TEXT            Output .gpk (default: <input>.tier.gpk)
```

## `genopack calibrate`

```text
Calibrate intrinsic completeness (aamer genus-core) against ground truth and write a CQAL section of calibrated per-genome columns. Ground truth: --checkm2 TSV, or the ingested XQAL if omitted. Also writes an isotonic+OLS JSON model and prints RMSE.
Usage: genopack calibrate [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Path to .gpk archive or directory of parts

Options:
  -h,--help                   Print this help message and exit
  --checkm2 TEXT              CheckM2 TSV ground truth (optional; falls back to ingested XQAL CheckM2 columns)
  -o,--output TEXT            Output JSON path for calibration model (default: calibration.json)
  -t,--threads INT            Threads (default: 8)
```

## `genopack cladesplit`

```text
Protein-aamer clade-split contamination tier (GUNC-style, fast). Build a panel of genus-diagnostic aamers from clean genomes, then score genomes by lineage-split.
Usage: genopack cladesplit [OPTIONS] [SUBCOMMAND]

Options:
  -h,--help                   Print this help message and exit

Subcommands:
  build                       Build a .csp panel from clean reference genomes
  score                       Score genomes against a .csp panel (per-genome minority_fraction)
  aamers                      Dump per-genome sorted-unique aamer sets (binary) for core/completeness R&D
```

## `genopack cladesplit build`

```text
Build a .csp panel from clean reference genomes
Usage: genopack cladesplit build [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT REQUIRED    TSV (accession, file_path, taxonomy)
  -o,--output TEXT REQUIRED   Output .csp panel
  -t,--threads INT            Worker threads (default: all cores)
  --frac-c INT                FracMinHash density 1/c on aamers (default: 30)
  --min-aa INT                Min inter-stop AA segment length (default: 8)
  --primitive TEXT            Protein k-mer primitive: aamer | metamer | strobemer (default: aamer)
```

## `genopack cladesplit score`

```text
Score genomes against a .csp panel (per-genome minority_fraction)
Usage: genopack cladesplit score [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT             TSV (accession, file_path) — or use --gpk
  --gpk TEXT                  Score live genomes inside a .gpk archive directly (flag contamination in a genopack file)
  --panel TEXT REQUIRED       Panel .csp
  -o,--output TEXT REQUIRED   Output per-genome TSV (incl. redundancy_fraction)
  -t,--threads INT            Worker threads (default: all cores)
  --frac-c INT                FracMinHash density 1/c (must match build; default: 30)
  --min-aa INT                Min AA segment (must match build; default: 8)
  --primitive TEXT            Protein k-mer primitive (must match build): aamer | metamer | strobemer
```

## `genopack cladesplit aamers`

```text
Dump per-genome sorted-unique aamer sets (binary) for core/completeness R&D
Usage: genopack cladesplit aamers [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  -i,--input TEXT REQUIRED    TSV (accession, file_path)
  -o,--output TEXT REQUIRED   Output binary aamer dump
  -t,--threads INT            Worker threads (default: all cores)
  --frac-c INT                FracMinHash density 1/c (default: 30)
  --min-aa INT                Min AA segment (default: 8)
  --primitive TEXT            Protein k-mer primitive: aamer | metamer | strobemer (default: aamer)
```

## `genopack bench-grid`

```text
Heterogeneous spike-fraction × ANI-distance benchmark from a manifest TSV
Usage: genopack bench-grid [OPTIONS] archive

Positionals:
  archive TEXT REQUIRED       Archive path (.gpk)

Options:
  -h,--help                   Print this help message and exit
  -o,--output TEXT REQUIRED   TSV output path
  --manifest TEXT REQUIRED    Manifest TSV (host_genus, contam_genus, ani_label, intra_offset)
  -t,--threads INT            Thread count
  -r,--reps INT               Replicates per cell
  --seed UINT                 Random seed
  --completeness TEXT         Comma-separated host completeness fractions 0.0-1.0 (default: 1.0)
```

## `genopack sim`

```text
Generate synthetic fragmented/contaminated genomes for completeness/contamination benchmarking (CheckM2-compatible 20kb chunk fragmentation).
Usage: genopack sim [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  --ref TEXT ... REQUIRED     Reference genome FASTA (repeatable)
  --taxonomy TEXT ...         GTDB taxonomy; one per --ref in order
  --contam TEXT ...           Contamination source FASTA (repeatable; each adds a grid dimension)
  --contam-label TEXT ...     Label for each --contam source (e.g. genus,family,phylum); one per --contam
  --contam-taxonomy TEXT ...  GTDB taxonomy for each --contam source; one per --contam
  --contam-self               Add each ref as its own contam source (tests marker_redundancy; label=self)
  --completeness TEXT         Comma-separated completeness fractions 0.0-1.0
  --contamination TEXT        Comma-separated contamination fractions 0.0-0.5
  --reps INT                  Replicates per combination (default: 3)
  --seed UINT                 Base random seed (default: 42)
  --chunk-size INT            Fixed fragment size in bp (default: 20000; ignored if --contig-n50 set)
  --min-chunk INT             Min chunk size to keep in bp (default: 1000)
  --contig-n50 INT            N50 for lognormal contig length distribution (0=fixed --chunk-size)
  --contig-sigma FLOAT        Lognormal sigma for contig lengths (default: 1.2)
  --output-dir TEXT REQUIRED  Output directory for FASTA files
  --output-tsv TEXT           Ground-truth TSV (default: <output-dir>/sim_manifest.tsv)
  --manifest-tsv TEXT         genopack-add manifest TSV (default: <output-dir>/add_manifest.tsv)
  -t,--threads INT            Parallel workers (default: 4)
```

## `genopack markers`

```text
Build or manage the SCG marker aamer panel (.mrk sidecar)
Usage: genopack markers [OPTIONS] SUBCOMMAND

Options:
  -h,--help                   Print this help message and exit

Subcommands:
  build                       Build markers.mrk from GTDB-Tk MSA files (bac120 + ar53)
  remerge                     Append the pre-merged pool to an existing .mrk panel (in place) so MarkerReader uses its zero-copy mmap fast-path instead of copying ~450MB per worker. No source genomes needed.
  score                       Score a FASTA file for SCG marker completeness
```

## `genopack markers build`

```text
Build markers.mrk from GTDB-Tk MSA files (bac120 + ar53)
Usage: genopack markers build [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  --gtdbtk-db TEXT REQUIRED   GTDB-Tk reference database root
  -o,--output TEXT REQUIRED   Output .mrk file
  --threshold FLOAT           Default presence threshold (default: 0.30)
  -t,--threads INT            Thread count (default: 1)
  --scale INT                 FracMinHash scale factor: keep 1/N of hashes (default: 1 = keep all; ignored with --dayhoff6)
  --dayhoff6                  Build Dayhoff-6 k=12 syncmer profile pool (recommended; compact, robust to divergence)
  --ic-threshold FLOAT        Min per-column IC fraction to include k-mer positions (default: 0.25; --dayhoff6 only)
  --expected-min-frac FLOAT   A marker is counted as expected for a genus only if it is detectable (≥1 IC-passing syncmer) in at least this fraction of the genus's reference genomes. Mirrors CheckM2's ~97%% single-copy universality criterion. (default: 0.50)
```

## `genopack markers remerge`

```text
Append the pre-merged pool to an existing .mrk panel (in place) so MarkerReader uses its zero-copy mmap fast-path instead of copying ~450MB per worker. No source genomes needed.
Usage: genopack markers remerge [OPTIONS] panel

Positionals:
  panel TEXT REQUIRED         Path to .mrk panel

Options:
  -h,--help                   Print this help message and exit
```

## `genopack markers score`

```text
Score a FASTA file for SCG marker completeness
Usage: genopack markers score [OPTIONS]

Options:
  -h,--help                   Print this help message and exit
  --fasta TEXT REQUIRED       Input FASTA file
  --markers TEXT REQUIRED     Markers .mrk file
  --genus TEXT REQUIRED       Target genus key (e.g. g__Escherichia)
  --min-hits INT              Min hits per marker to call present (default: 1)
```
