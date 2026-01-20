# Data Types

This guide covers the data types available in Aztec Noir contracts.

## Primitive Types

### Numeric Types

| Type | Size | Range | Use Case |
|------|------|-------|----------|
| `u8` | 8 bits | 0 to 255 | Flags, outcomes, small counters |
| `u32` | 32 bits | 0 to 4.2B | Block numbers, timestamps |
| `u64` | 64 bits | 0 to 18.4Q | Larger counters |
| `u128` | 128 bits | 0 to 340U | **Token amounts** (recommended) |
| `Field` | ~254 bits | Prime field | Hashes, identifiers, cryptographic ops |

### When to Use What

```rust
// Token amounts - ALWAYS use u128
pub amount: u128,

// Block numbers, timestamps
pub placed_at_block: u32,

// Boolean-like flags (0 or 1)
pub outcome: u8,  // 0 = NO, 1 = YES

// Hashes, unique identifiers, cryptographic values
pub entity_id: Field,
pub commitment: Field,
pub nullifier: Field,
```

### Field Type

`Field` is the native type in Noir - a prime field element (~254 bits). Use it for:
- Hashes and commitments
- Unique identifiers (entity_id, entry_id)
- Cryptographic operations
- When you need to perform arithmetic in proofs

```rust
// Creating Field values
let id: Field = 12345;
let hash: Field = std::hash::pedersen_hash([a, b, c]);

// Field arithmetic
let sum = a + b;
let product = a * b;

// Comparison
assert(id == expected_id);
```

---

## Address Types

### AztecAddress

Primary address type for Aztec. Use for all on-chain identities.

```rust
use aztec::prelude::AztecAddress;

// In storage
pub owner: AztecAddress,

// In function parameters
fn transfer(from: AztecAddress, to: AztecAddress) { }

// Common operations
let sender = context.msg_sender().unwrap();
let contract_addr = context.this_address();

// Comparison
assert(owner.eq(sender), "not owner");

// Zero check
assert(!owner.is_zero(), "invalid address");
```

### EthAddress

For Ethereum addresses (20 bytes). Used for cross-chain operations.

```rust
use aztec::protocol_types::address::EthAddress;

// In storage
pub recipient: EthAddress,

// Creating from Field
let eth_addr = EthAddress::from_field(recipient_field);

// Converting to Field (for cross-chain payloads)
let as_field: Field = eth_addr.to_field();
```

---

## String Types

### Fixed-Size Strings (str<N>)

For input parameters and constants:

```rust
// Function parameter (max 31 characters for single Field)
fn set_name(name: str<31>) {
    // Convert to compressed format for storage
    storage.name.initialize(FieldCompressedString::from_string(name));
}
```

### FieldCompressedString

For storing strings in public state (compressed into Field):

```rust
use compressed_string::FieldCompressedString;

// In storage
pub name: PublicImmutable<FieldCompressedString, Context>,
pub symbol: PublicImmutable<FieldCompressedString, Context>,

// Initialize
storage.name.initialize(FieldCompressedString::from_string(name));

// Read back
let stored_name = storage.name.read();
let name_string = stored_name.to_string();
```

---

## Custom Structs

### Basic Struct

```rust
use aztec::protocol_types::traits::{Deserialize, Packable, Serialize};
use std::meta::derive;

#[derive(Eq, Serialize, Deserialize, Packable)]
pub struct UserData {
    pub owner: AztecAddress,
    pub balance: u128,
    pub last_update: u32,
}

impl UserData {
    pub fn new(owner: AztecAddress, balance: u128, last_update: u32) -> Self {
        Self { owner, balance, last_update }
    }

    pub fn is_empty(self) -> bool {
        self.balance == 0
    }
}
```

### Required Derives for Storage

| Derive | Purpose |
|--------|---------|
| `Eq` | Enable equality comparison |
| `Serialize` | Convert to bytes for storage |
| `Deserialize` | Convert from bytes |
| `Packable` | Enable efficient storage packing |

---

## Note Types

Notes are encrypted private state. They form the foundation of privacy in Aztec.

