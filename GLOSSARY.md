# Maringa Glossary

Key Stellar, Soroban, and double-entry accounting terms used across the Maringa repositories.

| Term | Definition |
| --- | --- |
| **Stroop** | The smallest unit of a Stellar asset (`1 XLM` or `1 USDC` = `10,000,000` stroops, i.e. 7 decimal places). |
| **Basis Points (bps)** | One hundredth of a percent (`1 bps = 0.01%`; `10,000 bps = 100.00%`), used by `RevenueSplitterContract`. |
| **Soroban** | Stellar's Rust/WASM smart contract runtime (`soroban-sdk` v26 in `maringaa_contract`). |
| **SAC (Stellar Asset Contract)** | Native Soroban token interface wrapping classic Stellar assets such as USDC or XLM. |
| **Double-Entry Ledger** | Accounting model where every `JournalEntry` has balanced `DEBIT` and `CREDIT` `TransactionLine`s (`sum(debits) == sum(credits)`). |
| **Idempotency Key (`X-Idempotency-Key`)** | Client-supplied UUID header preventing duplicate execution on retried `POST` requests. |
| **Milestone Escrow** | `EscrowContract` holding deposited funds and releasing them sequentially per milestone with arbiter refund support. |
