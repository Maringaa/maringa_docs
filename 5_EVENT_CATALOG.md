# Event Catalog Document

## Project: Maringa
**Version:** 1.0.0  
**Date:** July 10, 2026  

---

## 1. Event Strategy
Every meaningful change in Maringa is published as an asynchronous domain event to the Event Bus.
*   **Routing Key Convention:** `<domain>.<aggregate>.<event_name>` (e.g., `payments.intent.settled`)
*   **Common Headers:**
    *   `eventId`: Unique UUIDv4 for tracing.
    *   `correlationId`: Tracing ID carried through all services in a workflow.
    *   `causationId`: The ID of the event or command that caused this event.
    *   `timestamp`: ISO 8601 UTC.
    *   `version`: Event schema version (e.g., `1.0`).

---

## 2. Event Directory

### 2.1 Payments Domain Events

#### `payments.intent.settled` (v1.0)
*   **Producer:** Payment Service
*   **Consumers:** Ledger Service, Organization Service, Notification Service, Treasury Service
*   **Payload Schema:**
    ```json
    {
      "paymentIntentId": "pi_99281a",
      "organizationId": "org_7721",
      "amount": "20000000.00",
      "currency": "NGN",
      "paymentMethod": "bank_transfer",
      "settledAt": "2026-07-10T19:08:44Z",
      "metadata": {
        "invoiceId": "inv_442"
      }
    }
    ```

### 2.2 Wallet Domain Events

#### `wallet.balance.funded` (v1.0)
*   **Producer:** Wallet Service
*   **Consumers:** Ledger Service, Analytics Service, Notification Service
*   **Payload Schema:**
    ```json
    {
      "walletId": "w_main_9921",
      "asset": "USDC",
      "amount": "5000.00",
      "newBalance": "12500.00",
      "reference": "stellar_tx_88291a"
    }
    ```

#### `wallet.balance.debited` (v1.0)
*   **Producer:** Wallet Service
*   **Consumers:** Ledger Service, Analytics Service
*   **Payload Schema:**
    ```json
    {
      "walletId": "w_main_9921",
      "asset": "USDC",
      "amount": "100.00",
      "newBalance": "12400.00",
      "reference": "payout_9821"
    }
    ```

### 2.3 Escrow Domain Events

#### `escrow.contract.created` (v1.0)
*   **Producer:** Escrow Service
*   **Consumers:** Notification Service, Ledger Service, Treasury Service
*   **Payload Schema:**
    ```json
    {
      "escrowId": "esc_8291a",
      "sorobanContractAddress": "CC...1234",
      "clientWalletId": "w_client_99",
      "contractorWalletId": "w_contr_88",
      "totalAmount": "10000.00",
      "asset": "USDC",
      "milestonesCount": 2
    }
    ```

#### `escrow.milestone.released` (v1.0)
*   **Producer:** Escrow Service
*   **Consumers:** Ledger Service, Notification Service, Treasury Service
*   **Payload Schema:**
    ```json
    {
      "escrowId": "esc_8291a",
      "milestoneId": 1,
      "amountReleased": "5000.00",
      "txHash": "stellar_tx_998a..."
    }
    ```

---

## 3. Reliability & Poison Pill Strategy (DLQ)
1. **At-Least-Once Delivery:** Events are persisted on the Event Bus. Consumers must acknowledge messages after successful processing.
2. **Idempotent Consumers:** Consumers must check their internal idempotency tables before executing actions to prevent processing duplicate messages.
3. **Retry Policy:** 
   *   If consumer processing fails, the event is retried with **Exponential Backoff with Jitter** (5 retries: 10s, 30s, 2m, 5m, 15m).
   *   After 5 unsuccessful retries, the event is routed to a **Dead Letter Queue (DLQ)** named `<consumer_group>.dlq`.
4. **Alerting:** An alert is generated in the dashboard when a message enters a DLQ, triggering engineering review or automated reconciliation.
