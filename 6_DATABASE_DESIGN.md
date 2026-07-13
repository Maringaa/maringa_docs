# Database Design Document

## Project: Maringa
**Version:** 1.0.0  
**Date:** July 10, 2026  

---

## 1. Multi-Database / Schema Architecture
To maintain loose coupling and support bounded contexts, each microservice owns its database. In practice, this is implemented using **PostgreSQL schemas** (e.g., `identity_schema`, `wallet_schema`, `ledger_schema`) or separate databases.

---

## 2. Core Schemas

### 2.1 Double-Entry Ledger Schema (`ledger_schema`)
This is the immutable heart of Maringa. It does not store balances directly. Balances are derived from journal entries.

```mermaid
erDiagram
    LEDGER ||--o{ JOURNAL_ENTRY : contains
    JOURNAL_ENTRY ||--|{ TRANSACTION_LINE : contains
    ACCOUNT ||--o{ TRANSACTION_LINE : records

    LEDGER {
        uuid id PK
        string name
        uuid organization_id
        timestamp created_at
    }

    ACCOUNT {
        uuid id PK
        uuid ledger_id FK
        string code "e.g., 1000-CASH, 2000-AR"
        string name
        string type "ASSET | LIABILITY | EQUITY | REVENUE | EXPENSE"
        string currency "NGN | USDC"
        timestamp created_at
    }

    JOURNAL_ENTRY {
        uuid id PK
        uuid ledger_id FK
        string description
        string correlation_id UK "For mapping to payments/escrow"
        timestamp posted_at
        timestamp created_at
    }

    TRANSACTION_LINE {
        uuid id PK
        uuid journal_entry_id FK
        uuid account_id FK
        numeric amount "18 digits precision, 4 decimal places"
        string type "DEBIT | CREDIT"
        timestamp created_at
    }
```

#### SQL DDL Schema Example
```sql
CREATE SCHEMA ledger_schema;

CREATE TABLE ledger_schema.ledgers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    organization_id UUID NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE ledger_schema.accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ledger_id UUID REFERENCES ledger_schema.ledgers(id),
    code VARCHAR(50) NOT NULL,
    name VARCHAR(255) NOT NULL,
    type VARCHAR(50) NOT NULL CHECK (type IN ('ASSET', 'LIABILITY', 'EQUITY', 'REVENUE', 'EXPENSE')),
    currency VARCHAR(10) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(ledger_id, code)
);

CREATE TABLE ledger_schema.journal_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ledger_id UUID REFERENCES ledger_schema.ledgers(id),
    description TEXT,
    correlation_id VARCHAR(255) UNIQUE NOT NULL,
    posted_at TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE ledger_schema.transaction_lines (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    journal_entry_id UUID REFERENCES ledger_schema.journal_entries(id) ON DELETE CASCADE,
    account_id UUID REFERENCES ledger_schema.accounts(id),
    amount NUMERIC(18, 4) NOT NULL CHECK (amount > 0),
    type VARCHAR(10) NOT NULL CHECK (type IN ('DEBIT', 'CREDIT')),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Indices for rapid querying
CREATE INDEX idx_lines_account ON ledger_schema.transaction_lines(account_id);
CREATE INDEX idx_journal_posted ON ledger_schema.journal_entries(posted_at);
```

### 2.2 Wallet Schema (`wallet_schema`)
Manages business wallets and balances.

```sql
CREATE SCHEMA wallet_schema;

CREATE TABLE wallet_schema.wallets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    type VARCHAR(50) NOT NULL CHECK (type IN ('TREASURY', 'SETTLEMENT', 'ESCROW', 'TAX')),
    name VARCHAR(255) NOT NULL,
    stellar_address VARCHAR(56) UNIQUE, -- Stellar public G-address
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE wallet_schema.balances (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    wallet_id UUID REFERENCES wallet_schema.wallets(id) ON DELETE CASCADE,
    currency VARCHAR(10) NOT NULL,
    available_balance NUMERIC(18, 4) NOT NULL DEFAULT 0.0000 CHECK (available_balance >= 0),
    reserved_balance NUMERIC(18, 4) NOT NULL DEFAULT 0.0000 CHECK (reserved_balance >= 0),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(wallet_id, currency)
);
```

---

## 3. Database Isolation Levels & Lock Strategies
*   **Default Isolation:** `Read Committed` for general read/write services.
*   **Ledger Ingestion & Updates:** Uses `Serializable` isolation or explicit row locks (`SELECT FOR UPDATE` on `wallet_schema.balances`) during double-entry postings to prevent race conditions and ensure balances never desynchronize.
*   **Optimistic Concurrency Control:** Balances include a version counter or `updated_at` filter to verify that a row has not been modified since it was loaded.
