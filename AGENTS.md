# AGENTS.md

Guidance for AI agents and contributors working on **TextForge**.

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Terminology](#2-terminology)
3. [How It Works](#3-how-it-works)
4. [Repository Layout](#4-repository-layout)
5. [Usage Modes](#5-usage-modes)
6. [Textual DSL](#6-textual-dsl)
7. [Interpolation](#7-interpolation)
8. [Bytecode Format](#8-bytecode-format)
9. [Watchers](#9-watchers)
10. [Core Types](#10-core-types)
11. [Cargo Features](#11-cargo-features)
12. [Common Tasks](#12-common-tasks)
13. [Golden Rules](#13-golden-rules)
14. [Pre-Commit Checklist](#14-pre-commit-checklist)
15. [Human Approval Required](#15-human-approval-required)
16. [Dependencies](#16-dependencies)
17. [bindings](#17-bindings)
18. [Keeping Documentation Current](#18-keeping-documentation-current)

---

## 1. Project Overview

TextForge is a **DSL for writing text-transformation pipelines**. A pipeline is a sequence of instructions, split into two categories:

| Category | Purpose |
|---|---|
| **Transforms** | Modify the input text directly. |
| **Instructions** | Build logical constructs: `if`, variables, `blk` blocks (reusable instruction groups), and more. |

Key design facts:

- **Linear DSL.** No recursion, no AST. Each instruction is a single line. High-level implementations (e.g. the Rust builder) can give the *illusion* of recursion/nesting.
- **Trait-object architecture.** Instructions are implemented as trait objects to keep maintenance simple and to avoid giant `match` statements and enums.
- **Published on crates.io**. Core version in `Cargo.toml`: `0.4.0` (release prepared, see `docs/release-0.4.0.md`); latest published: `0.3.2` (`docs/release-0.3.2.md`; earlier releases in `docs/release-0.3.1.md` and `docs/release-0.3.0.md`).
- **Minimum Rust version** (`rust-version`): 1.89, set by the dependencies (`uuid`). The published package holds only `src/` (without bindings), `docs/txfrc.schema.json`, `README.md`, `changelog.md`, `LICENSE-MIT` and `LICENSE-APACHE` (`include` in `Cargo.toml`); add a file there if library code starts reading it.
- **Legacy name.** The project was formerly called **ATP** ("Advanced Text Processor"). Some doctests and internals still reference `atp` / `Atp*`. This is a leftover from the rename, not a separate component.

---

## 2. Terminology

| Term | Meaning |
|---|---|
| **token** | In text parsing: a single word from the vector returned by `text::line_parser::split_line`. Elsewhere: a generic reference to either an *instruction* or a *transform*. The overlap is a known source of confusion. |
| **opcode** | Identifies a token in the bytecode-processing context. |
| **transform** | Instruction that modifies the text directly. |
| **instruction** | Logical instruction (variable definitions, blocks, etc.) that does not modify text directly. |
| **block (blk)** | The `blk {x} assoc {token};` instruction. Groups instructions under one name for later reuse. |
| **watcher** | A small function (usually a one-liner) run at some point in the pipeline that returns specific information about the text at that moment. |

> "Instructions" are occasionally called "tokens" in this codebase. Check context to tell which meaning applies.

---

## 3. How It Works

1. **Pipeline** is written (`.textforge` text file, `.textforgebc` bytecode file, or Rust builder). The core also accepts the aliases `.tft` (text) and `.tfb` (bytecode).
2. **Input text** is provided (any file).
3. The pipeline **executes sequentially** over the text.
4. The **transformed text** is written to a new file.

---

## 4. Repository Layout

| Path | Responsibility |
|---|---|
| `src/api` | Sole public entry point when the project is used as a crate. |
| `src/api/portable` | Language-neutral intermediate API consumed by bindings (see [section 17](#17-bindings)). |
| `src/bindings/{language}` | Independent binding repositories (`python`, `node`), excluded from the Cargo workspace and ignored by this repository's Git. |
| `src/main.rs` | The `txf` CLI entry point. |
| `src/bin/txfg` | The `txfg` game (`game` feature): rounds described by JSON files, a prompt, scores. See `docs/txfg.md`. |
| `src/bin` | Also placeholder binaries (`atp-shell`, `atp-game`), not built (`autobins = false`). |
| `src/bytecode` | Bytecode compilation. Only present under the `bytecode` feature. |
| `src/context` | The execution context, the read-only static context (`static_context.rs`: pipeline name, core version, input file, global-function registry), built-in variables and the single variable lookup (`builtins.rs`), and the debug trace (`debug_trace.rs`). See `docs/execution-context.md`. |
| `src/globals` | The lookup map the engine uses to decide which instruction to call for a given token. **Must be updated whenever an instruction is added.** |
| `src/macros` | Project macros. |
| `src/parser` | Types used for parsing the DSL, and for resolving/converting parameters and variables; `joins.rs` loads the pipelines `ppjn` joins. |
| `src/text` | Default way to use the DSL; handles the textual form. |
| `src/tokens/instructions` | Logical instructions that do not modify text directly. |
| `src/tokens/transforms` | Instructions that modify text. |
| `src/tokens/**/mod.rs` | Implementation of one specific instruction. |
| `src/tokens/**/test.rs` | Unit tests for that instruction. |
| `src/watchers` | Report-generation machinery used during pipeline processing. |
| `src/utils` | Shared utility definitions. |
| `tests/` | Integration tests and benchmarks. |
| `data/` | Sample files for testing the DSL in different contexts. |
| `pipelines/` | Example and benchmark pipeline files used by tests, examples and benchmark scripts. |
| `docs/` | Design notes, validation records and benchmark reports. |
| `examples/` | Cargo examples, mostly benchmark and probe programs. |
| `scripts/` | Reproducible benchmark and validation scripts. |

---

## 5. Usage Modes

TextForge can be used in three ways.

### 5.1 As a Rust crate

- `TextForgeBuilder` offers a concise builder for creating pipelines (and can give the illusion of recursion/nesting).
- The builder is almost never invoked directly for execution. Use **`TextForgeProcessor`** instead.
- Language bindings exist for Python (`textforgers`, PyO3) and Node.js (`textforge-node`, N-API). Both are built on `api::portable`; see [section 17](#17-bindings).

**`TextForgeProcessor` processing methods:**

| Method | Behavior |
|---|---|
| `process_single` | Processes one instruction on a given input. |
| `process_all` | Processes one full pipeline on a given input. |
| `process_single_with_debug` | Like `process_single`, and prints processing info to the console. |
| `process_all_with_debug` | Like `process_all`, and prints info for every step, plus a nested trace for `cblk`, `iter`, `onln`/`onck`/`onlni` and `rmape`, and the errors `tryi` ignored, each where it happened and in a final summary (see `docs/debug-output.md`). |
| `process_all_with_watchers` | Like `process_all`, with watchers enabled. |
| `process_file` | Reads an input file, runs a pipeline and writes the result to an output file. |
| `process_batch` | Processes multiple pipelines from different files in parallel. |
| `process_batch_in_pool` | Like `process_batch`, on a caller-supplied thread pool. |
| `with_profile`, `set_profile`, `profile` | Choose the `ExecutionProfile` (`api::profile`): memory/speed resources and safety `Limits` (`max_generated_bytes` for `rpt`/`padl`/`padr`, `max_iterations` for `iter`). A profile never changes the text produced; past a limit the run fails. Transforms read the limits from the execution context. See `docs/execution-profiles.md`. |
| `set_pipeline_name`, `pipeline_name` | Name a registered pipeline (read by the DSL as `__PIPELINE_NAME__`). Defaults to the identifier, or the file name without extension for pipelines read from files. |
| `process_*_buffered` | Buffered variants (`process_all_buffered`, `process_single_buffered`, `process_file_buffered`, `process_batch_buffered`). Requires the `buffered` feature. |

All processing modes (plain, debug, watchers and the buffered variants) run the same loop, `run_tokens` in `src/utils/apply.rs`; a mode only supplies the per-step behavior. Halting (`end`) and ordering rules live there.

With the `bytecode` feature, `TextForgeProcessor` also exposes `write_to_bytecode_file` and `read_from_bytecode_file` to persist and load compiled pipelines.

### 5.2 As a textual DSL

Hand-written `.textforge` files, shareable and processed through the CLI utility **`txf`**. `txf` alone reads `.txfrc` (JSON: `version`, `profile`, `overrides` with `spool_threshold`, `max_generated_bytes`, `max_iterations`; schema in `docs/txfrc.schema.json`) and accepts `--profile`, `--spool-threshold`, `--max-generated-bytes`, `--max-iterations`, `--config` and `--no-rc`; `txf config show` prints the effective profile. `--mode auto` (default) detects bytecode by its magic number; `-` is stdin/stdout; the pipeline is loaded before the input is read; `--read-mode line` and `--chomp` follow the line rules of `docs/lines.md`; `__INPUT_FILE__` is the `--input` path; `--output` is replaced atomically; `--watch`/`--watch-report` run the built-in watchers; `txf compile`, `decompile` and `check` convert and validate pipelines. Errors go to stderr as `TextForgeError::report` (kind, trace, parameters, input, cause, hint; colored on a terminal unless `NO_COLOR`) and the exit status names the step (0 ok, 1 run, 2 usage/configuration, 3 loading, 4 input/output). The guide is `docs/cli.md`; the helpers `txf` uses live in `utils::cli`. The library never reads configuration files implicitly.

### 5.3 As a bytecode generator

`.textforgebc` files describe and share pipelines in an optimized form. Bytecode is always **big-endian** (`be_bytes`). See [Bytecode Format](#8-bytecode-format).

---

## 6. Textual DSL

The textual form resembles assembly, and the comparison is fair in terms of the level of control it gives over the text.

**Syntax rules**

- One instruction per line.
- Every instruction ends with `;`.
- Comments start with `//` or `#`: a whole line, or after the `;` that ends an instruction (`ate x; // note`; `without_trailing_comment` in `src/text/reader.rs`). A leading UTF-8 byte order mark in a pipeline file is ignored.
- Words are split by `src/text/line_parser.rs` with shell-like quoting. Inside double quotes `\n`, `\t`, `\r` and `\0` are control characters; outside quotes they are errors; single quotes are literal; a real line break inside an instruction is an error. See `docs/text-syntax.md`.
- Instructions run sequentially.
- Structure: `{name} {params};`
- Parameters can have different types. Some are pure **literals** that do not affect behavior and are **dropped during parsing** (e.g. `assoc`, `do`, `times`, `apply`).
- Some instructions take one **nested instruction** as a parameter (`blk`, `ifdc`, `iter`, `onln`, `onck`, `onlni`, `tryi`). `ppjn` instead carries a whole joined pipeline, as an implicit parameter with no text form (`TextForgeParamTypes::Pipeline`, `SyntaxToken::Pipeline`). The root allows one nested level; a `blk` payload allows three (`MAX_DEPTH_NORMAL`/`MAX_DEPTH_ASSOC_PAYLOAD` in `src/parser/params.rs`).
- **Section instructions** (`onln`, `onck`, `onlni`) give the nested instruction only part of the text, so its indices are relative to that part. Lines and characters are base 0 (rule 22). See `docs/on-instructions.md`.
- **`ppjn {pipeline};`** runs a pipeline from another file in a new execution context (only the static context is shared; `end` is local). Its path is a literal, loaded with the outer pipeline (`src/parser/joins.rs`), relative to the file that contains it; cycles and nesting beyond `MAX_JOIN_DEPTH` are errors. Bytecode embeds the joined pipeline. See `docs/file-instructions.md`.
- **File instructions** (`wtf`, `apf`, `ppf`, `inf`) write the current text to a file (atomically, through `write_atomically` in `src/api/processor/file_io.rs`) or read UTF-8 files into it (`read_utf8_file`). Their paths are data: interpolated at execution time and, when relative, resolved from the directory of the pipeline file (`resolve_path`; Golden Rule 25), or from the working directory for pipelines built in code. `inf {index} {file}` shares `ins {index} {text}`'s argument order and index rules (`insert_after_char`). See `docs/file-instructions.md`.

**Naming convention**

Instruction names (especially transforms) abbreviate a short English phrase describing the operation. Example: `atb` = "add to beginning".

**Execution context**

A `GlobalExecutionContext` is created at the start of each processing run. It can be read and modified during execution and enables variables and other features. Any instruction may use it, though transforms commonly ignore it. It also carries a read-only `StaticContext` (pipeline name, core version, input file), shared through an `Arc` and never changed during a run; see `docs/execution-context.md`.

**Errors**

All execution errors are represented by `TextForgeError`. Most methods return a `Result` with that error type. Its code has a stable number (1–31) and name; errors raised while a pipeline runs also carry `details`: the trace of instructions they left (outermost first, with `file:line`), the resolved parameters of the instruction that failed (names from `src/globals/parameter_names.rs`, generated by `scripts/instruction_index.py`) and the cause. They are added on the error path only (`TokenWrapper::locate`, `with_note` in `iter` and `cblk`). `Display` is one plain line; `report()` is the full, colored report. The safety limits are `LimitExceededError` (31), the only code `tryi` does not ignore (`TextForgeErrorCode::ignorable`). `ErrorManager` is deprecated: the processor records nothing. See `docs/error-handling.md`.

**`tryi {instruction};`** runs one instruction and, when it fails, continues as if it had not run: the text is the one it received, and an instruction that runs others (`cblk`, `iter`, `ifdc`, `on*`, `tryi`) gets the variables, blocks, replacement maps and `end` back from a snapshot (`GlobalExecutionContext::snapshot`: an undo journal that records each value before its first change, so opening it copies nothing; `release` or `restore` closes it). Limits are never ignored, files written by `wtf` stay written, and the debug methods show each ignored error and a summary (`DebugTrace::ignore`); `process_all` still returns only the text.

**Example pipeline**

```text
dlf;            // Delete first character
atb "banana ";  // Add "banana " to the beginning of the input
dll;            // Delete last character
```

Input `xfruitx` → output `banana fruit`.

---

## 7. Interpolation

| Syntax | Purpose | Notes |
|---|---|---|
| `[[ 2 + 3 ]]` | Math expression interpolation | Resolved by `evalexpr`. Variables from the execution context can be referenced inside expressions. |
| `{{name}}` | Variable interpolation | Currently **only parameter substitution** is supported. Replaced at execution time by the value of the named variable. |

Text that only looks like a marker is **kept as written**: `{{`/`}}`/`[[`/`]]` that close nothing, `{{…}}` whose content is not a variable name, and `[[…]]` whose content is empty or starts with `:` (POSIX classes such as `[[:alpha:]]`). `\{{` and `\[[` escape a valid marker. Up to 0.3.1 such delimiters were deleted. Inside `[[ ]]`, `len(text)` counts characters (`GlobalFunctions::call`).

**Built-in variables** are read-only: `__PIPELINE_NAME__`, `__TEXTFORGE_VERSION__`, `__INPUT_FILE__` (empty when the input is not a file), `__LEN_CHARS__` and `__LINES__`. The last two describe the text the running instruction receives (the section, inside `on*`) and are computed only when a parameter reads them. `var`/`val`/`mutv`/`eval … in` cannot define these names (`ValidationError`). All reads go through `context::builtins::VarReader`. See `docs/execution-context.md`.

Variable names start with a letter or `_` and continue with letters, digits or `_` (`__COUNTER__`, `line_no`); `var`/`val`/`mutv`/`eval … in` reject other names (`check_definable`). A name defined with `val` cannot be defined again, changed or written by `eval … in` (`check_not_immutable`, `NonMutableVariableError`); variables have no scopes, so a `val` inside `iter` fails from the second iteration. A numeric parameter may also be written as an expression or template (`[[__COUNTER__ + 1]]`, `'{{a}}{{b}}'`): it is kept as text when parsed and must interpolate to a non-negative integer at execution time (`IncompatibleTypeError` otherwise). Plain text in a numeric position is still rejected while parsing.

**Binding in registered pipelines.** When a pipeline is registered, instructions that opt into `InstructionMethods::supports_preparation` (every built-in does; custom instructions default to no) and whose parameters are constant are bound once. Dynamic parameters are compiled once (`src/utils/template.rs`: literal text, variable reads and `[[ ]]` trees; constant expressions are evaluated once) and rendered per run; the last dynamic binding is reused while the resolved values repeat. `interpolate_with` stays the reference semantics: any change to interpolation must change both and keep the differential test in `src/utils/template/tests.rs` passing. See `docs/prepared-pipelines-and-shared-statistics.md` and `docs/benchmarks/engine/`.

---

## 8. Bytecode Format

Enabled by the `bytecode` feature. Compiling to bytecode makes pipeline files faster to read.

**Header**

```text
[magic_number          (8 bytes)]
[protocol_version      (8 bytes)]
[instruction_count     (4 bytes)]
```

**Per instruction** (repeated `instruction_count` times)

```text
[instruction_total_size  (8 bytes)]
[instruction_op_code     (4 bytes)]
[instruction_param_count (1 byte)]
```

**Per parameter** (repeated `instruction_param_count` times)

```text
[param_size          (8 bytes)]
[param_type          (4 bytes)]
[param_payload_size  (4 bytes)]
[param_payload       (N bytes)]
```

Parameter types: `0x01` string, `0x02` usize, `0x03` nested instruction, `0x04` variable reference, `0x05` joined pipeline (`ppjn`: a u32 instruction count followed by instruction records in the format above; nesting limited to `MAX_JOIN_DEPTH`).

**Rules**

- All conversion and reading uses **big-endian only**.
- Nested instruction parameters follow the text parser's depth limits: the reader rejects what the text parser rejects and loads what it accepts (one nested level at the root, three inside a `blk` payload, no block inside a block).
- A file is recognized as TextForge bytecode only if the magic number equals the byte sequence `38, 235, 245, 8, 244, 137, 1, 179`.

---

## 9. Watchers

Watchers are an optional feature (`watchers`). They are small functions that run at arbitrary points in a pipeline and extract specific information from the text at that point (length, whether it contains a given character, etc.).

- Collected results are aggregated and can be **exported to a `.json` report** via `serde` at the end of processing.
- A watcher can inspect: which instruction just ran, the text **before and after** each instruction, and the text's current state.
- **Purpose:** produce detailed, fully customizable feedback about pipelines for the user (human or machine), so logical errors can be found and the pipeline corrected.
- **Not for production runs.** Constantly executing functions adds overhead. Use watchers **only for feedback**. To run a finished pipeline, use `process_all`.

**Key types**

| Type | Role |
|---|---|
| `WatcherContext` | Simple struct exposing the data each watcher can access. Required parameter of every watcher; filled automatically by `process_all_with_watchers` on each pipeline iteration. |
| `WatcherList` | Stores the watchers to be executed. |
| `ExecutionWindows` | Enum specifying *when* a watcher runs (after every instruction, before a specific instruction, after, etc.). |

---

## 10. Core Types

| Type / Macro | Role |
|---|---|
| `InstructionMethods` | Trait implemented by every instruction; defines the universal method contract. |
| `TextForgeError` | Project-wide error type. **Every internal error must be converted to `TextForgeError` before being returned via `Result`.** |
| `TextForgeParamTypes` | Types accepted as parameters by instructions. |
| `ValType` | Simple enum for values that may be variables: either a literal value or a reference to a variable stored in the context. |
| `GlobalExecutionContext` | Manages the execution context of each pipeline. |
| `ExecutionProfile` | Engine resources (`spool_threshold`), presets `balanced`/`low-memory`/`fast`; never changes results (`src/api/profile.rs`). |
| `StaticContext` | Read-only facts about a run (pipeline name, core version, input file, `GlobalFunctions`), built by the processor and shared through an `Arc`. |
| `to_bytecode!` | Macro converting a token to its bytecode. |
| `parse_args!` | Macro converting a `TextForgeParamTypes` into its specific type so it can be stored in the instruction object during execution. |

---

## 11. Cargo Features

| Feature | Effect |
|---|---|
| `watchers` | Enables the reporting mechanism. |
| `bytecode` | Enables bytecode compilation code. |
| `buffered` | Enables buffered (spool-backed) processing; pulls in `tempfile`. |
| `cli` | Builds the `txf` binary (`required-features`) and exposes `utils::cli`; turns on `bytecode` and `watchers` and pulls in `clap`. |
| `game` | Builds the `txfg` game (`src/bin/txfg`, `required-features`); pulls in `clap`. Dependencies only the game needs go behind this feature. |
| `test_access` | Enables **all** features (bytecode + watchers + buffered + cli + game + test helpers). **Use only in tests.** |

---

## 12. Common Tasks

### Add a new instruction

`?` is either `instructions` or `transforms`, depending on the kind of instruction.

1. Create the directory `src/tokens/?/{name}`.
2. Implement the instruction in `src/tokens/?/{name}/mod.rs` using `InstructionMethods`.
3. Add unit tests in `src/tokens/?/{name}/test.rs`.
4. Update the global lookup table in `src/globals/table.rs`. **Avoid collisions** with existing names and opcodes.
5. Update `src/tokens/mod.rs` to include the new instruction. The project handles the rest.
6. Update `build_all_tokens_pipeline_safe` in `src/utils/test_helpers.rs` to include the new instruction.
7. Add a case to `tests/data/allocations/cases.json` (the allocation parity test requires one per registered instruction).
8. Add the instruction to `CATALOG` in `scripts/instruction_index.py` (syntax and a one-line effect) and run `python3 scripts/instruction_index.py`: it writes the instruction index of the rustdoc (`src/tokens/mod.rs`) and of `README.md`, the module lists and the first doc line of each instruction struct. `tests/instruction_index.rs` fails when an instruction is missing.

### Run an audit

1. Write an internal report in `docs/audits/` before changing code: for each finding, what is wrong, how to reproduce it (input, pipeline, observed and expected result) and the proposed fix.
2. Show the maintainer a summary of the report; findings that change behavior or a public contract wait for a decision, which is recorded in the report.
3. Fix the findings **one per commit**, each with a test that reproduces the previous behavior (rule 6), and mark them as fixed in the report.

### Prepare a release

1. The changelog section of the version opens with **Breaking changes** (API, features, minimum Rust version) and **Behavior changes** (what an existing pipeline may notice), followed by everything added, fixed and changed since the previous release. Check the API with `cargo semver-checks --baseline-version <previous>` and list every failure it reports.
2. The published package contains only what builds and documents the crate (`include` in `Cargo.toml`): no data sets, benchmarks, logs or scripts. Check it with `cargo package --list`, and keep `rust-version`, keywords, categories and the docs.rs features current.
3. The library must not depend on what only the `txf` program needs: CLI-only code and dependencies go behind the `cli` feature.
4. Record scope, validation and publication commands in `docs/release-<version>.md`. Version bumps and publication still need human approval (section 15).

---

## 13. Golden Rules

### Safety and correctness

1. **No direct `unsafe`** in project code.
2. **Panicking methods are forbidden in main code:** `.unwrap()`, `.expect()`, `.expect_err()`. They are allowed in tests. Propagate every error with `?`.
3. **Unicode-safe.** Every instruction must handle multi-byte characters.
4. **Transforms must handle edge cases:** empty strings, multibyte Unicode, emoji, and combining characters. Cover these in each token's unit tests.

### Testing

5. **All code must be tested.** For an instruction, put unit tests in a `test.rs` next to its `mod.rs`.
6. **Bug fixes must include a test** that reproduces the previous incorrect behavior.
7. **Bytecode changes must include serialization and deserialization tests.**

### Documentation

8. **Every new structure must be documented** with `cargo doc` comments.
9. **Every new object needs a doctest** with a code example, placed immediately before its definition.

Documentation is written in **English**: rustdoc, comments, Markdown files, commit messages and example data. Every public item is documented (`missing_docs` warns outside `test_access`, so clippy fails on gaps), and the rustdoc builds without warnings for the default and the docs.rs feature sets. New guides, notes, benchmark reports and audits are listed in `docs/README.md`.

### Performance

10. **Instructions must be heavily optimized**; they may run on very large text files.
11. **Optimizations must be justified by benchmarks** and must not introduce odd or unnecessary code.

### Compatibility

12. **Parser changes must preserve compatibility** with existing pipelines unless explicitly authorized.

### Workflow

13. **Each agent works in its own git worktree** to avoid interfering with other agents' work. Give each worktree its own `CARGO_TARGET_DIR` so parallel builds do not contend for the same `target/` directory.
14. Run the [pre-commit checklist](#14-pre-commit-checklist) before every commit.
15. Request human approval where required ([section 15](#15-human-approval-required)).
16. Keep `AGENTS.md`, `README.md` and the changelog current ([section 18](#18-keeping-documentation-current)).
17. **Version branches.** The work of a version is consolidated on `feat/<version>` (e.g. `feat/0.3.0`), by fast-forward from the worktree branches, before it reaches `main`.

### Instruction behavior

18. **An instruction does only what it is expected to do.** A transform changes exactly what its name and documentation say and nothing else, so pipelines stay predictable: a word instruction keeps the original separators, an instruction never rewrites the parts of the text it does not target, and instructions of the same family share edge rules (inclusive ranges accept `start == end`; an `end` past the text is clamped in the same way, for characters, words and lines; a single index that does not exist is an error; empty text where a position is required is an error). The rules and their documented exceptions (`ins`/`inf` at index 0, replacing without a match) are in `docs/indices-and-ranges.md`.
19. **Work-multiplying instructions are limited by default.** Instructions whose output or work grows with a parameter (`rpt`, `padl`, `padr`, `iter`) check generous default limits (`Limits`: `max_generated_bytes`, `max_iterations`) and fail with an error instead of exhausting memory, CPU or disk. The user decides: limits can be raised or set to `unlimited` in `ExecutionProfile`, `.txfrc` and `txf` flags. A new instruction of this kind uses the same limits; a profile or limit never changes the text produced, it can only make a run fail.
20. **Errors never carry the whole document.** When an error refers to the processed text, its `input` field and message use `utils::errors::input_excerpt`, not a copy of the text, which may be hundreds of megabytes.

21. **End indices are clamped to the text.** When an instruction receives an end index (or any index that closes a range) greater than the length of the text it operates on, it corrects the index to that length instead of failing. The length is measured in the unit the index counts (characters, words, lines) and, for the `on*` family, refers to the section the instruction receives. Example: `dlc 0 9999;` on a 5-character text behaves as `dlc 0 5;`. Clamping only applies to the end of a range: an invalid start, an inverted range and empty text where a position is required remain errors (see rule 18).
22. **All indices are zero-based.** Every instruction counts characters, words, lines and positions from `0`, with no exceptions per family. A new instruction never introduces a one-based index.

23. **A start index or a single index that does not exist is an error.** Unlike an end index (rule 21), a start index, or the only index an instruction receives, is never corrected: if it points past the text it operates on (measured in the unit it counts, and for the `on*` family relative to the section), the instruction returns a `TextForgeError` with an `input_excerpt` (rule 20) instead of clamping or silently doing nothing. Example: `dlc 9999 10000;` on a 5-character text fails.

24. **Indices are character indices.** Every index an instruction receives counts Unicode scalar values (`char`s), never bytes, and instructions convert it to a byte offset internally (rule 3). The only exception is an instruction that manipulates bytes explicitly, and its name and documentation must say so. Line and word indices follow the same logic: they count lines and words, not bytes.

25. **File paths are relative to the pipeline file.** A relative path in a pipeline (`wtf`, `apf`, `ppf`, `inf`, `ppjn`) starts from the directory of the file that contains the instruction, never from the working directory, so a pipeline gives the same result wherever it is run from (after a `cd`, from a script, from a scheduler). In a pipeline joined with `ppjn`, paths start from the joined file's directory. Only pipelines with no file (builder, portable plans, `add_transform`) use the working directory. Absolute paths are used as they are. A new instruction that opens files resolves its paths through `resolve_path` in `src/api/processor/file_io.rs`.

### Change verification

26. **Test rigorously after every change** and check that it introduces neither new bugs nor serious performance regressions (rerun the relevant benchmark when a hot path changes). Optimization work ends with a benchmark comparing the code before and after it, recorded in `docs/benchmarks/` with a reproducible script.

---

## 14. Pre-Commit Checklist

Run all of these before each commit:

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo clippy --all-targets --features test_access -- -D warnings
cargo test                              # includes doctests
cargo test --features bytecode
cargo test --features watchers
cargo test --features buffered
cargo test --features cli                # builds the txf binary
cargo test --features game               # builds and tests the txfg game
cargo test --features test_access       # enables bytecode + watchers + buffered + cli + game + test helpers
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --features bytecode,watchers,buffered,cli
```

Then review the documentation as described in [section 18](#18-keeping-documentation-current).

---

## 15. Human Approval Required

Ask a human before doing any of the following:

- Publishing to crates.io, bumping the version, or yanking a published version.
- `git push`, force-push, `git reset --hard`, or deleting branches/worktrees that contain unpushed changes.
- Adding a dependency or changing the license.
- Modifying a public contract or renaming file extensions.
- Anything not clearly covered by this document. **When in doubt, leave it out.**

---

## 16. Dependencies

### Runtime

| Crate | Usage |
|---|---|
| `serde`, `serde_json` | Watchers; the `jsone` and `jsonu` transforms. |
| `regex` | Regex parsing in several transforms. |
| `urlencoding` | `urle` and `urld` transforms. |
| `html-escape` | `htmle` and `htmlu` transforms. |
| `uuid` | Identifying transforms in the processor. |
| `colored` | Debug-mode output and the colors of error reports. |
| `clap` | Optional; CLI construction (`cli` and `game` features). |
| `rayon` | Parallelism in `process_batch`. |
| `evalexpr` | Resolving math expressions in `[[ ... ]]` interpolation. |
| `unicode-normalization` | The `unorm` transform (NFC, NFD, NFKC, NFKD). |
| `tempfile` | Optional; spool files for the `buffered` feature. |

### Testing

| Crate | Usage |
|---|---|
| `tempfile` | Temporary files in tests (via `test_access`). |
| `shell-words` | Reference implementation for the differential tests of `src/text/line_parser.rs` (dev-dependency). |


---

## 17. bindings

1. **Independent projects.** Each language binding lives in `src/bindings/{language_name}`. Each directory contains a separate crate, with independent versioning and its own Git repository. Keep binding changes and commits in that repository.

2. **Portable API only.** Bindings must use the intermediate API in `src/api/portable` directly. The binding crate must serve only as an adapter for the target language; do not duplicate the engine, instruction implementations, or domain validation. See [the portable API guide](docs/portable-api.md) and [the processor parity matrix](docs/portable-parity.md).

3. **One-to-one public API parity.** Use the public Rust APIs in `src/api/processor` (`src/api/processor.rs` and its submodules) and `src/api/builder` (`src/api/builder.rs` and its submodules) as the reference surface. Expose a one-to-one functional mirror through the portable API, preserving behavior while adapting signatures, types, and ownership to the target language. If the portable layer lacks a required capability, address that gap there, subject to existing public-contract approval rules, rather than bypassing it in a binding.

4. **Language conventions.** Follow the target language's development conventions, including naming and case styles. For example, Python method names use `snake_case`, while JavaScript method names use `camelCase`. These adaptations must preserve the corresponding Rust API's meaning and behavior.

5. **Core evolution.** Substantial core changes must trigger a review of the corresponding public API, portable API, and bindings. Update them as needed to expose new functionality and preserve parity. Keeping bindings current does not waive the human approval requirement below.

6. **Typing for dynamic languages.** When a dynamically typed target language provides facilities for typing and documenting exposed APIs, use them. Examples include Python type annotations and distributed typing metadata or stubs, and TypeScript declarations for JavaScript bindings.

7. **Human approval.** Updating bindings requires explicit manual approval from a human maintainer before making binding changes.

8. **Native documentation, tests, and commits.** Thoroughly document and test each binding using the target language's native tools and conventions. Make frequent, focused commits for each functionality in the binding's own repository, and run all applicable pre-commit checks before each commit.

9. **Compatibility matrix.** Document the supported core versions or pinned revisions, target-language versions, operating systems, architectures, and enabled Cargo features. Distinguish supported and tested configurations from unverified source-build possibilities. Review this matrix whenever the core snapshot or binding changes.

10. **Errors and lossless conversions.** Preserve portable error codes, stages, messages, and diagnostic context in idiomatic target-language errors. Reject invalid or out-of-range numbers without truncation or silent coercion. Preserve Unicode and native path representations without lossy conversion; document unsupported representations explicitly.

11. **Ownership, callbacks, and concurrency.** Define and document object ownership, resource release, moved/consumed values, callback lifetimes, exception propagation, re-entrancy, and thread-safety. Follow the target runtime's locking requirements. Test supported lifecycle and concurrent-use guarantees, including failure and cleanup paths; mark unavailable facilities explicitly.

12. **Parity tests.** Maintain a method-level mapping between the public Rust API and each binding. Use tests that compare results and errors against the corresponding Rust implementation, including edge cases and enabled optional features. Record missing methods or features as parity gaps; documentation of a gap does not satisfy the one-to-one parity requirement. Keep reference fixtures tied to the supported core revision and detect stale mappings in CI.

13. **Distribution validation.** In CI, build the final distributable packages, install them in clean environments, and run tests against those installed artifacts across the supported compatibility matrix. Verify that typing metadata and required native libraries are included. When source distributions are provided, rebuild and test them outside the checkout. Publishing remains subject to human approval.

14. **Clean, maintainable code.** Apply KISS (Keep It Simple), YAGNI (You Aren't Gonna Need It), DRY (Don't Repeat Yourself), separation of concerns, and single responsibility with human readability and maintenance as the goal. Use descriptive names, small focused functions, explicit control flow, and clear module boundaries. Avoid speculative abstractions, unnecessary indirection, hidden runtime API generation, and duplicated domain logic. Keep generated code readable, identify its source and regeneration command, and verify freshness. Apply these principles pragmatically; do not add abstractions merely to remove trivial repetition. Explain non-obvious interop constraints and tradeoffs in comments.

15. **Binding documentation.** Each binding keeps its own `README.md` and `Changelog.md` current under the rule in [section 18](#18-keeping-documentation-current). When a binding's status, version or supported core revision changes, also update the binding summary in this repository (`README.md` and `docs/{language}-bindings.md`).

---

## 18. Keeping Documentation Current

`AGENTS.md`, `README.md` and the changelog must always describe the **current** state of the project, not a past or planned one. Stale documentation is a bug.

1. **Same change set.** Any substantial change to the core or to a binding updates `AGENTS.md` (core only), `README.md` and the changelog of the affected repository in the same commit or pull request. Substantial changes include new or removed instructions, public API changes, new Cargo features, new dependencies, version bumps, renamed files or extensions, new binaries or commands, layout changes, and changes to rules or workflow.
2. **Facts must match the code.** Versions, file extensions, feature lists, dependency lists, commands, paths and instruction counts must be checked against `Cargo.toml`, the source and the file system, not copied from older documentation. When two documents disagree, fix both against the code.
3. **Unreleased changes.** Changes not yet published go under an `Unreleased` heading at the top of the changelog. Do not describe a version as published until it has been published, and do not leave a published version described as "planned" or "candidate".
4. **No dangling references.** When a document, section or file is renamed, update every link and reference to it (`grep -rn` the old name before committing).
5. **Remove resolved notes.** Delete roadmap items, warnings and "not yet" notes once they no longer apply, and remove leftover drafting or assistant remarks.
6. **Tool-specific files follow.** `CLAUDE.md` and other agent-specific files must agree with this document; section references in them must point to the right section.
