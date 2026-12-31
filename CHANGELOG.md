# Changelog

All notable changes to `wasm_encoder` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **LEB128 & binary primitives (`leb128.blood`):**
  - `@inline(always)` 1-byte and 2-byte fast-path canonical ULEB128/SLEB128 encoders (`encode_u32`,
    `encode_u64`, `encode_i32`, `encode_i64`, `encode_s33`), `u32_leb_size`, `u64_leb_size`.
  - Little-endian IEEE-754 `f32`/`f64`, 16-byte `v128`, UTF-8 names (`encode_name`,
    `encode_name_bytes`), byte/u32 vectors, `SectionId` (`0..=13`), and zero-copy section framing.
- **WebAssembly 2.0 types & constant expressions (`types.blood`):**
  - `ValType` (`I32`, `I64`, `F32`, `F64`, `V128`, `FuncRef`, `ExternRef`, `Ref`), `RefType`,
    `HeapType`, `AbstractHeapType`, `FuncType`, `BlockType`.
  - `Limits` (32-bit, `memory64`/`table64`, `shared`, custom page size `log2`), `TableType`,
    `MemoryType`, `GlobalType`, `TagKind`/`TagType`, `EntityType`, `ExportKind`.
  - `MemArg` (single-memory compact encoding + bit-6 multi-memory + 64-bit offsets), `Ieee32`,
    `Ieee64`, `V128Value`, and reusable `ConstExpr` (including extended-const `i32`/`i64`
    `add`/`sub`/`mul`).
- **Instructions & `Function` builder (`instructions.blood`):**
  - Reusable `Function` builder with zero-allocation two-pass run-length local compression
    (`Function.new_with_locals_types`), explicit `(count, ValType)` groups (`Function.new`),
    `.reset_*` buffer reuse, typed `Instruction` enum, and direct `@inline(always)` emitters for
    all WebAssembly 2.0 instructions (control, tail calls, exception `throw`/`throw_ref`,
    reference, parametric, variable, table, 23 memory loads/stores, bulk memory `0xFC`, numeric,
    sign-extension `0xC0..=0xC4`, saturating float-to-int `0xFC 0x00..=0x07`, and SIMD `v128`
    `0xFD` including 2-byte ULEB128 opcodes).
- **Core Module & all 16 section builders (`sections.blood`):**
  - `Module` (`\0asm\x01\0\0\0`, `.with_capacity`, `.reset`, `.as_slice`, `.finish`) plus
    `CustomSection`, `NameSection` (`NameMap`, `IndirectNameMap`, subsections `0..=11`),
    `ProducersSection` (`ProducersField`), `TypeSection`, `ImportSection`, `FunctionSection`,
    `TableSection`, `MemorySection`, `GlobalSection`, `ExportSection`, `StartSection`,
    `ElementSection` (Active MVP/Table, Passive, Declared with functions & expressions),
    `DataCountSection`, `CodeSection`, `DataSection` (Active mem0/memN, Passive), and
    `TagSection`.
- **Verification suite (35 tests):**
  - LEB128 boundary vectors (`0`, `127`, `128`, `-64`, `-65`, `i32::MIN/MAX`, `i64::MIN/MAX`,
    `u64::MAX`, `s33`), canonical byte-for-byte checks for every section and instruction group,
    contiguous opcode tables, full multi-section executable module structural verification,
    reusable buffer equivalence, and `std.Tape` property tests.
