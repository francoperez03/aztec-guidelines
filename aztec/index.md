# Aztec Development Guide

Best practices for building privacy-preserving applications on Aztec Network.

## Sections

### Contracts
- [Overview](./contracts/index.md) - Getting started with Aztec Noir contracts
- [Project Structure](./contracts/01-project-structure.md) - Directory layout, Nargo.toml
- [Data Types](./contracts/02-data-types.md) - Field, addresses, structs, notes
- [Storage & State](./contracts/03-storage-state.md) - Public/private state management
- [Functions](./contracts/04-functions.md) - Decorators, contexts, patterns
- [Cross-Contract Calls](./contracts/05-cross-contract-calls.md) - Calling other contracts
- [Events & Logging](./contracts/06-events-logging.md) - Events and note emissions
- [Auth Patterns](./contracts/07-auth-patterns.md) - AuthWit, permissions

### Testing (Unit - Noir)
- [Testing Overview](./contracts/testing/index.md) - Testing strategy
- [Unit Tests](./contracts/testing/01-unit-tests.md) - Test patterns and examples
- [Test Utilities](./contracts/testing/02-test-utilities.md) - Helpers and assertions

### Testing (E2E - TypeScript)
- [E2E Setup](./contracts/testing/03-e2e-setup.md) - PXE, sandbox, funded accounts
- [E2E Tests](./contracts/testing/04-e2e-tests.md) - Writing integration tests
- [E2E Utilities](./contracts/testing/05-e2e-utilities.md) - Helper functions

### Frontend (React + Aztec.js)
- [Overview](./frontend/index.md) - Frontend integration guide
- [Architecture](./frontend/01-architecture.md) - Layered architecture patterns
- [Wallet Setup](./frontend/02-wallet-setup.md) - EmbeddedWallet, PXE, accounts
- [Contract Interaction](./frontend/03-contract-interaction.md) - Simulate vs send
- [AuthWit from Frontend](./frontend/04-authwit-frontend.md) - Authorization witnesses
- [State Management](./frontend/05-state-management.md) - Context, hooks, services
- [PXE Management](./frontend/06-pxe-management.md) - Operation queue, error handling
- [Types & Utilities](./frontend/07-types-utilities.md) - Type conversions, helpers

---

## Quick Start

### 1. Create Contract

```rust
#[aztec]
pub contract MyContract {
    use aztec::macros::aztec;
    use aztec::prelude::{AztecAddress, PublicMutable, Map};

    #[storage]
    struct Storage<Context> {
        admin: PublicImmutable<AztecAddress, Context>,
        balances: Map<AztecAddress, PublicMutable<u128, Context>, Context>,
    }

    #[external("public")]
    #[initializer]
    fn constructor(admin: AztecAddress) {
        storage.admin.initialize(admin);
    }

    #[external("public")]
    fn deposit(amount: u128) {
        let sender = context.msg_sender().unwrap();
        let current = storage.balances.at(sender).read();
        storage.balances.at(sender).write(current + amount);
    }

    #[external("public")]
    #[view]
    fn balance_of(owner: AztecAddress) -> u128 {
        storage.balances.at(owner).read()
    }
}
```

### 2. Configure Nargo.toml

```toml
[package]
name = "my_contract"
type = "contract"
compiler_version = ">=0.36.0"

[dependencies]
aztec = { git = "https://github.com/AztecProtocol/aztec-packages/", tag = "v3.0.0-devnet.5", directory = "noir-projects/aztec-nr/aztec" }
```

### 3. Write Tests

```rust
#[test]
unconstrained fn deposit_success() {
    let mut env = TestEnvironment::new();
    let owner = env.create_account();
    let contract = env.deploy(MyContract::interface());

    env.call_public(owner, MyContract::at(contract).constructor(owner));
    env.call_public(owner, MyContract::at(contract).deposit(100));

    let balance = MyContract::at(contract).balance_of(owner).view(&mut env);
    assert_eq(balance, 100);
}
```

### 4. Build & Test

```bash
nargo compile
nargo test
```

---

## Key Concepts

### Privacy Model

| State Type | Visibility | Storage | Use Case |
|------------|------------|---------|----------|
| Public | Everyone | On-chain | Totals, metadata |
| Private | Owner only | Notes (encrypted) | Balances, entries |

### Function Contexts

| Context | Execution | Can Access |
|---------|-----------|------------|
| Private | Off-chain | Private notes, can enqueue public |
| Public | On-chain | Public state only |
| Utility | Off-chain (no proof) | Read all state |

### Cross-Context Calls

```
Private → Private: .call()      // Immediate
Private → Public:  .enqueue()   // Deferred
Public → Public:   .call()      // Immediate
Public → Private:  ❌           // Not allowed
```

---

## Reference Examples

See `/packages/avm/` for production contract examples:
- `token_contract/` - Full ERC-20 style token with privacy
- `vault/` - Vault with cross-contract calls
