# A proposed architecture for KCL

**Make `kcl-lib` the public interface to a collection of independently understandable subsystems, with the interpreter at its center.**

The organizing principle should be information hiding. Each crate should own a substantial piece of complexity that other developers can safely ignore when working elsewhere in the system.

KCL has an interesting architectural challenge. It is simultaneously a programming language, a CAD modeling system, and an interactive editing environment. A good architecture needs to accommodate all three.

## 1. Where things stand today

The current `kcl-lib/src` contains approximately **177,000 lines of Rust** across 169 files, including tests.

| Area | Lines | Responsibilities |
|---|---:|---|
| `execution/` | 53,188 | Interpreter, memory, types, caching, geometry, artifacts, solving |
| `std/` | 36,500 | Native standard library implementations |
| `frontend` | 28,215 | Interactive sketch editing and AST manipulation |
| `parsing/` | 19,824 | Parser, AST, source navigation, editor functionality |
| `simulation_tests` | 11,957 | Integration tests |
| `unparser.rs` | 4,519 | Formatting and code generation |
| `named_views/` | 3,875 | Camera and visibility resolution |
| `docs/` | 3,781 | Standard library documentation |
| `engine/` | 3,159 | Engine communication |
| Other | 12,127 | Linting, settings, filesystem, tooling, etc. |

Size alone isn't the fundamental problem. The more significant issue is **how much knowledge crosses module boundaries**.

- The [AST implementation](rust/kcl-lib/src/parsing/ast/types/mod.rs) knows about runtime values, execution metadata, and LSP completion items.
- [ExecState](rust/kcl-lib/src/execution/state.rs) manages environments, module loading, consumed geometry, solver state, scene objects, diagnostics, and artifacts.
- 37 of the 39 Rust files in `std/` reference `ExecState`.
- [Sketch editing](rust/kcl-lib/src/frontend.rs) directly reads and writes cached interpreter memory.
- The [language server](rust/kcl-language-server/src/lib.rs) accesses compiler internals through a collection of hidden re-exports.

Splitting these directories directly into crates would produce circular dependencies and force a great deal of implementation detail into public interfaces.

The opportunity is to redesign the interfaces first.

## 2. The proposed architecture

Six new crates, alongside the existing crates, would provide a reasonable target.

Arrows indicate dependencies. Existing shared data crates are omitted from the diagram for clarity.

```mermaid
flowchart TD
    WASM[kcl-wasm-lib]
    PY[kcl-python-bindings]
    CLI[CLI and other consumers]
    LSP[kcl-language-server]

    LIB[kcl-lib]
    EDIT[kcl-edit]
    RUNTIME[kcl-runtime]
    PROGRAM[kcl-program]
    SKETCH[kcl-sketch]
    MODEL[kcl-modeling]
    ART[kcl-artifacts]
    SYNTAX[kcl-syntax]
    CODEC[kcl-engine-codec]

    WASM --> LIB
    PY --> LIB
    CLI --> LIB
    LSP --> PROGRAM
    LSP --> RUNTIME

    LIB --> EDIT
    LIB --> RUNTIME
    LIB --> PROGRAM

    EDIT --> PROGRAM
    EDIT --> RUNTIME

    RUNTIME --> PROGRAM
    RUNTIME --> SKETCH
    RUNTIME --> MODEL
    RUNTIME --> ART

    MODEL --> CODEC
    PROGRAM --> SYNTAX

    style LIB fill:#475569,color:#fff
    style RUNTIME fill:#2563eb,color:#fff
    style PROGRAM fill:#0f766e,color:#fff
    style SKETCH fill:#0f766e,color:#fff
    style MODEL fill:#0f766e,color:#fff
    style ART fill:#0f766e,color:#fff
    style EDIT fill:#0f766e,color:#fff
```

The existing `kcl-api` and `kcl-error` remain foundational crates. They already provide useful shared vocabulary without depending on the interpreter.

Each proposed crate should answer one deceptively simple question.

| Crate | Question it answers |
|---|---|
| `kcl-program` | What does this source code represent, and how can it be changed? |
| `kcl-runtime` | What happens when this program executes? |
| `kcl-sketch` | What geometry satisfies these constraints? |
| `kcl-modeling` | How is this modeling operation performed? |
| `kcl-artifacts` | How did this geometry come into existence? |
| `kcl-edit` | How does this user interaction change the program and scene? |
| `kcl-lib` | How does an application use KCL? |

## 3. What each crate would own

### `kcl-program` — The language frontend

This is the conventional compiler frontend, with additional responsibilities for source-based editing.

**Owns**

- Parsing and syntax diagnostics
- AST representation
- Formatting and code generation
- Source ranges, node paths, and navigation
- Program annotations and language-version declarations
- Syntax-based linting and transformations
- Standard library declaration and documentation inspection

