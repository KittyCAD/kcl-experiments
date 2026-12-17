# KCL Rust workspace: target architecture (rings)

Status: draft proposal for the team. It describes the end state only; the path from today's code is a separate document.

Companion: `kcl-rust-architecture-current.md` (the code as it is, at `main` `f0f0e325fa`). References to "today" below point into that document's sections.

---

## 1. The idea

KCL is a programming language, so the code that implements it is organised the way a language implementation is: as concentric rings around a small core.

- **Ring 0 is the language and only the language.** It holds syntax, values, types and units, the evaluator, modules, a prelude written mostly in KCL, and a short, fixed list of extension points. It knows nothing about CAD, the modeling engine, editors, browsers or Python.
- **Each ring adds one kind of capability** on top of the rings inside it, and only through those extension points. Inner rings never name anything from outer rings.
- **The core grows only when it must.** This is the discipline of a small Scheme. Scheme keeps a handful of core forms and builds everything else with macros and libraries; a new core form is added only when a feature cannot be expressed with what exists. KCL already has its version of the macro mechanism. Since KCL 4, a block is an opaque value, and a consumer written in Rust decides how to evaluate it (ADRs 0001–0003 in `rust/dev-docs/adr/`). `sketch` became an ordinary function that consumes a block. This design makes that the rule for every domain feature, not the exception.
- **The compiler enforces the rings.** Each ring is one or more crates. Cargo refuses dependency cycles between crates, so the direction of dependencies is checked by the build itself. A small check over `cargo metadata` adds what Cargo cannot know: which ring each crate belongs to, and which external crates each ring may use.

```
┌─ Ring 4  Bindings and products ──────────────────────────────────────────────────┐
│  kcl-wasm-lib · kcl-python-bindings · LSP binary · CLIs · test server            │
│ ┌─ Ring 3  Language tools ─────────────────────────────────────────────────────┐ │
│ │  lint · docs generator · sketch editing (frontend) · LSP library · visualizer │ │
│ │ ┌─ Ring 2  Hosting ─────────────────────────────────────────────────────────┐ │ │
│ │ │  engine transports · file systems and module loading · execution cache ·   │ │ │
│ │ │  project settings · ExecutorContext (the `kcl-lib` façade)                 │ │ │
│ │ │ ┌─ Ring 1  Modeling domain ─────────────────────────────────────────────┐ │ │ │
│ │ │ │  geometry values · CAD stdlib · sketch solving · artifact graph and    │ │ │ │
│ │ │ │  operations · named views · GD&T · drawing   (+ contract: kcl-api)     │ │ │ │
│ │ │ │ ┌─ Ring 0  The language ───────────────────────────────────────────┐  │ │ │ │
│ │ │ │ │  reader and printer · values · types and units · evaluator ·     │  │ │ │ │
│ │ │ │ │  modules · KCL prelude · extension points                        │  │ │ │ │
│ │ │ │ └──────────────────────────────────────────────────────────────────┘  │ │ │ │
│ │ │ └───────────────────────────────────────────────────────────────────────┘ │ │ │
│ │ └───────────────────────────────────────────────────────────────────────────┘ │ │
│ └───────────────────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────────────────┘
          dependencies point inward only; extension happens at ring 0's seams
```

## 2. The rings

