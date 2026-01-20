# Events & Logging

This guide covers how to emit events and manage note emissions in Aztec contracts.

## Event Types

In Aztec, there are two main ways to log information:
1. **Events**: Structured data emitted for indexing (like EVM events)
2. **Note Emissions**: Required when creating/modifying private notes

---

## Defining Events

### Event Declaration

```rust
#[event]
struct Transfer {
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
}

#[event]
struct EntryCreated {
    entity_id: Field,
    outcome: u8,
    amount: u128,
    entry_id: Field,
    commitment: Field,
}

#[event]
struct EntitySettled {
    entity_id: Field,
    winning_outcome: u8,
    total_pool: u128,
}
```

### Event Field Types

Events can contain:
- `Field` - For hashes, IDs
- `u8, u32, u64, u128` - Numeric values
- `AztecAddress` - Addresses
- `bool` - Boolean flags

---

## Emitting Events

### In Private Context

```rust
use aztec::prelude::emit_event_in_private;
use aztec::note::messaging::MessageDelivery;

#[external("private")]
fn create_entry(
    from: AztecAddress,
    entity_id: Field,
    outcome: u8,
    amount: u128,
) {
    // ... entry logic ...

    // Emit event
    emit_event_in_private(
        EntryCreated {
            entity_id,
            outcome,
            amount,
            entry_id,
            commitment,
        },
        &mut context,
        from,                                    // Event owner
        MessageDelivery.UNCONSTRAINED_ONCHAIN,   // Delivery method
    );
}
```

### Message Delivery Options

| Option | Description | Use Case |
|--------|-------------|----------|
| `UNCONSTRAINED_ONCHAIN` | No proof required, visible on-chain | Regular events |
| `CONSTRAINED_ONCHAIN` | Proof required, visible on-chain | Note emissions |

For standard events, use `UNCONSTRAINED_ONCHAIN`.

---

## Note Emissions

When creating or modifying private notes, you must emit them:

### Creating Notes

```rust
#[external("private")]
fn mint_private(to: AztecAddress, amount: u128) {
    let note = UintNote::new(amount, to);

    // Insert and emit the note
    storage.private_balances.at(to)
        .insert(note)
        .emit(to, MessageDelivery.CONSTRAINED_ONCHAIN);
}
```

### Spending Notes (with change)

```rust
#[external("private")]
fn transfer_private(from: AztecAddress, to: AztecAddress, amount: u128) {
    // Spend from sender (creates change note if needed)
    let spent = storage.private_balances.at(from).sub(from, amount);
    spent.emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);

    // Create note for recipient
    let received = storage.private_balances.at(to).add(to, amount);
    received.emit(to, MessageDelivery.CONSTRAINED_ONCHAIN);
}
```

### Custom Note Emissions

```rust
#[external("private")]
fn create_record(from: AztecAddress, entity_id: Field, amount: u128) {
    let entry_note = EntryNote::new(
        from,
        entity_id,
        outcome,
        amount,
        entry_id,
        commitment,
        randomness,
        block_number,
    );

    // Insert custom note and emit
    storage.user_entries.at(from)
        .insert(entry_note)
        .emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);
}
```

---

## Common Patterns

### Event + Note Emission

Often you want both an event (for indexing) and note emission (for state):

```rust
#[external("private")]
fn create_entry(from: AztecAddress, entity_id: Field, outcome: u8, amount: u128) {
    let entry_id = generate_unique_id();
    let commitment = compute_commitment(from, entity_id, outcome, amount);

    // 1. Create and emit the note (state change)
    let entry_note = EntryNote::new(from, entity_id, outcome, amount, entry_id, commitment, randomness, block_number);
    storage.user_entries.at(from)
        .insert(entry_note)
        .emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);

    // 2. Emit event (for indexing/UI)
    emit_event_in_private(
        EntryCreated { entity_id, outcome, amount, entry_id, commitment },
        &mut context,
        from,
        MessageDelivery.UNCONSTRAINED_ONCHAIN,
    );
}
```

### Transfer Event Pattern

```rust
#[event]
struct Transfer {
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
}

#[external("private")]
fn transfer_private(from: AztecAddress, to: AztecAddress, amount: u128, _nonce: Field) {
    _validate_from_private::<4>(&mut context, from);

    // Update balances
    let spent = storage.private_balances.at(from).sub(from, amount);
    spent.emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);

    let received = storage.private_balances.at(to).add(to, amount);
    received.emit(to, MessageDelivery.CONSTRAINED_ONCHAIN);

    // Emit transfer event
    emit_event_in_private(
        Transfer { from, to, amount },
        &mut context,
        from,
        MessageDelivery.UNCONSTRAINED_ONCHAIN,
    );
}
```

