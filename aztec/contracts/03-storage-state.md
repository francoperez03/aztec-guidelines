# Storage & State

This guide covers how to manage public and private state in Aztec contracts.

## Storage Declaration

All state variables are declared in a `#[storage]` struct:

```rust
#[storage]
struct Storage<Context> {
    // Public immutable (set once in constructor)
    name: PublicImmutable<FieldCompressedString, Context>,
    admin: PublicImmutable<AztecAddress, Context>,

    // Public mutable (read/write)
    total_supply: PublicMutable<u128, Context>,
    balances: Map<AztecAddress, PublicMutable<u128, Context>, Context>,

    // Private state (notes)
    private_balances: Map<AztecAddress, PrivateSet<UintNote, Context>, Context>,
}
```

---

## Public State

### PublicImmutable

Set once, never changes. Use for configuration and metadata.

```rust
use aztec::prelude::PublicImmutable;

// Declaration
admin: PublicImmutable<AztecAddress, Context>,
name: PublicImmutable<FieldCompressedString, Context>,
decimals: PublicImmutable<u8, Context>,

// Initialize (only in #[initializer] function)
#[external("public")]
#[initializer]
fn constructor(admin: AztecAddress, name: str<31>) {
    storage.admin.initialize(admin);
    storage.name.initialize(FieldCompressedString::from_string(name));
    storage.decimals.initialize(18);
}

// Read (anywhere)
let admin = storage.admin.read();
```

### PublicMutable

Read/write public state.

```rust
use aztec::prelude::PublicMutable;

// Declaration
total_supply: PublicMutable<u128, Context>,
is_paused: PublicMutable<bool, Context>,

// Write (in public functions)
#[external("public")]
fn mint(amount: u128) {
    let current = storage.total_supply.read();
    storage.total_supply.write(current + amount);
}

// Read
let supply = storage.total_supply.read();
```

---

## Private Immutable State

### SinglePrivateImmutable

For storing a single private note that is set once and never changes. Common for account contracts storing public keys or credentials.

```rust
use aztec::state_vars::SinglePrivateImmutable;

// Declaration
#[storage]
struct Storage<Context> {
    signing_public_key: SinglePrivateImmutable<EcdsaPublicKeyNote, Context>,
}

// Initialize in constructor (only once)
#[external("private")]
#[initializer]
fn constructor(signing_pub_key_x: [u8; 32], signing_pub_key_y: [u8; 32]) {
    let pub_key_note = EcdsaPublicKeyNote::new(signing_pub_key_x, signing_pub_key_y);

    // Initialize and emit the note
    storage.signing_public_key
        .initialize(pub_key_note)
        .emit(context.msg_sender(), MessageDelivery.CONSTRAINED_ONCHAIN);
}

// Read the note (in private functions)
#[external("private")]
fn verify_signature(message_hash: Field) -> bool {
    let public_key = storage.signing_public_key.get_note();
    // Use public_key.x and public_key.y for verification
}
```

### When to Use SinglePrivateImmutable

| Use Case | Storage Type |
|----------|--------------|
| Public key for account contracts | `SinglePrivateImmutable` |
| One-time credentials | `SinglePrivateImmutable` |
| Configuration that never changes | `SinglePrivateImmutable` |
| Balances (change over time) | `PrivateSet` |
| Multiple notes per user | `PrivateSet` |

### Key Differences from PrivateSet

```rust
// SinglePrivateImmutable: One note, set once
signing_key: SinglePrivateImmutable<KeyNote, Context>,

// PrivateSet: Multiple notes, add/remove anytime
balances: Map<AztecAddress, PrivateSet<UintNote, Context>, Context>,
```

---

## Private State

Private state uses "notes" - encrypted data only visible to owners.

### PrivateSet

Collection of notes for a user:

