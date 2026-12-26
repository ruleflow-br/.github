# RuleFlow — Engineering portfolio

**Maintainer:** [Gustavo Magalhães](https://github.com/gutinhomagalhaes)

**Review the code:** [RuleFlow Engine](https://github.com/ruleflow-br/ruleflow-engine-oss) · **Run the demo:** [Workflow Studio](https://ruleflow-br.github.io/ruleflow-wasm-oss/workflow.html) · **Organization:** [ruleflow-br](https://github.com/ruleflow-br)

## Project at a glance

RuleFlow is a deterministic Rust decision and workflow engine that separates business rules from application code. It originated in a commercial AWS-native platform; after the hosted service was discontinued, its non-commercial core was prepared as an Apache-2.0 open-source engineering portfolio. A public, static browser demo executes the actual Rust engine through WebAssembly without a paid runtime or external credentials.

The public artifacts are a ten-crate Rust workspace, WebAssembly bindings, a browser decision editor and visual workflow debugger, local model examples, and HTTP integration references. The original commercial Studio, Go control plane and cloud infrastructure are not published. Development is human-led with AI-assisted tooling.

## Reviewer walkthrough

| Time | Action | What it demonstrates |
| --- | --- | --- |
| 0–1 min | [Decision Playground](https://ruleflow-br.github.io/ruleflow-wasm-oss/): run the default order, change a decision-table condition from `> 15` to `> 1` and rerun. | Actual evaluated output changes from `EXPRESS` to `FREIGHT`; rule-match reason changes from `RULE_MATCH:R2` to `RULE_MATCH:R1`. |
| 1–2 min | [Workflow Studio](https://ruleflow-br.github.io/ruleflow-wasm-oss/workflow.html): choose Order fulfillment, add a breakpoint to `route`, click Debug workflow, then Step into. | Real suspension of the Rust interpreter before the gateway, not a playback of final results. |
| 2–3 min | Select the completed `classify` timeline occurrence and inspect Changes, then Continue. | Scoped state snapshots, reason codes, elapsed timing and final trace. Default flow: 10 steps, 20 events. |
| 3–4 min | Choose the Transaction risk triage example; compare High synthetic risk, Routine transaction and Large synthetic amount. | Editable decision tables, ordered branching and simulated human review for software demonstration. |
| 4–5 min | Export ASL and project JSON; follow the code links below. | Compilation/interpretation boundaries and a reproducible review path. |

## Architecture

```text
  JSON models / synthetic inputs              Local HTTP / Lambda adapters
                 |                                       |
     Browser (visual editor)                             |
                 |                                       |
        Web Worker / WASM bindings                       |
                 +----------------+----------------------+
                                  |
                          ruleflow-engine facade
                                  |
          +-----------+-----------+-----------+----------+
          |           |           |           |          |
       Decision    Workflow   Validation     Diff       ASL
          |       interpreter                            compiler
          +-----------+-----------+
                      |
            Model / expression / value
```

The façade is shared by the WebAssembly bindings and the local native adapters. Typed values use Decimal-backed numeric arithmetic and civil dates; the expression language is deliberately restricted. Decision outputs and task results accumulate in namespaced state, rather than replacing the entire workflow input.

### Why the debugger is a meaningful Rust example

The initial synchronous observer emits `step_started` and `step_trace` events from the interpreter itself. The debugger extends the same interpreter with awaitable checkpoints containing exact scope-local state snapshots. The synchronous APIs use the same core without an async runtime; the browser callback returns a Promise that the Rust future awaits until the user resumes the Web Worker execution. Nested parallel scopes are explicit, so identical step IDs in different branches are distinguishable. No backend, SharedArrayBuffer or cross-origin isolation is required.

The debugger does not re-run already executed steps. Its test polls the paused Rust future repeatedly and verifies that no extra checkpoints are emitted, then resumes and compares the final JSON trace against the legacy API.

## Source-code review guide

| Topic | Source |
| --- | --- |
| Core evaluator and expression engine | [Decision crate](https://github.com/ruleflow-br/ruleflow-engine-oss/tree/main/crates/ruleflow-decision) · [Expression crate](https://github.com/ruleflow-br/ruleflow-engine-oss/tree/main/crates/ruleflow-expr) |
| Workflow interpreter and runtime state | [interpret.rs](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/2bac338c8d8780033573b071882e7441cfde9ebf/crates/ruleflow-workflow/src/interpret.rs) |
| Public Rust façade | [lib.rs](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/2bac338c8d8780033573b071882e7441cfde9ebf/crates/ruleflow-engine/src/lib.rs) |
| Observer and debug regressions | [workflow_events.rs](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/2bac338c8d8780033573b071882e7441cfde9ebf/crates/ruleflow-engine/tests/workflow_events.rs) · [workflow_debug.rs](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/2bac338c8d8780033573b071882e7441cfde9ebf/crates/ruleflow-engine/tests/workflow_debug.rs) |
| WebAssembly bridge and asynchronous checkpoint protocol | [Rust bindings](https://github.com/ruleflow-br/ruleflow-wasm-oss/blob/aa2669e2b038569f4d6664b450dc8aadaeffa1bf/src/lib.rs) · [engine-worker.js](https://github.com/ruleflow-br/ruleflow-wasm-oss/blob/aa2669e2b038569f4d6664b450dc8aadaeffa1bf/playground/engine-worker.js) |
| Direct canvas editing and timeline | [workflow-canvas.js](https://github.com/ruleflow-br/ruleflow-wasm-oss/blob/aa2669e2b038569f4d6664b450dc8aadaeffa1bf/playground/workflow-canvas.js) · [debug-panel.js](https://github.com/ruleflow-br/ruleflow-wasm-oss/blob/aa2669e2b038569f4d6664b450dc8aadaeffa1bf/playground/debug-panel.js) |
| End-to-end verification | [Chromium regression suite](https://github.com/ruleflow-br/ruleflow-wasm-oss/blob/aa2669e2b038569f4d6664b450dc8aadaeffa1bf/scripts/test_playground.py) |

## Quality evidence

- [Engine v0.12.2 source snapshot](https://github.com/ruleflow-br/ruleflow-engine-oss/commit/2bac338c8d8780033573b071882e7441cfde9ebf) — [stable and minimum Rust 1.88 CI](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/runs/51965267714), [security checks](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/runs/51965267706).
- [WASM source snapshot](https://github.com/ruleflow-br/ruleflow-wasm-oss/commit/aa2669e2b038569f4d6664b450dc8aadaeffa1bf) — [Node/WASM parity](https://github.com/ruleflow-br/ruleflow-wasm-oss/actions/runs/51966055936), [security checks](https://github.com/ruleflow-br/ruleflow-wasm-oss/actions/runs/51966055965), [real Chromium regression and GitHub Pages deployment](https://github.com/ruleflow-br/ruleflow-wasm-oss/actions/runs/51966055974).
- [Standalone examples](https://github.com/ruleflow-br/ruleflow-examples-oss) and [local HTTP integration](https://github.com/ruleflow-br/integrations) verify against the immutable v0.12.0 baseline: [examples CI](https://github.com/ruleflow-br/ruleflow-examples-oss/actions/runs/51955466768), [integrations CI](https://github.com/ruleflow-br/integrations/actions/runs/51955482635).
- Reproduce native tests, local HTTP examples and the browser build from the respective repository READMEs. The original [v0.12.0 release](https://github.com/ruleflow-br/ruleflow-engine-oss/releases/tag/v0.12.0) is retained; the demo pins the validated v0.12.2 commit. The engine workspace retains `publish = false`.

## Engineering trade-offs and limits

- **Repeatable evaluation:** deterministic mocks replace real external side effects. Local parallel branches are evaluated deterministically; the demo does not claim concurrent service execution.
- **Observability:** the timeline reports worker-observed elapsed timing, including checkpoint overhead and excluding time spent paused. It is not a production profiling benchmark. Before/after state is captured in debug mode within local memory limits.
- **Security:** local HTTP is not a tenant-authenticated public API. No active commercial service or production credentials are required. All included model inputs are synthetic; examples are not actual lending or risk policies.
- **Deployment:** ASL output demonstrates a compilation target, not a deployed AWS workflow. GitHub Pages serves static files and WebAssembly; decision and workflow input data stay within the browser.
- **Versioning:** the new debugger API is additive; the legacy model, synchronous API and result trace remain compatible. Software is pre-1.0.

[Open architecture documentation](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/main/docs/architecture.md) · [Run native tests](https://github.com/ruleflow-br/ruleflow-engine-oss#develop) · [Build the browser distribution](https://github.com/ruleflow-br/ruleflow-wasm-oss#build-and-run)