Its conceptual interface might look like this.

```rust
Program::parse(source)
program.format(options)
program.node_at(position)
program.imports()
program.apply_edits(edits)
program.diagnostics()
```

A developer should be able to build a formatter, syntax checker, documentation generator, or substantial parts of the language server using this crate alone.

The existing [kcl-syntax design](rust/kcl-syntax/README.md) already anticipates a lossless concrete syntax tree inspired by rust-analyzer and Roslyn. That is a good foundation. Keep `kcl-syntax` independent of other KCL crates and build the higher-level language representation above it.

**Move execution behavior currently implemented as inherent methods on AST nodes into the interpreter.** An AST node should describe an addition expression. The interpreter should determine what addition means.

Likewise, conversion into `tower_lsp` types belongs in the language server.

### `kcl-runtime` — The interpreter

This is the heart of the system.

The existing [CEK machine](rust/kcl-lib/src/execution/machine.rs) is a strong architectural foundation worth retaining. Its explicit continuation stack is particularly valuable for WASM execution.

The runtime should own the following responsibilities.

- Evaluation and control flow
- Environments, closures, and captured blocks
- Runtime types, coercion, and KCL value semantics
- Function calls and native function dispatch
- Module execution and import ordering
- Language-version-dependent behavior
- Incremental execution and interpreter memory

The main interface should be a **stateful execution session**.

```rust
let mut session = Session::new(config);

let outcome = session.execute(&program).await?;
let value = session.evaluate_expression(&expr).await?;
let preview = session.preview_sketch(target, edits).await?;
```

The session hides cache invalidation, memory reuse, execution planning, module environments, and the coordination of engine state.

This is especially important because KCL execution has several distinct behaviors.

| Execution | Contract |
|---|---|
| Full execution | Evaluate the program and interact with the modeling engine. |
| Mock execution | Evaluate without a live engine, accepting limitations on geometry-dependent queries. |
| Sketch execution | Evaluate a selected sketch against retained state without contacting the engine. |
| Incremental execution | Reuse previous work when the program, imports, settings, and engine session permit it. |

Remote project execution should remain an alternative application-level execution path. It returns execution results without providing local interpreter memory.

The public runtime interface should expose results and queries. The CEK machine, environment arena, continuation frames, and mutable `ExecState` should remain private.

### `kcl-sketch` — Constraint-based geometry

This is one of the strongest opportunities for a genuinely deep module.

Today, sketch solving spans several files, including the following.

- [std/constraints.rs](rust/kcl-lib/src/std/constraints.rs)
- [execution/exec_ast.rs](rust/kcl-lib/src/execution/exec_ast.rs)
- [execution/sketch_solve.rs](rust/kcl-lib/src/execution/sketch_solve.rs)
- [execution/geometry.rs](rust/kcl-lib/src/execution/geometry.rs)
- [execution/state.rs](rust/kcl-lib/src/execution/state.rs)
- [std/solver.rs](rust/kcl-lib/src/std/solver.rs)

The proposed crate would accept a description of a geometric problem and return its solution.

```rust
let mut sketch = SketchProblem::new(units);

let a = sketch.point(initial_a)?;
let b = sketch.point(initial_b)?;
let line = sketch.line(a, b)?;

sketch.horizontal(line)?;
sketch.distance(a, b, length)?;

let solution = sketch.solve(options)?;
```

Behind that interface, the crate owns these details.

- Translation into `ezpz` constraints
- Unit normalization and tolerances
- Hidden solver variables
- Initial guesses and temporary drag constraints
- Constraint priorities
- Freedom and conflict analysis
- Solved segment construction

The runtime evaluates the KCL statements that create the problem. The sketch crate understands the geometry of the problem. The modeling crate creates the resulting geometry in the engine when required.

This separation would allow most solver behavior to be tested without parsing KCL, constructing an interpreter, or connecting to an engine.

It also provides a natural architecture for future block consumers such as assembly or drawing functionality, should those eventually be developed.

### `kcl-modeling` — CAD operations and engine interaction

KCL's modeling engine has much richer semantics than a conventional interpreter's output device.

Consider [extrude](rust/kcl-lib/src/std/extrude.rs). Its implementation handles argument coercion, command construction, engine queries, face identification, cloned geometry, tag relationships, and mock execution behavior.

A deeper modeling interface could expose operations like these.

```rust
model.extrude(targets, options).await?
model.fillet(edges, options).await?
model.region(sketch, selection).await?
model.face_of(body, reference).await?
```

The crate should own the following responsibilities.