```rust
use aztec::prelude::PrivateSet;
use uint_note::UintNote;

// Declaration
user_notes: Map<AztecAddress, PrivateSet<UintNote, Context>, Context>,

// Insert a note (in private function)
#[external("private")]
fn deposit(owner: AztecAddress, amount: u128) {
    let note = UintNote::new(amount, owner);
    storage.user_notes.at(owner)
        .insert(note)
        .emit(owner, MessageDelivery.CONSTRAINED_ONCHAIN);
}

// Read notes (in unconstrained function)
#[external("utility")]
unconstrained fn get_balance(owner: AztecAddress) -> u128 {
    let notes = storage.user_notes.at(owner);
    // Sum all notes
    notes.balance_of()
}
```

### Custom BalanceSet Wrapper

For optimized balance management:

```rust
// types/balance_set.nr
use aztec::prelude::{AztecAddress, PrivateSet};
use aztec::context::{PrivateContext, UtilityContext};
use uint_note::UintNote;

pub struct BalanceSet<Context> {
    pub set: PrivateSet<UintNote, Context>,
}

impl BalanceSet<&mut PrivateContext> {
    // Add to balance
    pub fn add(self, owner: AztecAddress, addend: u128) -> OuterNoteEmission<UintNote> {
        let mut addend_note = UintNote::new(addend, owner);
        self.set.insert(addend_note)
    }

    // Subtract from balance
    pub fn sub(self, owner: AztecAddress, subtrahend: u128) -> OuterNoteEmission<UintNote> {
        self.set.pop_notes(
            NoteGetterOptions::new()
                .select(UintNote::properties().value, Comparator.GTE, subtrahend)
                .set_limit(1)
        );
        // Handle change...
    }
}

impl BalanceSet<UtilityContext> {
    // Read total balance
    pub unconstrained fn balance_of(self) -> u128 {
        self.set.sum()
    }
}
```

---

## Map Storage

### Simple Map

```rust
use aztec::prelude::Map;

// Declaration
balances: Map<AztecAddress, PublicMutable<u128, Context>, Context>,
processed: Map<Field, PublicMutable<bool, Context>, Context>,

// Usage
let balance = storage.balances.at(user).read();
storage.balances.at(user).write(new_balance);

let is_processed = storage.processed.at(entry_id).read();
storage.processed.at(entry_id).write(true);
```

### Nested Maps

```rust
// Declaration (user -> entity -> amount)
user_entity_entries: Map<AztecAddress, Map<Field, PublicMutable<u128, Context>, Context>, Context>,

// Usage
let entry_amount = storage.user_entity_entries.at(user).at(entity_id).read();
storage.user_entity_entries.at(user).at(entity_id).write(amount);
```

### Map with Private State

```rust
// Private notes per user
private_balances: Map<AztecAddress, PrivateSet<UintNote, Context>, Context>,

// Custom notes per user
user_entries: Map<AztecAddress, PrivateSet<EntryNote, Context>, Context>,

// Usage in private function
storage.user_entries.at(from)
    .insert(entry_note)
    .emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);
```

---

## Context Types

Different functions have access to different contexts:

### PrivateContext

Available in `#[external("private")]` functions:

```rust
#[external("private")]
fn private_transfer(from: AztecAddress, to: AztecAddress, amount: u128) {
    // Can read private state
    let notes = storage.private_balances.at(from);

    // Can get caller
    let sender = context.msg_sender().unwrap();

    // Can get contract address
    let this = context.this_address();

    // Can get block info
    let block = context.anchor_block_header.global_variables.block_number;
}
```

### PublicContext

Available in `#[external("public")]` functions:

```rust
#[external("public")]
fn public_transfer(from: AztecAddress, to: AztecAddress, amount: u128) {
    // Can read/write public state
    let balance = storage.public_balances.at(from).read();
    storage.public_balances.at(to).write(balance + amount);

    // Can get caller
    let sender = context.msg_sender().unwrap();
}
```

### UtilityContext

Available in `unconstrained` functions (read-only):

```rust
#[external("utility")]
unconstrained fn get_balance(owner: AztecAddress) -> u128 {
    // Can read public state
    storage.public_balances.at(owner).read()
}
```

---

## State Access Patterns

### Reading Public State

```rust
// In public function
let value = storage.my_value.read();

// In view function
#[view]
fn get_value() -> u128 {
    storage.my_value.read()
}

// In utility function
unconstrained fn query_value() -> u128 {
    storage.my_value.read()
}
```

