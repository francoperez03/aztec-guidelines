# Test Utilities

This guide covers helper functions and utilities for testing Aztec contracts.

## Test Environment

### Creating the Environment

```rust
use aztec::test::helpers::test_environment::TestEnvironment;

pub unconstrained fn setup() -> (TestEnvironment, AztecAddress, AztecAddress) {
    // Create environment
    let mut env = TestEnvironment::new();

    // Create accounts
    let owner = env.create_account();
    let user = env.create_account();

    (env, owner, user)
}
```

### With Account Contracts

For tests requiring account abstraction features:

```rust
pub unconstrained fn setup_with_accounts() -> (TestEnvironment, AztecAddress, AztecAddress) {
    // Creates accounts with full account contract functionality
    let mut env = TestEnvironment::new_with_accounts();

    let owner = env.create_account();
    let user = env.create_account();

    (env, owner, user)
}
```

---

## Setup Functions

### Basic Contract Setup

```rust
use crate::Token;

pub unconstrained fn setup_token() -> (TestEnvironment, AztecAddress, AztecAddress) {
    let mut env = TestEnvironment::new();
    let owner = env.create_account();

    // Deploy contract
    let token = env.deploy(Token::interface());

    // Initialize
    env.call_public(
        owner,
        Token::at(token).constructor("TestToken", "TST", 18, owner),
    );

    (env, token, owner)
}
```

### Setup with Initial Balance

```rust
global INITIAL_SUPPLY: u128 = 10_000;

pub unconstrained fn setup_and_mint_to_public(
    with_account_contracts: bool,
) -> (TestEnvironment, AztecAddress, AztecAddress, AztecAddress) {
    let mut env = if with_account_contracts {
        TestEnvironment::new_with_accounts()
    } else {
        TestEnvironment::new()
    };

    let owner = env.create_account();
    let recipient = env.create_account();
    let token = env.deploy(Token::interface());

    // Initialize
    env.call_public(
        owner,
        Token::at(token).constructor("Test", "TST", 18, owner),
    );

    // Mint to recipient
    env.call_public(
        owner,
        Token::at(token).mint_to_public(recipient, INITIAL_SUPPLY),
    );

    (env, token, owner, recipient)
}
```

### Setup with Private Balance

```rust
pub unconstrained fn setup_and_mint_to_private(
    with_account_contracts: bool,
) -> (TestEnvironment, AztecAddress, AztecAddress, AztecAddress) {
    let mut env = if with_account_contracts {
        TestEnvironment::new_with_accounts()
    } else {
        TestEnvironment::new()
    };

    let owner = env.create_account();
    let recipient = env.create_account();
    let token = env.deploy(Token::interface());

    // Initialize
    env.call_public(
        owner,
        Token::at(token).constructor("Test", "TST", 18, owner),
    );

    // Mint privately to recipient
    env.call_private(
        owner,
        Token::at(token).mint_to_private(recipient, INITIAL_SUPPLY),
    );

    (env, token, owner, recipient)
}
```

### Setup with Minter Role

```rust
pub unconstrained fn setup_with_minter(
    with_account_contracts: bool,
) -> (TestEnvironment, AztecAddress, AztecAddress, AztecAddress, AztecAddress) {
    let mut env = if with_account_contracts {
        TestEnvironment::new_with_accounts()
    } else {
        TestEnvironment::new()
    };

    let admin = env.create_account();
    let minter = env.create_account();
    let user = env.create_account();
    let token = env.deploy(Token::interface());

    // Initialize with minter
    env.call_public(
        admin,
        Token::at(token).constructor_with_minter("Test", "TST", 18, admin, minter),
    );

    (env, token, admin, user, minter)
}
```

### Multi-Contract Setup

```rust
pub unconstrained fn setup_vault_with_token() -> (
    TestEnvironment,
    AztecAddress,  // vault
    AztecAddress,  // token
    AztecAddress,  // owner
    AztecAddress,  // user
) {
    let mut env = TestEnvironment::new();

    let owner = env.create_account();
    let user = env.create_account();

    // Deploy token
    let token = env.deploy(Token::interface());
    env.call_public(owner, Token::at(token).constructor("Test", "TST", 18, owner));

    // Deploy vault with token reference
    let vault = env.deploy(Vault::interface());
    env.call_public(owner, Vault::at(vault).constructor(token, owner));

    // Mint tokens to user
    env.call_public(owner, Token::at(token).mint_to_public(user, 10000));

    (env, vault, token, owner, user)
}
```

---

## Assertion Helpers

### Balance Checks

