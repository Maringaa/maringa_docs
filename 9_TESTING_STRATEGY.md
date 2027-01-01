# Testing Strategy Document

## Project: Maringa
**Version:** 1.0.0  
**Date:** July 10, 2026  

---

## 1. Testing Pyramid
Maringa employs a multi-tiered testing strategy to ensure reliability, security, and absolute correctness of financial transactions.

```
       /\
      /  \     E2E / Playwright (Core Journeys)
     /----\
    /      \   Integration & Contract (Pact / Testcontainers)
   /--------\
  /          \  Unit Tests & Soroban Contract Tests (Jest / Cargo Test)
 /____________\
```

---

## 2. Core Testing Methodologies

### 2.1 Unit Testing
*   **Smart Contracts (`maringaa_contract`):** `cargo test` and `cargo clippy --all-targets -- -D warnings` run in Soroban's native SDK testing environment (testing `EscrowContract` and `RevenueSplitterContract` invariants, auth, and events).
*   **Backend (`maringaa_backend`):** `npm test` (Jest) tests `AppController`, `AppService` double-entry ledger balance invariants, and `StellarService` Soroban RPC behavior.
*   **Frontend (`maringa_frontend`):** `npm test` (Vitest + React Testing Library) tests dashboard components (`LedgerInspector`, `EscrowManager`, `FreighterConnect`).

| Repository | CI Command(s) | Workflow |
| --- | --- | --- |
| `maringaa_contract` | `cargo clippy --all-targets -- -D warnings`, `cargo test`, `cargo build --target wasm32v1-none --release` | `.github/workflows/ci.yml` |
| `maringaa_backend` | `npm run lint`, `npm test`, `npm run build` | `.github/workflows/ci.yml` |
| `maringa_frontend` | `npm run lint`, `npm test`, `npm run build` | `.github/workflows/ci.yml` |

### 2.2 Integration Testing
*   **Database & Queues:** We use **Testcontainers** to spin up clean instances of PostgreSQL, Redis, and RabbitMQ in Docker before executing integration tests.
*   **Ledger Balance Invariants:** Integration tests verify double-entry rules by executing concurrent transactions and confirming that ledger balances remain accurate without race conditions.

### 2.3 Soroban Smart Contract Testing
*   Contracts are validated in Rust using simulated network environments:
    *   **Authorization Tests:** Verify that transactions reject if unauthorized users call `release_milestone` or `distribute`.
    *   **Overdraft Tests:** Verify that contracts refuse token transfers if their internal locked balances are insufficient.

### 2.4 End-to-End (E2E) Testing
*   **Tool:** Playwright.
*   **Coverage:** Complete payment flows: Customer opens payment link -> triggers mock bank transfer -> event bus triggers payout -> check dashboard for balance update.

---

## 3. Stellar Sandbox Testing (Horizon/Soroban RPC)
Local testing utilizes the Stellar local sandboxed network:
1.  **Stellar CLI Standalone Mode:** A local dockerized Stellar node is started (`stellar-core`, `horizon`, `soroban-rpc`).
2.  **Contract Deployment:** Scripts compile contracts to WASM, deploy them to the local network, initialize them, and write contract IDs to configuration files.
3.  **Friendbot:** The local Friendbot account funds test addresses with XLM/USDC before running test cases.

---

## 4. Resilience & Chaos Engineering
Because Maringa is an event-driven system, we run resilience drills:
*   **Queue Interruptions:** Shut down RabbitMQ during payment intent processing, then restart it to verify that events are consumed and ledger state remains consistent.
*   **Compensating Transactions (Saga Testing):** Force a payout failure on the final step of a supplier payment saga to verify that previous ledger journal entries are correctly reversed.
