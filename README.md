# `wasm_encoder` — Pure Blood WebAssembly 2.0 Binary Encoder

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/wasm-encoder@v0.1.0 --name wasm_encoder` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Complete, typed, high-performance **WebAssembly 2.0 Core Module binary encoder** in pure **Blood `v0.0.26`**, mirroring the section-builder architecture and producing **bit-for-bit identical `.wasm` binaries** to Bytecode Alliance's `wasm-encoder` (`0.264.0`, `bytecodealliance/wasm-tools`), completing the Blood WebAssembly suite alongside `wasmparser`, `wat`, and `wasmi`.

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero I/O — works identically on native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-copy & reusable buffers:** All section builders (`Module`, `TypeSection`, `ImportSection`, `FunctionSection`, `TableSection`, `MemorySection`, `GlobalSection`, `ExportSection`, `ElementSection`, `CodeSection`, `DataSection`, `TagSection`, `NameSection`, `ProducersSection`, `Function`, `ConstExpr`) write directly into pre-allocated `std.bytes.Bytes` buffers with `.clear()`/`.reset()` support and `@inline(always)` 1-byte / 2-byte LEB128 fast paths.
- **Full WebAssembly 2.0 coverage:** All 13 Core Module sections (`0..=12`) + `TagSection` (`13`, Exception Handling) + `CustomSection`, `NameSection` (all subsections `0..=11`), `ProducersSection`, `memory64`/`table64`/`shared`/custom page sizes, multi-memory `MemArg` (bit-6 flag), extended `ConstExpr` (`i32`/`i64` `add`/`sub`/`mul`), automatic local run-length compression (`Function.new_with_locals_types`), and the full WebAssembly 2.0 instruction set (control, tail calls, reference types, parametric, variable, table, bulk memory `0xFC`, numeric, sign-extension `0xC0..=0xC4`, saturating float-to-int `0xFC 0x00..=0x07`, and SIMD `v128` `0xFD`).
- **Bit-for-bit verified:** Byte-exact parity verified across 35 unit/property tests and a 12-module, 240-function, 78,676-instruction, 209,638-byte V8-validated benchmark oracle (`WebAssembly.validate() == true` on every module).

## Installation

Add `wasm_encoder` to your `package.blood`:

```blood
Package {
    name: "my_compiler"
    src: "."
    deps: [
        Dep { name: "wasm_encoder", git: "https://github.com/Blood-Libs/wasm-encoder", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Encode a Complete WebAssembly 2.0 Module

```blood
let types: wasm_encoder.TypeSection = wasm_encoder.TypeSection.new()
types.function([.I32, .I32], [.I32])

let funcs: wasm_encoder.FunctionSection = wasm_encoder.FunctionSection.new()
funcs.function(0u32)

let exports: wasm_encoder.ExportSection = wasm_encoder.ExportSection.new()
exports.export("add", .Func, 0u32)

let f: wasm_encoder.Function = wasm_encoder.Function.new_with_locals_types([.I32, .I32, .I64])
f.local_get(0u32)
f.local_get(1u32)
f.i32_add()
f.end()

let code: wasm_encoder.CodeSection = wasm_encoder.CodeSection.new()
code.function(f)

let module: wasm_encoder.Module = wasm_encoder.Module.new()
module.type_section(types)
module.function_section(funcs)
module.export_section(exports)
module.code_section(code)

let wasm_bytes: Vec<u8> = module.finish()
```

### Multi-Memory, Bulk Memory, Extended `ConstExpr`, SIMD `v128`, and `NameSection`

```blood
let mems: wasm_encoder.MemorySection = wasm_encoder.MemorySection.new()
mems.memory(wasm_encoder.MemoryType.from_limits(wasm_encoder.Limits.mem64(1u64, .Some(64u64))))

let ce: wasm_encoder.ConstExpr = wasm_encoder.ConstExpr.global_get(0u32)
ce.push_i32_const(64i32)
ce.push_i32_add()

let f: wasm_encoder.Function = wasm_encoder.Function.empty()
f.i32_const(0i32)
f.v128_load(wasm_encoder.MemArg.with_memory(16u64, 4u32, 1u32))
f.v128_const(wasm_encoder.V128Value.from_u32x4(1u32, 2u32, 3u32, 4u32))
f.i32x4_add()
f.end()

let names: wasm_encoder.NameSection = wasm_encoder.NameSection.new()
names.module("simd_kernel")
let fn_names: wasm_encoder.NameMap = wasm_encoder.NameMap.new()
fn_names.append(0u32, "vec_add")
names.functions(fn_names)
```

## Module Overview

| File | Responsibility |
|---|---|
| `leb128.blood` | `@inline(always)` ULEB128/SLEB128 (`u32`, `u64`, `i32`, `i64`, `s33`), IEEE-754 `f32`/`f64` LE, `v128` 16B LE, UTF-8 names, vector & section framing, `SectionId` (`0..=13`) |
| `types.blood` | `ValType`, `RefType`, `HeapType`, `AbstractHeapType`, `FuncType`, `BlockType`, `Limits` (32-bit, `memory64`, `shared`, custom page size), `TableType`, `MemoryType`, `GlobalType`, `TagType`, `EntityType`, `ExportKind`, `MemArg` (multi-memory), `Ieee32`/`Ieee64`, `V128Value`, `ConstExpr` (incl. extended-const) |
| `instructions.blood` | `Function` builder with zero-alloc run-length local compression & buffer reuse, typed `Instruction` enum, and direct `@inline(always)` emitters for the complete Wasm 2.0 + SIMD `v128` + tail-call + EH instruction set |
| `sections.blood` | `Module` and all 16 section builders (`CustomSection`, `NameSection`/`NameMap`/`IndirectNameMap`, `ProducersSection`/`ProducersField`, `TypeSection`, `ImportSection`, `FunctionSection`, `TableSection`, `MemorySection`, `GlobalSection`, `ExportSection`, `StartSection`, `ElementSection`, `DataCountSection`, `CodeSection`, `DataSection`, `TagSection`) |

## Feature Parity vs `wasm-encoder` (`0.264.0`)

| Feature | Wasm Spec | Status | Notes |
|---|---|---|---|
| Canonical LEB128 (`u32`/`u64`/`i32`/`i64`/`s33`) | Core 2.0 §5.2 | Full | `@inline(always)` 1B/2B fast paths; verified for `MIN`/`MAX` edge cases |
| Core sections (`0..=12`) + `TagSection` (`13`) | Core 2.0 + EH | Full | Zero-copy `encode_counted_section` directly into `Module` buffer |
| `CustomSection`, `NameSection`, `ProducersSection` | Core 2.0 + Tool Conventions | Full | All `name` subsections `0..=11` + `raw`; zero-copy `*_bytes` fast paths |
| `Function` automatic local compression | Core 2.0 §5.5.13 | Full | Two-pass zero-alloc run-length compression (`new_with_locals_types`) |
| `ElementSection` (Active MVP/Table, Passive, Declared) | Core 2.0 §5.5.12 | Full | Exact `0x00..=0x07` flag parity with `wasm-encoder` |
| `DataSection` (Active mem0/memN, Passive) & `DataCount` | Core 2.0 §5.5.14–15 | Full | Exact `0x00`/`0x01`/`0x02` segment encoding |
| `Limits`, `memory64`, `table64`, `shared`, `MemArg` | Memory64 / Multi-Memory | Full | Bit-6 multi-memory flag + 64-bit offsets + custom page sizes |
| `ConstExpr` + Extended Constant Expressions | Core 2.0 + Extended Const | Full | `i32`/`i64`/`f32`/`f64`/`v128`/`global.get`/`ref.null`/`ref.func` + `add`/`sub`/`mul` |
| Full Wasm 2.0 + Bulk Memory + Tail Calls + SIMD `v128` | Core 2.0 + SIMD + Tail Call | Full | Direct methods + `Instruction` enum; canonical 2-byte ULEB128 for SIMD opcodes `>= 0x80` |

## Testing & Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