```rust
pub unconstrained fn check_public_balance(
    env: TestEnvironment,
    token: AztecAddress,
    owner: AztecAddress,
    expected: u128,
) {
    let balance = Token::at(token).balance_of_public(owner).view(&mut env);
    assert_eq(balance, expected);
}

pub unconstrained fn check_private_balance(
    env: TestEnvironment,
    token: AztecAddress,
    owner: AztecAddress,
    expected: u128,
) {
    let balance = Token::at(token).balance_of_private(owner).view(&mut env);
    assert_eq(balance, expected);
}

pub unconstrained fn check_total_supply(
    env: TestEnvironment,
    token: AztecAddress,
    expected: u128,
) {
    let supply = Token::at(token).total_supply().view(&mut env);
    assert_eq(supply, expected);
}
```

### Get Balance (Without Assertion)

```rust
pub unconstrained fn get_public_balance(
    env: TestEnvironment,
    token: AztecAddress,
    owner: AztecAddress,
) -> u128 {
    Token::at(token).balance_of_public(owner).view(&mut env)
}

pub unconstrained fn get_private_balance(
    env: TestEnvironment,
    token: AztecAddress,
    owner: AztecAddress,
) -> u128 {
    Token::at(token).balance_of_private(owner).view(&mut env)
}
```

### Note Inspection

```rust
pub unconstrained fn get_private_balance_notes(
    env: TestEnvironment,
    token: AztecAddress,
    owner: AztecAddress,
    offset: u32,
) -> BoundedVec<UintNote, 10> {
    Token::at(token).get_notes(owner, offset).view(&mut env)
}

pub unconstrained fn count_notes(
    env: TestEnvironment,
    token: AztecAddress,
    owner: AztecAddress,
) -> u32 {
    let notes = get_private_balance_notes(env, token, owner, 0);
    notes.len()
}
```

---

## AuthWit Helpers

### Adding AuthWit

```rust
use aztec::test::helpers::authwit as authwit_cheatcodes;

pub unconstrained fn add_transfer_authwit(
    env: TestEnvironment,
    token: AztecAddress,
    authorizer: AztecAddress,  // Token owner
    caller: AztecAddress,      // Who will execute
    to: AztecAddress,
    amount: u128,
) {
    let transfer_call = Token::at(token)
        .transfer_private_to_public(authorizer, to, amount, 0);

    authwit_cheatcodes::add_private_authwit_from_call_interface(
        env,
        authorizer,
        caller,
        transfer_call,
    );
}
```

### Public AuthWit

```rust
pub unconstrained fn add_public_transfer_authwit(
    env: TestEnvironment,
    token: AztecAddress,
    authorizer: AztecAddress,
    caller: AztecAddress,
    to: AztecAddress,
    amount: u128,
) {
    let transfer_call = Token::at(token)
        .transfer_public_to_public(authorizer, to, amount, 0);

    authwit_cheatcodes::add_public_authwit_from_call_interface(
        env,
        authorizer,
        caller,
        transfer_call,
    );
}
```

---

## Test Constants

```rust
// Define in utils.nr for reuse
global INITIAL_SUPPLY: u128 = 10_000;
global TRANSFER_AMOUNT: u128 = 1_000;
global SMALL_AMOUNT: u128 = 1;
global LARGE_AMOUNT: u128 = 1_000_000;

// Token metadata
global TOKEN_NAME: str<31> = "TestToken";
global TOKEN_SYMBOL: str<31> = "TST";
global TOKEN_DECIMALS: u8 = 18;
```

---

## Complete Utils Example

