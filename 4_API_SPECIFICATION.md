# API Specification Document

## Project: Maringa
**Version:** 1.0.0  
**Date:** July 10, 2026  

---

## 1. Global API Design Principles
*   **Base URL:** `https://api.maringa.co/v1`
*   **Format:** RESTful JSON. Request and response bodies must use `camelCase`.
*   **Headers:**
    *   `Authorization: Bearer <JWT_ACCESS_TOKEN>` (for user endpoints)
    *   `X-API-Key: maringa_live_...` (for backend/developer endpoints)
    *   `X-Idempotency-Key: <UUID>` (mandatory for POST/PUT mutation commands)
*   **Error Responses:** Consistent schema across all services:
    ```json
    {
      "success": false,
      "error": {
        "code": "INSUFFICIENT_FUNDS",
        "message": "The source wallet does not have enough balance to complete the transfer.",
        "details": {
          "walletId": "w_12345",
          "available": "500.00",
          "required": "1200.00"
        }
      }
    }
    ```

---

## 2. Authentication & Authorization
Uses standard OpenID Connect (OIDC) / OAuth 2.0. Users exchange email/password or API key for a short-lived JWT (15-minute expiry) and a long-lived HTTP-only refresh token.

---

## 3. Key Endpoints

### 3.1 Organization & Identity
*   `POST /auth/login` - Authenticate user, return JWT and refresh token.
*   `POST /organizations` - Register a new business organization.
*   `GET /organizations/:id/members` - Retrieve members of an organization.

### 3.2 Wallets
*   `POST /wallets` - Create a business or escrow wallet.
    *   *Payload:* `{ "type": "TREASURY" | "ESCROW", "currency": "NGN" | "USDC", "name": "Main Reserve" }`
*   `GET /wallets/:id` - Fetch wallet details, balances, and Stellar G-address.
*   `POST /wallets/transfer` - Internal wallet-to-wallet transfer.

### 3.3 Payments & Payment Intents
*   `POST /payments/intents` - Create a stateful payment intent.
    *   *Headers:* `X-Idempotency-Key: <UUID>`
    *   *Payload:*
        ```json
        {
          "amount": 20000000.00,
          "currency": "NGN",
          "paymentMethod": "bank_transfer",
          "description": "Invoice #442 Supplier Payment",
          "metadata": {
            "orderId": "ord_88291"
          }
        }
        ```
    *   *Response:* Returns a PaymentIntent object with status `payment_intent_created` and transaction references.

### 3.4 Invoicing & Workflows
*   `POST /invoices` - Create and send an invoice with automated settlement routing rules.
    *   *Payload:*
        ```json
        {
          "customerId": "cust_9983",
          "items": [
            { "description": "Construction Materials", "amount": 18000000.00 }
          ],
          "automationRules": {
            "splits": [
              { "recipientWalletId": "w_supplier_882", "percentage": 85.00 },
              { "recipientWalletId": "w_tax_reserve", "percentage": 5.00, "isWithholdingTax": true },
              { "recipientWalletId": "w_treasury_main", "percentage": 10.00 }
            ],
            "triggerStellarSettlement": true
          }
        }
        ```

### 3.5 Escrow Management
*   `POST /escrows` - Open an escrow contract on-chain.
    *   *Payload:*
        ```json
        {
          "amount": "5000.00",
          "asset": "USDC",
          "contractorWalletId": "w_contr_9821",
          "milestones": [
            { "id": 1, "description": "Delivery of items", "percentage": 50 },
            { "id": 2, "description": "System Go-Live", "percentage": 50 }
          ]
        }
        ```
*   `POST /escrows/:id/release` - Approve a milestone and release funds.

---

## 4. Idempotency Flow
When a request with `X-Idempotency-Key` arrives:
1. Lookup key in Redis cache.
2. If found and state is `COMPLETED`, return the cached JSON response.
3. If found and state is `PROCESSING`, return `409 Conflict` (request already in progress).
4. If not found, insert key with state `PROCESSING` and set a 24-hour TTL. Proceed to process the command, update database, and update Redis state to `COMPLETED` along with the response payload.
5. If command fails, delete the idempotency key to allow retry.

---

## 5. Local Development `curl` Walkthrough

When running `maringaa_backend` locally (`http://localhost:3001`):

```bash
# 1. Create a wallet
curl -s -X POST http://localhost:3001/wallets \
  -H "Content-Type: application/json" \
  -H "X-Idempotency-Key: $(uuidgen)" \
  -d '{"organizationId":"org_chidi","type":"TREASURY","currency":"USDC","name":"Stellar Treasury"}'

# 2. Create an escrow
curl -s -X POST http://localhost:3001/escrows \
  -H "Content-Type: application/json" \
  -H "X-Idempotency-Key: $(uuidgen)" \
  -d '{"amount":1000,"asset":"USDC","contractorWalletId":"w_supplier_1","milestones":[{"id":1,"description":"Phase 1","percentage":50},{"id":2,"description":"Phase 2","percentage":50}]}'
```
