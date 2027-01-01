# `pdb_debug` — Pure Blood Zero-Alloc Microsoft PDB / MSF v7.00 & CodeView Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/pdb-debug/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/pdb-debug/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/pdb-debug@v0.1.0 --name pdb_debug`
> **Docs & Benchmarks:** [blood-libs.github.io/pdb-debug/](https://blood-libs.github.io/pdb-debug/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.130 ms | 0.204 ms | **Blood 1.57× faster** |
| WASM32 `Oz` gz | 9.0 KiB | 36.5 KiB | -75% |
| Native ELF / RSS | 169.9 KiB / 1824 KiB | 365.2 KiB / 2508 KiB | -53% ELF |
| LLVM Tests | 46/46 passed (0.81s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary parser and canonical writer for **Microsoft Windows PDB / MSF v7.00 (Program Database)** debugging symbol files (MSVC / Clang-CL / Rust-Windows) — covering the Multi-Stream File v7.00 container, Stream 1 PDB Info (GUID/Age/Named Streams), Stream 3 DBI (Header/Modules/Section Contributions/Extra Streams), Stream 2 TPI & Stream 4 IPI (CodeView Type/ID Records + `LF_FIELDLIST` + Numeric Leaves), CodeView Symbol Records (`S_*`), and canonical MSF v7.00 serialization — written in pure **Blood `v0.0.26`**, inspired by `willglynn/pdb` (`pdb 0.8.0`).

Supported format features:

- **MSF v7.00 Multi-Stream File (`msf.blood`):**
  - Full SuperBlock validation (`"Microsoft C/C++ MSF 7.00\r\n\x1A\x44\x53\0\0\0"`, power-of-two `block_size` in `{512, 1024, 2048, 4096}`, Free Block Map index, `num_blocks`, `num_directory_bytes`, multi-block `block_map_addr` indirection).
  - Zero-allocation `@derive(Copy)` `MsfView` with O(1) directory access across both single-block and arbitrary non-contiguous multi-block Stream Directories, nil streams (`0xFFFFFFFF`), empty streams, zero-copy fast path (`stream_contiguous` / `stream_slice_contiguous`) when stream blocks are contiguous, coalesced chunk iteration (`StreamBlockIter`), zero-alloc `read_stream_into`, and allocating `read_stream`.
- **Stream 1 — PDB Info (`pdb_info.blood`):**
  - Decodes `version` (`VC70 = 20000404`), timestamp `signature`, `age`, raw mixed-endian 16-byte `guid` (+ `guid_rfc4122()` & `guid_fields()`), and the Named Streams Hash Table (`NamedStreamIter`, `find_named_stream` for `"/names"`, `"/LinkInfo"`, `"/src/headerblock"`, etc.) with zero heap allocations.
- **Stream 3 — DBI Debug Information (`dbi.blood`):**
  - Full 64-byte `NewDBIHdr` parser (`DbiHeader`, `MachineType` for AMD64/X86/ARM64/RISC-V/etc., `sym_record_stream`, `global_symbol_stream`, `public_symbol_stream`, all 7 substream slices).
  - Zero-allocation `@derive(Copy)` `ModuleIter` (64-byte `MODI` + NUL-terminated `module_name` & `object_file_name` + 4-byte alignment), `SectionContributionIter` (V60 28-byte and V2 32-byte strides), and optional `DbiExtraStreams` (`DbgHdr`).
- **Stream 2 TPI / Stream 4 IPI — CodeView Type & ID Records (`tpi.blood`):**
  - 56-byte TPI/IPI V80 header parser (`TpiHeader`, `TpiStream`).
  - Zero-allocation `@derive(Copy)` `TypeIter`, `FieldIter`, `ArgListIter`, `MethodListIter`, and `ArrayDimIter` supporting `LF_MODIFIER`, `LF_POINTER` (including member pointers), `LF_PROCEDURE`, `LF_MFUNCTION`, `LF_ARGLIST`, `LF_FIELDLIST` (`LF_MEMBER`, `LF_ENUMERATE`, `LF_STMEMBER`, `LF_BCLASS`, `LF_VBCLASS`, `LF_IVBCLASS`, `LF_NESTTYPE`, `LF_METHOD`, `LF_ONEMETHOD`, `LF_VFUNCTAB`, `LF_INDEX` + `0xF0..0xFF` padding), `LF_ARRAY` & `LF_STRIDED_ARRAY`, `LF_CLASS`, `LF_STRUCTURE`, `LF_STRUCTURE19`, `LF_INTERFACE`, `LF_UNION`, `LF_ENUM`, `LF_BITFIELD`, `LF_METHODLIST`, `LF_FUNC_ID`, `LF_MFUNC_ID`, `LF_STRING_ID`, and full CodeView Numeric Leaves (`< 0x8000`, `LF_CHAR`, `LF_SHORT`, `LF_USHORT`, `LF_LONG`, `LF_ULONG`, `LF_QUADWORD`, `LF_UQUADWORD`).
- **CodeView Symbol Records (`symbol.blood`):**
  - Zero-allocation `@derive(Copy)` `SymbolIter` (automatically skipping `S_ALIGN` / `S_SKIP` with `seek(byte_offset)` support) decoding `S_PUB32`, `S_LDATA32`, `S_GDATA32`, `S_LPROC32`, `S_GPROC32`, `S_LPROC32_ID`, `S_GPROC32_ID`, `S_UDT`, `S_CONSTANT`, `S_OBJNAME`, `S_COMPILE3`, `S_LOCAL`, `S_GTHREAD32`, `S_LTHREAD32`, `S_PROCREF`, `S_LPROCREF`, `S_DATAREF`, `S_END`, `S_PROC_ID_END`, `S_INLINESITE_END`, and `Unknown`.
- **Unified Facade & Canonical MSF v7.00 Writer (`pdb.blood`, `writer.blood`):**
  - `PdbView` (`@derive(Copy)`) for direct zero-alloc access to Stream 1, Stream 2, Stream 3, Stream 4, and Stream 5.
  - `MsfWriter` (contiguous and fragmented modes, periodic FPM1/FPM2 generation, multi-block directories) plus `PdbInfoBuilder`, `DbiBuilder`, `TpiBuilder`, `FieldListBuilder`, and `SymbolBuilder` for complete `.pdb` round-trips.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation fast path:** `MsfView.open`, `PdbView.open`, `PdbInfo.parse`, `DbiStream.parse`, `ModuleIter`, `SectionContributionIter`, `TpiStream.parse`, `TypeIter`, `FieldIter`, `ArgListIter`, `MethodListIter`, `ArrayDimIter`, and `SymbolIter` perform **0 heap allocations** — proven by `@budget(max_heap_allocs: 0)` tests in `property_tests.blood` and across the full 232 KiB benchmark `.pdb` fixture.

## Installation

Add `pdb_debug` to your `package.blood`:

```blood
Package {
    name: "my_pdb_tool"
    src: "."
    deps: [
        Dep { name: "pdb_debug", git: "https://github.com/Blood-Libs/pdb-debug", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Reading a `.pdb` with Zero Heap Allocations

```blood
let pdb: pdb_debug.PdbView = pdb_debug.PdbView.open(raw_pdb_bytes)?

// Stream 1: PDB Info (GUID & Age)
let info: pdb_debug.PdbInfo = pdb.pdb_info()?
let guid_rfc4122: [u8; 16] = info.guid_rfc4122()

// Stream 3: DBI Modules
let dbi: pdb_debug.DbiStream = pdb.dbi()?
let mods: pdb_debug.ModuleIter = dbi.modules()
loop {
    match mods.next()? {
        .Some(m) => {
            let _name: [u8] = m.module_name
        },
        .None => break,
    }
}

// Stream 2: TPI CodeView Types & FieldLists
let tpi: pdb_debug.TpiStream = pdb.tpi()?
let types: pdb_debug.TypeIter = tpi.iter()
loop {
    match types.next()? {
        .Some(rec) => {
            match rec.parse()? {
                .FieldList { bytes } => {
                    let fields: pdb_debug.FieldIter = pdb_debug.FieldIter.new(bytes)
                    loop {
                        match fields.next()? {
                            .Some(_field) => {},
                            .None => break,
                        }
                    }
                },
                _ => {},
            }
        },
        .None => break,
    }
}

// Stream 5: Global Symbol Records
let syms: pdb_debug.SymbolIter = pdb.global_symbols()?
loop {
    match syms.next()? {
        .Some(sr) => {
            let _parsed: pdb_debug.SymbolData = sr.parse()?
        },
        .None => break,
    }
}
```

### Building a Canonical MSF v7.00 `.pdb`

```blood
let w: pdb_debug.MsfWriter = pdb_debug.MsfWriter.new_4096()
w.set_stream(pdb_debug.STREAM_OLD_DIRECTORY, "")
w.set_stream(pdb_debug.STREAM_PDB_INFO, stream1.view_of())
w.set_stream(pdb_debug.STREAM_TPI, stream2.view_of())
w.set_stream(pdb_debug.STREAM_DBI, stream3.view_of())
w.set_stream(pdb_debug.STREAM_IPI, stream4.view_of())
w.set_stream(5u32, stream5.view_of())
let pdb_bytes: Vec<u8> = w.finish()
```

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `pdb` 0.8.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`6709818870563197585`), ABBA interleaving, and `5×` liveness gates. Full harness and all 159 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 156-pdb-debug Benchmark Workload (Microsoft PDB / MSF v7.00 Full Info + DBI Modules + TPI Types + Global Symbols Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.130 ms/call | 0.204 ms/call | **Blood 1.57× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1824 KiB | 2508 KiB | -27% |
| **Native ELF binary** (stripped release) | 169.9 KiB | 365.2 KiB | -53% |
| **Release build time** (cold) | 1.7s | 4.6s | 2.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.142 ms/call | 0.236 ms/call | **Blood 1.66× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 30.2 KiB / **11.0 KiB** | 101.8 KiB / 37.6 KiB | -71% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 22.8 KiB / **9.0 KiB** | 95.1 KiB / 36.5 KiB | -75% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=46 executed=46 passed=46 failed=0 skipped=0 refused=0` (0.81s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.57× faster natively** (`0.130 ms` vs `0.204 ms`) and **Blood is 1.66× faster in WASM32** (-75% `Oz` gz), with `0 unsafe`, `caps: []`, -53% native ELF, and -27% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
