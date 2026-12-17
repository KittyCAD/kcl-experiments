# KCL Rust workspace: architecture as it is today

Scope: the Rust workspace under `rust/` in `KittyCAD/modeling-app`. The TypeScript app is out of scope except where it calls into Rust.

Snapshot: `main` at `f0f0e325fa`, read on 2026-12-14.

Method:

- Crate dependencies come from `cargo metadata`, `cargo tree` and `Cargo.lock`. They were confirmed with the compiler: `cargo check` for native and wasm32, and cargo's `unused_dependencies` lint (section 2.2).
- Module dependencies inside `kcl-lib` come from rust-analyzer 1.100.1 name resolution: two SCIP indexes, one native and one wasm32, both built with `cfg(test)` off (section 3.2).
- Everything else comes from reading the files named below.

Every statement was checked against the code unless it is marked [Inference]. Line counts come from `wc -l`. The split between production and test lines is a heuristic: whole test files, plus everything after the first `#[cfg(test)] mod` in a file. The tools and their raw outputs are kept beside this document, in `tools/` and `verify/`.

---

## 1. What the workspace does

The workspace implements KCL, Zoo's CAD language. It provides the lexer, parser, formatter, linter, interpreter and standard library. It also provides the client for the Zoo modeling engine and the editing API that sketch mode uses. Five kinds of consumer use it:

- The Design Studio app (TypeScript) uses it through the `kcl-wasm-lib` WebAssembly module.
- Editors use it through `kcl-language-server`: the VS Code extension and the in-app LSP, which runs inside the wasm module.
- Python uses it through `kcl-python-bindings` (PyO3).
- `KittyCAD/cli` uses it as a crates.io dependency. The `cli-compatibility` crate and its workflow check that the CLI still builds against the local crates.
- The Zoo modeling engine is called by the interpreter over a WebSocket, using `kittycad-modeling-cmds` messages.

## 2. Crates

There are 16 workspace members, plus `glb-render`. `glb-render` is not a member but is a path dev-dependency of `kcl-lib`. Rust lines: about 206k in total, of which `kcl-lib` has about 181k (about 102k production and 75k test, by the heuristic above).

| Crate | Kind | Published | Lines | Role |
|---|---|---|---|---|
| `kcl-lib` | lib, bins `kcl-lib-bin` and `kcl-parse` | yes | 181,257 | Everything in section 3: syntax, analysis, interpreter, stdlib, engine client, artifact graph, sketch-mode editing API, docs generator, settings |
| `kcl-api` | lib | yes | 4,005 | Serializable types shared across language boundaries: artifact graph, operations, scene `Object`s, `NodePath`, units and numeric types, `TypedPath`, `DefaultPlanes`, `KclValueView`. Exported to TypeScript (ts-rs) and Python (pyo3 feature) |
| `kcl-error` | lib | yes | 818 | `KclError`, `SourceRange`, `ModuleId`, `CompilationIssue` |
| `kcl-syntax` | lib | yes | 1,268 | Lossless lexer: `SyntaxKind`, keywords, `lex` |
| `kcl-grammar` | lib + bin `kcl-grammar-driver` | no | 806 | LALRPOP reference recognizer. It currently covers only the settings annotation. Nothing in the workspace depends on it |
| `kcl-engine-codec` | lib | yes | 53 | JSON and MessagePack (de)serializers for the engine protocol. It is a separate crate so that Cargo caches the serde monomorphizations |
| `kittycad-point` | lib | yes | 493 | `Point2d`/`Point3d`. The workspace copy has **no dependents**: `kcl-api` and `kittycad-modeling-cmds` both resolve the crates.io copy, and `Cargo.lock` holds both |
| `kcl-wasm-lib` | cdylib (wasm32 only) | no | 2,045 | Browser front door: a `Context` with a live and a mock `ExecutorContext`, a shared `Cache`, a `ProjectManager` and a `FrontendState`. About 70 `#[wasm_bindgen]` exports. ASTs cross the boundary as JSON strings |
| `kcl-language-server` | lib + bin | yes | 9,140 (4,706 tests) | tower-lsp servers for KCL and Copilot. They reach `kcl-lib` internals through its `#[doc(hidden)] pub mod lsp_support` |
| `kcl-python-bindings` | cdylib + rlib + bin `stub_gen` | yes | 2,652 | Parse, execute, mock-execute, snapshot, export, measure, bounding box, format, lint. `KclSession` keeps an engine connection open between calls. `kcl.pyi` is generated |
| `kcl-test-server` | lib | yes | 248 | A worker pool that executes KCL, reusing an engine session per KCL version. It has no consumer inside the workspace |
| `kcl-derive-docs` | proc-macro | yes | 485 | `for_each_example_test` and `for_all_example_test`, used by the stdlib doc example tests |
| `kcl-directory-test-macro` | proc-macro | yes | 195 | Generates one test per directory that contains `main.kcl` |
| `glb-render` | lib + bin | n/a | 1,427 | Renders a Zoo GLB to PNG. Used only by `kcl-lib` test code (`test_server.rs`) |
| `cli-compatibility` | bin | no | 251 | Builds `KittyCAD/cli` against the local crates (`.github/workflows/cli-compatibility.yml`) |
| `kcl-bumper` | bin | no | 468 | Bumps crate versions in lockstep |
| `kcl-language-server-release` | bin | no | 438 | Builds and packages LSP releases |