```rust
// test/utils.nr

use aztec::prelude::AztecAddress;
use aztec::test::helpers::test_environment::TestEnvironment;
use aztec::test::helpers::authwit as authwit_cheatcodes;

use crate::Token;

// Constants
global INITIAL_SUPPLY: u128 = 10_000;
global TOKEN_NAME: str<31> = "TestToken";
global TOKEN_SYMBOL: str<31> = "TST";
global TOKEN_DECIMALS: u8 = 18;

// ============================================
// Setup Functions
// ============================================

pub unconstrained fn setup(
    with_account_contracts: bool,
) -> (TestEnvironment, AztecAddress, AztecAddress, AztecAddress) {
    let mut env = if with_account_contracts {
        TestEnvironment::new_with_accounts()
    } else {
        TestEnvironment::new()
    };

    let owner = env.create_account();
    let recipient = env.create_account();
    let token = env.deploy(Token::interface());

    env.call_public(
        owner,
        Token::at(token).constructor(TOKEN_NAME, TOKEN_SYMBOL, TOKEN_DECIMALS, owner),
    );

    (env, token, owner, recipient)
}

pub unconstrained fn setup_and_mint_to_public(
    with_account_contracts: bool,
) -> (TestEnvironment, AztecAddress, AztecAddress, AztecAddress) {
    let (mut env, token, owner, recipient) = setup(with_account_contracts);

    env.call_public(
        owner,
        Token::at(token).mint_to_public(recipient, INITIAL_SUPPLY),
    );

    (env, token, owner, recipient)
}

pub unconstrained fn setup_and_mint_to_private(
    with_account_contracts: bool,
) -> (TestEnvironment, AztecAddress, AztecAddress, AztecAddress) {
    let (mut env, token, owner, recipient) = setup(with_account_contracts);

    env.call_private(
        owner,
        Token::at(token).mint_to_private(recipient, INITIAL_SUPPLY),
    );

    (env, token, owner, recipient)
}

// ============================================
// Balance Assertions
// ============================================

pub unconstrained fn check_public_balance(
    env: TestEnvironment,
    token: AztecAddress,
    owner: AztecAddress,
    expected: u128,
) {
    let balance = Token::at(token).balance_of_public(owner).view(&mut env);
    assert_eq(balance, expected);
}

pub unconstrained fn check_private_balance(
    env: TestEnvironment,
    token: AztecAddress,
    owner: AztecAddress,
    expected: u128,
) {
    let balance = Token::at(token).balance_of_private(owner).view(&mut env);
    assert_eq(balance, expected);
}

pub unconstrained fn check_total_supply(
    env: TestEnvironment,
    token: AztecAddress,
    expected: u128,
) {
    let supply = Token::at(token).total_supply().view(&mut env);
    assert_eq(supply, expected);
}

// ============================================
// Balance Getters
// ============================================

pub unconstrained fn get_public_balance(
    env: TestEnvironment,
    token: AztecAddress,
    owner: AztecAddress,
) -> u128 {
    Token::at(token).balance_of_public(owner).view(&mut env)
}

pub unconstrained fn get_private_balance(
    env: TestEnvironment,
    token: AztecAddress,
    owner: AztecAddress,
) -> u128 {
    Token::at(token).balance_of_private(owner).view(&mut env)
}

// ============================================
// AuthWit Helpers
// ============================================

pub unconstrained fn add_private_transfer_authwit(
    env: TestEnvironment,
    token: AztecAddress,
    authorizer: AztecAddress,
    caller: AztecAddress,
    to: AztecAddress,
    amount: u128,
) {
    let call = Token::at(token)
        .transfer_private_to_public(authorizer, to, amount, 0);

    authwit_cheatcodes::add_private_authwit_from_call_interface(
        env,
        authorizer,
        caller,
        call,
    );
}
```

---

## Best Practices

### 1. Create Specific Setup Functions

```rust
// Good - purpose-specific setups
pub unconstrained fn setup_for_transfer_tests() -> (...) { }
pub unconstrained fn setup_for_mint_tests() -> (...) { }
pub unconstrained fn setup_for_vault_tests() -> (...) { }

// Bad - one giant setup trying to do everything
pub unconstrained fn setup_everything() -> (...) { }
```

### 2. Use Constants

```rust
// Good - defined once, reused
global INITIAL_SUPPLY: u128 = 10_000;
check_private_balance(env, token, owner, INITIAL_SUPPLY);

// Bad - magic numbers
check_private_balance(env, token, owner, 10000);
```

### 3. Return All Needed Addresses

```rust
// Good - returns everything test might need
pub unconstrained fn setup() -> (
    TestEnvironment,
    AztecAddress,  // contract
    AztecAddress,  // owner
    AztecAddress,  // user
    AztecAddress,  // minter
) { }

// Bad - might need to call setup multiple times
pub unconstrained fn setup() -> (TestEnvironment, AztecAddress) { }
```

### 4. Document Setup Functions

```rust
/// Sets up a token contract with initial private balance
/// @param with_account_contracts Whether to use full account contracts
/// @return env Test environment
/// @return token Token contract address
/// @return owner Owner/admin address (has minter role)
/// @return recipient Address with initial balance (INITIAL_SUPPLY)
pub unconstrained fn setup_and_mint_to_private(
    with_account_contracts: bool,
) -> (TestEnvironment, AztecAddress, AztecAddress, AztecAddress) { }
```

---

## Common Test Patterns

### Before/After Pattern

```rust
#[test]
unconstrained fn transfer_updates_balances() {
    let (mut env, token, owner, recipient) = utils::setup_and_mint(false);
    let amount = 100;

    // Before
    let owner_before = utils::get_private_balance(env, token, owner);
    let recipient_before = utils::get_private_balance(env, token, recipient);

    // Action
    env.call_private(
        owner,
        Token::at(token).transfer_private_to_private(owner, recipient, amount, 0),
    );

    // After - verify changes
    utils::check_private_balance(env, token, owner, owner_before - amount);
    utils::check_private_balance(env, token, recipient, recipient_before + amount);
}
```

### Parameterized Tests (Manual)

```rust
#[test]
unconstrained fn transfer_various_amounts() {
    let amounts = [1, 100, 1000, 9999];

    for i in 0..4 {
        let (mut env, token, owner, recipient) = utils::setup_and_mint(false);
        let amount = amounts[i];

        env.call_private(
            owner,
            Token::at(token).transfer_private_to_private(owner, recipient, amount, 0),
        );

        utils::check_private_balance(env, token, recipient, amount);
    }
}
```

---

Back to [Testing Overview](./index.md)