### Standard UintNote

For simple numeric private values (like balances):

```rust
use uint_note::UintNote;

// Creating a note
let note = UintNote::new(amount, owner);

// Partial note (for commitments)
let commitment = UintNote::partial(
    owner,
    storage_slot,
    context,
    owner,
    completer_address,
);
```

### Custom Note Type

For complex private data:

```rust
use aztec::prelude::AztecAddress;
use aztec::protocol_types::traits::{Deserialize, Packable, Serialize};
use std::meta::derive;

#[derive(Eq, Serialize, Deserialize, Packable)]
#[note]  // <-- This macro makes it a note type
pub struct EntryNote {
    // Required: owner field for privacy
    pub owner: AztecAddress,

    // Custom fields
    pub entity_id: Field,
    pub outcome: u8,
    pub amount: u128,
    pub entry_id: Field,
    pub commitment: Field,
    pub randomness: Field,
    pub placed_at_block: u32,
}

impl EntryNote {
    pub fn new(
        owner: AztecAddress,
        entity_id: Field,
        outcome: u8,
        amount: u128,
        entry_id: Field,
        commitment: Field,
        randomness: Field,
        placed_at_block: u32,
    ) -> Self {
        Self {
            owner,
            entity_id,
            outcome,
            amount,
            entry_id,
            commitment,
            randomness,
            placed_at_block
        }
    }
}
```

### Note Requirements

1. **Must have `owner` field**: `AztecAddress` that controls the note
2. **Must use `#[note]` macro**: Generates required note methods
3. **Must derive required traits**: `Eq, Serialize, Deserialize, Packable`

---

## Custom Packable Implementation

When your note data exceeds 31 bytes per field (the Field element limit), you must implement custom `Packable` trait. This is common for cryptographic data like public keys.

### Example: 64-byte ECDSA Public Key Note

```rust
use dep::aztec::{
    protocol_types::traits::Packable,
    macros::notes::note
};

#[note]
#[derive(Eq)]
pub struct EcdsaPublicKeyNote {
    pub x: [u8; 32],  // secp256k1 public key X coordinate
    pub y: [u8; 32],  // secp256k1 public key Y coordinate
}

impl EcdsaPublicKeyNote {
    pub fn new(x: [u8; 32], y: [u8; 32]) -> Self {
        EcdsaPublicKeyNote { x, y }
    }
}

// Custom packing: 64 bytes cannot fit in default packing
// Solution: Pack into 4 Fields
impl Packable for EcdsaPublicKeyNote {
    let N: u32 = 4;

    // Pack: [x_main, x_last, y_main, y_last]
    fn pack(self) -> [Field; Self::N] {
        let mut x: Field = 0;
        let mut y: Field = 0;
        let mut mul: Field = 1;

        // Pack first 31 bytes using byte multiplication
        for i in 1..32 {
            let byte_x: Field = self.x[31 - i] as Field;
            x = x + (byte_x * mul);
            let byte_y: Field = self.y[31 - i] as Field;
            y = y + (byte_y * mul);
            mul *= 256;
        }

        // Last byte stored separately (doesn't fit in 31-byte Field)
        let last_x = self.x[31] as Field;
        let last_y = self.y[31] as Field;

        [x, last_x, y, last_y]
    }

    fn unpack(packed_note: [Field; Self::N]) -> Self {
        let mut x: [u8; 32] = [0; 32];
        let mut y: [u8; 32] = [0; 32];

        // Unpack main bytes (big-endian)
        let part_x: [u8; 32] = packed_note[0].to_be_bytes();
        for i in 0..31 {
            x[i] = part_x[i + 1];  // Skip first byte (padding)
        }
        x[31] = packed_note[1].to_be_bytes::<32>()[31];

        let part_y: [u8; 32] = packed_note[2].to_be_bytes();
        for i in 0..31 {
            y[i] = part_y[i + 1];
        }
        y[31] = packed_note[3].to_be_bytes::<32>()[31];

        EcdsaPublicKeyNote { x, y }
    }
}
```