### 2.1 Crate dependency graph

Workspace edges (normal unless marked), plus the external crates that matter for layering:

```
kcl-wasm-lib ──► kcl-language-server ──► kcl-lib
      │                                     ▲
      ├──────────────────────────────────────┤
      └──► kcl-api                          │
kcl-python-bindings ──► kcl-lib, kcl-api    │
kcl-test-server ──────► kcl-lib             │
                                            │
kcl-lib ──► kcl-api ──► kcl-error           │
   │   ──► kcl-error                        │
   │   ──► kcl-syntax ◄── kcl-grammar       │
   │   ──► kcl-engine-codec ──► kittycad-modeling-cmds
   │   ──► kittycad-modeling-cmds (feature exec-kcl) ──► kcl-api, kcl-error   (external cycle, see below)
   │   ──► ezpz (constraint solver), kittycad (API client), winnow (parser), tower-lsp
   └─dev─► kcl-derive-docs, kcl-directory-test-macro, glb-render
```

**The loop between repositories.** `kittycad-modeling-cmds` is published from another repository. Its optional `exec-kcl` feature (`src/exec_kcl.rs`) depends on `kcl-api` and `kcl-error`: it defines the KCL-result payload of remote execution, which carries `ArtifactGraph`, `KclValueView`, `Operation`, `Object` and `CompilationIssue`. `kcl-lib` enables `exec-kcl`. `rust/Cargo.toml` contains `[patch.crates-io] kcl-api = { path = "kcl-api" }, kcl-error = { path = "kcl-error" }`, so local builds use the workspace copies. The crate graph itself is acyclic: `kcl-api` and `kcl-error` do not depend on `kittycad-modeling-cmds`. The loop is between repositories and their releases. [Inference] A change to `kcl-api` or `kcl-error` that breaks source compatibility therefore needs a coordinated `kittycad-modeling-cmds` release.

### 2.2 What the compiler confirms

All runs used the pinned toolchain, rustc 1.100.1, with `--locked`.

| Check | Command | Result |
|---|---|---|
| Native build of everything | `cargo check --workspace --all-targets` | Compiles with no errors and no warnings |
| No unused native dependency | The same run. Cargo's `unused_dependencies` lint is warn-by-default in cargo 1.100. When every target of a package is built, it reports `[dependencies]` and `[build-dependencies]` entries that no target uses | No warnings: every native normal and build dependency of every member is used. Dev-dependencies are outside the lint's reach, per cargo's documentation |
| wasm32 build | `cargo check --target wasm32-unknown-unknown -p kcl-wasm-lib -p kcl-lib -p kcl-language-server -p kcl-api -p kcl-error -p kcl-syntax -p kcl-engine-codec --lib` | Compiles |
| No unused wasm32 dependency | `cargo check --target wasm32-unknown-unknown -p kcl-lib -p kcl-language-server --lib --bins` | `kcl-lib` declares `gloo-utils` for wasm32 (`kcl-lib/Cargo.toml:130`) and does not use it; only `kcl-wasm-lib` does. `kcl-lib-bin` does not compile for wasm32 (it uses `#[tokio::main]` and native-only constructors); it is a native CLI |
| `kcl-lib` without `engine` | `cargo check -p kcl-lib --lib --no-default-features --features cli` | Fails: 10 × `unresolved import crate::engine::engine_manager` |
| `kcl-lib` without `cli` | `cargo check -p kcl-lib --lib --no-default-features --features engine` | Compiles |

`cargo tree --workspace -i` on the local `kittycad-point` lists no dependents.

Every workspace edge in the graph above is a dependency that is actually used:

