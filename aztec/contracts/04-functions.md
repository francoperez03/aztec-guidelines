# Functions

This guide covers function patterns, decorators, and contexts in Aztec contracts.

## Function Decorators

### #[external("public")]

Public functions execute on-chain. Everyone can see inputs/outputs.

```rust
#[external("public")]
fn transfer_public(from: AztecAddress, to: AztecAddress, amount: u128) {
    // Runs on-chain
    // Can read/write public state
    // Cannot read private state
    let balance = storage.public_balances.at(from).read();
    assert(balance >= amount, "insufficient balance");

    storage.public_balances.at(from).write(balance - amount);
    storage.public_balances.at(to).write(
        storage.public_balances.at(to).read() + amount
    );
}
```

### #[external("private")]

Private functions execute off-chain with proofs. Inputs/outputs are hidden.

```rust
#[external("private")]
fn transfer_private(from: AztecAddress, to: AztecAddress, amount: u128, _nonce: Field) {
    // Runs off-chain, generates proof
    // Can read/write private state (notes)
    // Can enqueue public calls

    // Validate caller
    _validate_from_private::<4>(&mut context, from);

    // Spend from sender
    let spent = storage.private_balances.at(from).sub(from, amount);
    spent.emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);

    // Credit to recipient
    let received = storage.private_balances.at(to).add(to, amount);
    received.emit(to, MessageDelivery.CONSTRAINED_ONCHAIN);
}
```

### #[external("utility")]

Unconstrained read-only queries. No proofs, fast execution.

```rust
#[external("utility")]
unconstrained fn balance_of_private(owner: AztecAddress) -> u128 {
    // Read-only, no proof
    // Can read public and private state
    // Cannot write anything
    storage.private_balances.at(owner).balance_of()
}

#[external("utility")]
unconstrained fn get_entity_info(entity_id: Field) -> (u128, u128, bool) {
    let yes_total = storage.yes_totals.at(entity_id).read();
    let no_total = storage.no_totals.at(entity_id).read();
    let resolved = storage.resolved.at(entity_id).read();
    (yes_total, no_total, resolved)
}
```

---

## Special Decorators

### #[initializer]

Constructor function. Called once at deployment.

```rust
#[external("public")]
#[initializer]
fn constructor(
    name: str<31>,
    symbol: str<31>,
    decimals: u8,
    admin: AztecAddress,
) {
    // Initialize immutable state
    storage.name.initialize(FieldCompressedString::from_string(name));
    storage.symbol.initialize(FieldCompressedString::from_string(symbol));
    storage.decimals.initialize(decimals);
    storage.admin.initialize(admin);
}
```

### #[view]

Read-only function that cannot modify state.

```rust
#[external("public")]
#[view]
fn total_supply() -> u128 {
    storage.total_supply.read()
}

#[external("public")]
#[view]
fn balance_of_public(owner: AztecAddress) -> u128 {
    storage.public_balances.at(owner).read()
}
```

### #[internal]

Only callable from within the same contract.

```rust
#[external("public")]
#[internal]
fn increase_balance_internal(to: AztecAddress, amount: u128) {
    // Can only be called from this contract
    let current = storage.public_balances.at(to).read();
    storage.public_balances.at(to).write(current + amount);
}

// Usage: enqueue from private
#[external("private")]
fn deposit(to: AztecAddress, amount: u128) {
    // ... private logic ...

    // Enqueue internal public call
    MyContract::at(context.this_address())
        .increase_balance_internal(to, amount)
        .enqueue(&mut context);
}
```

### #[noinitcheck]

Skip initialization check for functions that don't need it. Improves performance for account contract entrypoints.

```rust
// Account contract entrypoint - doesn't need init check
#[external("private")]
#[noinitcheck]
fn entrypoint(app_payload: AppPayload, fee_payment_method: u8, cancellable: bool) {
    let actions = AccountActions::init(self.context, is_valid_impl);
    actions.entrypoint(app_payload, fee_payment_method, cancellable);
}

// Auth verification - also skips init check
#[external("private")]
#[noinitcheck]
#[view]
fn verify_private_authwit(inner_hash: Field) -> Field {
    let actions = AccountActions::init(self.context, is_valid_impl);
    actions.verify_private_authwit(inner_hash)
}
```

### #[nophasecheck]

Skip phase checking for specific functions. Used when transaction phases don't apply.

```rust
// Combined with noinitcheck for account entrypoints
#[external("private")]
#[noinitcheck]
#[nophasecheck]
fn entrypoint(app_payload: AppPayload, fee_payment_method: u8, cancellable: bool) {
    // Phase checking is skipped
    let actions = AccountActions::init(self.context, is_valid_impl);
    actions.entrypoint(app_payload, fee_payment_method, cancellable);
}
```

