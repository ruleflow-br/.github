# RuleFlow

**RuleFlow** is an enterprise platform where decisions become workflows.

We are building a proprietary AWS-native platform for:

- decision automation;
- business rules;
- workflow orchestration;
- human tasks;
- enterprise governance;
- auditability and observability.

## Stack

- Frontend: Rust/WASM
- Backend: Rust + Go
- Gateway: Kong
- Auth: Keycloak
- Runtime: AWS ECS/Fargate, Step Functions, EventBridge, SQS
- Data: Aurora PostgreSQL, DynamoDB, S3, OpenSearch

## Repositories

- `ruleflow` — product overview, architecture and RFCs
- `ruleflow-docs` — documentation
- `ruleflow-studio` — Rust/WASM frontend
- `ruleflow-wasm` — shared WASM crates
- `ruleflow-engine` — Rust engine/core
- `ruleflow-control-plane` — Go platform APIs
- `ruleflow-gateway` — Kong configuration
- `ruleflow-auth` — Keycloak configuration
- `ruleflow-infra` — AWS infrastructure
- `ruleflow-examples` — vertical demos
