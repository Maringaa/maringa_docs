# Domain-Driven Design (DDD) Document

## Project: Maringa
**Version:** 1.0.0  
**Date:** July 10, 2026  

---

## 1. Ubiquitous Language
*   **Organization:** A legal business entity operating on Maringa.
*   **Member:** An identity attached to an organization with specific RBAC permissions.
*   **Wallet:** An account holding fiat/crypto assets. Can be *Treasury*, *Settlement*, or *Escrow*.
*   **Double-Entry Ledger:** An immutable financial log where total debits must equal total credits.
*   **Journal Entry:** A collection of balanced ledger transactions.
*   **Payment Intent:** A stateful object representing a customer's request to make a payment.
*   **Saga:** A sequence of local transactions running across bounded contexts.
*   **Soroban Smart Contract:** On-chain WebAssembly code executing payments, splits, or escrow releases on Stellar.

---

## 2. Bounded Contexts Map

```mermaid
graph TD
    subgraph Identity Context
        User[User Aggregate]
    end

    subgraph Organization Context
        Org[Org Aggregate] --> Member[Member Entity]
    end

    subgraph Wallet Context
        Wallet[Wallet Aggregate] --> Balance[Balance Value Object]
    end

    subgraph Payments Context
        PaymentIntent[PaymentIntent Aggregate] --> PaymentLink[PaymentLink Entity]
    end

    subgraph Accounting Context
        Ledger[Ledger Aggregate] --> Journal[Journal Entry Entity]
        Journal --> TransactionLine[Transaction Line Value Object]
    end

    subgraph Treasury Context
        Payout[Payout Aggregate] --> SorobanTx[Soroban Tx Value Object]
    end

    %% Context Mappings
    Org -- Customer of --> Payments
    Wallet -- Backs --> Payments
    Payments -- Emits events to --> Accounting
    Treasury -- Moves funds for --> Wallet
```

---

## 3. Core Context Specifications

### Identity & Organization Context
*   **Aggregate Root:** `Organization`
    *   **Entities:** `Member`, `Invitation`
    *   **Value Objects:** `OrgId`, `Email`, `TaxRegistrationNumber`, `Role` (Owner, Admin, Accountant, Developer)
*   **Aggregate Root:** `User`
    *   **Value Objects:** `UserId`, `PasswordHash`, `MFASecret`

### Wallet Context
*   **Aggregate Root:** `Wallet`
    *   **Entities:** `WalletBalance` (Split by Currency: NGN, KES, USDC, XLM)
    *   **Value Objects:** `WalletId`, `WalletType` (Treasury, Settlement, Escrow, TaxReserve), `Address` (Stellar Account G-address)
*   **Domain Rules:**
    *   A wallet cannot go below zero balance unless it is an overdraft-enabled treasury wallet.
    *   All wallet balance modifications must correspond to a Ledger transaction.

### Payments Context
*   **Aggregate Root:** `PaymentIntent`
    *   **Value Objects:** `PaymentIntentId`, `Amount`, `Currency`, `Status` (Created, Authorized, Captured, Settled, Failed), `IdempotencyKey`
    *   **Entities:** `PaymentLink`
*   **Domain Rules:**
    *   A PaymentIntent must remain immutable once status is `Settled` or `Failed`.
    *   Every PaymentIntent requires an IdempotencyKey.

### Accounting Context
*   **Aggregate Root:** `Ledger`
    *   **Entities:** `JournalEntry`
    *   **Value Objects:** `LedgerId`, `TransactionLine` (Debit/Credit), `Asset` (NGN, USDC)
*   **Domain Rules:**
    *   **Double-Entry Invariant:** The sum of all debits in a `JournalEntry` must equal the sum of all credits.
    *   Journal entries are append-only. No updates, no deletes.

### Treasury Context
*   **Aggregate Root:** `Payout`
    *   **Value Objects:** `PayoutId`, `SorobanContractAddress`, `SettlementStatus` (Pending, Executed, Verified, Compensated)
*   **Domain Rules:**
    *   Any on-chain Stellar transaction must map back to an internal ledger transaction.

---

## 4. Key Aggregate Invariant Implementations
*   **Debit/Credit Balance Invariant:**
    ```typescript
    class JournalEntry {
      private lines: TransactionLine[] = [];

      addDebit(account: string, amount: number) {
        this.lines.push(new TransactionLine(account, amount, 'DEBIT'));
      }

      addCredit(account: string, amount: number) {
        this.lines.push(new TransactionLine(account, amount, 'CREDIT'));
      }

      validate(): boolean {
        const debits = this.lines.filter(l => l.type === 'DEBIT').reduce((s, l) => s + l.amount, 0);
        const credits = this.lines.filter(l => l.type === 'CREDIT').reduce((s, l) => s + l.amount, 0);
        return debits === credits;
      }
    }
    ```
