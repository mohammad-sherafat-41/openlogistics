# OpenLogistics

Global, multi-sided logistics marketplace and operations platform.

## Product direction
OpenLogistics connects shippers, traders, freight forwarders, carriers, warehouses, customs brokers and logistics partners through a trusted, API-first marketplace.

- Business model: B2B/B2B2B marketplace
- Geographic strategy: global architecture; initial commercial focus on Iran, Iraq, GCC and Central Asia
- Delivery: phased
- Reference: [oTMS](https://www.otms.com/en/)
- Source of truth: this repository

## Documentation
- [Product vision](docs/business/vision.md)
- [Business model and workflows](docs/business/business-model.md)
- [Functional scope](docs/product/functional-scope.md)
- [MVP boundary and pilot plan](docs/product/mvp.md)
- [Roadmap](docs/product/roadmap.md)
- [System architecture](docs/architecture/system-architecture.md)
- [Domain model](docs/architecture/domain-model.md)
- [Blockchain decision](docs/architecture/blockchain.md)
- [Security](docs/governance/security.md)
- [Acceptance criteria](docs/governance/acceptance-criteria.md)
- [Initial market and regulatory capability matrix](docs/product/discovery/market-matrix.md)
- [Initial market compliance register](docs/governance/compliance-register.md)
- [Delivery governance](docs/governance/delivery-governance.md)
- [Dependency graph](docs/planning/dependency-graph.md)
- [GitHub issue index](docs/planning/issue-index.md)
- [RFP - فارسی](docs/rfp/RFP-FA.md)
- [RFP - English](docs/rfp/RFP-EN.md)

## Delivery principles
1. Deliver a usable marketplace core before advanced automation.
2. Keep the platform modular; extract independently deployable services when justified.
3. Treat each organization as a tenant and enforce isolation at every layer.
4. Use event-driven integration for asynchronous workflows.
5. Keep authoritative business data off-chain; use blockchain selectively for multi-party proofs.
6. Make every feature observable, testable, secure and documented.

## Execution
- Start with [Epic #1 — P0 discovery](https://github.com/mohammad-sherafat-41/openlogistics/issues/1).
- Track all work in [GitHub Issues](https://github.com/mohammad-sherafat-41/openlogistics/issues).
- Follow the [dependency graph](docs/planning/dependency-graph.md) and [issue index](docs/planning/issue-index.md).
- Every implementation issue defines expected files, behavior, dependencies, acceptance criteria and tests.
- Deliver changes through reviewed pull requests and automated CI.

## Current status
Documentation and planning bootstrap has been committed. The repository has not yet been populated with production application code. The issue backlog is a detailed implementation plan, not a claim that features are already implemented.
