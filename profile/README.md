<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ruleflow-br/ruleflow-wasm-oss/aa2669e2b038569f4d6664b450dc8aadaeffa1bf/playground/logo-symbol-color-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ruleflow-br/ruleflow-wasm-oss/aa2669e2b038569f4d6664b450dc8aadaeffa1bf/playground/logo-symbol-color-light.svg">
  <img alt="RuleFlow logo" src="https://raw.githubusercontent.com/ruleflow-br/ruleflow-wasm-oss/aa2669e2b038569f4d6664b450dc8aadaeffa1bf/playground/logo-symbol-color-light.svg" width="64">
</picture>

# RuleFlow

**Deterministic decision automation and visual workflow orchestration — built in Rust.**

[![Engine CI](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/workflows/ci.yml) [![Playground Pages](https://github.com/ruleflow-br/ruleflow-wasm-oss/actions/workflows/pages.yml/badge.svg?branch=main)](https://github.com/ruleflow-br/ruleflow-wasm-oss/actions/workflows/pages.yml) [![Engine security](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/workflows/security.yml) [![Engine v0.12.2](https://img.shields.io/badge/engine-v0.12.2-blue)](https://github.com/ruleflow-br/ruleflow-engine-oss/commit/2bac338c8d8780033573b071882e7441cfde9ebf) [![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/main/LICENSE)

**[Try Workflow Studio](https://ruleflow-br.github.io/ruleflow-wasm-oss/workflow.html) · [Try the Decision Playground](https://ruleflow-br.github.io/ruleflow-wasm-oss/) · [Read the Rust source](https://github.com/ruleflow-br/ruleflow-engine-oss) · [Technical portfolio walkthrough](https://github.com/ruleflow-br/.github/blob/main/PORTFOLIO.md)**

RuleFlow separates business rules from application code. A single Rust engine evaluates versioned JSON decision models, interprets workflows with explainable traces, and compiles state machines to AWS Step Functions' Amazon States Language (ASL). Its actual compiled WebAssembly runs in the browser: no sign-in, backend, database, cloud credentials, or active AWS deployment is required.

Originally developed for an AWS-native commercial platform, RuleFlow is now a **local-first open-source engineering portfolio**, maintained by [Gustavo Magalhães](https://github.com/gutinhomagalhaes). The hosted commercial service has been discontinued. The public repositories are intentionally separated from the private commercial components.

## Interactive showcase

| Capability | What to try |
| --- | --- |
| **Decision evaluation** | Edit decision tables, hit policies, expressions and input data; run embedded tests and inspect node-level reason codes. |
| **Visual workflow editor** | Drag nodes, connect transitions on the canvas, configure gateways and parallel branches, validate models and export project JSON. |
| **Live execution** | Run a workflow with deterministic task mocks and observe executed steps, traversed transitions, actual trace events and final state. |
| **Real step-by-step debugger** | Set scoped breakpoints and use Step into, Continue, Pause or Stop. The Rust interpreter suspends at an awaited checkpoint and resumes the same execution. |
| **Execution timeline and variables** | Select a step occurrence to inspect its scope, start offset, duration and reason; compare before/after snapshots and variable changes in debug mode. |
| **ASL compilation** | Export a real Step Functions definition locally without deploying resources. |

### A three-minute demo

1. Open [Workflow Studio](https://ruleflow-br.github.io/ruleflow-wasm-oss/workflow.html) and select **Order fulfillment**.
2. Add a breakpoint to the `route` gateway. Click **Debug workflow**, then **Step into**.
3. The interpreter pauses before the gateway. Select the `classify` occurrence in the timeline and inspect **Changes**: the decision writes `route: EXPRESS`, `shipping_fee: 12` and `handling_days: 1`.
4. Click **Continue**. Inspect the completed trace and final state. The default scenario records 10 executed steps and 20 interpreter events, including both parallel branches.
5. Change the scenario or a canvas connection and rerun; the result is evaluated by the Rust engine rather than scripted UI logic.

## Sample workflows

Four editable projects, each with three deterministic scenarios:

| Example | Demonstrates |
| --- | --- |
| [Order fulfillment](https://github.com/ruleflow-br/ruleflow-wasm-oss/blob/main/playground/order-workflow.json) | Decision routing, service mock, caught dispatch failure, parallel fulfillment and wait. |
| [Credit application review](https://github.com/ruleflow-br/ruleflow-wasm-oss/blob/main/playground/credit-review-workflow.json) | Synthetic eligibility assessment, human review and caught identity-check failure. |
| [Transaction risk triage](https://github.com/ruleflow-br/ruleflow-wasm-oss/blob/main/playground/fraud-triage-workflow.json) | Synthetic risk classification, ordered gateway branches, human investigation and audit mocks. |
| [Document approval](https://github.com/ruleflow-br/ruleflow-wasm-oss/blob/main/playground/document-approval-workflow.json) | Parallel format/signature checks, human review, archive failure and exception path. |

These are **synthetic software demonstrations**, not actual lending, fraud, compliance or operational policies.

## Public repositories

| Repository | Focus |
| --- | --- |
| [**ruleflow-engine-oss**](https://github.com/ruleflow-br/ruleflow-engine-oss) | Ten-crate Rust workspace: typed values, deterministic expression parser/evaluator, decision tables, validation, workflow interpretation, ASL compilation, semantic diffs and HTTP/Lambda adapters. |
| [**ruleflow-wasm-oss**](https://github.com/ruleflow-br/ruleflow-wasm-oss) | Thin JSON/WASM façade, Web Worker, decision editor, drag-and-drop Workflow Studio, resumable debugger, timeline, variable inspector and browser tests. |
| [**ruleflow-examples-oss**](https://github.com/ruleflow-br/ruleflow-examples-oss) | Standalone loan and onboarding models, embedded decision cases and locally verified ASL compilation against the original public tagged release. |
| [**integrations**](https://github.com/ruleflow-br/integrations) | Verified local Axum HTTP integration and clearly labeled historical multi-language API-contract references. |

## Engineering highlights

- **Deterministic Rust core:** Decimal-backed values, a restricted expression language, civil dates backed by `time`, typed models and structured validation errors.
- **Shared execution semantics:** Rust façade consumed by the WebAssembly binding and local Axum server; native adapters are separate crates.
- **Awaitable checkpoints:** a shared synchronous/asynchronous interpreter core, exact scope paths for nested branches, and a debug-specific cancellation error without changing legacy simulation variants.
- **Explainability and correctness:** reason codes, ordered traces, embedded test cases, scope-local state snapshots and stable-ID semantic diffs.
- **Release discipline:** locked builds, Rust 1.88 minimum, formatting, Clippy, native/WASM tests, browser regression checks, dependency/license checks and secret scanning.

## Verification and reproducibility

| Evidence | Verified snapshot |
| --- | --- |
| Rust engine: stable and Rust 1.88, native tests, WASM build | [Engine CI](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/runs/51965267714) · [Security](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/runs/51965267706) |
| WASM build and Node-based parity checks | [WASM CI](https://github.com/ruleflow-br/ruleflow-wasm-oss/actions/runs/51966055936) · [Security](https://github.com/ruleflow-br/ruleflow-wasm-oss/actions/runs/51966055965) |
| Browser: real pause/resume, scoped breakpoints, snapshots, timeline, nine new scenarios, existing regression tests and publication | [Chromium + Pages deployment](https://github.com/ruleflow-br/ruleflow-wasm-oss/actions/runs/51966055974) |
| Standalone examples and local HTTP integrations | [Examples CI](https://github.com/ruleflow-br/ruleflow-examples-oss/actions/runs/51955466768) · [Integrations CI](https://github.com/ruleflow-br/integrations/actions/runs/51955482635) (pinned v0.12.0) |

The browser currently uses the verified engine [v0.12.2 source commit](https://github.com/ruleflow-br/ruleflow-engine-oss/commit/2bac338c8d8780033573b071882e7441cfde9ebf). The original [v0.12.0 open-source release tag](https://github.com/ruleflow-br/ruleflow-engine-oss/releases/tag/v0.12.0) remains available; the workspace package version and RuleFlow Model version are independent. Current CI results are on each repository's Actions tab.

**Scope:** service and human tasks are mocked, waits are instantaneous, branch execution is deterministic (not concurrent external services), and retries are compiled rather than replayed locally. Debug snapshots are bounded and breakpoints are session-scoped. ASL compilation is not AWS deployment.

## About this portfolio

Gustavo maintains this collection as an engineering showcase of the original RuleFlow platform's core concepts. Development is human-led with AI-assisted tooling; the source, architecture decisions, tests and reproducible builds are provided for independent review.

The original Rust/Leptos Studio, Go control plane and AWS infrastructure remain private. The public browser Studio is an adaptation of the original visual identity. Each published component is licensed under **Apache-2.0** with its own notices; pre-1.0 software, no hosted service or support SLA. For feedback, use repository issues and the engine's [security guidance](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/main/SECURITY.md).
