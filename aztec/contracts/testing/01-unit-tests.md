# Unit Tests

This guide covers writing unit tests for Aztec Noir contracts.

## Test File Structure

### Module Declaration (test/mod.nr)

```rust
mod utils;
mod transfer_private_to_public;
mod transfer_public_to_public;
mod mint_to_public;
mod mint_to_private;
mod edge_cases;
```

### Individual Test File

```rust
// test/transfer_private_to_public.nr
use crate::Token;
use crate::test::utils;

#[test]
unconstrained fn transfer_success_self() {
    // Test implementation
}

#[test(should_fail_with = "insufficient balance")]
unconstrained fn transfer_failure_insufficient() {
    // Test implementation
}
```

---

## Writing Tests

### Basic Test Structure

```rust
#[test]
unconstrained fn descriptive_test_name() {
    // 1. Setup
    let (mut env, contract, owner, user) = utils::setup();

    // 2. Execute
    env.call_private(
        owner,
        Contract::at(contract).function_to_test(arg1, arg2),
    );

    // 3. Assert
    utils::check_expected_state(env, contract, expected_value);
}
```

### Success Test Example

```rust
#[test]
unconstrained fn transfer_private_to_public_on_behalf_of_self() {
    // Setup: Create environment and mint tokens to owner
    let (mut env, token_contract_address, owner, _) =
        utils::setup_and_mint_to_private_without_minter(false);

    let mint_amount = 10000;
    let transfer_amount = mint_amount / 10;

    // Execute: Transfer from private to public
    env.call_private(
        owner,
        Token::at(token_contract_address)
            .transfer_private_to_public(owner, owner, transfer_amount, 0),
    );

    // Assert: Check balances changed correctly
    utils::check_private_balance(
        env,
        token_contract_address,
        owner,
        mint_amount - transfer_amount,
    );
    utils::check_public_balance(
        env,
        token_contract_address,
        owner,
        transfer_amount,
    );
}
```

### Failure Test Example

```rust
#[test(should_fail_with = "Assertion failed: caller is not minter")]
unconstrained fn mint_to_public_failure_as_non_minter() {
    // Setup with minter role
    let (mut env, token_contract_address, _, _, minter) =
        utils::setup_with_minter(false);

    let non_minter = env.create_account();
    let mint_amount = 10000;

    // Execute: Non-minter tries to mint (should fail)
    env.call_public(
        non_minter,  // Wrong caller
        Token::at(token_contract_address).mint_to_public(non_minter, mint_amount),
    );
}
```

---

## Testing with AuthWit

### Transfer on Behalf of Another

```rust
use aztec::test::helpers::authwit as authwit_cheatcodes;

#[test]
unconstrained fn transfer_private_to_public_on_behalf_of_other() {
    let (mut env, token, owner, recipient) = utils::setup_and_mint(false);
    let mint_amount = 10000;
    let transfer_amount = 1000;

    // Create call interface
    let transfer_call = Token::at(token)
        .transfer_private_to_public(owner, recipient, transfer_amount, 0);

    // Add AuthWit: owner authorizes recipient to execute
    authwit_cheatcodes::add_private_authwit_from_call_interface(
        env,
        owner,      // Authorizer
        recipient,  // Authorized caller
        transfer_call,
    );

    // Execute as recipient (authorized by owner)
    env.call_private(recipient, transfer_call);

    // Assert
    utils::check_private_balance(env, token, owner, mint_amount - transfer_amount);
    utils::check_public_balance(env, token, recipient, transfer_amount);
}
```

### AuthWit Failure Test

```rust
#[test(should_fail)]
unconstrained fn transfer_failure_without_authwit() {
    let (mut env, token, owner, attacker) = utils::setup_and_mint(false);

    // Attacker tries to transfer without AuthWit
    env.call_private(
        attacker,
        Token::at(token).transfer_private_to_public(owner, attacker, 100, 0),
    );
    // Should fail - no AuthWit
}
```

---

## Testing Edge Cases

### Zero Amount

```rust
#[test(should_fail_with = "amount must be positive")]
unconstrained fn transfer_failure_zero_amount() {
    let (mut env, token, owner, recipient) = utils::setup_and_mint(false);

    env.call_private(
        owner,
        Token::at(token).transfer_private_to_public(owner, recipient, 0, 0),
    );
}
```

### Zero Address

```rust
#[test(should_fail_with = "invalid recipient")]
unconstrained fn transfer_failure_zero_address() {
    let (mut env, token, owner, _) = utils::setup_and_mint(false);

    env.call_private(
        owner,
        Token::at(token).transfer_private_to_public(
            owner,
            AztecAddress::zero(),
            100,
            0,
        ),
    );
}
```

### Exact Balance Transfer

```rust
#[test]
unconstrained fn transfer_success_exact_balance() {
    let (mut env, token, owner, recipient) = utils::setup_and_mint(false);
    let exact_balance = 10000;

    // Transfer exactly all tokens
    env.call_private(
        owner,
        Token::at(token).transfer_private_to_public(owner, recipient, exact_balance, 0),
    );

    utils::check_private_balance(env, token, owner, 0);
    utils::check_public_balance(env, token, recipient, exact_balance);
}
```

