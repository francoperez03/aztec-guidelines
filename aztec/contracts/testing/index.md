# Testing Overview

This section covers testing strategies and patterns for Aztec Noir contracts.

## Table of Contents

### Unit Tests (Noir)
1. [Unit Tests](./01-unit-tests.md) - Testing individual functions
2. [Test Utilities](./02-test-utilities.md) - Helpers and assertions

### E2E Tests (TypeScript)
3. [E2E Setup](./03-e2e-setup.md) - PXE, sandbox, funded accounts
4. [E2E Tests](./04-e2e-tests.md) - Writing end-to-end tests
5. [E2E Utilities](./05-e2e-utilities.md) - Helper functions and patterns

---

## Testing Philosophy

### Test Organization

Organize tests by function, one test file per function:

```
test/
├── mod.nr                          # Test module declaration
├── utils.nr                        # Shared utilities
├── transfer_private_to_public.nr   # Tests for specific function
├── transfer_public_to_public.nr
├── mint_to_public.nr
├── mint_to_private.nr
└── edge_cases.nr                   # Edge cases and integration
```

### Test Naming Convention

```rust
// Pattern: {action}_{success|failure}_{condition}

// Success cases
#[test]
unconstrained fn transfer_success_on_behalf_of_self() { }

#[test]
unconstrained fn mint_success_as_minter() { }

// Failure cases
#[test(should_fail_with = "insufficient balance")]
unconstrained fn transfer_failure_insufficient_balance() { }

#[test(should_fail_with = "caller is not minter")]
unconstrained fn mint_failure_as_non_minter() { }
```

---

## Test Types

### Unit Tests

Test individual functions in isolation:

```rust
#[test]
unconstrained fn transfer_private_to_public_on_behalf_of_self() {
    let (mut env, token, owner, _) = utils::setup_and_mint(false);

    let transfer_amount = 100;
    env.call_private(
        owner,
        Token::at(token).transfer_private_to_public(owner, owner, transfer_amount, 0),
    );

    utils::check_private_balance(env, token, owner, INITIAL_SUPPLY - transfer_amount);
    utils::check_public_balance(env, token, owner, transfer_amount);
}
```

### Failure Tests

Test expected failures:

```rust
#[test(should_fail_with = "insufficient balance")]
unconstrained fn transfer_failure_insufficient_balance() {
    let (mut env, token, owner, _) = utils::setup_and_mint(false);

    // Try to transfer more than balance
    env.call_private(
        owner,
        Token::at(token).transfer_private_to_public(owner, owner, INITIAL_SUPPLY + 1, 0),
    );
}
```

### Integration Tests

Test multiple functions together:

```rust
#[test]
unconstrained fn full_deposit_withdraw_cycle() {
    let (mut env, vault, token, owner) = utils::setup_vault(false);

    // 1. Deposit
    env.call_private(
        owner,
        Vault::at(vault).deposit_private(owner, 1000, 0),
    );

    // 2. Check state
    utils::check_vault_balance(env, vault, owner, 1000);

    // 3. Withdraw
    env.call_private(
        owner,
        Vault::at(vault).withdraw_private(owner, 500, 0),
    );

    // 4. Verify final state
    utils::check_vault_balance(env, vault, owner, 500);
}
```

---

## Test Environment

### Creating Environment

```rust
use aztec::test::helpers::test_environment::TestEnvironment;

#[test]
unconstrained fn my_test() {
    // Create test environment
    let mut env = TestEnvironment::new();

    // Create test accounts
    let owner = env.create_account();
    let user = env.create_account();

    // Deploy contract
    let contract = env.deploy(MyContract::interface());

    // Initialize
    env.call_public(owner, MyContract::at(contract).constructor(owner));
}
```

### Calling Functions

```rust
// Private function call
env.call_private(
    caller,
    MyContract::at(contract).private_function(arg1, arg2),
);

// Public function call
env.call_public(
    caller,
    MyContract::at(contract).public_function(arg1, arg2),
);
```

---

## Setup Patterns

### Basic Setup

```rust
pub unconstrained fn setup() -> (TestEnvironment, AztecAddress, AztecAddress) {
    let mut env = TestEnvironment::new();
    let owner = env.create_account();
    let contract = env.deploy(MyContract::interface());

    env.call_public(owner, MyContract::at(contract).constructor(owner));

    (env, contract, owner)
}
```

### Setup with Initial State

```rust
pub unconstrained fn setup_with_balance(
    initial_balance: u128,
) -> (TestEnvironment, AztecAddress, AztecAddress, AztecAddress) {
    let mut env = TestEnvironment::new();
    let owner = env.create_account();
    let user = env.create_account();
    let token = env.deploy(Token::interface());

    // Initialize
    env.call_public(owner, Token::at(token).constructor("Test", "TST", 18, owner));

    // Mint initial balance
    env.call_public(owner, Token::at(token).mint_to_public(user, initial_balance));

    (env, token, owner, user)
}
```

### Setup Variants

```rust
// Without account contracts (faster, simpler)
pub unconstrained fn setup_simple() -> (...) {
    setup_internal(false)
}

// With account contracts (needed for some AuthWit tests)
pub unconstrained fn setup_with_accounts() -> (...) {
    setup_internal(true)
}

fn setup_internal(with_account_contracts: bool) -> (...) {
    let mut env = if with_account_contracts {
        TestEnvironment::new_with_accounts()
    } else {
        TestEnvironment::new()
    };
    // ...
}
```

---

## Quick Reference

### Test Decorators

```rust
#[test]                              // Basic test
#[test(should_fail)]                 // Expects any failure
#[test(should_fail_with = "msg")]    // Expects specific error
unconstrained fn test_name() { }     // Required for tests
```

### Common Assertions

```rust
assert(condition);
assert(condition, "error message");
assert_eq(actual, expected);
```

### Environment Methods

```rust
env.create_account()                 // Create test account
env.deploy(Contract::interface())    // Deploy contract
env.call_private(caller, call)       // Execute private function
env.call_public(caller, call)        // Execute public function
```

---

## Quick Reference

### Unit Tests (Noir)
```bash
nargo test                    # Run all unit tests
nargo test --exact test_name  # Run specific test
```

### E2E Tests (TypeScript)
```bash
npm run test:e2e              # Run all e2e tests
npm run test:e2e -- --grep "pattern"  # Filter tests
```

---

Continue to [Unit Tests](./01-unit-tests.md) for Noir testing patterns, or [E2E Setup](./03-e2e-setup.md) for TypeScript integration tests.