### When to Use Custom Packable

| Data Size | Default Packing | Custom Packing |
|-----------|-----------------|----------------|
| ≤31 bytes | ✅ Works | Not needed |
| 32-62 bytes | ❌ Overflow | ✅ Use 2+ Fields |
| 64 bytes (keys) | ❌ Overflow | ✅ Use 4 Fields |
| Arbitrary | ❌ | ✅ Calculate N |

### Byte-to-Field Conversion Patterns

```rust
// Pattern 1: Multiplication accumulator (for packing)
let mut value: Field = 0;
let mut mul: Field = 1;
for i in 0..31 {
    value = value + (bytes[30 - i] as Field * mul);
    mul *= 256;
}

// Pattern 2: Big-endian conversion (for unpacking)
let bytes: [u8; 32] = field_value.to_be_bytes();

// Pattern 3: Little-endian (for cross-chain payloads)
let bytes: [u8; 31] = value.to_le_bytes::<31>();
```

---

## Containers

### BoundedVec

Fixed-capacity dynamic array:

```rust
use aztec::prelude::BoundedVec;

// Create with max 10 elements
let mut items: BoundedVec<Field, 10> = BoundedVec::new();

// Add elements
items.push(value);

// Access
let first = items.get(0);
let len = items.len();

// Iterate
for i in 0..items.len() {
    let item = items.get(i);
}
```

### Map

Key-value storage (see [Storage & State](./03-storage-state.md) for details):

```rust
use aztec::prelude::Map;

// In storage
balances: Map<AztecAddress, PublicMutable<u128, Context>, Context>,

// Usage
let balance = storage.balances.at(user).read();
storage.balances.at(user).write(new_balance);
```

---

## Type Conversions

### Field to/from Numeric

```rust
// u128 to Field
let amount: u128 = 1000;
let as_field: Field = amount as Field;

// Field to u128 (be careful with overflow!)
let back: u128 = as_field as u128;
```

### Address Conversions

```rust
// AztecAddress to Field
let addr: AztecAddress = context.msg_sender().unwrap();
let as_field: Field = addr.to_field();

// Field to AztecAddress
let back = AztecAddress::from_field(as_field);

// EthAddress to Field
let eth_addr: EthAddress = ...;
let as_field: Field = eth_addr.to_field();
```

### Bytes and Serialization

```rust
// To bytes (Little Endian)
let bytes: [u8; 31] = value.to_le_bytes::<31>();

// From bytes
let value = Field::from_le_bytes(bytes);
```

---

## Best Practices

### 1. Use u128 for Token Amounts
```rust
// Good
pub amount: u128,

// Bad - may overflow for large amounts
pub amount: u64,
```

### 2. Use Field for Identifiers
```rust
// Good - can hold any hash or large number
pub entity_id: Field,
pub entry_id: Field,

// Bad - may be too small
pub entity_id: u64,
```

### 3. Use Appropriate Address Type
```rust
// Aztec addresses
pub owner: AztecAddress,
pub contract: AztecAddress,

// Cross-chain (EVM) addresses
pub evm_recipient: EthAddress,
```

### 4. Include Owner in Notes
```rust
#[note]
pub struct MyNote {
    pub owner: AztecAddress,  // Always first!
    // ... other fields
}
```

### 5. Derive All Required Traits
```rust
#[derive(Eq, Serialize, Deserialize, Packable)]
#[note]  // For notes
pub struct MyType { }
```

---

## Common Patterns

### Creating Unique IDs

```rust
// Using keccak hash
use std::hash::keccak256;

let unique_id: Field = keccak256(
    [sender.to_field(), block_number as Field, nonce],
    3
)[0] as Field;
```

### Working with Randomness

```rust
use aztec::oracle::random::random;

// Get random Field in private context
let randomness: Field = random();
```

### Commitment Hashing

```rust
use std::hash::pedersen_hash;

let commitment = pedersen_hash([
    owner.to_field(),
    entity_id,
    outcome as Field,
    amount as Field,
]);
```

---

Next: [Storage & State](./03-storage-state.md)
