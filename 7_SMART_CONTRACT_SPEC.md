# Smart Contract Specification Document

## Project: Maringa
**Version:** 1.0.0  
**Date:** July 10, 2026  

---

## 1. Blockchain Architecture: Stellar & Soroban
Maringa uses the **Stellar Network** for asset settlement (e.g., USDC, XLM, or tokenized fiat) via its WASM-based smart contract engine, **Soroban**. 
*   **On-Chain Boundary:** Financial custody, multisig release approvals, escrow states, and split execution logic.
*   **Off-Chain Boundary:** Organization details, transaction metadata, user identities, accounting ledgers, and notifications.

---

## 2. Soroban Storage Model
Soroban uses a strict storage model to control ledger bloat. Keys must specify storage type:
1.  **Persistent Storage:** Used for core state (e.g., Escrow contract details, balances, parameters). Storage fee must be periodically renewed.
2.  **Instance Storage:** Shared contract parameters, contract owner, token addresses. Shared with the contract WASM bytecode.
3.  **Temporary Storage:** Short-lived keys (e.g., transient authorization nonces). Cleaned up automatically upon expiry.

---

## 3. Escrow Smart Contract Interface

This contract locks funds and releases them upon milestones verification or arbitrated agreement.

### Rust Interface Outline
```rust
use soroban_sdk::{contract, contractimpl, Address, Env, String, Symbol, Vec};

#[contract]
pub struct EscrowContract;

#[contractimpl]
impl EscrowContract {
    /// Initializes the escrow contract
    pub fn initialize(
        env: Env,
        client: Address,
        contractor: Address,
        arbiter: Address,
        token: Address,
        total_amount: i128,
        milestones: u32,
    ) {
        // Core parameter initialization, save to instance storage
    }

    /// Deposits funds into the escrow (invoked by the client)
    pub fn deposit(env: Env, amount: i128) {
        // Transfers token from client to contract address
    }

    /// Releases a milestone percentage of funds (invoked by client or arbiter)
    pub fn release_milestone(env: Env, milestone_id: u32) {
        // Verifies caller (client.require_auth() or arbiter.require_auth())
        // Calculates share, transfers to contractor
        // Emits milestone_released event
    }

    /// Refunds remaining funds back to client (invoked by contractor or arbiter)
    pub fn refund(env: Env, amount: i128) {
        // Requires auth from contractor/arbiter, transfers to client
    }
}
```

---

## 4. Revenue Splitter Smart Contract Interface

This contract takes incoming token transfers and automatically splits them across predefined addresses in specific ratios (percentages).

### Rust Interface Outline
```rust
use soroban_sdk::{contract, contractimpl, Address, Env, Map, Vec};

#[contract]
pub struct RevenueSplitterContract;

#[contractimpl]
impl RevenueSplitterContract {
    /// Initializes splitter with array of recipients and shares (represented in basis points, e.g. 500 = 5%)
    pub fn initialize(
        env: Env,
        owner: Address,
        token: Address,
        shares: Map<Address, u32>,
    ) {
        // Validates total shares sum to 10000 (100.00%)
        // Saves configuration
    }

    /// Receives payment and splits it instantly to all recipients
    pub fn distribute(env: Env, sender: Address, amount: i128) {
        // Authenticates sender
        // Iterates through shares Map
        // Calculates share: (amount * recipient_share) / 10000
        // Executes token transfers from contract (or sender) to recipients
        // Emits revenue_split event
    }
}
```

---

## 5. Security Model & Authentication
1.  **Auth Invariant:** All mutating methods require explicit signature verification using Soroban's native `Address.require_auth()` framework.
2.  **Multisig Support:** Integrates with Stellar's native account multisig capabilities when executing operations from treasury accounts.
3.  **Reentrancy Protection:** Leverages Soroban's single-threaded, call-stack execution to avoid reentrancy vectors. State updates must always precede token transfer calls.