- Evaluated CAD geometry and its identity
- Modeling operation implementations
- Geometry consumption and lifetime rules
- Topology and tag correspondence
- Engine commands, batching, and response handling
- Native, WASM, and mock engine transports

The interpreter supplies evaluated arguments and source attribution. The modeling implementation determines how to produce the requested result.

One particularly valuable rule would be that **native standard library functions performing modeling operations should never need to understand WebSocket response types**.

The existing [EngineTransport](rust/kcl-lib/src/engine/engine_manager/engine_transport.rs) and `kcl-engine-codec` provide useful infrastructure underneath this interface.

### `kcl-artifacts` — Geometry provenance

This deserves its own crate because explaining a CAD model is a substantial problem in its own right.

The existing [artifact graph builder](rust/kcl-lib/src/execution/artifact.rs) already contains much of the necessary implementation. It combines modeling commands, engine responses, artifacts created directly by execution, source locations, and previously cached results.

A possible interface would take an execution trace and a source index.

```rust
let graph = ArtifactGraphBuilder::new(previous_graph)
    .apply(execution_trace, source_index)?;
```

The crate hides these details.

- Correlating commands with engine responses
- Reconstructing relationships between modeling operations
- Resolving cloned and patterned geometry
- Tracking consumed artifacts
- Associating geometry with originating source
- Merging incremental execution results

The source index should supply resolved source references without exposing interpreter module environments.

Ideally, a recorded execution trace could be replayed to reproduce an artifact graph without rerunning KCL or contacting the modeling engine.

This distinction matters because the artifact graph supports selection, highlighting, debugging, and editing independently of the interpreter's internal representation.

### `kcl-edit` — Interactive program editing

The current `frontend` code is substantial enough to be a subsystem in its own right. The name `kcl-edit` also avoids ambiguity with the conventional compiler meaning of frontend.

Its interface should represent user intentions.

```rust
editor.add_segment(segment).await?
editor.move_points(movement).await?
editor.add_constraint(constraint).await?
editor.trim(stroke).await?
editor.restore(checkpoint).await?
```

Each operation can produce a source delta, scene delta, diagnostics, and checkpoint information.

This crate owns the difficult correspondence between source code and interactive geometry.

- Locating the relevant source constructs
- Generating valid KCL edits
- Preserving literal styles and units
- Coordinating sketch previews
- Committing solved variable values
- Undo and redo checkpoints

It should depend on the runtime through an opaque session interface. An editing checkpoint may contain a runtime checkpoint, but editing code should have no knowledge of environment stacks or cached module representations.

## 4. The most important architectural change

### Separate execution intent from program representation

There is a particularly good example in the current codebase that illustrates the value of this proposal.

Editing a sketch today involves five steps across the codebase.

