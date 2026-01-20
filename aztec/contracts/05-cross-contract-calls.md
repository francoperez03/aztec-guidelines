# Cross-Contract Calls

This guide covers how to call other contracts from Aztec Noir.

## Overview

In Aztec, cross-contract calls work differently depending on context:
- **Private → Private**: Direct `.call()` - immediate execution
- **Private → Public**: `.enqueue()` - deferred execution
- **Public → Public**: Direct `.call()` - immediate execution

---

## Importing External Contracts

### In Nargo.toml

```toml
[dependencies]
# Local contracts in workspace
token = { path = "../token_contract" }
vault = { path = "../vault" }

# External protocol contracts
bridge = { path = "../bridge" }
```

### In Contract Code

```rust
// Import the contract interface
use dep::token::Token;
use dep::vault::Vault;
use dep::bridge::Bridge;
```

---

## Contract References

### Getting a Contract Reference

```rust
// Reference to another contract at specific address
let token_ref = Token::at(token_address);
let vault_ref = Vault::at(vault_address);

// Reference to self
let self_ref = MyContract::at(context.this_address());
```

### Reading Contract Address from Storage

```rust
#[storage]
struct Storage<Context> {
    token_address: PublicImmutable<AztecAddress, Context>,
}

// In function
let token = Token::at(storage.token_address.read());
```

---

## Call Patterns

### Private → Private (.call)

Private functions calling other private functions use `.call()`:

```rust
#[external("private")]
fn deposit_private(from: AztecAddress, amount: u128, _nonce: Field) {
    // Call another contract's private function
    Token::at(storage.token_address.read())
        .transfer_private_to_private(from, context.this_address(), amount, _nonce)
        .call(&mut context);

    // Continue with local logic
    let note = DepositNote::new(from, amount);
    storage.deposits.at(from).insert(note);
}
```

### Private → Public (.enqueue)

Private functions scheduling public execution use `.enqueue()`:

```rust
#[external("private")]
fn transfer_private_to_public(
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
    _nonce: Field,
) {
    // Validate and spend private notes
    _validate_from_private::<4>(&mut context, from);
    let spent = storage.private_balances.at(from).sub(from, amount);
    spent.emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);

    // Enqueue public balance update (executed later in public phase)
    Token::at(context.this_address())
        .increase_public_balance_internal(to, amount)
        .enqueue(&mut context);
}
```

### Public → Public (.call)

Public functions calling other public functions use `.call()`:

```rust
#[external("public")]
fn deposit_public(from: AztecAddress, amount: u128, _nonce: Field) {
    // Call another contract's public function
    Token::at(storage.token_address.read())
        .transfer_public_to_public(from, context.this_address(), amount, _nonce)
        .call(&mut context);

    // Update local state
    let current = storage.deposits.at(from).read();
    storage.deposits.at(from).write(current + amount);
}
```

---

## Self-Calls

### Calling Internal Functions

```rust
// Internal function (only callable from within contract)
#[external("public")]
#[internal]
fn update_total_internal(amount: u128) {
    let current = storage.total.read();
    storage.total.write(current + amount);
}

// Private function that needs public state update
#[external("private")]
fn process_deposit(amount: u128) {
    // ... private logic ...

    // Enqueue internal public call
    MyContract::at(context.this_address())
        .update_total_internal(amount)
        .enqueue(&mut context);
}
```

---

## Cross-Chain Calls (Bridge)

### Publishing Messages

```rust
#[external("private")]
fn send_cross_chain_message(
    payload: [u8; 100],
    consistency_level: u8,
    _nonce: Field,
) {
    let sender = context.msg_sender().unwrap();

    // Call Bridge to publish message
    Bridge::at(storage.bridge_address.read())
        .publish_message_in_private(
            1,                    // portal_id
            payload,              // message payload
            0,                    // sequence (0 for auto)
            consistency_level,    // finality level
            sender,               // message sender
            _nonce,               // authwit nonce
        )
        .call(&mut context);
}
```

### Complete Cross-Chain Flow Example

```rust
#[external("private")]
fn create_entry(
    entity_id: Field,
    outcome: u8,
    amount: u128,
    _nonce: Field,
) {
    let from = context.msg_sender().unwrap();

    // 1. Transfer tokens to vault
    Token::at(storage.token_address.read())
        .transfer_private_to_private(from, context.this_address(), amount, _nonce)
        .call(&mut context);

    // 2. Create entry note
    let entry_id = generate_entry_id(entity_id, from, amount);
    let entry_note = EntryNote::new(from, entity_id, outcome, amount, entry_id);
    storage.entries.at(from).insert(entry_note)
        .emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);

    // 3. Encode cross-chain payload
    let payload = encode_entry_payload(entity_id, entry_id, outcome, amount);

    // 4. Send via Bridge
    Bridge::at(storage.bridge_address.read())
        .publish_message_in_private(1, payload, 0, 2, from, 0)
        .call(&mut context);
}
```