| Ring | Adds | Crates (end state) | May depend on |
|---|---|---|---|
| 0 Language | KCL itself: reader and printer, values, types and units, evaluator, modules, version semantics, pure prelude, extension points | `kcl-error`, `kcl-syntax`, `kcl-core` | nothing in the workspace except earlier ring-0 crates, in that order |
| 1 Modeling domain | Meaning for CAD: geometry values, the CAD standard library, the sketch block consumer and solver, the modeling engine as an interface, artifact graph and operations | `kcl-api` (contract), `kcl-model`, `kcl-sketch` | ring 0; `kittycad-modeling-cmds` (the engine's instruction set); `ezpz` |
| 2 Hosting | Running KCL somewhere: engine transports, sessions and batching, file systems and module loading, incremental re-execution, settings | `kcl-engine-codec`, `kcl-engine`, `kcl-lib` (façade) | rings 0–1; `tokio`, `reqwest`, `tungstenite`, `wasm-bindgen` and other platform crates |
| 3 Language tools | Working on KCL code: lint, docs, the sketch editing API, LSP, visualizer | `kcl-lint`, `kcl-docs`, `kcl-frontend`, `kcl-language-server` (lib) | rings 0–2; `lsp-types`, `tower-lsp` |
| 4 Bindings and products | Front doors for other languages and processes | `kcl-wasm-lib`, `kcl-python-bindings`, CLI binaries, `kcl-test-server` | rings 0–3; `pyo3`, `wasm-bindgen` |

Two further classes sit outside the rings:

- **Test support**: `kcl-derive-docs`, `kcl-directory-test-macro`, `glb-render` and the simulation-test harness. These may be used only as dev-dependencies.
- **Release tooling**: `kcl-bumper`, `kcl-language-server-release`, `cli-compatibility` and `kcl-grammar`, which is a reference recognizer for the grammar. These are exempt from the ring rules.

**Contract crates.** Some data has to cross repository and language boundaries: `kcl-api` reaches TypeScript through ts-rs, Python through pyo3, and the engine protocol through `exec-kcl`. A contract crate holds plain data for one ring's outputs. It depends only on the contracts of inner rings, never on any ring's implementation. Serialization frameworks (ts-rs, pyo3 derives) attach only to contract crates, behind features, and to ring 4.

- `kcl-api` is ring 1's contract: artifact graph, operations, scene objects, value views.
- Ring 0's contract is small: source ranges, module ids, diagnostics, node paths, units and numeric types.

This keeps the cross-repository loop with `kittycad-modeling-cmds` harmless. The protocol depends on ring 1's contract, ring 1's implementation depends on the protocol, and nothing points back.

## 3. Ring 0: the language

### 3.1 What it contains

- **Reader and printer** (`kcl-syntax`): lexer (exists today), AST, parser, node paths, the AST digest used for caching, a visitor, and the canonical printer (recast).
  - The printer belongs here, as `write` belongs to a Scheme core. Every outer ring that edits code needs it, and it depends on nothing but the AST.
- **Diagnostics** (`kcl-error`): source ranges, module ids, `CompilationIssue`, and the core error kinds.
- **Semantics** (`kcl-core`):
  - the core value model;
  - types, ascription and coercion;
  - numbers with units, and unit conversion;
  - environments and memory;
  - the evaluator (the CEK machine);
  - functions and labelled arguments;
  - modules and imports, against an abstract module loader;
  - `kclVersion` semantics;
  - generic annotations;
  - the extension points of section 3.3.
- **The KCL prelude**: the parts of the standard library that are about the language rather than CAD, written in KCL wherever possible. Today that is `prelude`, `math`, `array`, `string`, `units`, `types`, `vector`, `turns` and `runtime`. `turns`, `vector` and `units` already declare no Rust implementations. The Rust primitives behind the rest (arithmetic, strings, arrays, assertions) live in `kcl-core`.

### 3.2 What it must not contain

- Any CAD concept: planes, faces, edges, sketches, solids, tags' geometric meaning, GD&T, views, sheets.
- The engine: `kittycad-modeling-cmds`, `kittycad`, engine ids, batching, default planes.
- Platforms: `tokio`, sockets, `wasm-bindgen`, `js-sys`, any `cfg(target_arch)`.
- Editors and bindings: `lsp-types`, `tower-lsp`, `ts-rs`, `pyo3`.
- Execution modes. "Mock", "live" and "sketch mode" are not core concepts; they are different sets of capabilities supplied by an outer ring (section 3.3).

### 3.3 The extension points: the whole interface between ring 0 and the rest

Outer rings add behaviour only through these seven points. The list is part of the core's inventory (section 6). Adding to it is a core change.

| # | Extension point | What an outer ring supplies | Scheme analogue | Replaces today |
|---|---|---|---|---|
| E1 | **Primitives** | Native functions bound to KCL declarations `@(impl = ...)` by qualified name, through a registry each ring fills | foreign function interface | the 189-arm `match (module, name)` in `std::std_fn`, which fails only at run time |
| E2 | **Host value kinds** | Opaque value kinds with a KCL type name, subtyping and coercion rules, display, and a view for the contract. The core stores, passes and type-checks them; it never looks inside | records and foreign objects | the 14 CAD variants of `KclValue` (of 29) and 18 of `PrimitiveType` (of 27) |
| E3 | **Block consumers** | Functions that receive a block value and evaluate it zero or more times. They provide extra bindings, an opened module, and handlers for context-only forms such as `var` | the macro mechanism; closest to fexprs | sketch logic inside the evaluator (`prepare_sketch_surface`, `finalize_sketch_block` in `exec_ast.rs`) |
| E4 | **Capabilities** | The effects a primitive may perform, supplied per execution: modeling engine, module loading, diagnostics sink. A capability that is absent is an error, not a made-up answer | the host environment | `ContextType` (Live, Mock, MockCustomForwarded), `MockConfig`, sketch-mode flags in core state |
| E5 | **Execution events** | Observers of evaluation: call entry and exit with node paths, bindings, annotations | evaluator hooks and tracing | artifact graph and operations built inside `ExecState` |
| E6 | **Annotations** | Meaning for `@name(...)` attributes. The core parses them generically and interprets only the language's own (`@settings` for units and version, `@no_std`) | declarations read by libraries | interpretation spread across the evaluator |
| E7 | **Execution-state slots** | Typed per-execution state owned by one ring: consumed-geometry tracking, constraint state, artifact state | parameterize, and dynamic state owned by a library | CAD fields of `ExecState` |

**Host values: dynamic, not generic.** Host values are `Arc<dyn HostValue>` with typed downcasts at the primitive boundary, behind the typed views that exist today (`KclValueView`). The core stays non-generic and simple. KCL values are immutable, so `Arc` cloning is cheap. Type checks use the registered kind, not a downcast.

The alternative is to make the core generic over a host-value type `H`, which keeps exhaustive matching in ring 1. I recommend against it: every core API would carry `H`, for one instantiation in practice. [Inference] The cost of dynamic dispatch is negligible next to engine round trips.

### 3.4 Kernel forms and derived forms

Ring 0 evaluates a small **kernel** of forms. Everything else in the surface syntax is a **derived form**, rewritten into kernel forms in one lowering step that keeps node paths. Candidates for derived forms include:

- pipelines (`|>`, `%`);
- ranges;
- operator syntax, as calls to prelude functions;
- version-gated evaluation orders.

The kernel is then the core's only evaluation surface, in the way Scheme's macro expander leaves only core forms for the evaluator.

Version differences belong in the lowering where possible. For example, the KCL 3.0 order of evaluating member access becomes a choice of rewrite, not a branch in the machine.

The surface AST stays lossless for tools. The lowering exists only between the AST and the evaluator.

[Inference] This step is optional for the first version of the rings. It is listed because it is what keeps the core small as syntax grows.

## 4. Ring 1: the modeling domain

- **`kcl-model`**:
  - the geometry host kinds (Plane, Face, Edge, Segment, Sketch, Solid, Helix, ImportedGeometry, GD&T annotation, CameraView, NamedView, Sheet), registered through E2;
  - the CAD standard library: its KCL declarations (`sketch`, `solid`, `sweep`, `hole`, `gear`, `gdt`, `appearance`, `transform`, `view`, `drawing`, `assembly`) and their primitives (E1);
  - the modeling engine as a trait, `ModelingEngine`: send, batch, await response;
  - engine object ids, default planes, consumed-geometry rules (E7);
  - the artifact graph and the operation log, built from execution events (E5) and the command and response log.
- **`kcl-sketch`**: the `sketch` block consumer (E3), sketch variables and constraints, the ezpz solver and freedom analysis. It is the first block consumer, and the model for future domain languages (assembly, CAM, drawing). Each of those becomes a ring-1 library with no change to ring 0.
- **`kcl-api`**: ring 1's contract (section 2).

Ring 1 never opens a socket. It reaches the engine only through the `ModelingEngine` capability, so it compiles unchanged for every platform.

## 5. Rings 2 to 4

- **Ring 2: hosting.**
  - `kcl-engine` implements `ModelingEngine` over the native WebSocket, the browser bridge, and two engine-less variants. The first answers nothing and is today's mock. The second refuses any call and is today's sketch mode.
  - Ring 2 also holds the file systems and the module loader, the execution cache (it uses ring 0's AST digest), remote execution, project settings and runtime flags.
  - `kcl-lib` stays the name of the ring-2 façade, `ExecutorContext` and `ExecOutcome`. It assembles ring 0 and ring 1 outputs into one result. `KittyCAD/cli` and other users of the published crate keep their dependency.
- **Ring 3: language tools.** These work on KCL code and may run it through ring 2. They are:
  - the linter;
  - the stdlib docs generator;
  - the sketch editing API (`FrontendState`, trim, AST edits);
  - the LSP library and its type conversions;
  - the sketch visualizer.
- **Ring 4: bindings and products.** These translate and do nothing else. The wasm module, the Python package, the LSP binary, the CLIs and the test server each depend on the public APIs of inner rings. There are no `#[doc(hidden)] pub` back doors like today's `lsp_support`.

## 6. Rules and what enforces each

| Rule | What it means | Enforced by |
|---|---|---|
| R1 Inward only | A crate depends only on crates of its own ring or inner rings. Edges inside a ring follow a declared order | Cargo (no cycles between crates), plus a ring check over `cargo metadata`. Each crate declares `[package.metadata.kcl] ring = N` in its `Cargo.toml` |
| R2 Ring-specific external crates | Each ring has an allow-list of external crates, checked transitively. Ring 0 gets no engine, platform, editor or binding crates; ring 1 no transports | The ring check, over the resolved dependency graph |
| R3 Platform-neutral core | Rings 0 and 1 contain no `cfg(target_arch)` and build for native and wasm32 | The ring check (text), plus `cargo check --target wasm32-unknown-unknown` of rings 0–1 |
| R4 Serialization at the edges | ts-rs and pyo3 derives appear only in contract crates and ring 4 | The ring check (R2's allow-lists) |
| R5 Extension, not modification | Outer rings add behaviour only through E1–E7. Changing the core inventory needs an ADR in `rust/dev-docs/adr/`. The inventory is: kernel forms, core value variants, core type constructors, extension points, Rust primitives of the prelude | Exhaustive `match` functions in `kcl-core` over each inventory enum, listing every variant: adding one fails to compile until the inventory and this document are updated. Plus review |
| R6 Stdlib parity | Every `@(impl = ...)` declaration has exactly one registered primitive, and every primitive has a declaration | A test that loads all registries and all std modules (replaces today's run-time "No implementation found") |
| R7 No unused dependencies | Every declared dependency is used | Cargo's `unused_dependencies` lint. CI already makes it an error for native builds, because `just lint` sets `CARGO_BUILD_WARNINGS=deny`; it is extended to the wasm32 build of every wasm crate |
| R8 The architecture document is checked | The ring table in this document is generated from, or compared against, the crate metadata. Paths named in docs exist | The ring check |

Because each ring is a crate set, R1 needs no name-resolution tooling: the compiler and `cargo metadata` are enough. Name resolution (the SCIP tooling used for the current-state document) is needed only while a ring still shares a crate with another, that is, during the migration.

## 7. One program through the rings

```kcl
profile = sketch(on = XY) {
  a = line(start = [var 0mm, var 0mm], end = [var 10mm, var 0mm])
  ...
}
part = extrude(profile, length = 5mm)
```

1. **Ring 0** reads the program, lowers the derived forms, and evaluates `sketch(on = XY) { ... }`. The trailing block becomes a block value (ADR 0003). `sketch` resolves to a primitive registered by `kcl-sketch` (E1).
2. **Ring 1, `kcl-sketch`**, as block consumer (E3), evaluates the block through ring 0. It opens the solver module, handles each `var`, collects the constraints, solves them with ezpz, and returns a `Sketch` host value (E2).
3. **Ring 1, `kcl-model`**: `extrude` builds modeling commands and sends them through the `ModelingEngine` capability (E4). From execution events (E5) it records the operation and the artifacts.
4. **Ring 2** supplies the capability: the WebSocket transport natively, the browser bridge in wasm. It then assembles `ExecOutcome` from ring 0's variables and issues and ring 1's artifact graph and operations.
5. **Ring 3**: in sketch editing, `kcl-frontend` re-runs the same program with ring 2's engine-refusing capability and maps the outcome to the scene graph.
6. **Ring 4**: `kcl-wasm-lib` hands the result to TypeScript as `kcl-api` contract types.

Nothing in steps 1–3 depends on where the engine is or who is asking.

## 8. Where today's code goes

The table covers today's top-level `kcl-lib` modules (current-state document, section 3.1) and the other crates.

| Today | Destination |
|---|---|
| `parsing` (token, parser, ast, digest), `walk`, `unparser`, `fmt` | Ring 0 `kcl-syntax`. `Program::lint` leaves the AST for `kcl-lint` |
| `errors` (core kinds) | Ring 0 `kcl-error`. The engine kinds (`Engine`, `EngineHangup`, `EngineInternal`) become a ring-1 error carried through a generic host-error kind. `KclErrorWithOutputs` becomes a ring-2 result type |
| `execution`: machine, exec_ast (non-sketch), fn_call, memory, types, kcl_value (core variants), annotations, import, import_graph, `modules`, state (core part); `unit_conversion`, `id`, `collections`, `util`, `log` | Ring 0 `kcl-core` |
| `std`: math, string, array, assert, fail, runtime; `std/{prelude,math,array,string,units,types,vector,turns,runtime}.kcl` | Ring 0 prelude |
| `execution`: artifact, cad_op, geometry, gdt_transforms, modeling, kcl_value_view, id_generator; `std` CAD modules; `named_views`; `import_format`; `engine` default planes and the batching interface | Ring 1 `kcl-model` |
| `execution`: sketch_solve, solver_arc; `std`: sketch, constraints, solver, region consumption | Ring 1 `kcl-sketch` |
| `kcl-api` (ring-1 data); its units, numeric types and node path | Ring 1 contract; the ring-0 parts move down and are re-exported for compatibility |
| `engine` transports and sessions, `kcl-engine-codec`; `fs`, `thread`, `wasm`; `execution`: cache, remote, `ExecutorContext`; `settings`, `runtime_flags` | Ring 2 |
| `lint`, `docs`, `frontend`, `project`, `lsp_types`, `tooling`; `kcl-language-server` (lib) | Ring 3 |
| `kcl-wasm-lib`, `kcl-python-bindings`, `kcl-test-server`, `src/main.rs`, `src/bin/kcl-parse.rs`, `test_server` | Ring 4 |
| `kcl-derive-docs`, `kcl-directory-test-macro`, `glb-render`, `simulation_tests` | Test support |
| `kcl-bumper`, `kcl-language-server-release`, `cli-compatibility`, `kcl-grammar` | Release tooling / exempt |
| `kittycad-point` (workspace copy, unused) | Remove, or make it the published source of the crates.io copy |

Today's cycle of 12 modules (current-state document, 3.2) is broken by the moves above. Each back-edge in that table becomes either a move to the right ring or a use of an extension point:

- `parsing → lint, unparser`: lint moves out; the printer moves in.
- `parsing → execution`: version detection becomes syntax.
- `errors → execution, frontend, tooling`: the outputs leave the error type.
- `engine → execution`: default planes move to ring 1.
- `execution → frontend, tooling`: sketch rendering and scene accessors move to rings 1 and 3.
- `lint → engine, frontend`: lint uses ring 1 and ring 0 APIs.
- `named_views ↔ std`: both become ring 1.

## 9. Open questions for the team

1. **Ring boundaries.** Is the printer core (proposed: yes)? Are units core (proposed: yes, because dimensional numbers are KCL semantics)? Do tags stay core as names, with their geometric meaning in ring 1 (proposed: yes)?
2. **Host values.** Dynamic (`Arc<dyn HostValue>`, proposed) or generic over the host type?
3. **Kernel lowering** (section 3.4). Adopt in the first version, or after the rings exist?
4. **The engine protocol's `exec-kcl` payload.** Keep it in `kittycad-modeling-cmds`, depending on `kcl-api`? Or move the remote-execution result type into this repository, so that the protocol carries opaque bytes and the loop between repositories disappears?
5. **Naming.** Ring 0's contract (spans, diagnostics, node paths, units) can grow inside `kcl-error`, or become a new crate. `kcl-error` is already a dependency of `kittycad-modeling-cmds`, which argues for growing it.