1. [Frontend code](rust/kcl-lib/src/frontend.rs#L5177) traverses the AST and marks a sketch block as being edited.
2. The [AST representation](rust/kcl-lib/src/parsing/ast/types/mod.rs#L1936) stores `is_being_edited`.
3. The [digest implementation](rust/kcl-lib/src/parsing/ast/digest.rs#L648) incorporates that flag.
4. The [executor](rust/kcl-lib/src/execution/exec_ast.rs#L2314) searches for marked expressions to decide what to skip.
5. The [CEK machine](rust/kcl-lib/src/execution/machine.rs#L2891) checks the flag to determine when to exit.

One concept requires knowledge across five locations.

The proposed design would make the target of execution an explicit input.

```rust
enum ExecutionRequest<'a> {
    Full(&'a Program),
    Mock(&'a Program),
    SketchPreview {
        program: &'a Program,
        target: SketchTarget,
        options: PreviewOptions,
    },
}
```

The runtime would own target resolution, cached environment restoration, and early termination. The execution plan would distinguish preview requests from full execution for caching purposes.

The program representation could remain unchanged throughout.

That is what a deep module buys the project. A developer implementing another interactive editing feature wouldn't need to understand the interpreter's control flow or hashing implementation.

## 5. Where the standard library belongs

A separate `kcl-stdlib` crate is tempting, given its size. Splitting it as it stands would be premature.

The current [StdFn](rust/kcl-lib/src/std/mod.rs#L53) interface essentially gives every native function the entire mutable interpreter.

The better division is by responsibility.

| Responsibility | Owner |
|---|---|
| KCL declarations and documentation | Language-level standard library sources |
| Argument binding, coercion, callbacks | `kcl-runtime` |
| String, array, and language intrinsics | `kcl-runtime` |
| CAD operation implementations | `kcl-modeling` |
| Constraint implementations | `kcl-sketch` |
| Registration of native functions | `kcl-runtime` |

For example, the native implementation of `extrude` in the runtime could eventually become a small adapter.

```rust
async fn extrude(call: NativeCall<'_>) -> Result<Value> {
    let targets = call.targets()?;
    let options = call.extrude_options()?;

    let result = call.model.extrude(targets, options).await?;

    Ok(Value::from(result))
}
```

The deeper CAD implementation lives elsewhere.

A standalone standard library crate becomes worthwhile once the native function interface is sufficiently small and stable.

## 6. How the architecture handles KCL's special requirements

A conventional compiler pipeline is insufficient on its own. KCL needs bidirectional relationships between source, execution, and geometry.

Consider dragging a point on a sketch attached to an extruded face.

```mermaid
sequenceDiagram
    participant UI as Design Studio
    participant E as kcl-edit
    participant P as kcl-program
    participant R as kcl-runtime
    participant S as kcl-sketch
    participant M as kcl-modeling

    UI->>E: Move point
    E->>P: Apply source transformation
    P-->>E: Updated program
    E->>R: Preview selected sketch
    R->>R: Restore cached environment and face
    R->>S: Solve constraints with drag anchors
    S-->>R: Geometry, freedom and variable solutions
    R-->>E: Preview result
    E->>P: Commit solved values when appropriate
    E-->>UI: Source and scene changes

    Note over E,M: No engine contact during preview

    UI->>R: Execute committed program
    R->>M: Perform modeling operations
    M-->>R: Geometry and recorded effects
    R-->>UI: Execution outcome and artifact graph
```

Several existing guarantees should guide the design.

- **Stable identity.** Source ranges, node paths, artifact IDs, object IDs, and engine entity IDs have different meanings. Their correspondence must remain explicit.
- **Incremental execution.** The session owns the validity of cached results across file switches, import changes, language versions, and engine reconnections.
- **Partial results.** Failed execution can still produce useful variables, operations, artifacts, and diagnostics.
- **Language compatibility.** KCL 1 through 4 share the same interpreter and sketch implementation, with version-specific semantics as established in the [shared sketch implementation ADR](dev-docs/adr/0001-shared-sketch-block-implementation.md).
- **Interactive engine queries.** Evaluation must be able to request geometry information while running. A design that collects every modeling command for execution at the end would break legitimate KCL programs.

## 7. How to get there

The migration could happen incrementally, while retaining `kcl-lib` as the compatibility facade for existing consumers.

| Order | Extraction | Reason |
|---|---|---|
| 1 | `kcl-artifacts` | Existing implementation already resembles a transformation from inputs to an output graph. |
| 2 | `kcl-program` | Establishes an independently usable language frontend and removes reverse dependencies on execution. |
| 3 | `kcl-sketch` | Isolates substantial mathematical complexity and creates a fast, focused test surface. |
| 4 | `kcl-modeling` | Centralizes geometry semantics and engine communication. This is likely the hardest extraction. |
| 5 | `kcl-runtime` | Consolidates the remaining interpreter and execution-session responsibilities behind a deliberately small interface. |
| 6 | `kcl-edit` | Moves interactive editing onto the newly established program and runtime interfaces. |

Each extraction should begin by establishing the intended interface inside `kcl-lib`. Moving the implementation into a separate crate becomes the final step of that extraction.

The existing simulation tests are particularly valuable here. They already check program memory, operations, artifact commands, artifact graphs, diagnostics, and rendered results. They can act as compatibility tests throughout the migration.

The strictly versioned crate dependencies and publishing process would also need to accommodate the additional crates.

## 8. Design principles to agree on as a team

A few rules would help prevent the new architecture from gradually recreating the current coupling.

1. **Each crate owns a difficult decision.** A crate that merely groups related data structures needs further justification.
2. **Keep mutable interpreter state private.** No other subsystem should require `&mut ExecState`.
3. **Expose domain operations.** Clients should request an extrusion, a constraint solution, or a source edit.
4. **Keep shared data crates small.** Avoid creating a `kcl-common` crate that accumulates every type involved in a dependency cycle.
5. **Test through the same interfaces production code uses.**
6. **Allow large implementations.** A 20,000-line crate with a small, coherent interface can be an excellent deep module.

---

## Recommendation for the presentation

The central argument worth presenting to the team is that each subsystem should be independently understandable.

> KCL's architecture should allow a developer to change how constraints are solved without understanding the interpreter, change how the interpreter manages memory without understanding sketch editing, and change how geometry is constructed without understanding the language server.

**Start with `kcl-artifacts` as a proof of concept and use `kcl-sketch` as the most compelling demonstration of the long-term design.**

The proposal assumes that preserving existing language behavior, interactive editing, and external binding compatibility takes priority over introducing a new intermediate representation or rewriting the interpreter. The existing CEK machine provides a good basis for this architecture.
