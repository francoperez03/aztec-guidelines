# Project Structure

This guide covers how to organize an Aztec Noir contract project.

## Directory Layout

```
my_contract/
├── Nargo.toml              # Package manifest (required)
└── src/
    ├── main.nr             # Main contract file (required)
    ├── types.nr            # Type exports module (optional)
    ├── types/              # Custom type definitions (optional)
    │   ├── my_note.nr      # Custom note type
    │   └── my_struct.nr    # Other custom types
    └── test/               # Test files (recommended)
        ├── mod.nr          # Test module declaration
        ├── utils.nr        # Shared test utilities
        └── my_function.nr  # Tests for specific function
```

---

## Nargo.toml Configuration

The `Nargo.toml` file defines your package and its dependencies.

### Basic Configuration

```toml
[package]
name = "my_contract"
type = "contract"
authors = ["Your Name"]
compiler_version = ">=0.36.0"

[dependencies]
aztec = { git = "https://github.com/AztecProtocol/aztec-packages/", tag = "v3.0.0-devnet.5", directory = "noir-projects/aztec-nr/aztec" }
```

### Common Dependencies

```toml
[dependencies]
# Core Aztec framework (always required)
aztec = { git = "https://github.com/AztecProtocol/aztec-packages/", tag = "v3.0.0-devnet.5", directory = "noir-projects/aztec-nr/aztec" }

# Standard note types for balances
uint_note = { git = "https://github.com/AztecProtocol/aztec-packages/", tag = "v3.0.0-devnet.5", directory = "noir-projects/aztec-nr/uint-note" }

# String compression for metadata storage
compressed_string = { git = "https://github.com/AztecProtocol/aztec-packages/", tag = "v3.0.0-devnet.5", directory = "noir-projects/aztec-nr/compressed-string" }

# Contract instance registry for cross-contract calls
contract_instance_registry = { git = "https://github.com/AztecProtocol/aztec-packages/", tag = "v3.0.0-devnet.5", directory = "noir-projects/noir-contracts/contracts/contract_instance_registry_contract" }

# Local dependencies (other contracts in your project)
token = { path = "../token_contract" }
vault = { path = "../vault" }
```

### Workspace Configuration

For multi-contract projects, use a workspace:

```toml
# Root Nargo.toml
[workspace]
members = [
    "token_contract",
    "vault",
    "bridge"
]
```

---

## Main Contract File (main.nr)

### Structure Template

```rust
// 1. Contract macro and imports
#[aztec]
pub contract MyContract {
    // 2. Framework imports
    use aztec::macros::aztec;
    use aztec::prelude::{
        AztecAddress, Map, PublicMutable, PublicImmutable, PrivateSet
    };
    use aztec::context::{PrivateContext, PublicContext};

    // 3. Local module imports
    pub mod types;
    mod test;

    // 4. Global constants
    global MAX_NOTES: u32 = 10;

    // 5. Storage declaration
    #[storage]
    struct Storage<Context> {
        admin: PublicImmutable<AztecAddress, Context>,
        total_count: PublicMutable<u128, Context>,
        user_data: Map<AztecAddress, PublicMutable<u128, Context>, Context>,
    }

    // 6. Initializer (constructor)
    #[external("public")]
    #[initializer]
    fn constructor(admin: AztecAddress) {
        storage.admin.initialize(admin);
    }

    // 7. External functions
    #[external("public")]
    fn do_something(amount: u128) {
        // implementation
    }

    // 8. View functions
    #[external("public")]
    #[view]
    fn get_total() -> u128 {
        storage.total_count.read()
    }

    // 9. Internal functions
    #[external("public")]
    #[internal]
    fn internal_update(value: u128) {
        storage.total_count.write(value);
    }

    // 10. Utility functions
    #[external("utility")]
    unconstrained fn query_data(user: AztecAddress) -> u128 {
        storage.user_data.at(user).read()
    }

    // 11. Library methods (helpers)
    #[contract_library_method]
    fn _validate_admin(context: &mut PublicContext, admin: AztecAddress) {
        assert(context.msg_sender().unwrap().eq(admin), "not admin");
    }
}
```