---

## Common Patterns

### Token Approval Flow

When a contract needs to spend user's tokens:

```rust
// User must first create AuthWit for the contract to spend tokens
// Then contract can call transfer on behalf of user

#[external("private")]
fn deposit(from: AztecAddress, amount: u128, _nonce: Field) {
    // This works because user created AuthWit
    Token::at(storage.token.read())
        .transfer_private_to_private(from, context.this_address(), amount, _nonce)
        .call(&mut context);
}
```

### Vault Deposit/Withdraw Pattern

```rust
// Deposit: user → vault
#[external("private")]
fn deposit_private(from: AztecAddress, amount: u128, _nonce: Field) {
    // Take tokens from user
    Token::at(storage.asset.read())
        .transfer_private_to_private(from, context.this_address(), amount, _nonce)
        .call(&mut context);

    // Credit shares to user
    storage.shares.at(from).add(from, calculate_shares(amount));
}

// Withdraw: vault → user
#[external("private")]
fn withdraw_private(from: AztecAddress, shares: u128, _nonce: Field) {
    // Burn user's shares
    storage.shares.at(from).sub(from, shares);

    // Transfer tokens to user
    let assets = calculate_assets(shares);
    Token::at(storage.asset.read())
        .transfer_private_to_private(context.this_address(), from, assets, 0)
        .call(&mut context);
}
```

### Multi-Step Cross-Contract Flow

```rust
#[external("private")]
fn complex_operation(from: AztecAddress, amount: u128, _nonce: Field) {
    // Step 1: Transfer tokens (private → private)
    Token::at(token_address)
        .transfer_private_to_private(from, context.this_address(), amount, _nonce)
        .call(&mut context);

    // Step 2: Process internally
    let processed_amount = process(amount);

    // Step 3: Update public state (private → public, enqueued)
    MyContract::at(context.this_address())
        .update_total_internal(processed_amount)
        .enqueue(&mut context);

    // Step 4: Notify other contract (private → private)
    Oracle::at(oracle_address)
        .record_operation(from, processed_amount, 0)
        .call(&mut context);
}
```

---

## Important Rules

### 1. Context Matching

| Caller Context | Target Context | Method |
|----------------|----------------|--------|
| Private | Private | `.call(&mut context)` |
| Private | Public | `.enqueue(&mut context)` |
| Public | Public | `.call(&mut context)` |
| Public | Private | ❌ Not allowed |

### 2. Enqueued Calls Execute Later

```rust
#[external("private")]
fn example() {
    // This executes NOW (in private phase)
    do_private_stuff();

    // This is SCHEDULED for later (public phase)
    MyContract::at(self)
        .public_stuff()
        .enqueue(&mut context);

    // This also executes NOW (before public_stuff!)
    more_private_stuff();
}
```

### 3. AuthWit for Spending Others' Tokens

```rust
// If from != caller, user must have created AuthWit
fn transfer_from_user(from: AztecAddress, amount: u128, _nonce: Field) {
    // This requires AuthWit if from != msg_sender
    Token::at(token)
        .transfer_private_to_private(from, to, amount, _nonce)
        .call(&mut context);
}
```

---

## Best Practices

### 1. Store Contract Addresses

```rust
#[storage]
struct Storage<Context> {
    token: PublicImmutable<AztecAddress, Context>,
    vault: PublicImmutable<AztecAddress, Context>,
}

// Don't hardcode addresses
let token = Token::at(storage.token.read());  // Good
let token = Token::at(AztecAddress::from_field(0x123...));  // Bad
```

### 2. Handle Failures

```rust
// Validate before calling
assert(!token_address.is_zero(), "token not configured");

// Check return values if applicable
let result = OtherContract::at(addr).function().call(&mut context);
assert(result.success, "external call failed");
```

### 3. Document External Dependencies

```rust
/// Deposits tokens into the vault
/// @dev Requires Token contract at storage.token
/// @dev User must have approved this contract via AuthWit
#[external("private")]
fn deposit(from: AztecAddress, amount: u128, _nonce: Field) {
    Token::at(storage.token.read())
        .transfer_private_to_private(from, context.this_address(), amount, _nonce)
        .call(&mut context);
}
```

### 4. Use Consistent Nonce Handling

```rust
// Pass _nonce through to external calls that need it
fn deposit(from: AztecAddress, amount: u128, _nonce: Field) {
    Token::at(token)
        .transfer(..., _nonce)  // Pass through
        .call(&mut context);
}

// Use 0 for calls where you are the owner
fn internal_transfer(amount: u128) {
    Token::at(token)
        .transfer(context.this_address(), recipient, amount, 0)  // We own it, nonce = 0
        .call(&mut context);
}
```

---

Next: [Events & Logging](./06-events-logging.md)
