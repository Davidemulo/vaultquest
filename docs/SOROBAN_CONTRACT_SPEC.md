# Soroban Contract Specification: Drip Wave

## 1. Overview
This document specifies the architecture, storage schema, function boundaries, and events for the Soroban-native Drip Wave (VaultQuest) smart contracts.

The primary responsibility of the Soroban contract is to provide a cryptographically secure, on-chain source of truth for vault balances, user positions, and prize pool accounting. It deliberately excludes off-chain abstractions like recurring subscription schedules, relying instead on explicit `drip` operations.

## 2. Storage Model

The contract relies on `Persistent` and `Instance` storage.

### 2.1 Vault (Instance Storage)
Represents the global state of a prize pool.
- `admin`: `Address` — Admin with authority to manage the vault configuration.
- `token`: `Address` — The Stellar asset address accepted by the vault.
- `total_deposits`: `i128` — Total principal deposited across all users.
- `total_yield`: `i128` — Total yield generated and added to the prize pool.
- `prize_pool`: `i128` — Current available prize pool size.
- `status`: `u32` — State enum (0: Active, 1: Paused, 2: Closed).

### 2.2 User Position (Persistent Storage)
Keyed by `(VaultAddress, UserAddress)`.
- `principal_amount`: `i128` — User's deposited principal.
- `yield_earned`: `i128` — Yield distributed to this user (if applicable).
- `tickets_count`: `u64` — The user's weight for prize eligibility.
- `last_activity`: `u64` — Timestamp of the last `join`, `drip`, or `withdraw`.

### 2.3 Payout State (Persistent Storage)
Keyed by `PayoutId` or `(VaultAddress, UserAddress, RoundId)`.
- `amount`: `i128` — Prize amount won.
- `claimed`: `bool` — Whether the prize has been claimed.

## 3. Function Interfaces

### 3.1 `create`
**Signature:** `fn create(env: Env, admin: Address, token: Address) -> Result<(), Error>`
- **Behavior:** Initializes the instance storage for a new Vault/Drip Pool.
- **Invariants:** Cannot be called twice.
- **Failure Cases:** Reverts if already initialized.

### 3.2 `join`
**Signature:** `fn join(env: Env, user: Address, amount: i128) -> Result<(), Error>`
- **Behavior:** Deposits the `amount` of the vault's token from the `user` into the vault. Creates or updates the user position.
- **Invariants:** User's `principal_amount` increases by `amount`. `total_deposits` increases by `amount`.
- **Failure Cases:** Reverts if vault is paused/closed, if amount is <= 0, or if user lacks allowance/balance.

### 3.3 `drip`
**Signature:** `fn drip(env: Env, user: Address, amount: i128) -> Result<(), Error>`
- **Behavior:** Adds funds to an existing position. Often called by off-chain bots authorized by the user, or directly by the user.
- **Invariants:** Target user must have an active position.
- **Failure Cases:** Reverts if position does not exist.

### 3.4 `claim`
**Signature:** `fn claim(env: Env, user: Address, payout_id: u64) -> Result<(), Error>`
- **Behavior:** Allows a user to claim their won prize. Transfers token to the user and marks payout as claimed.
- **Invariants:** Payout must exist and belong to the `user`. `prize_pool` decreases by `amount`.
- **Failure Cases:** Reverts if payout is already claimed, doesn't exist, or user is incorrect.

### 3.5 `withdraw`
**Signature:** `fn withdraw(env: Env, user: Address, amount: i128) -> Result<(), Error>`
- **Behavior:** Withdraws the specified amount of principal back to the user. Updates `tickets_count` proportionally.
- **Invariants:** User must have at least `amount` in `principal_amount`. `total_deposits` decreases.
- **Failure Cases:** Reverts if requested amount > principal, or if vault lacks liquidity.

## 4. Events
To ensure off-chain indexers and backends can reconcile state, the contract emits:
- `["Vault", "created", vault_id]`
- `["Vault", "joined", vault_id, user, amount]`
- `["Vault", "dripped", vault_id, user, amount]`
- `["Vault", "withdrawn", vault_id, user, amount]`
- `["Vault", "prize_awarded", vault_id, user, amount, payout_id]`
- `["Vault", "prize_claimed", vault_id, user, payout_id]`

## 5. Errors
- `AlreadyInitialized`
- `NotInitialized`
- `VaultPaused`
- `InsufficientBalance`
- `Unauthorized`
- `InvalidAmount`
- `PayoutNotFound`
- `PayoutAlreadyClaimed`

## 6. Assumptions and Upgradability
- **Tokens:** Assumes standard Soroban token interfaces (SAC).
- **Time:** Relies on ledger timestamps for epochs/cadence checks.
- **Upgradability:** The contract will implement Soroban's standard upgradability (`env.deployer().update_current_contract_wasm()`) protected by the `admin` address.