---

## Types Module (types.nr)

Export custom types for use in main contract and tests:

```rust
// src/types.nr
pub mod balance_set;
pub mod entry_note;
pub mod user_data;
```

---

## Custom Note Type (types/entry_note.nr)

```rust
use aztec::prelude::AztecAddress;
use aztec::protocol_types::traits::{Deserialize, Packable, Serialize};
use std::meta::derive;

#[derive(Eq, Serialize, Deserialize, Packable)]
#[note]
pub struct EntryNote {
    pub owner: AztecAddress,
    pub entity_id: Field,
    pub outcome: u8,
    pub amount: u128,
    pub entry_id: Field,
    pub commitment: Field,
    pub randomness: Field,
    pub created_at_block: u32,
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
        created_at_block: u32,
    ) -> Self {
        Self { owner, entity_id, outcome, amount, entry_id, commitment, randomness, created_at_block }
    }
}
```

---

## Test Module Structure

### Test Module Declaration (test/mod.nr)

```rust
mod utils;
mod transfer_tests;
mod mint_tests;
mod edge_cases;
```

### Shared Utilities (test/utils.nr)

```rust
use aztec::prelude::AztecAddress;
use aztec::test::helpers::test_environment::TestEnvironment;
use dep::my_contract::MyContract;

pub unconstrained fn setup() -> (TestEnvironment, AztecAddress, AztecAddress) {
    let mut env = TestEnvironment::new();
    let admin = env.create_account();
    let user = env.create_account();

    // Deploy contract
    let contract_address = env.deploy(MyContract::interface());

    // Initialize
    env.call_public(admin, MyContract::at(contract_address).constructor(admin));

    (env, contract_address, admin)
}
```

---

## Best Practices

### 1. File Organization
- **One concept per file**: Keep `types/` subdirectory for complex types
- **Group related functions**: Keep public/private variants together
- **Test file per function**: `transfer_private_to_public.nr`, `mint_to_public.nr`

### 2. Naming Conventions
- **Contract**: PascalCase (`MyContract`, `TokenVault`)
- **Functions**: snake_case (`transfer_private_to_public`)
- **Constants**: UPPER_SNAKE_CASE (`MAX_NOTES`, `INITIAL_SUPPLY`)
- **Types/Structs**: PascalCase (`EntryNote`, `UserBalance`)
- **Private helpers**: Prefix with underscore (`_validate_admin`)

### 3. Module Visibility
```rust
// Public module - accessible from tests and other contracts
pub mod types;

// Private module - only accessible within contract
mod internal_helpers;
```

### 4. Import Organization
```rust
// 1. Aztec framework imports first
use aztec::macros::aztec;
use aztec::prelude::{AztecAddress, Map, PublicMutable};

// 2. Then local modules
pub mod types;
use crate::types::entry_note::EntryNote;

// 3. Then external dependencies
use dep::token::Token;
```

---

## Common Patterns

### Storage with Nested Maps

```rust
#[storage]
struct Storage<Context> {
    // Simple map
    balances: Map<AztecAddress, PublicMutable<u128, Context>, Context>,

    // Nested map (user -> entity -> balance)
    user_entity_balances: Map<AztecAddress, Map<Field, PublicMutable<u128, Context>, Context>, Context>,
}

// Usage
let balance = storage.balances.at(user).read();
let entity_balance = storage.user_entity_balances.at(user).at(entity_id).read();
```

### Private Note Storage

```rust
#[storage]
struct Storage<Context> {
    // Private notes for each user
    user_notes: Map<AztecAddress, PrivateSet<EntryNote, Context>, Context>,
}
```

---

Next: [Data Types](./02-data-types.md)
