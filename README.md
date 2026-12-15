## CH3 File Format Specification (Version 2.0)

### Purpose and Overview
The CH3 file format is a compact, efficient storage format for native base modification calls generated from third-generation sequencing platforms (e.g., Oxford Nanopore). It was developed to drastically reduce storage requirements, streamline downstream analysis, and facilitate integration with the MethylSeqR R package. CH3 is optimized for speed, compression, and extensibility while maintaining compatibility with a broad set of programming tools and environments.


### File Container and Encoding
- **Underlying format**: Apache Parquet (columnar, binary format)
- **Compression**: Zstandard (zstd) is applied during file creation
- **Encoding**: Dictionary encoding for categorical fields (e.g., chromosome, modification code)
- **Query support**: Internal column-based access and row group indexing for rapid region-based queries. A target of 524,288 rows per group balances file size and range queries for the tested ModSeqR workloads. Row-group size is a writer setting.


### Core Schema 

| Column Name    | Type     | Description                                                                 | Required |
|----------------|----------|-----------------------------------------------------------------------------|----------|
| `read_id`      | uuid     | Unique identifier for the read                                              | Yes      |
| `chrom`        | string   | Chromosome or contig name                                                   | Yes      |
| `read_position`| uint32   | 0-based read coordinate of modified base                                    | Yes      |
| `ref_position` | int64   | Normalized 0-based left coordinate of the call interval                     | Yes      |
| `interval_width` | uint8  | Length of the call interval in bases. Defaults to 2 if the column is absent. | No       |
| `read_length`  | uint32   | Total length of the read                                                    | Yes      |
| `query_kmer`   | string   | Nucleotide k-mer at the modification site (e.g., CG, A, or the DRACH site)  | Yes      |
| `call_prob`    | float32  | Call probability at the site (range: 0.0–1.0)                               | Yes      |
| `call_code`    | string   | Modification identifier (e.g., m, h, -); extensible for other codes         | Yes      |
| `base_qual`    | uint8    | Phred-scaled quality score of the base                                      | Yes      |
| `flag`         | uint16   | SAMtools-style bit flags. Encodes strand (+/-), alignment status (primary, secondary, supplementary)  | Yes      |

**Schema Notes:**

- `ref_position` uses the same normalized coordinate as CH3 1.x `start`. For a CpG, calls from complementary strands at the same dyad share this coordinate. Convert a raw modkit `ref_position` to the normalized coordinate before writing CH3.
- The half-open interval is `[ref_position, ref_position + interval_width)`. Write an explicit nonzero `interval_width` for each row if any interval has a width other than 2. A single-base interval has a width of 1.
- When converting CH3 1.x, copy `start` to `ref_position` and compute `interval_width = end - start`. Use the legacy `start` even if the file also has an optional raw `ref_position` column. Readers can expose `start = ref_position` and `end = ref_position + interval_width` for existing analyses.

- The `flag` field follows SAMtools-style bit flags, compacted into a single integer field. Used to indicate:
   - Alignment classification: primary, secondary, supplementary, or unaligned
   - Strand: positive or negative

   *Example:*
   - `0` = positive strand, primary alignment
   - `16` = negative strand, primary alignment

### Example Entry

| read_id | chrom | read_position | ref_position | read_length | query_kmer | call_prob | call_code | base_qual | flag |
| --- | --- | ---: | ---: | ---: | --- | ---: | --- | ---: | ---: |
| 550e8400-e29b-41d4-a716-446655440000 | chr3 | 452 | 1057320 | 9842 | CG | 0.93 | m | 18 | 16 |

The example omits `interval_width` and represents `[1057320, 1057322)`.


### Reading Columns
- Programs should only read columns that are needed. 
- Explicitly stating which columns should be read will make the program more robust when optional columns are added.


### Extensibility and Custom Columns
- Users may include additional columns as needed for specific applications (e.g., read group, flow cell ID). Sample names are not included, as the file should only contain one sample.
- Reserved names must not be overwritten (e.g., `read_id`, `mod_code`)
- Columns must use supported Parquet data types and be self-describing


### File Naming Convention (Optional)
- Recommended: `<sample_name>.ch3`
- When multiple modifications are tracked, suffix can be used (e.g., `sample_5mC.ch3`)


### Software Compatibility
- **Write support** for CH3 2.0 is provided by `ModSeqR::make_mod_archive()` and the standalone `modkit-ch3` writer in builds that implement this specification.
- **Read support** for both CH3 versions is provided by ModSeqR builds that implement this specification. General Parquet readers can load the stored columns.
- **Platform compatibility**: Any system supporting Parquet (Linux, macOS, Windows)


### Specification Versioning
- Current version: **CH3 v2.0**. See the [CH3 1.0 specification](https://github.com/Wasatch-Biolabs-Bfx/CH3/blob/1823c63fbabf979ffea247399216c1095cd68357/README.md) for the legacy layout.
- Writers must set `ch3_format_version` to the UTF-8 value `2.0` in the Parquet file key-value metadata.
- Readers should use this metadata to select the coordinate layout. Untagged files with `start` and `end` use the CH3 1.x layout. A file that contains only `ref_position` needs an explicit CH3 version to distinguish it from raw modkit data.
- Versioning follows Semantic Versioning: `MAJOR.MINOR`
  - Major = incompatible changes
  - Minor = backward-compatible updates (e.g., new optional fields)


### Availability and Licensing
- This specification is maintained in the [CH3 repository](https://github.com/Wasatch-Biolabs-Bfx/CH3).
- License: See the github repository


### Contact
For questions or contributions, please contact Jonathon T. Hill (jhill@byu.edu)
