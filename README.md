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
- [Roadmap](docs/product/roadmap.md)
- [System architecture](docs/architecture/system-architecture.md)
- [Domain model](docs/architecture/domain-model.md)
- [Security](docs/governance/security.md)
- [Acceptance criteria](docs/governance/acceptance-criteria.md)
- [Delivery governance](docs/governance/delivery-governance.md)
- [RFP - فارسی](docs/rfp/RFP-FA.md)
- [RFP - English](docs/rfp/RFP-EN.md)

## Delivery principles
1. Deliver a usable marketplace core before advanced automation.
2. Keep the platform modular; extract independently deployable services when justified.
3. Treat each organization as a tenant and enforce isolation at every layer.
4. Use event-driven integration for asynchronous workflows.
5. Keep authoritative business data off-chain; use blockchain selectively for multi-party proofs.
6. Make every feature observable, testable, secure and documented.

## Repository workflow
Work is tracked through GitHub Issues. Every implementation issue must define scope, file-level changes, acceptance criteria, tests, dependencies and documentation updates. Changes are delivered through reviewed pull requests and automated CI.

## Current status
Documentation and planning bootstrap. No production application implementation is implied by this repository yet.