- Normal edges: the `unused_dependencies` lint covers them, natively for every member and on wasm32 for `kcl-wasm-lib`.
- The three dev edges of `kcl-lib`, which the lint does not cover, are each referenced from test code:
  - `kcl-derive-docs` in `docs/kcl_doc.rs:1738`;
  - `glb-render` in `test_server.rs:177`;
  - `kcl-directory-test-macro` in `simulation_tests/kcl_samples.rs:47`.

## 3. Inside `kcl-lib`

### 3.1 Modules

Approximate production lines (tests excluded by the heuristic) and roles, grouped by concern. The groups describe what each module does; the code does not enforce them (section 3.2).

| Group | Module | Prod lines | Role |
|---|---|---|---|
| Foundation | `errors` | ~650 | `KclError` wrappers, `KclErrorWithOutputs`, `Report` |
| | `id`, `collections`, `log`, `util`, `thread`, `runtime_flags`, `unit_conversion`, `import_format` | small | Shared helpers, native/wasm thread shim, runtime flags |
| | `fs` | ~380 | `FileSystem` trait with local, wasm and in-memory implementations |
| | `settings` | ~730 | App and project settings types (TOML), settings docs generator |
| | `lsp_types` | 108 | Conversions between KCL source data and LSP types |
| Syntax | `parsing` | ~13k | `token` (adapter over `kcl-syntax`'s lexer), `parser` (winnow, 8.8k lines including tests), `ast` (types, `NodePath`, digest for caching) |
| | `walk` | ~1.4k | AST visitor and traversal |
| | `unparser`, `fmt` | ~1.6k | Recast (formatter) and number formatting |
| Analysis | `lint` | ~1.5k | Lint rules and checks, with fixes |
| Runtime | `execution` | ~32k | Interpreter: `ExecutorContext`, `ExecState`, `cache`, `import`/`import_graph`, `modules`, `exec_ast` (statement and module execution), `machine` (CEK evaluator), `fn_call`, `memory` (arena), `types`, `kcl_value`, `artifact` (artifact graph), `sketch_solve` (ezpz), `geometry`, `gdt_transforms` |
| | `modules` | ~340 | Module ids and paths. Embeds the KCL stdlib sources with `include_str!` (`modules.rs:89-108`) |
| | `named_views` | ~1.2k | Camera and named-view values and their resolution |
| Library | `std` (Rust) | ~27k | 39 modules of builtins (sketch, extrude, constraints, gdt, csg, patterns, ...) |
| | `rust/kcl-lib/std/*.kcl` | 21 files | The KCL-visible stdlib surface (see section 3.4) |
| Engine I/O | `engine` | ~3.0k | `EngineManager` (batching, async commands, default planes, scene reset) over an `EngineTransport` trait with three implementations: native WebSocket, wasm (JS bridge) and mock |
| Editor services | `frontend` | ~15k | `FrontendState`, which implements `SketchApi` (14 operations). It edits the AST, recasts, mock-executes in sketch mode and returns `SourceDelta` + `SceneGraphDelta`. Includes `trim` (6.7k lines) |
| | `project` | ~250 | `ProjectManager`, which implements `LifecycleApi` (open, add, update or switch files). Marked `#![allow(dead_code)]` |
| Tooling | `docs` | ~2.0k | Stdlib documentation generator |
| | `tooling` | ~700 | Sketch PNG visualizer, image comparison (`#[doc(hidden)] pub`) |
| | `test_server` | ~500 | Execute-and-render helpers (native only) |
| Façades in `lib.rs` | `exec`, `front`, `engine_connection`, `std_utils`, `pretty`, `lsp_support`, `wasm_engine` | — | Re-export modules that form the crate's public API. `lsp_support` is `#[doc(hidden)]` and exists for `kcl-language-server` |

Largest files: `frontend.rs` 16,459 lines, `execution/mod.rs` 11,025, `parsing/parser.rs` 8,769, `execution/exec_ast.rs` 7,532, `frontend/trim.rs` 6,743, `parsing/ast/types/mod.rs` 6,450, `std/constraints.rs` 5,742.

### 3.2 Module dependencies: one cycle of 12 modules

**How the graph was built.** rust-analyzer 1.100.1 indexed the workspace twice, once for the host and once for `wasm32-unknown-unknown`, with `cfg.setTest = false`. Each index is SCIP, which records every name in the code with the definition it resolves to. That includes paths inside function bodies, method calls resolved by type inference, macro uses, and items reached through `pub use` re-exports.

- Each reference is attributed to the module that defines the target item. A re-export therefore creates no edge to the module that re-exports it.
- Occurrences inside inline `#[cfg(test)]` items are dropped by source position. rust-analyzer still resolves names in inactive inline code, so this filter is needed.
- Self-check: after filtering, references to `kcl-lib`'s dev-only crates (insta, tempfile, pretty_assertions and the rest) number 0.

The result: 28 library modules, 81 directed edges. Tools: `tools/scip_module_graph.py`. Raw output: `verify/05-kcl-lib-module-graph.txt`, `verify/kcl-lib-module-edges.tsv`.

12 of the 28 modules form one strongly connected component:

`engine, errors, execution, frontend, lint, modules, named_views, parsing, std, tooling, unparser, walk`

Outside any cycle: `collections, docs, fmt, fs, id, import_format, log, lsp_types, project, runtime_flags, settings, test_server, thread, unit_conversion, util, wasm`.

Edges that close the cycle, with reference counts and the first locations:

| Edge | Refs | Where | What crosses |
|---|---|---|---|
| `parsing → execution` | 128 | `parsing/ast/digest.rs:266`, `parsing/mod.rs:8`, `parsing/ast/types/path.rs:9` | `ArrayLen`, KCL version computation, `ProgramLookup` |
| `parsing → lint` | 11 | `parsing/ast/types/mod.rs:590-608` | `Program::lint`, `Program::lint_all` |
| `parsing → unparser` | 6 | `parsing/ast/types/mod.rs:1519-1523` | `ExprContext` |
| `errors → execution` | 31 | `errors.rs:23-32` | `KclErrorWithOutputs` carries `ExecState`, `ArtifactGraph`, operations |
| `errors → modules, frontend, tooling` | 19, 1, 1 | `errors.rs:36, 165, 262` | `ModulePath`/`ModuleSource`, `SceneGraph`, sketch PNG error |
| `engine → execution, settings` | 118, 4 | `engine/engine_manager.rs:27-43` | `DefaultPlanes`, `IdGenerator`, `PlaneInfo`, backface colour defaults |
| `execution → frontend` | 4 | `execution/mod.rs:109-110, 536` | `PointExt`, `SegmentExt` |
| `execution → tooling` | 17 | `execution/mod.rs:654-673` | `ExecOutcome::render_sketch_png` |
| `lint → engine, frontend` | 3, 6 | `lint/checks/offset_plane.rs:5`, `lint/checks/chained_profiles.rs:7-8` | Default plane info, name allocation |
| `tooling → std, frontend` | 2, 7 | `tooling/sketch_visualizer/{types,sampling,extract}.rs` | Solver tolerance, spline sampling, scene object accessors |
| `named_views ↔ std` | 8, 24 | `named_views/values.rs:16`, `std/args.rs:1487` | View values are std-layer types, and std argument coercion produces them |
| `modules → execution` | 14 | `modules.rs:13-17` | `EnvironmentRef`, `ModuleArtifactState`, `PreImportedGeometry` |

Comparison with the earlier text scan of `crate::<module>` paths (`verify/06-text-scan-vs-compiler.txt`):

- **Text-scan edges that resolution does not confirm (14).** All of them go through re-exports of items defined in other crates. Examples: `crate::errors::KclError` re-exports `kcl_error`; `crate::execution::types::NumericType` and `TypedPath` re-export `kcl_api`. Because of these edges, the text scan wrongly put `fmt`, `fs`, `lsp_types` and `util` in the cycle.
- **Edges only resolution finds (9).** They come from macro uses (`log!`) and glob re-exports. For example, `execution` re-exports `named_views::values::*`, so `std → named_views` is a real dependency that no `crate::named_views` path shows.

### 3.3 Runtime pipeline

```
source text
  │ kcl-syntax::lexer::lex ─► parsing::token::adapter ─► parsing::parser (winnow)
  ▼
AST  Node<Program>  (+ digest)                              [parsing, walk]
  │ ExecutorContext::run_with_caching   (execution/mod.rs:1870)
  │   cache plan: NoAction | CheckImportsOnly | ReExecute   [execution::cache]
  │   import universe; imported modules pre-executed in parallel on cloned state
  │   root module: exec_module_body ─► machine::run_block   [exec_ast, machine]
  │       builtin call ─► std::std_fn(path, name) ─► Rust stdlib fn
  │                         └─► ModelingCmd ─► EngineManager (batch)
  │                                              └─► EngineTransport: ws | wasm | mock
  │   build_artifact_graph from commands + responses        (execution/state.rs:1505)
  ▼
ExecOutcome { variables, operations, artifact_graph, named_views, scene_objects,
              issues, filenames, default_planes, engine_scene_generation, ... }
```

State lives in two places:

- `ExecutorContext` is a cloneable handle. It holds the engine (`Arc<EngineManager>`), the `Cache`, the file system, the settings and the `ContextType` (Live, Mock or MockCustomForwarded).
- `ExecState` holds `GlobalState` (module maps, issues, artifacts, named views, sketch-mode flags) and `ModuleState`.

Execution modes are described in `rust/kcl-lib/kcl_execution_modes.md`:

- engine execution;
- mock execution (no engine; answers are undefined);
- sketch-mode execution (the full AST is executed up to the marked sketch block, and contacting the engine is an error).

Sketch editing flow, used by the app through wasm:

```
TS ─► kcl-wasm-lib Context::{new_sketch, add_segment, add_constraint, execute_trim, ...}
   ─► FrontendState (SketchApi): mutate AST ─► recast ─► mock execute (sketch mode, ezpz solve)
   ◄─ (SourceDelta, SceneGraphDelta)
```

### 3.4 Standard library

The stdlib has two halves, joined by strings:

- **KCL declarations**: `rust/kcl-lib/std/*.kcl`, 21 files, embedded with `include_str!`. Functions declare their implementation with an annotation. Counts: `@(impl = std_rust)` 166, `std_rust_constraint` 17, `primitive` 9, `std_rust_constrainable` 6.
- **Rust implementations**: dispatched by a `match (module, fn_name)` with 189 arms in `std::std_fn` (`std/mod.rs:227`), and by `std::std_ty` for primitive types (`std/mod.rs:939`). An unmatched pair returns an internal error at run time.

[Inference] Nothing at compile time checks that every `impl = std_rust` declaration has a Rust arm, or that every arm has a declaration. The generated-docs and example tests cover this indirectly.

### 3.5 Native and wasm, features

- 62 `cfg(target_arch = "wasm32")` / `cfg(not(...))` sites in `kcl-lib`. Each of these has a native and a wasm implementation:
  - `thread/` (tokio or JS promises);
  - `fs/` (local or wasm);
  - engine transports;
  - `engine/async_tasks`.
- Features: `default = [cli, engine, artifact-graph]`; `pyo3`; `disable-println`; `lsp-test-util`; `dhat-heap`; `benchmark-execution`; `snapshot-engine-responses`; `e2e-fault-injection`.
  - `artifact-graph` is documented in `Cargo.toml` as a legacy no-op, and no code reads it. `kcl-wasm-lib` and `scripts/generate-bindings.sh` still pass it.
  - `engine` gates only `engine::engine_manager`, but `ExecutorContext` uses `EngineManager` unconditionally, so `kcl-lib` does not build without `engine` (section 2.2). `cli` is optional in practice: the library builds without it.

## 4. Public surfaces and generated artifacts

| Surface | Defined by | Snapshot / check |
|---|---|---|
| `kcl-lib` Rust API | `lib.rs` re-exports and façade modules; `lsp_support` and `tooling` are `#[doc(hidden)] pub` | `cli-compatibility` workflow (CLI's usage only) |
| TypeScript types | ts-rs `#[ts(export)]` in 37 files across `kcl-lib` and `kcl-api` (for example `FrontendApi.ts`) | `rust/kcl-lib/expected-bindings/ts-rs`; `npm run bindings:verify` / `bindings:check` |
| wasm functions | `#[wasm_bindgen]` in `kcl-wasm-lib` | none in Rust; [Inference] the TypeScript build type-checks against the generated package |
| Python API | PyO3 in `kcl-python-bindings`; stub types from `kcl-api`/`kcl-lib` with the `pyo3` feature | `kcl.pyi` regenerated by `stub_gen`; `update-python-stubs.yml` |
| Stdlib docs | `docs` module, `docs/kcl-std/` (generated by tests) | `just verify docs::gen_std_tests::test_generate_stdlib` |
| Engine protocol | `kittycad-modeling-cmds` (external) | none local |

### 4.1 What each consumer actually uses of `kcl-lib`

The table counts references from each consumer's production code to `kcl-lib` items, grouped by the module that defines them. It uses the same SCIP indexes and the same `#[cfg(test)]` filter (`tools/consumer_usage.py`; raw output in `verify/07-kcl-lib-consumers.txt`). `<root>` is `lib.rs`, which defines `Program`.

| Consumer | `kcl-lib` modules used (reference count) |
|---|---|
| `kcl-wasm-lib` | frontend 208, execution 50, `<root>` 41, errors 38, std 21, engine 12, project 12, fmt 9, settings 9, fs 7, runtime_flags 3, named_views 1 |
| `kcl-language-server` | parsing 203, docs 40, `<root>` 32, execution 26, fs 24, lsp_types 20, walk 17, errors 4, lint 2, unparser 2 |
| `kcl-python-bindings` | execution 123, `<root>` 23, errors 23, unit_conversion 19, engine 15, lint 11, parsing 1, unparser 1 |
| `kcl-test-server` | execution 12, test_server 5, `<root>` 4 |

Each consumer uses a different slice. The language server works mostly on syntax (parsing, walk, docs). The browser module works mostly on the sketch editing API (frontend). Python works mostly on execution.

## 5. Tests

- Simulation tests: 496 directories in `rust/kcl-lib/tests/`, driven by `simulation_tests.rs`, with insta snapshots. Created and updated through `just new-sim-test`, `just verify` and `just overwrite-sim-test`. Most need `ZOO_API_TOKEN`.
- Integration test `executor` (`e2e/executor/`: cache and cache-contract), requires `engine`.
- Inline unit tests: about 75k lines in `kcl-lib`.
- LSP tests: 4,706 lines.
- Python tests: `kcl-python-bindings/tests`.
- Benches: 7 criterion/dhat benches in `kcl-lib`, one in the LSP crate. There is also a `fuzz/` crate.

## 6. What is checked today, and what is not

Checked in CI:
- `cargo check`, `clippy` (workspace lint list; `unsafe_code = "deny"`), `fmt` (nightly) and tests;
- unused native dependencies: `just lint` (`.github/workflows/cargo-clippy.yml:63`) sets `CARGO_BUILD_WARNINGS=deny`, which turns cargo's warn-by-default `unused_dependencies` lint into an error. A two-crate scratch workspace with cargo 1.100.1 confirmed this. On wasm32 `just lint` covers only `kcl-wasm-lib`, which is why `gloo-utils` in `kcl-lib` (2.2) is not caught;
- TypeScript binding snapshots;
- Python stubs;
- stdlib docs;
- `KittyCAD/cli` compatibility;
- wasm build.

Not checked by anything:
- Which crate may depend on which. The graph in 2.1 holds today only because nobody has added an edge.
- Module dependencies inside `kcl-lib` (section 3.2).
- That the KCL stdlib declarations and the `std_fn` arms correspond one to one.
- That this kind of documentation matches the code (section 7).

## 7. Places where the documentation and the code disagree

- `rust/AGENTS.md` ("Standard library contributions") points at `rust/kcl-lib/kcl/std` and `rust/kcl-lib/kcl/src/std`. Neither exists; the real directories are `rust/kcl-lib/std` and `rust/kcl-lib/src/std`.
- `rust/AGENTS.md` ("Project overview") lists 3 of the 17 crates.
- `rust/kcl-lib/README.md:7` links `contributing.md`, but the file is named `CONTRIBUTING.md`, so the link fails on case-sensitive file systems.
- The workspace `kittycad-point` crate is not used by any workspace crate (section 2).
- `kcl-lib` declares `gloo-utils` as a wasm32 dependency that it does not use (section 2.2).
- The `artifact-graph` feature has no effect but is still enabled by callers (section 3.5).

## 8. Facts in this document a tool could check

These are candidates for a future check, not a proposal:

- The crate table: generate it from, or validate it against, `cargo metadata` (members, kind, publish flag, workspace edges).
- The crate graph in 2.1: an allowed-edge list checked against `cargo metadata`.
- The module dependency set in 3.2: an allowed-edge list, with a list of existing violations that may only shrink. Section 3.2 shows that a text scan of `crate::` paths gets about a fifth of the edges wrong because of re-exports and macros. The check has to rest on name resolution: a rust-analyzer SCIP index, as here, or a rustc-based tool.
- Unused dependencies: cargo's `unused_dependencies` lint already fails CI for native builds (section 6). A wasm32 `cargo check` of `kcl-lib` with `--lib --bins` would catch the wasm-only case in 2.2, but `kcl-lib-bin` must first be excluded or made to build on wasm32.
- Stdlib parity in 3.4: the `impl = std_rust*` declarations against the `std_fn` arms.
- The paths named in documentation exist (catches the drift in section 7).
