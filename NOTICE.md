# NOTICE

`wasm_encoder` (`Blood-Libs/wasm-encoder`) is an independent, clean-room pure Blood
implementation of a WebAssembly 2.0 binary encoder, mirroring the section-builder
architecture and canonical binary output of Bytecode Alliance's `wasm-encoder`.

## Upstream Reference Studied

- **Project:** `bytecodealliance/wasm-tools` (`crates/wasm-encoder`)
  - **Repository:** <https://github.com/bytecodealliance/wasm-tools>
  - **Crate:** `wasm-encoder` `0.264.0` (crates.io)
  - **Commit SHA studied:** `484760a6912a8f8c3c76e36f2ef3dc3373abcfbe`
  - **Original Authors:** Nick Fitzgerald <fitzgen@gmail.com> and The Wasmtime Project Developers
  - **Original License:** `Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT`

## Specifications Implemented

- **WebAssembly Core Specification, Version 2.0** (W3C Candidate Recommendation) — binary
  encoding for modules, LEB128 primitives, types, sections 0–12, constant expressions,
  multi-value, bulk memory, reference types, sign-extension operators, non-trapping
  float-to-int conversions, tail calls, and 128-bit SIMD (`v128`).
- **WebAssembly Memory64 & Multi-Memory Proposals** — 64-bit `Limits` / `MemoryType` /
  `TableType` and multi-memory `MemArg` flags.
- **WebAssembly Extended Constant Expressions Proposal** — `i32`/`i64` `add`/`sub`/`mul`
  in `ConstExpr`.
- **WebAssembly Exception Handling Proposal** — `TagSection` (`id = 13`), `TagType`,
  `ExportKind.Tag`, `EntityType.Tag`, `throw`, and `throw_ref`.
- **WebAssembly Extended Name Section & Tool Conventions (`producers`)** — `NameSection`
  (`NameMap`, `IndirectNameMap`) and `ProducersSection` (`ProducersField`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written to produce byte-for-byte identical
WebAssembly 2.0 binaries and are licensed under the Apache License, Version 2.0 (see
`LICENSE`).
