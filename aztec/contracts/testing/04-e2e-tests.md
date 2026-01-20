# E2E Tests

This guide covers writing end-to-end tests for Aztec contracts.

## Test Structure

### Basic Test File

```typescript
import { AztecAddress, Fr, TxStatus } from '@aztec/aztec.js';
import { setupTestSuite } from './utils';
import { TokenContract } from '../artifacts/Token.js';

describe('Token Contract', () => {
  let wallet: any;
  let deployer: any;
  let alice: any;
  let bob: any;
  let token: TokenContract;

  beforeAll(async () => {
    const setup = await setupTestSuite();
    wallet = setup.wallet;
    [deployer, alice, bob] = setup.accounts;

    // Deploy contract
    token = await TokenContract.deploy(
      wallet,
      'TestToken',
      'TST',
      18,
      deployer.getAddress()
    )
      .send()
      .deployed();
  });

  describe('Public Functions', () => {
    it('should mint tokens', async () => {
      // Test implementation
    });
  });

  describe('Private Functions', () => {
    it('should transfer privately', async () => {
      // Test implementation
    });
  });
});
```

---

## Calling Contract Functions

### Public Function Execution

```typescript
// Execute public function
await token.methods
  .mint_to_public(alice.getAddress(), 1000n)
  .send({ from: deployer.getAddress() })
  .wait();
```

### Private Function Execution

```typescript
// Execute private function
await token.methods
  .transfer_private_to_private(
    alice.getAddress(),  // from
    bob.getAddress(),    // to
    100n,                // amount
    0n                   // nonce
  )
  .send({ from: alice.getAddress() })
  .wait();
```

### Simulation (Read-Only)

```typescript
// Simulate to read state without transaction
const balance = await token.methods
  .balance_of_public(alice.getAddress())
  .simulate();

expect(balance).toBe(1000n);
```

### Private Balance Reading

```typescript
// Private balance requires caller context
const privateBalance = await token.methods
  .balance_of_private(alice.getAddress())
  .simulate({ from: alice.getAddress() });

expect(privateBalance).toBe(500n);
```

---

## Transaction Handling

### Waiting for Confirmation

```typescript
// Basic wait
await token.methods.transfer(...).send().wait();

// With timeout
const receipt = await token.methods
  .transfer(...)
  .send()
  .wait({ timeout: 120 });

expect(receipt.status).toBe(TxStatus.SUCCESS);
```

### Checking Transaction Status

```typescript
const tx = token.methods.transfer(...).send();
const receipt = await tx.wait();

if (receipt.status === TxStatus.SUCCESS) {
  console.log('Transaction succeeded');
  console.log('Block number:', receipt.blockNumber);
  console.log('Tx hash:', receipt.txHash.toString());
}
```

### Error Handling

```typescript
it('should fail with insufficient balance', async () => {
  await expect(
    token.methods
      .transfer_private_to_private(alice.getAddress(), bob.getAddress(), 999999n, 0n)
      .send({ from: alice.getAddress() })
      .wait()
  ).rejects.toThrow();
});
```

---

## Authorization Witnesses (AuthWit)

### Creating AuthWit

When a contract needs to spend another user's tokens:

```typescript
// 1. Create the action to authorize
const action = token.methods.transfer_private_to_public(
  alice.getAddress(),     // from (token owner)
  vault.address,          // to (destination)
  amount,                 // amount
  nonce                   // nonce
);

// 2. Create auth witness (alice authorizes vault to execute)
const witness = await wallet.createAuthWit(
  alice,                  // authorizer (who owns the tokens)
  {
    caller: vault.address,  // who will execute the call
    action: action.request()
  }
);

// 3. Execute with auth witness
await vault.methods
  .deposit(alice.getAddress(), amount, nonce)
  .send({ from: alice.getAddress() })
  .with({ authWitnesses: [witness] })
  .wait();
```

### Public AuthWit