### Overflow Check

```rust
#[test(should_fail)]
unconstrained fn transfer_failure_overflow() {
    let (mut env, token, owner, recipient) = utils::setup_and_mint(false);

    // Try to transfer MAX_U128
    env.call_private(
        owner,
        Token::at(token).transfer_private_to_public(
            owner,
            recipient,
            0xffffffffffffffffffffffffffffffff,  // MAX_U128
            0,
        ),
    );
}
```

---

## Testing State Changes

### Multiple Operations

```rust
#[test]
unconstrained fn multiple_transfers_accumulate() {
    let (mut env, token, owner, recipient) = utils::setup_and_mint(false);
    let initial = 10000;
    let transfer1 = 100;
    let transfer2 = 200;

    // First transfer
    env.call_private(
        owner,
        Token::at(token).transfer_private_to_public(owner, recipient, transfer1, 0),
    );

    // Second transfer
    env.call_private(
        owner,
        Token::at(token).transfer_private_to_public(owner, recipient, transfer2, 0),
    );

    // Assert cumulative state
    utils::check_private_balance(env, token, owner, initial - transfer1 - transfer2);
    utils::check_public_balance(env, token, recipient, transfer1 + transfer2);
}
```

### Bidirectional Transfers

```rust
#[test]
unconstrained fn bidirectional_transfers() {
    let (mut env, token, alice, bob) = utils::setup_and_mint_both(false);

    // Alice sends to Bob
    env.call_private(
        alice,
        Token::at(token).transfer_private_to_private(alice, bob, 100, 0),
    );

    // Bob sends back to Alice
    env.call_private(
        bob,
        Token::at(token).transfer_private_to_private(bob, alice, 50, 0),
    );

    // Net: Alice -50, Bob +50
    utils::check_private_balance(env, token, alice, 10000 - 100 + 50);
    utils::check_private_balance(env, token, bob, 10000 + 100 - 50);
}
```

---

## Testing Notes

### Checking Note Count

```rust
#[test]
unconstrained fn verify_note_creation() {
    let (mut env, token, owner, recipient) = utils::setup_and_mint(false);

    // Get notes before
    let notes_before = utils::get_private_balance_notes(env, token, recipient, 0);
    assert_eq(notes_before.len(), 0);

    // Transfer creates note
    env.call_private(
        owner,
        Token::at(token).transfer_private_to_private(owner, recipient, 100, 0),
    );

    // Get notes after
    let notes_after = utils::get_private_balance_notes(env, token, recipient, 0);
    assert_eq(notes_after.len(), 1);
}
```

### Multiple Notes Scenario

```rust
#[test]
unconstrained fn multiple_small_transfers_create_multiple_notes() {
    let (mut env, token, owner, recipient) = utils::setup_and_mint(false);

    // Multiple small transfers
    for _ in 0..5 {
        env.call_private(
            owner,
            Token::at(token).transfer_private_to_private(owner, recipient, 10, 0),
        );
    }

    // Balance should be sum
    utils::check_private_balance(env, token, recipient, 50);

    // Multiple notes created
    let notes = utils::get_private_balance_notes(env, token, recipient, 0);
    assert(notes.len() >= 1);  // May be consolidated
}
```

---

## Test Organization Best Practices

### 1. One Test Per Scenario

```rust
// Good - specific scenarios
#[test]
unconstrained fn transfer_success_full_balance() { }

#[test]
unconstrained fn transfer_success_partial_balance() { }

#[test(should_fail_with = "insufficient balance")]
unconstrained fn transfer_failure_exceeds_balance() { }

// Bad - multiple scenarios in one test
#[test]
unconstrained fn transfer_various_scenarios() {
    // Too many things tested together
}
```

### 2. Descriptive Names

```rust
// Good - clear what's being tested
#[test]
unconstrained fn mint_to_public_success_as_minter() { }

#[test(should_fail_with = "caller is not minter")]
unconstrained fn mint_to_public_failure_as_non_minter() { }

// Bad - unclear names
#[test]
unconstrained fn test1() { }

#[test]
unconstrained fn mint_test() { }
```

### 3. Group Related Tests

```rust
// test/transfer_private_to_public.nr
// All tests for this specific function

#[test]
unconstrained fn transfer_private_to_public_success_self() { }

#[test]
unconstrained fn transfer_private_to_public_success_on_behalf() { }

#[test(should_fail_with = "insufficient balance")]
unconstrained fn transfer_private_to_public_failure_insufficient() { }
```

### 4. Use Setup Functions

```rust
// Good - reusable setup
let (env, token, owner, user) = utils::setup_and_mint(false);

// Bad - duplicated setup in each test
let mut env = TestEnvironment::new();
let owner = env.create_account();
// ... many lines of setup
```

---

## Running Tests

```bash
# Run all tests
nargo test

# Run specific test
nargo test --exact transfer_private_to_public_success_self

# Run with output
nargo test --show-output
```

---

Next: [Test Utilities](./02-test-utilities.md)