### Approval Event Pattern

```rust
#[event]
struct Approval {
    owner: AztecAddress,
    spender: AztecAddress,
    amount: u128,
}

// Note: In Aztec, approvals use AuthWit rather than approval storage
// Events can still be emitted for indexing purposes
```

---

## Cross-Chain Event Payloads

When sending data cross-chain (e.g., via Bridge), you often need to serialize event data:

```rust
#[external("private")]
fn send_entry_cross_chain(
    entity_id: Field,
    entry_id: Field,
    outcome: u8,
    amount: u128,
) {
    // Encode payload for cross-chain message
    let mut payload: [u8; 100] = [0; 100];

    // Message type (ENTRY = 0x01)
    payload[0] = 0x01;

    // Encode outcome
    payload[1] = outcome;

    // Encode entity_id (31 bytes, little endian)
    let entity_bytes = entity_id.to_le_bytes::<31>();
    for i in 0..31 {
        payload[2 + i] = entity_bytes[i];
    }

    // Encode entry_id (31 bytes, little endian)
    let entry_bytes = entry_id.to_le_bytes::<31>();
    for i in 0..31 {
        payload[33 + i] = entry_bytes[i];
    }

    // Encode amount (compressed)
    let amount_bytes = compress_amount(amount);
    // ... copy to payload

    // Send via Bridge
    Bridge::at(bridge_address)
        .publish_message_in_private(1, payload, 0, 2, sender, 0)
        .call(&mut context);
}
```

---

## Important Rules

### 1. Always Emit Note Changes

```rust
// GOOD - Note is emitted
storage.balances.at(owner)
    .insert(note)
    .emit(owner, MessageDelivery.CONSTRAINED_ONCHAIN);

// BAD - Note not emitted, won't be stored!
storage.balances.at(owner).insert(note);
```

### 2. Use Correct Delivery for Purpose

```rust
// Events (for indexing): UNCONSTRAINED_ONCHAIN
emit_event_in_private(event, ctx, owner, MessageDelivery.UNCONSTRAINED_ONCHAIN);

// Notes (state changes): CONSTRAINED_ONCHAIN
note_emission.emit(owner, MessageDelivery.CONSTRAINED_ONCHAIN);
```

### 3. Event Owner Should Be Relevant

```rust
// Good - sender is the event owner
emit_event_in_private(Transfer { from, to, amount }, ctx, from, ...);

// Good - for entity events, use entity owner or relevant party
emit_event_in_private(EntitySettled { entity_id, ... }, ctx, entity_owner, ...);
```

---

## Best Practices

### 1. Define Events at Contract Level

```rust
#[aztec]
pub contract MyContract {
    // Define all events at top
    #[event]
    struct Created { ... }

    #[event]
    struct Updated { ... }

    #[event]
    struct Deleted { ... }

    // Then storage and functions
}
```

### 2. Include Relevant IDs in Events

```rust
#[event]
struct EntryCreated {
    entity_id: Field,     // Which entity
    entry_id: Field,      // Unique identifier
    outcome: u8,          // Outcome value
    amount: u128,         // How much
    commitment: Field,    // Cryptographic commitment
}
```

### 3. Keep Events Minimal but Useful

```rust
// Good - essential information
#[event]
struct Transfer {
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
}

// Bad - too much information
#[event]
struct Transfer {
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
    block_number: u32,
    timestamp: u64,
    transaction_hash: Field,
    from_balance_before: u128,
    from_balance_after: u128,
    // ...
}
```

### 4. Document Event Usage

```rust
/// Emitted when a user creates an entry
/// @notice Indexed by entity_id and entry_id
/// @dev commitment = hash(owner, entity_id, outcome, amount)
#[event]
struct EntryCreated {
    entity_id: Field,
    outcome: u8,
    amount: u128,
    entry_id: Field,
    commitment: Field,
}
```

---

## Querying Events

Events are queried off-chain using the Aztec SDK:

```typescript
// Example: Query EntryCreated events for an entity
const events = await pxe.getUnencryptedLogs({
  contractAddress: vaultAddress,
  eventSelector: EventSelector.fromSignature('EntryCreated(Field,u8,u128,Field,Field)'),
});

// Filter by entity_id
const entityEntries = events.filter(e => e.entity_id === targetEntityId);
```

---

Next: [Auth Patterns](./07-auth-patterns.md)