```typescript
// For public function authorization
const publicAction = token.methods.transfer_public_to_public(
  alice.getAddress(),
  vault.address,
  amount,
  nonce
);

const publicWitness = await wallet.createAuthWit(
  alice,
  {
    caller: vault.address,
    action: publicAction.request(),
    isPublic: true  // Mark as public authwit
  }
);
```

### Helper Function for AuthWit

```typescript
async function setPrivateAuthWit(
  wallet: any,
  authorizer: any,
  caller: AztecAddress,
  action: any
): Promise<any> {
  return wallet.createAuthWit(authorizer, {
    caller,
    action: action.request()
  });
}

// Usage
const witness = await setPrivateAuthWit(
  wallet,
  alice,
  vault.address,
  token.methods.transfer_private_to_public(...)
);
```

---

## Complete Test Examples

### Minting and Transfer Test

```typescript
describe('Token Transfers', () => {
  it('should mint and transfer tokens', async () => {
    const mintAmount = 1000n;
    const transferAmount = 100n;

    // Mint to alice (public)
    await token.methods
      .mint_to_public(alice.getAddress(), mintAmount)
      .send({ from: deployer.getAddress() })
      .wait();

    // Verify mint
    const balanceAfterMint = await token.methods
      .balance_of_public(alice.getAddress())
      .simulate();
    expect(balanceAfterMint).toBe(mintAmount);

    // Transfer from alice to bob (public to public)
    await token.methods
      .transfer_public_to_public(
        alice.getAddress(),
        bob.getAddress(),
        transferAmount,
        0n
      )
      .send({ from: alice.getAddress() })
      .wait();

    // Verify transfer
    const aliceBalance = await token.methods
      .balance_of_public(alice.getAddress())
      .simulate();
    const bobBalance = await token.methods
      .balance_of_public(bob.getAddress())
      .simulate();

    expect(aliceBalance).toBe(mintAmount - transferAmount);
    expect(bobBalance).toBe(transferAmount);
  });
});
```

### Private State Test

```typescript
describe('Private Balances', () => {
  it('should shield tokens (public to private)', async () => {
    const amount = 500n;

    // First mint to public
    await token.methods
      .mint_to_public(alice.getAddress(), amount)
      .send({ from: deployer.getAddress() })
      .wait();

    // Shield (move to private)
    await token.methods
      .transfer_public_to_private(
        alice.getAddress(),
        alice.getAddress(),
        amount,
        0n
      )
      .send({ from: alice.getAddress() })
      .wait();

    // Check public balance is 0
    const publicBalance = await token.methods
      .balance_of_public(alice.getAddress())
      .simulate();
    expect(publicBalance).toBe(0n);

    // Check private balance
    const privateBalance = await token.methods
      .balance_of_private(alice.getAddress())
      .simulate({ from: alice.getAddress() });
    expect(privateBalance).toBe(amount);
  });
});
```

### Cross-Contract Call Test

```typescript
describe('Vault Deposits', () => {
  let vault: VaultContract;

  beforeAll(async () => {
    // Deploy vault with token reference
    vault = await VaultContract.deploy(
      wallet,
      token.address,
      deployer.getAddress()
    )
      .send()
      .deployed();
  });

  it('should deposit tokens into vault', async () => {
    const depositAmount = 100n;
    const nonce = Fr.random();

    // Mint tokens to alice
    await token.methods
      .mint_to_private(alice.getAddress(), depositAmount)
      .send({ from: deployer.getAddress() })
      .wait();

    // Create authwit for vault to transfer alice's tokens
    const transferAction = token.methods.transfer_private_to_public(
      alice.getAddress(),
      vault.address,
      depositAmount,
      nonce
    );

    const witness = await wallet.createAuthWit(alice, {
      caller: vault.address,
      action: transferAction.request()
    });

    // Deposit into vault (vault will call token.transfer)
    await vault.methods
      .deposit(alice.getAddress(), depositAmount, nonce)
      .send({ from: alice.getAddress() })
      .with({ authWitnesses: [witness] })
      .wait();

    // Verify vault state
    const vaultBalance = await vault.methods
      .get_balance(alice.getAddress())
      .simulate({ from: alice.getAddress() });
    expect(vaultBalance).toBe(depositAmount);
  });
});
```