### Unsafe Blocks with Safety Comments

When using `unsafe` blocks, always document why the usage is safe:

```rust
#[external("private")]
#[initializer]
fn constructor(signing_pub_key_x: [u8; 32], signing_pub_key_y: [u8; 32]) {
    let pub_key_note = EcdsaPublicKeyNote::new(signing_pub_key_x, signing_pub_key_y);

    // Safety: get_sender_for_tags is unconstrained but the result
    // is only used for note delivery optimization, not for security
    let original_sender = unsafe { get_sender_for_tags().unwrap_or(self.address) };

    // Safety: set_sender_for_tags is unconstrained but only affects
    // which address receives the note delivery tag
    unsafe { set_sender_for_tags(self.address) };

    storage.signing_public_key
        .initialize(pub_key_note)
        .emit(context.msg_sender(), MessageDelivery.CONSTRAINED_ONCHAIN);

    // Restore original sender
    unsafe { set_sender_for_tags(original_sender) };
}
```

### Oracle Calls Pattern

Oracles require `unsafe` blocks since they're unconstrained:

```rust
use aztec::oracle::auth_witness::get_auth_witness;

#[contract_library_method]
fn is_valid_impl(context: &mut PrivateContext, outer_hash: Field) -> bool {
    // Load signature from oracle (unconstrained)
    // Safety: Auth witness is provided by the PXE and verified
    // cryptographically below - invalid signatures will fail verification
    let witness: [Field; 64] = unsafe { get_auth_witness(outer_hash) };

    let mut signature: [u8; 64] = [0; 64];
    for i in 0..64 {
        signature[i] = witness[i] as u8;
    }

    // Cryptographic verification (constrained)
    std::ecdsa_secp256k1::verify_signature(
        public_key.x,
        public_key.y,
        signature,
        message_hash,
    )
}
```

---

## Contract Library Methods

Reusable helper functions that can be used across the contract.

```rust
// Validation helper (private context)
#[contract_library_method]
fn _validate_from_private<let N: u32>(context: &mut PrivateContext, from: AztecAddress) {
    if (!from.eq(context.msg_sender().unwrap())) {
        assert_current_call_valid_authwit::<N>(context, from);
    }
}

// Validation helper (public context)
#[contract_library_method]
unconstrained fn _validate_from_public(context: &mut PublicContext, from: AztecAddress) {
    if (!from.eq(context.msg_sender().unwrap())) {
        assert_current_call_valid_authwit_public(context, from);
    }
}

// Admin check helper
#[contract_library_method]
fn _validate_admin(sender: AztecAddress, admin: AztecAddress) {
    assert(admin.eq(sender), "caller is not admin");
}

// Balance update helper
#[contract_library_method]
fn _increase_public_balance(
    balances: Map<AztecAddress, PublicMutable<u128, &mut PublicContext>, &mut PublicContext>,
    to: AztecAddress,
    amount: u128,
) {
    let current = balances.at(to).read();
    balances.at(to).write(current + amount);
}
```

---

## Parameter Conventions

### Standard Parameter Order

```rust
fn transfer(
    from: AztecAddress,      // 1. Source
    to: AztecAddress,        // 2. Destination
    amount: u128,            // 3. Amount/Value
    _nonce: Field,           // 4. AuthWit nonce (if needed)
)
```

### AuthWit Nonce Parameter

Functions that can be called on behalf of others use `_nonce`:

```rust
// The underscore prefix indicates it's for AuthWit
fn transfer(from: AztecAddress, to: AztecAddress, amount: u128, _nonce: Field) {
    // _nonce is used by AuthWit system, not directly in code
    _validate_from_private::<4>(&mut context, from);
    // ... transfer logic
}
```

### Parameter Count in Validation

```rust
// <N> = number of function parameters (including _nonce)
_validate_from_private::<4>(&mut context, from);  // 4 params: from, to, amount, _nonce
_validate_from_private::<3>(&mut context, from);  // 3 params: from, to, amount
```

---

## Context Access

### Getting Caller Address

```rust
// In any function type
let sender = context.msg_sender().unwrap();

// Check if caller is a specific address
assert(sender.eq(expected), "unauthorized");
```

### Getting Contract Address

```rust
let this = context.this_address();

// Use for self-calls
MyContract::at(context.this_address())
    .some_internal_function()
    .enqueue(&mut context);
```

### Getting Block Information

```rust
// In private context
let block_number = context.anchor_block_header.global_variables.block_number;
let timestamp = context.anchor_block_header.global_variables.timestamp;
```