### Writing Public State

```rust
// Only in public functions (not view, not private)
#[external("public")]
fn update_value(new_value: u128) {
    storage.my_value.write(new_value);
}
```

### Reading Private State

```rust
// In private function - get notes to spend
#[external("private")]
fn spend(owner: AztecAddress, amount: u128) {
    let notes = storage.private_balances.at(owner);
    // Use NoteGetterOptions to select notes
}

// In utility function - sum all notes
unconstrained fn balance_of(owner: AztecAddress) -> u128 {
    storage.private_balances.at(owner).balance_of()
}
```

### Writing Private State (Notes)

```rust
// Insert new note
storage.private_balances.at(owner)
    .insert(note)
    .emit(owner, MessageDelivery.CONSTRAINED_ONCHAIN);

// Nullify note (mark as spent)
storage.private_balances.at(owner)
    .pop_notes(options);  // Returns and nullifies notes
```

---

## Note Lifecycle

1. **Create**: Insert note into PrivateSet
2. **Read**: Query notes in utility functions
3. **Spend**: Pop notes (nullify) when using value
4. **Change**: Create new note with remaining value

```rust
#[external("private")]
fn transfer(from: AztecAddress, to: AztecAddress, amount: u128) {
    // 1. Spend notes from sender
    let spent = storage.private_balances.at(from)
        .sub(from, amount);
    spent.emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);

    // 2. Create note for recipient
    let received = storage.private_balances.at(to)
        .add(to, amount);
    received.emit(to, MessageDelivery.CONSTRAINED_ONCHAIN);
}
```

---

## Best Practices

### 1. Initialize Immutables in Constructor

```rust
#[initializer]
fn constructor(admin: AztecAddress) {
    storage.admin.initialize(admin);
    // Only place to set PublicImmutable
}
```

### 2. Use Maps for User-Specific Data

```rust
// Good - each user has own storage
balances: Map<AztecAddress, PublicMutable<u128, Context>, Context>,

// Bad - single value for all
balance: PublicMutable<u128, Context>,
```

### 3. Always Emit Note Changes

```rust
// Good - note change is emitted
storage.notes.at(owner)
    .insert(note)
    .emit(owner, MessageDelivery.CONSTRAINED_ONCHAIN);

// Bad - note not emitted, won't be stored
storage.notes.at(owner).insert(note);
```

### 4. Choose Correct MessageDelivery

```rust
// CONSTRAINED_ONCHAIN - Creates proof, more secure
.emit(owner, MessageDelivery.CONSTRAINED_ONCHAIN);

// UNCONSTRAINED_ONCHAIN - No proof, for events only
emit_event_in_private(event, &mut context, owner, MessageDelivery.UNCONSTRAINED_ONCHAIN);
```

### 5. Use Utility Functions for Reads

```rust
// Good - efficient read-only query
#[external("utility")]
unconstrained fn get_balance(owner: AztecAddress) -> u128 {
    storage.balances.at(owner).read()
}

// Bad - unnecessary proof generation
#[external("public")]
fn get_balance(owner: AztecAddress) -> u128 {
    storage.balances.at(owner).read()
}
```

---

## Common Patterns

### Track Processed Items

```rust
processed_entries: Map<Field, PublicMutable<bool, Context>, Context>,

fn process_entry(entry_id: Field) {
    assert(!storage.processed_entries.at(entry_id).read(), "already processed");
    storage.processed_entries.at(entry_id).write(true);
    // process...
}
```

### Counter Pattern

```rust
next_id: PublicMutable<u64, Context>,

fn get_next_id() -> u64 {
    let id = storage.next_id.read();
    storage.next_id.write(id + 1);
    id
}
```

### Owner List Pattern

```rust
// Track all owners who have balance
owners: Map<AztecAddress, PublicMutable<bool, Context>, Context>,
owner_count: PublicMutable<u64, Context>,

fn add_owner(owner: AztecAddress) {
    if !storage.owners.at(owner).read() {
        storage.owners.at(owner).write(true);
        let count = storage.owner_count.read();
        storage.owner_count.write(count + 1);
    }
}
```

---

Next: [Functions](./04-functions.md)
