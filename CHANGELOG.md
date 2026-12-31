# Changelog

All notable changes to `pdb_debug` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-allocation error taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `PdbError` covering MSF SuperBlock, block bounds, directory,
    nil/fragmented stream, PDB Info, Named Streams, DBI, ModInfo, TPI/IPI, Numeric Leaves,
    CodeView padding, Symbol Records, and string termination failures.
- **MSF v7.00 Multi-Stream File engine (`msf.blood`):**
  - `parse_superblock` and `@derive(Copy)` `MsfView` supporting `block_size` in
    `{512, 1024, 2048, 4096}`, 2-level indirect Stream Directory (both single-block and
    non-contiguous multi-block directories in O(1) without heap allocation), nil streams
    (`0xFFFFFFFF`), contiguous zero-copy `stream_contiguous` fast path, coalesced
    `StreamBlockIter`, zero-alloc `read_stream_into`, and allocating `read_stream`.
- **Stream 1 PDB Info (`pdb_info.blood`):**
  - `PdbInfo.parse` (`VC70`, signature, age, raw GUID + `guid_rfc4122()` & `guid_fields()`),
    zero-alloc `NamedStreamIter`, and `find_named_stream`.
- **Stream 3 DBI Debug Information (`dbi.blood`):**
  - `parse_dbi_header` (64-byte `NewDBIHdr`), `MachineType`, `DbiStream.parse` (all 7
    substream slices), zero-alloc `@derive(Copy)` `ModuleIter` (with 4-byte alignment),
    `SectionContributionIter` (V60 & V2), and `DbiExtraStreams`.
- **Stream 2 TPI / Stream 4 IPI CodeView Type & ID Records (`tpi.blood`):**
  - `parse_tpi_header`, `TpiStream.parse`, CodeView Numeric Leaves (`< 0x8000`, `LF_CHAR`,
    `LF_SHORT`, `LF_USHORT`, `LF_LONG`, `LF_ULONG`, `LF_QUADWORD`, `LF_UQUADWORD`),
    CodeView padding (`0xF0..0xFF`), and zero-alloc `@derive(Copy)` `TypeIter`, `FieldIter`,
    `ArgListIter`, `MethodListIter`, and `ArrayDimIter` decoding all major `LF_*` type and
    IPI ID records.
- **CodeView Symbol Records (`symbol.blood`):**
  - Zero-alloc `@derive(Copy)` `SymbolIter` (skipping `S_ALIGN` / `S_SKIP` with `seek`) and
    `SymbolRecord.parse` supporting `S_PUB32`, `S_LDATA32`, `S_GDATA32`, `S_LPROC32`,
    `S_GPROC32`, `S_LPROC32_ID`, `S_GPROC32_ID`, `S_UDT`, `S_CONSTANT`, `S_OBJNAME`,
    `S_COMPILE3`, `S_LOCAL`, `S_GTHREAD32`, `S_LTHREAD32`, `S_PROCREF`, `S_LPROCREF`,
    `S_DATAREF`, `S_END`, `S_PROC_ID_END`, `S_INLINESITE_END`, and `Unknown`.
- **Unified `PdbView` & Canonical MSF v7.00 Writer (`pdb.blood`, `writer.blood`):**
  - `@derive(Copy)` `PdbView` facade for zero-alloc PDB inspection.
  - `MsfWriter` (`finish` & `finish_fragmented`, periodic FPM1/FPM2 blocks, multi-block
    directories) + `PdbInfoBuilder`, `DbiBuilder`, `TpiBuilder`, `FieldListBuilder`, and
    `SymbolBuilder`.
- **Verification suite (46 tests):**
  - 40 unit, edge-case, multi-block fragmented, periodic FPM, CodeView vector, and
    round-trip tests in `pdb_tests.blood`.
  - 6 `@budget(max_heap_allocs: 0)` proof, `std.Tape` property, and zero-trap fuzz tests
    in `property_tests.blood`.
