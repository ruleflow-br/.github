# RuleFlow

**An open-source technical portfolio for deterministic decision automation and workflow orchestration.**

RuleFlow was built as an AWS-native platform for business rules, decision tables, workflow compilation and enterprise governance. The hosted commercial service was discontinued. The engine is now published for local-first, open-source exploration; no paid hosting or deployed AWS service is required.

## Engineering focus

- **Rust:** typed values, a deterministic expression evaluator, decision tables, workflow interpretation and compilation, HTTP and Lambda adapters.
- **WebAssembly:** reusable engine bindings and a Rust/Leptos Studio frontend.
- **Go:** platform control-plane APIs and connector workers.
- **Architecture:** contract-driven boundaries, tenant isolation, authentication, event-driven orchestration, and automated CI/security checks.

## Explore the project

| Component | Description | Release status |
| --- | --- | --- |
| [RuleFlow Engine](https://github.com/ruleflow-br/ruleflow-engine-oss) | Rust workspace (10 crates), RuleFlow Model and deterministic execution | [v0.12.0 public release](https://github.com/ruleflow-br/ruleflow-engine-oss/releases/tag/v0.12.0), Apache-2.0; Rust 1.88 minimum |
| RuleFlow WASM | WebAssembly bindings | Candidate validation pending |
| RuleFlow Studio | Rust/WASM visual modeling interface | Candidate validation pending |
| [Integrations](https://github.com/ruleflow-br/integrations) | API integration examples | Public |

Other technical components are being reviewed for open-source publication. The target license for reviewed owner-controlled source is Apache-2.0; check each published repository for its actual license and notices.

## Development practice

RuleFlow is maintained as a technical portfolio by its owner, Gustavo Magalhães. Development used AI-assisted tooling alongside human-led architecture, implementation review, testing and release decisions. Review the source, design documents and reproducible tests to evaluate the engineering.

No active hosted service or cloud credentials are needed to inspect the published code.
