# Maringa Documentation & Architecture Specifications

**Maringa** is an open-source financial operating system for African commerce, combining an immutable double-entry ledger, programmable payment workflows, and trustless on-chain settlement on **Stellar (Soroban)**.

---

## 📚 Specification Index

| # | Document | Focus |
| --- | --- | --- |
| 1 | [1_PRD.md](1_PRD.md) | Product vision, personas, and core user journeys |
| 2 | [2_SYSTEM_ARCHITECTURE.md](2_SYSTEM_ARCHITECTURE.md) | System topology, services, and data flow |
| 3 | [3_DOMAIN_DRIVEN_DESIGN.md](3_DOMAIN_DRIVEN_DESIGN.md) | Bounded contexts, aggregates, and domain invariants |
| 4 | [4_API_SPECIFICATION.md](4_API_SPECIFICATION.md) | REST endpoints, idempotency, and webhook contracts |
| 5 | [5_EVENT_CATALOG.md](5_EVENT_CATALOG.md) | Domain events and asynchronous saga triggers |
| 6 | [6_DATABASE_DESIGN.md](6_DATABASE_DESIGN.md) | PostgreSQL / TypeORM schema and ledger tables |
| 7 | [7_SMART_CONTRACT_SPEC.md](7_SMART_CONTRACT_SPEC.md) | Soroban Milestone Escrow and Revenue Splitter specs |
| 8 | [8_FRONTEND_DESIGN_SYSTEM.md](8_FRONTEND_DESIGN_SYSTEM.md) | UI tokens, layout patterns, and dashboard components |
| 9 | [9_TESTING_STRATEGY.md](9_TESTING_STRATEGY.md) | Unit, contract, integration, and E2E testing plan |
| 10 | [10_OPERATIONAL_RUNBOOK.md](10_OPERATIONAL_RUNBOOK.md) | Deployment, monitoring, and incident response |

---

## 🔗 Maringa Ecosystem Repositories

- **Smart Contracts (Stellar / Soroban):** [Maringaa/maringaa_contract](https://github.com/Maringaa/maringaa_contract)
- **Backend API & Double-Entry Ledger:** [Maringaa/maringaa_backend](https://github.com/Maringaa/maringaa_backend)
- **Frontend Dashboard:** [Maringaa/maringa_frontend](https://github.com/Maringaa/maringa_frontend)
- **Architecture & Specifications:** [Maringaa/maringa_docs](https://github.com/Maringaa/maringa_docs)

---

## 🤝 Contributing & License

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

Licensed under the [MIT License](LICENSE).
