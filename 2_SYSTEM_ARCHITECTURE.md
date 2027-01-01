# System Architecture Document

## Project: Maringa
**Version:** 1.0.0  
**Date:** July 10, 2026  

---

## 1. Architectural Overview
Maringa is designed as a distributed, event-driven system built on Domain-Driven Design (DDD) principles. It separates read operations from write operations (CQRS) and integrates with the Stellar blockchain for high-speed, programmable settlements.

```mermaid
graph TD
    %% Clients
    NextJS[Next.js Frontend] -->|HTTPS / WSS| Gateway[API Gateway / NestJS BFF]

    %% Authentication
    Gateway --> Auth[Auth & Auth Service]

    %% Command processing
    Gateway -->|Dispatch Command| Commands[NestJS Command Handlers]

    %% Write Databases
    Commands -->|Write| DB_Write[(PostgreSQL Write DB)]
    Commands -->|Publish Event| EventBus[Event Bus: NATS JetStream / RabbitMQ]

    %% Event Handlers
    EventBus -->|Consume Event| Ledger[Ledger Service]
    EventBus -->|Consume Event| Treasury[Treasury & Settlement Service]
    EventBus -->|Consume Event| Notify[Notification Service]
    EventBus -->|Consume Event| ReadModelUpdater[Read Model Updater]

    %% Read models
    ReadModelUpdater -->|Update| Redis[(Redis Caching)]
    ReadModelUpdater -->|Sync| DB_Read[(PostgreSQL Read DB)]
    ReadModelUpdater -->|Index| ElasticSearch[(ElasticSearch / ClickHouse)]

    %% Queries
    Gateway -->|Query| Redis
    Gateway -->|Query| DB_Read

    %% Stellar Integration
    Treasury -->|RPC Transactions| Soroban[Soroban Smart Contracts]
    StellarNetwork[Stellar Network] -.->|On-chain State| Soroban
    Indexer[Stellar Indexer / Horizon] -->|Sync Events| Treasury
```

---

## 2. Technology Stack Selection
| Layer | Technology | Rationale |
|---|---|---|
| **Frontend** | Next.js 15+, React, TypeScript, TailwindCSS / CSS Variables | High performance, server-side rendering (SSR), and smooth dashboard states. |
| **API Gateway & Backend** | NestJS, TypeScript, Fastify | Structural robustness, native support for CQRS, microservices, and dependency injection. |
| **Event Bus** | RabbitMQ / NATS JetStream | Ideal for highly-reliable, persistent event streaming with support for wildcards. |
| **Primary Database** | PostgreSQL 16+ (TimescaleDB extension) | ACID compliance for ledger entries, with relational capabilities for core entities. |
| **Read Models & Cache** | Redis & PostgreSQL (Read replica) | Low latency dashboard views, caching balances and session states. |
| **Blockchain Settlement** | Stellar Network & Soroban | Ultra-low fees, sub-5 second finality, built-in asset issuance, and WASM smart contracts. |

---

## 3. Communication Patterns
1. **Synchronous Requests (Command Validation & Queries):** 
   Next.js talks to the API Gateway using HTTP REST / JSON. The API Gateway validates tokens, ensures idempotency, and immediately dispatches commands or returns cached query models.
2. **Asynchronous Processing (Event-Driven):** 
   Services communicate through the Event Bus. Once a service executes a command, it publishes a domain event. Downstream services consume these events asynchronously.
3. **Outbox Pattern:** 
   To guarantee that events are published if and only if the database transaction succeeds, the backend writes events to an `outbox` table within the same transaction and a background worker relays them to the Event Bus.

---

## 4. CQRS (Command Query Responsibility Segregation)
Maringa segregates writes (Commands) from reads (Queries):
*   **Write Path:** Handled by NestJS command handlers. Modifies state, ensures domain invariants, writes to the event store / relational PostgreSQL, and fires events.
*   **Read Path:** Ingests events to project pre-computed dashboard views in Redis or PostgreSQL read tables. Queries bypass complex business logic to fetch these pre-computed models directly.

---

## 5. Saga Orchestrator vs. Choreography
Maringa uses a hybrid approach:
*   **Choreography** is used for simple, decoupled side effects (e.g., `WalletFunded` -> Notification Service sends email).
*   **Orchestration (Saga)** is used for complex transactions spanning multiple services (e.g., supplier settlement). The `SettlementSaga` acts as a coordinator, tracking steps and issuing compensating actions (refunds, ledger rollback) if any step fails.

---

## 6. Stellar Settlement Engine
The **Stellar Settlement Service** resides in the Treasury domain:
*   **Stellar CLI/SDK:** Interacts with Soroban smart contracts.
*   **Transaction Construction:** Compiles transactions, signs with merchant-custody keys (managed via HSM/KMS), and submits them to the network.
*   **Maringa Indexer:** Listens to Stellar ledger close events to confirm transaction status and marks settlement completes.

---

## 7. Repository Topology

```mermaid
flowchart LR
    Docs["Maringaa/maringa_docs (Specs & Runbooks)"]
    Frontend["Maringaa/maringa_frontend (Next.js + Freighter)"]
    Backend["Maringaa/maringaa_backend (NestJS + TypeORM + StellarService)"]
    Contract["Maringaa/maringaa_contract (Soroban Escrow & Splitter)"]

    Frontend -->|REST + Socket.IO| Backend
    Frontend -->|Freighter Wallet| Contract
    Backend -->|Soroban RPC| Contract
    Docs -.->|Specifies| Frontend
    Docs -.->|Specifies| Backend
    Docs -.->|Specifies| Contract
```
