# Aztec Contracts - Best Practices

This section covers best practices for writing Aztec Noir contracts with privacy features.

## Table of Contents

1. [Project Structure](./01-project-structure.md) - How to organize your contract
2. [Data Types](./02-data-types.md) - Types available in Aztec Noir
3. [Storage & State](./03-storage-state.md) - Managing public and private state
4. [Functions](./04-functions.md) - Function patterns and decorators
5. [Cross-Contract Calls](./05-cross-contract-calls.md) - Calling other contracts
6. [Events & Logging](./06-events-logging.md) - Emitting events and notes
7. [Auth Patterns](./07-auth-patterns.md) - Authorization and permissions
8. [Proof Verification](./08-proof-verification.md) - Verifying ZK proofs in contracts
9. [Frontend Integration](./09-frontend-integration.md) - Aztec.js and wallet integration
10. [Testing](./testing/index.md) - Unit and integration tests

---

## Core Principles

### 1. Privacy First
Aztec provides privacy by default. Always consider:
- What data should be private (user balances, individual entries)
- What data can be public (totals, metadata)
- How to design nullifiers to prevent double-spending

### 2. Context Awareness
Functions execute in different contexts:
- **Private**: Off-chain execution, can read private state
- **Public**: On-chain execution, can read/write public state
- **Utility**: Unconstrained queries, read-only

### 3. Note-Based State
Private state is stored as "notes" - encrypted data that only the owner can read:
- Notes are created (inserted) and destroyed (nullified)
- A balance is the sum of all unspent notes
- Notes enable privacy but require different patterns than traditional state

---

## Quick Reference

### Contract Declaration
```rust
#[aztec]
pub contract MyContract {
    use aztec::macros::aztec;

    #[storage]
    struct Storage<Context> {
        // state variables
    }

    // functions
}
```

### Function Types
```rust
#[external("public")]   // Public execution
#[external("private")]  // Private execution
#[external("utility")]  // Read-only query
#[initializer]          // Constructor
#[view]                 // Read-only (no state changes)
#[internal]             // Only callable from this contract
```

### State Types
```rust
PublicImmutable<T>   // Set once, never changes
PublicMutable<T>     // Public read/write
PrivateSet<T>        // Private notes collection
Map<K, V>            // Key-value storage
```

---

## Project Structure Overview

```
my_contract/
├── Nargo.toml           # Package manifest
└── src/
    ├── main.nr          # Contract definition
    ├── types.nr         # Type exports module
    ├── types/           # Custom type definitions
    │   └── my_note.nr   # Custom note types
    └── test/            # Test files
        ├── mod.nr       # Test module
        └── my_test.nr   # Individual tests
```

Continue to [Project Structure](./01-project-structure.md) for detailed setup instructions.
