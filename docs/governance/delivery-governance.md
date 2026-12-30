# Delivery Governance

## Planning
Track work with GitHub Epics and small implementation issues. Each issue states objective, user/business value, in-scope/out-of-scope, dependencies, exact files/modules expected, data/API/event changes, authorization, observability, tests, acceptance checklist and documentation.

## Branching
Use short-lived feature branches named feature/<issue>-<slug>, fix/<issue>-<slug> or docs/<issue>-<slug>. Protect main; require PR review and CI.

## Pull requests
Link issue, summarize design, list migrations and rollout/rollback, attach test evidence and screenshots where relevant. Avoid unrelated changes. Prefer small PRs.

## Release
Semantic versioning for APIs/packages. Changelog, migration plan, feature flags for risky rollout, smoke tests and rollback plan required.

## Issue sizing
Prefer tasks deliverable in 0.5–2 engineering days. Split larger work by vertical behavior or layer. A module Epic links all tasks. Dependencies must be explicit and cycles avoided.

## Labels convention
type:epic, type:feature, type:task, type:bug, area:backend, area:frontend, area:infra, area:docs, area:security, phase:p0..phase:p6, priority:p0..p3.

## Environments
Local, CI, staging and production are separate. Production data is never copied to lower environments without approved anonymization. External payments and partner systems use sandbox credentials in non-production.

## Acceptance authority
Product owner accepts business behavior; technical lead accepts architecture/code quality; QA accepts evidence; security owner signs off high-risk controls.