---

## Function Patterns

### Public Transfer Pattern

```rust
#[external("public")]
fn transfer_public_to_public(
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
    _nonce: Field,
) {
    // 1. Validate caller
    _validate_from_public(&mut context, from);

    // 2. Check balance
    let from_balance = storage.public_balances.at(from).read();
    assert(from_balance >= amount, "insufficient balance");

    // 3. Update balances
    storage.public_balances.at(from).write(from_balance - amount);
    _increase_public_balance(storage.public_balances, to, amount);
}
```

### Private Transfer Pattern

```rust
#[external("private")]
fn transfer_private_to_private(
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
    _nonce: Field,
) {
    // 1. Validate caller
    _validate_from_private::<4>(&mut context, from);

    // 2. Spend from sender (decreases notes)
    let spent = storage.private_balances.at(from).sub(from, amount);
    spent.emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);

    // 3. Credit to recipient (creates note)
    let received = storage.private_balances.at(to).add(to, amount);
    received.emit(to, MessageDelivery.CONSTRAINED_ONCHAIN);
}
```

### Private to Public Pattern

```rust
#[external("private")]
fn transfer_private_to_public(
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
    _nonce: Field,
) {
    // 1. Validate caller
    _validate_from_private::<4>(&mut context, from);

    // 2. Spend private notes
    let spent = storage.private_balances.at(from).sub(from, amount);
    spent.emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);

    // 3. Enqueue public balance increase (executed later)
    Token::at(context.this_address())
        .increase_public_balance_internal(to, amount)
        .enqueue(&mut context);
}
```

### Mint Pattern

```rust
#[external("public")]
fn mint_to_public(to: AztecAddress, amount: u128) {
    // Only minter can mint
    _validate_minter(context.msg_sender().unwrap(), storage.minter.read());

    // Increase balance
    _increase_public_balance(storage.public_balances, to, amount);

    // Update total supply
    let supply = storage.total_supply.read();
    storage.total_supply.write(supply + amount);
}
```

---

## Error Handling

### Assert with Message

```rust
assert(condition, "error message");

// Common validations
assert(amount > 0, "amount must be positive");
assert(!address.is_zero(), "invalid address");
assert(balance >= amount, "insufficient balance");
assert(sender.eq(admin), "unauthorized");
```

### Custom Error Patterns

```rust
// Check and fail early
fn validate_entity(entity_id: Field) {
    let entity = storage.entities.at(entity_id).read();
    assert(!entity.settled, "entity already settled");
    assert(entity.expires_at > context.block_number(), "entity expired");
}
```

---

## Best Practices

### 1. Validate Early

```rust
fn transfer(from: AztecAddress, to: AztecAddress, amount: u128) {
    // Validate first
    assert(amount > 0, "amount must be positive");
    assert(!to.is_zero(), "invalid recipient");
    _validate_from_private::<3>(&mut context, from);

    // Then execute
    // ...
}
```

### 2. Use Helper Functions

```rust
// Good - reusable
#[contract_library_method]
fn _check_balance(balances: Map<...>, owner: AztecAddress, required: u128) {
    let balance = balances.at(owner).read();
    assert(balance >= required, "insufficient balance");
}

// Bad - duplicated inline
fn transfer1(...) {
    let balance = storage.balances.at(from).read();
    assert(balance >= amount, "insufficient balance");
}
fn transfer2(...) {
    let balance = storage.balances.at(from).read();
    assert(balance >= amount, "insufficient balance");
}
```

### 3. Consistent Parameter Order

```rust
// Good - consistent: from, to, amount, nonce
fn transfer(from, to, amount, _nonce)
fn deposit(from, to, amount, _nonce)
fn withdraw(from, to, amount, _nonce)

// Bad - inconsistent
fn transfer(from, to, amount)
fn deposit(to, from, amount)
fn withdraw(amount, from, to)
```

### 4. Name Internal Functions Clearly

```rust
// Good - clear intent
#[internal]
fn increase_public_balance_internal(to, amount)

#[internal]
fn complete_deposit_internal(to, amount)

// Bad - unclear
#[internal]
fn update(to, amount)
```

### 5. Document Complex Logic

```rust
/// Transfer tokens privately, handling note management
/// @param from Source address (must authorize or be caller)
/// @param to Destination address
/// @param amount Amount to transfer (in base units)
/// @param _nonce AuthWit nonce for authorization
#[external("private")]
fn transfer_private(from: AztecAddress, to: AztecAddress, amount: u128, _nonce: Field) {
    // ...
}
```

---

Next: [Cross-Contract Calls](./05-cross-contract-calls.md)
