# Product Requirements Document (PRD)

## Project: Maringa (The Financial Operating System for African Commerce)
**Version:** 1.0.0  
**Date:** July 10, 2026  
**Status:** Approved  

---

## 1. Executive Summary
Maringa is the **Financial Operating System for African Commerce**. 

### Vision
To become the financial infrastructure powering African businesses by making every business payment programmable, automated, auditable, and scalable.

### Motto
*"The Financial Operating System for African Commerce"*

### The Problem
African businesses do not struggle with receiving money; they struggle with **everything after the payment**. Post-payment workflows are heavily manual, error-prone, and disconnected. 
When a customer pays (e.g., ₦20 million via bank transfer or card), a business must manually:
1. Verify the payment receipt.
2. Update the accounting/ERP systems.
3. Disburse payouts to suppliers.
4. Calculate and distribute agent/partner commissions.
5. Deduct and remit withholding/sales taxes.
6. Notify relevant internal and external stakeholders.
7. Reconcile bank statements against ledger records.
8. Update inventory counts.
9. Generate compliance and operations reports.

### The Solution: Maringa
Maringa turns every payment into an automated workflow. It treats payments not as isolated database updates or static API calls, but as **domain events** that trigger autonomous, asynchronous, and auditable workflows.

---

## 2. User Personas
1. **Chidi (Business Owner - B2B Wholesaler):** Needs to receive large payments from retail buyers, instantly trigger supplier payouts, track inventory, and calculate logistics partner commissions without hiring 5 accountants.
2. **Fatoumata (Platform Product Manager - eCommerce Marketplace):** Needs programmable escrows, split payments between vendors, automated commission deductions, and instant settlements via stablecoins or local fiat.
3. **Adebayo (Lead Accountant - Enterprise Merchant):** Needs an immutable double-entry audit trail, automated reconciliation, tax withholding tracking, and daily financial reporting matching bank balances.
4. **Developer Dan (Fintech Engineer):** Needs clean REST/gRPC APIs, clear webhooks with HMAC signatures, a staging sandbox, and an SDK to orchestrate complex payment flows.

---

## 3. Scope & Core Features
Maringa is structured in phases. The scope of the initial platform includes:

### Core Capabilities
*   **Programmable Workflows:** Chain actions together (e.g., *Payment Received* -> *Reserve Escrow* -> *Notify Accounting* -> *Trigger Supplier payout*).
*   **Multi-Wallet Architecture:** Local fiat balances, stablecoins, escrow balances, and treasury reserves.
*   **Double-Entry Ledger:** An immutable record of all financial events.
*   **Stellar Integration:** Stellar network (via Soroban smart contracts) for low-cost, instant cross-border settlement, escrow, and revenue splitting.
*   **Webhook & Notification Hub:** Instant notification of system events via Email, SMS, and WhatsApp.

---

## 4. Key User Journeys & Business Rules

### Journey 1: Supplier Payment Workflow (Automated Revenue Split)
1. **Trigger:** A customer pays ₦20M via a Maringa Payment Link.
2. **Verification:** System verifies funds arrival and publishes `PaymentSettled`.
3. **Double-Entry:** Ledger records Debit: Cash Wallet, Credit: Accounts Receivable.
4. **Tax Deduction:** System automatically calculates 5% withholding tax, placing it in a Tax Reserve sub-wallet.
5. **Revenue Split:** 85% is instantly routed to the Supplier Wallet, 10% is routed to the Business Treasury Wallet, and 5% is routed to the Agent Commission Wallet.
6. **Stellar Settlement:** The supplier's payout is batch-settled using USDC on the Stellar network via a Soroban contract.
7. **Notification:** WhatsApp/Email alerts sent to the supplier and business owner.

### Journey 2: Milestone-based Escrow for Services
1. **Setup:** A business creates an Escrow Wallet for a project milestone.
2. **Funding:** Client funds the escrow. Maringa publishes `EscrowCreated`.
3. **Verification:** Funds are locked in a Soroban smart contract on-chain.
4. **Milestone Completion:** Contractor submits work, business owner signs off.
5. **Release:** System triggers Soroban contract to release funds to the contractor's wallet.
6. **Compensation Logic:** If the client rejects the milestone, arbitration rules apply, permitting refund or partial payout.

---

## 5. Non-Functional Requirements (NFRs)
*   **Security:** OAuth2/OIDC, JWT-based RBAC, HMAC-SHA256 webhook signatures, TLS 1.3 in-transit, and AES-256 at-rest.
*   **Scalability:** Horizontally scalable microservices; event-driven model to prevent cascading failures.
*   **Auditability:** Every financial state change must be derived from an immutable double-entry journal entry.
*   **Idempotency:** All commands must enforce idempotency using an `Idempotency-Key` header.
*   **Availability:** Target 99.99% uptime for core payment ingestion.

---

## 6. Success Metrics
*   **Workflow Latency:** Average time from payment confirmation to downstream action execution < 2 seconds.
*   **Settlement Cost:** 90% reduction in settlement fees compared to traditional cross-border SWIFT or local banking rails.
*   **Developer Activation:** Time-to-first-API-call under 10 minutes.
*   **Reconciliation Time:** Reduced from hours/days to real-time.