---

## Test Patterns

### Before/After State Verification

```typescript
it('should update balances correctly', async () => {
  const amount = 100n;

  // BEFORE
  const aliceBefore = await getBalance(token, alice);
  const bobBefore = await getBalance(token, bob);

  // ACTION
  await token.methods
    .transfer_private_to_private(alice.getAddress(), bob.getAddress(), amount, 0n)
    .send({ from: alice.getAddress() })
    .wait();

  // AFTER
  const aliceAfter = await getBalance(token, alice);
  const bobAfter = await getBalance(token, bob);

  // VERIFY
  expect(aliceAfter).toBe(aliceBefore - amount);
  expect(bobAfter).toBe(bobBefore + amount);
});
```

### Multiple Sequential Operations

```typescript
it('should handle multiple transfers', async () => {
  const transfers = [
    { to: bob, amount: 100n },
    { to: charlie, amount: 50n },
    { to: bob, amount: 25n },
  ];

  for (const { to, amount } of transfers) {
    await token.methods
      .transfer_private_to_private(
        alice.getAddress(),
        to.getAddress(),
        amount,
        0n
      )
      .send({ from: alice.getAddress() })
      .wait();
  }

  // Verify final balances
  const bobBalance = await token.methods
    .balance_of_private(bob.getAddress())
    .simulate({ from: bob.getAddress() });
  expect(bobBalance).toBe(125n);
});
```

### Testing Events

```typescript
it('should emit transfer event', async () => {
  const tx = await token.methods
    .transfer_public_to_public(alice.getAddress(), bob.getAddress(), 100n, 0n)
    .send({ from: alice.getAddress() });

  const receipt = await tx.wait();

  // Check for events in receipt logs
  expect(receipt.status).toBe(TxStatus.SUCCESS);
  // Event verification depends on contract implementation
});
```

---

## Best Practices

### 1. Use Helper Functions

```typescript
// Reusable balance check
async function expectBalance(
  token: TokenContract,
  account: any,
  expected: bigint,
  type: 'public' | 'private' = 'public'
) {
  const balance = type === 'public'
    ? await token.methods.balance_of_public(account.getAddress()).simulate()
    : await token.methods.balance_of_private(account.getAddress())
        .simulate({ from: account.getAddress() });

  expect(balance).toBe(expected);
}
```

### 2. Descriptive Test Names

```typescript
// Good
it('should transfer tokens from alice to bob when alice has sufficient balance', async () => {});
it('should fail when transferring more than available balance', async () => {});

// Bad
it('test1', async () => {});
it('transfer works', async () => {});
```

### 3. Test Error Cases

```typescript
describe('Error Cases', () => {
  it('should reject unauthorized mint', async () => {
    await expect(
      token.methods
        .mint_to_public(alice.getAddress(), 1000n)
        .send({ from: alice.getAddress() })  // Not minter
        .wait()
    ).rejects.toThrow();
  });

  it('should reject zero address transfer', async () => {
    await expect(
      token.methods
        .transfer_public_to_public(
          alice.getAddress(),
          AztecAddress.ZERO,
          100n,
          0n
        )
        .send({ from: alice.getAddress() })
        .wait()
    ).rejects.toThrow();
  });
});
```

### 4. Clean State Between Tests

```typescript
describe('Isolated Tests', () => {
  let localToken: TokenContract;

  beforeEach(async () => {
    // Deploy fresh contract for each test
    localToken = await TokenContract.deploy(
      wallet,
      'Test',
      'TST',
      18,
      deployer.getAddress()
    )
      .send()
      .deployed();
  });

  it('test 1', async () => {
    // Uses fresh contract
  });

  it('test 2', async () => {
    // Uses another fresh contract
  });
});
```

---

Next: [E2E Utilities](./05-e2e-utilities.md)
