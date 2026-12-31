# NOTICE

`pdb_debug` (`Blood-Libs/pdb-debug`) is an independent, clean-room pure Blood
implementation of the Microsoft Windows PDB / MSF v7.00 (Program Database) and
CodeView debugging symbol format, covering MSF v7.00 Multi-Stream File parsing,
Stream 1 PDB Info (GUID, Age, Version, Named Streams), Stream 3 DBI (Header,
Modules, Section Contributions, Extra Streams), Stream 2 TPI / Stream 4 IPI
CodeView Type Records, CodeView Symbol Records, and a canonical MSF v7.00 writer.

## Upstream Reference Studied

- **Project:** `willglynn/pdb` (crate `pdb` `0.8.0`)
  - **Repository:** <https://github.com/willglynn/pdb>
  - **Release Tag / Commit SHA studied:** `0.8.0` (`b052964e09d03eb190c8a60dc76344150ff8a9df`)
  - **Original Authors:** Jan Michael Auer, Will Glynn, and pdb Developers
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **Microsoft MSF v7.00 (Multi-Stream File):** 32-byte SuperBlock magic
  (`"Microsoft C/C++ MSF 7.00\r\n\x1A\x44\x53\0\0\0"`), Free Block Maps, 2-level
  indirect Stream Directory, nil (`0xFFFFFFFF`) and multi-block streams.
- **Microsoft PDB / CodeView Format (`microsoft-pdb` / LLVM PDB docs):**
  - Stream 1: PDB Info Stream (`VC70`, GUID, Age, Signature, Named Streams Hash Table)
  - Stream 2 / 4: TPI & IPI Streams (56-byte header, `LF_*` type/ID records,
    `LF_FIELDLIST` sub-records with `0xF1..0xFF` padding, CodeView Numeric Leaves)
  - Stream 3: DBI Stream (64-byte `NewDBIHdr`, 4-byte-aligned `ModInfo` entries,
    `SectionContribution` V60/V2 entries, optional `DbgHdr` stream indices)
  - Symbol Record Stream (`S_PUB32`, `S_GDATA32`, `S_LDATA32`, `S_GPROC32`,
    `S_LPROC32`, `S_GPROC32_ID`, `S_LPROC32_ID`, `S_UDT`, `S_CONSTANT`,
    `S_OBJNAME`, `S_COMPILE3`, `S_LOCAL`, `S_END`, etc.)

This repository contains no code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the MIT License (see `LICENSE`).
