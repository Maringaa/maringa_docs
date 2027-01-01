# Operational Runbook Document

## Project: Maringa
**Version:** 1.0.0  
**Date:** July 10, 2026  

---

## 1. Observability Stack
Maringa monitors its infrastructure using a unified telemetry pipeline:
*   **Metrics:** Prometheus scraper collecting endpoints from NestJS actuator services. Visualization via Grafana.
*   **Logs:** Structured JSON logs sent to a central OpenSearch/ClickHouse cluster.
*   **Traces:** OpenTelemetry (OTel) instrumentation for distributed tracing across gateway, services, and Stellar indexer.

---

## 2. Key Alert Metrics
| Metric | Alert Threshold | Severity | Recommended Action |
|---|---|---|---|
| **Ledger Inbalance** | `sum(debits) != sum(credits)` | **P1 - CRITICAL** | Page Ledger Team. Freeze processing. Inspect recent journal entries. |
| **Queue Depth** | `rabbitmq_queue_messages > 5000` | P2 - HIGH | Auto-scale worker containers. Check for downstream service health. |
| **Stellar RPC Latency** | `stellar_rpc_response_time > 8000ms` | P2 - HIGH | Check Stellar Network status. Failover to secondary RPC endpoint. |
| **Webhook Failure Rate** | `webhook_failures > 5%` | P3 - MEDIUM | Check customer destination endpoint. Log response status codes. |

---

## 3. Incident Scenarios & Standard Operating Procedures (SOPs)

### SOP 01: Re-indexing Stellar Blockchain Events
If the Settlement Service fails to register blockchain confirmations (e.g., due to indexer crash or RPC downtime):
1.  Verify the last successfully indexed ledger sequence number from the database.
2.  Start the indexer in **Historical Replay** mode:
    ```bash
    npm run indexer:replay -- --start-ledger=4492100 --end-ledger=4492950
    ```
3.  Monitor the logs to confirm that missed payments are caught and `payments.intent.settled` events are correctly published.

### SOP 02: Ledger Reconciliation Discrepancy
If an automated daily job reports that a wallet's current balance does not match the sum of its double-entry ledger lines:
1.  **Freeze Payouts:** Temporarily disable outward transactions for the affected organization.
2.  **Audit Logs Query:** Run query to extract all ledger events since the last matching checkpoint.
3.  **Trace:** Check if any Stellar transaction was executed on-chain without creating a corresponding journal entry in the database.
4.  **Correction:** Draft a compensating journal entry to re-balance the ledger once the root cause is resolved. Do not modify existing entries.

### SOP 03: RabbitMQ Node Failure
If a queue node goes offline:
1.  Kubernetes will auto-restart the pod.
2.  Verify the NATS/RabbitMQ cluster has re-established consensus.
3.  Monitor the **Dead Letter Queue (DLQ)** to check if any in-flight payments failed.
4.  Initiate consumer recovery commands to replay events that failed to process.
---

## 4. Backup & Disaster Recovery (DR)
*   **Database backups:** Automated hourly incremental backups and daily full snapshots to secure S3 storage.
*   **Stellar Recovery:** In the event of backend database loss, our internal Ledger state for Stellar transactions can be fully reconstructed by re-indexing all transactions on-chain.

---

## 5. Stellar Testnet Deployment & Freighter Walkthrough

1. **Build & Deploy Soroban Contracts (`maringaa_contract`):**
   ```bash
   stellar keys generate maringa --network testnet --fund
   stellar contract build
   stellar contract deploy --wasm target/wasm32v1-none/release/escrow.wasm --source maringa --network testnet
   stellar contract deploy --wasm target/wasm32v1-none/release/revenue_splitter.wasm --source maringa --network testnet
   ```
2. **Configure & Start Backend (`maringaa_backend`):**
   ```bash
   docker compose up -d
   cp .env.example .env
   # Set STELLAR_SETTLEMENT_SECRET_KEY in .env
   npm install && npm run start:dev
   ```
3. **Connect Freighter in Dashboard (`maringa_frontend`):**
   - Switch Freighter browser extension to **Testnet**.
   - Start the dashboard (`npm run dev`) and click **Connect Freighter** in the header.
