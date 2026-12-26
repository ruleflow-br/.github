# RuleFlow

**Deterministic decision automation and workflow orchestration — built in Rust.**

[![Engine CI](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/workflows/ci.yml) [![Engine security](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/workflows/security.yml) [![Release](https://img.shields.io/badge/release-v0.12.0-blue)](https://github.com/ruleflow-br/ruleflow-engine-oss/releases/tag/v0.12.0) [![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/main/LICENSE)

**[Launch the interactive RuleFlow Playground](https://ruleflow-br.github.io/ruleflow-wasm-oss/)** — edit decision tables and expressions, build [visual workflows](https://ruleflow-br.github.io/ruleflow-wasm-oss/workflow.html), execute the actual Rust engine in WebAssembly, and inspect decision and workflow traces. No account, backend or AWS infrastructure required.

RuleFlow separates business rules from application code. Its engine evaluates versioned decision models, produces explainable execution traces, validates and compares model snapshots, and interprets or compiles workflows. The same core Rust implementation is reused by native and WebAssembly consumers.

Originally built for an AWS-native commercial platform, RuleFlow is now a **local-first open-source technical portfolio** maintained by [Gustavo Magalhães](https://github.com/gutinhomagalhaes). The hosted commercial service has been discontinued. The public projects require no paid service, account, cloud credentials or deployed AWS infrastructure.

## Explore the public projects

| Repository | What you can review |
| --- | --- |
| [**RuleFlow Engine**](https://github.com/ruleflow-br/ruleflow-engine-oss) | Ten-crate Rust workspace: typed values, expression evaluation, decision tables, validation, workflow interpretation, ASL compilation, semantic diffs and HTTP/Lambda adapters. [Release v0.12.0](https://github.com/ruleflow-br/ruleflow-engine-oss/releases/tag/v0.12.0) |
| [**RuleFlow WASM**](https://github.com/ruleflow-br/ruleflow-wasm-oss) | Thin WebAssembly bindings over the same engine, an interactive [browser playground](https://ruleflow-br.github.io/ruleflow-wasm-oss/), visual workflow builder with ASL export, Node-based parity tests and Chromium regression checks. |
| [**RuleFlow Examples**](https://github.com/ruleflow-br/ruleflow-examples-oss) | Synthetic loan and onboarding models with embedded decision tests and locally verified workflow compilation. |
| [**RuleFlow Integrations**](https://github.com/ruleflow-br/integrations) | Local HTTP integration demo and multi-language historical control-plane API references. |

Each public project is licensed under Apache-2.0. The former SaaS, including infrastructure and commercial application components, is not part of the public release.

## Engineering focus

- **Rust systems design:** a typed model, deterministic expression language, Decimal-backed arithmetic, civil dates and a focused public façade.
- **Explainability and correctness:** node-level reason codes, structural validation, embedded test cases and stable-ID semantic diffs.
- **Workflow semantics:** local interpretation, result merging, parallel branches, gateways, retry/catch and Amazon States Language compilation.
- **Portable execution:** shared evaluation logic behind a local Axum HTTP service and WebAssembly bindings.
- **Release discipline:** reproducible locked builds, minimum Rust version 1.88, formatting, Clippy, native/WASM tests, and dependency/license/secret scanning.

## Start here

1. [Try the live playground](https://ruleflow-br.github.io/ruleflow-wasm-oss/) — edit a rule and inspect the resulting trace, or [create and simulate a workflow](https://ruleflow-br.github.io/ruleflow-wasm-oss/workflow.html).
2. [Read the architecture and trade-offs](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/main/docs/architecture.md).
3. [Run the engine locally](https://github.com/ruleflow-br/ruleflow-engine-oss#quick-start) with the synthetic decision fixture.
4. [Build the playground locally](https://github.com/ruleflow-br/ruleflow-wasm-oss#build-and-run) or [run both example models](https://github.com/ruleflow-br/ruleflow-examples-oss#run-locally).
5. [Inspect the source and release checks](https://github.com/ruleflow-br/ruleflow-engine-oss/releases/tag/v0.12.0).

The first engine release passed 116 workspace tests on stable Rust and on Rust 1.88; the WASM wrapper passed four Node-based WebAssembly tests. See [engine CI](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/runs/51952122542), [engine security](https://github.com/ruleflow-br/ruleflow-engine-oss/actions/runs/51952122480), and [WASM CI](https://github.com/ruleflow-br/ruleflow-wasm-oss/actions/runs/51952977432) for the original release evidence. The [playground deployment and browser regression checks](https://github.com/ruleflow-br/ruleflow-wasm-oss/actions/runs/51958296260) also passed, including rule edits, trace export, invalid-model handling, embedded test cases and a mobile viewport. Current results are available in each repository's Actions tab.

## About this portfolio

The original platform also included a Rust/Leptos Studio interface, Go control-plane services and AWS orchestration infrastructure. Those commercial components remain private. Public source releases are deliberately separated from the original histories.

Development is human-led with AI-assisted tooling. Architecture, design choices, review, testing and release decisions are the focus of this portfolio. Contributions and constructive technical feedback are welcome; use the relevant repository's issue tracker, and report security issues through its [security guidance](https://github.com/ruleflow-br/ruleflow-engine-oss/blob/main/SECURITY.md).

**License:** Apache-2.0, with component-specific notices in each repository. Pre-1.0 software; no hosted service or support SLA is offered.
