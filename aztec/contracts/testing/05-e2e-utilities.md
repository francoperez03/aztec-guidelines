# E2E Utilities

This guide covers helper functions and utilities for Aztec e2e tests.

## Setup Utilities

### Complete Setup Function

```typescript
import { AztecAddress, Fr } from '@aztec/aztec.js';
import { createAztecNodeClient } from '@aztec/aztec.js/node';
import { registerInitialSandboxAccountsInWallet, TestWallet } from '@aztec/test-wallet/server';
import { createStore } from '@aztec/kv-store/lmdb-v2';
import { getPXEConfig } from '@aztec/pxe/server';
import type { AztecLMDBStoreV2 } from '@aztec/kv-store/lmdb-v2';
import type { PXE } from '@aztec/pxe/server';

const { NODE_URL = 'http://localhost:8080' } = process.env;
const node = createAztecNodeClient(NODE_URL);

export const setupTestSuite = async () => {
  // Create persistent LMDB store
  const store: AztecLMDBStoreV2 = await createStore('pxe', 2, {
    dataDirectory: 'store',
    dataStoreMapSizeKb: 1e6,
  });

  // Configure PXE
  const l1Contracts = await node.getL1ContractAddresses();
  const pxeConfig = {
    ...getPXEConfig(),
    l1Contracts,
    proverEnabled: false,
  };

  // Create test wallet
  const wallet: TestWallet = await TestWallet.create(node, pxeConfig, { store });
  const pxe: PXE = (wallet as any).pxe;

  // Register funded sandbox accounts
  const accounts: AztecAddress[] = await registerInitialSandboxAccountsInWallet(wallet);

  return { pxe, store, wallet, accounts };
};
```

---

## Constants

```typescript
// Common amounts
export const AMOUNT = 1000n;

// Utility to create amounts (multiples of AMOUNT)
export const wad = (n: number = 1) => AMOUNT * BigInt(n);

// Usage
const amount = wad(10);  // 10000n
```

---

## AuthWit Helpers

### Private AuthWit

```typescript
import { AuthWitness } from '@aztec/aztec.js/authorization';
import type { ContractFunctionInteraction } from '@aztec/aztec.js/contracts';

export async function setPrivateAuthWit(
  caller: AztecAddress,
  action: ContractFunctionInteraction,
  authorizer: AztecAddress,
  wallet: Wallet,
): Promise<AuthWitness> {
  return wallet.createAuthWit(authorizer, { caller, action } as any);
}

// Usage
const transferAction = token.methods.transfer_private_to_private(
  alice,
  vault.address,
  amount,
  nonce
);

const witness = await setPrivateAuthWit(
  vault.address,    // caller (contract executing the transfer)
  transferAction,   // the action being authorized
  alice,            // authorizer (token owner)
  wallet
);
```

### Public AuthWit

```typescript
export async function setPublicAuthWit(
  caller: AztecAddress,
  action: ContractFunctionInteraction,
  authorizer: AztecAddress,
  wallet: TestWallet,
) {
  const validateAction = await wallet.setPublicAuthWit(
    authorizer,
    { caller, action } as any,
    true,  // approved
  );
  await validateAction.send().wait();
}

// Usage
await setPublicAuthWit(
  vault.address,
  token.methods.transfer_public_to_public(alice, vault.address, amount, nonce),
  alice,
  wallet
);
```

---

## Balance Assertion Helpers

### Check Both Balances

```typescript
export const expectTokenBalances = async (
  token: TokenContract,
  address: AztecAddress | { getAddress: () => AztecAddress },
  publicBalance: bigint | number | Fr,
  privateBalance: bigint | number | Fr,
  caller?: TestWallet,
) => {
  const aztecAddress = address instanceof AztecAddress
    ? address
    : address.getAddress();

  const t = caller ? token.withWallet(caller) : token;

  const toBigInt = (val: bigint | number | Fr) => {
    if (typeof val === 'bigint') return val;
    if (typeof val === 'number') return BigInt(val);
    if (val instanceof Fr) return val.toBigInt();
    throw new Error('Unsupported type for balance');
  };

  expect(
    await t.methods.balance_of_public(aztecAddress).simulate({ from: aztecAddress })
  ).toBe(toBigInt(publicBalance));

  expect(
    await t.methods.balance_of_private(aztecAddress).simulate({ from: aztecAddress })
  ).toBe(toBigInt(privateBalance));
};

// Usage
await expectTokenBalances(token, alice, 0n, 1000n);  // 0 public, 1000 private
```

### Note Inspection

```typescript
import { UniqueNote } from '@aztec/aztec.js/note';

export const expectUintNote = (
  note: UniqueNote,
  amount: bigint,
  owner: AztecAddress
) => {
  // UintNote structure: [owner, randomness, amount]
  expect(note.note.items[0]).toEqual(new Fr(owner.toBigInt()));
  expect(note.note.items[2]).toEqual(new Fr(amount));
};
```

---

## Cryptographic Helpers

### Generate Commitment

Matches contract logic: `commitment = poseidon2Hash([entityId, amount, secret])`

```typescript
import { poseidon2Hash } from '@aztec/foundation/crypto';

export async function generateCommitment(
  entityId: Fr,
  amount: bigint,
  secret: Fr
): Promise<Fr> {
  return await poseidon2Hash([entityId, new Fr(amount), secret]);
}

// Usage
const secret = Fr.random();
const commitment = await generateCommitment(entityId, 1000n, secret);
```

### Compute Nullifier

```typescript
export async function computeNullifier(
  entityId: Fr,
  commitment: Fr,
  recipient: Fr
): Promise<Fr> {
  const hash = await poseidon2Hash([entityId, commitment, recipient]);
  return truncateTo248Bits(hash);  // For bridge compatibility
}
```

### 248-Bit Truncation (bridge Compatibility)

Values sent through bridge must fit in 31 bytes (248 bits):

```typescript
export function truncateTo248Bits(value: Fr): Fr {
  const bytes = value.toBuffer();
  bytes[0] = 0;  // Zero out first byte
  return Fr.fromBuffer(bytes);
}

export function generateRandom248BitField(): Fr {
  return truncateTo248Bits(Fr.random());
}
```

---

## ID Generators

```typescript
// Secret (internal to Aztec, full 256 bits)
export function generateSecret(): Fr {
  return Fr.random();
}

// Entry ID (truncated for bridge)
export function generateEntryId(): Fr {
  return generateRandom248BitField();
}

// Entity ID (truncated for bridge)
export function generateEntityId(): Fr {
  return generateRandom248BitField();
}

// AuthWit nonce (internal to Aztec)
export function generateAuthwitNonce(): Fr {
  return Fr.random();
}
```

---

## Complete Entry Parameters Generator

```typescript
export async function generateEntryParams(entityId?: Fr, amount: bigint = AMOUNT) {
  const entity = entityId ? truncateTo248Bits(entityId) : generateEntityId();
  const secret = generateSecret();
  const commitment = await generateCommitment(entity, amount, secret);
  const entryId = generateEntryId();
  const authwitNonce = generateAuthwitNonce();
  const outcome = 1n; // YES

  return {
    entityId: entity,
    secret,
    commitment,
    entryId,
    authwitNonce,
    outcome,
  };
}

// Usage
const params = await generateEntryParams(undefined, 500n);
// params.entityId, params.secret, params.commitment, etc.
```

---

## High-Level Action Helpers

### Create Entry Helper

```typescript
export async function createEntry(
  vault: VaultContract,
  token: TokenContract,
  user: AztecAddress,
  admin: AztecAddress,
  amount: bigint,
  wallet: Wallet,
  options?: {
    entityId?: Fr;
    outcome?: bigint;
    commitment?: Fr;
    entryId?: Fr;
    authwitNonce?: Fr;
    secret?: Fr;
  },
) {
  // Generate or use provided params
  const params = options?.commitment && options?.secret && options?.entityId
    ? {
        entityId: options.entityId,
        secret: options.secret,
        commitment: options.commitment,
        outcome: options.outcome ?? 1n,
        entryId: options.entryId ?? generateEntryId(),
        authwitNonce: options.authwitNonce ?? generateAuthwitNonce(),
      }
    : await generateEntryParams(options?.entityId, amount);

  const { entityId, secret, commitment, entryId, authwitNonce, outcome } = params;

  // Validate outcome
  const outcomeU8 = Number(outcome);
  if (outcomeU8 !== 0 && outcomeU8 !== 1) {
    throw new Error(`Invalid outcome: ${outcomeU8}. Must be 0 or 1`);
  }

  // Validate amount
  if (amount <= 0n) {
    throw new Error(`Amount must be positive, got: ${amount}`);
  }
  const MAX_U128 = (1n << 128n) - 1n;
  if (amount > MAX_U128) {
    throw new Error(`Amount exceeds u128 max: ${amount}`);
  }

  // Create transfer authwit
  const transferAction = token.methods.transfer_private_to_private(
    user,
    admin,
    amount,
    authwitNonce,
  );
  const witness = await setPrivateAuthWit(vault.address, transferAction, user, wallet);

  // Execute entry creation
  const entryTx = await vault.methods
    .createEntry(entityId, outcomeU8, amount, commitment, entryId, authwitNonce, user)
    .with({ authWitnesses: [witness] })
    .send({ from: user })
    .wait();

  return {
    tx: entryTx,
    entityId,
    outcome,
    commitment,
    entryId,
    authwitNonce,
    secret,  // Return for processing later
  };
}

// Usage
const result = await createEntry(vault, token, alice, admin, 1000n, wallet);
// result.secret needed to claim later
```

---

## Type Conversion Helpers

### toBigInt

```typescript
export function toBigInt(value: any): bigint {
  if (typeof value === 'bigint') return value;
  if (typeof value === 'number') return BigInt(value);
  if (typeof value === 'string') return BigInt(value);
  if (value && typeof value.toBigInt === 'function') {
    return value.toBigInt();  // Fr, AztecAddress, etc.
  }
  if (value && typeof value.toString === 'function') {
    return BigInt(value.toString());
  }
  throw new Error(`Cannot convert ${typeof value} to bigint`);
}

// Usage
const amount = toBigInt(someFrValue);
const address = toBigInt(aztecAddress);
```

---

## Error Handling Helpers

### Format Test Errors

BigInt values can cause JSON serialization issues. Use this helper:

```typescript
export function formatTestError(error: any): string {
  if (!error) return 'Unknown error';

  // Handle Jest assertion errors
  if (error.matcherResult) {
    const { actual, expected } = error.matcherResult;
    return `Test Assertion Failed:\n  Expected: ${stringifyValue(expected)}\n  Received: ${stringifyValue(actual)}`;
  }

  // Handle regular errors
  if (error.message) {
    return `Error: ${error.message}`;
  }

  return `Error: ${String(error)}`;
}

function stringifyValue(value: any): string {
  if (typeof value === 'bigint') return `${value.toString()}n`;
  if (value === null) return 'null';
  if (value === undefined) return 'undefined';
  if (typeof value === 'object') {
    try {
      return JSON.stringify(value, (_, v) =>
        typeof v === 'bigint' ? `${v.toString()}n` : v
      );
    } catch {
      return String(value);
    }
  }
  return String(value);
}
```

### Run Test Step with Error Handling

```typescript
export async function runTestStep<T>(
  stepName: string,
  fn: () => Promise<T>
): Promise<T | null> {
  try {
    return await fn();
  } catch (error: any) {
    console.error(`\nFailed at: ${stepName}`);
    console.error(formatTestError(error));

    const sanitizedError = new Error(formatTestError(error));
    if (error?.stack) {
      sanitizedError.stack = error.stack;
    }
    throw sanitizedError;
  }
}

// Usage
const result = await runTestStep('Mint tokens to alice', async () => {
  return token.methods.mint_to_public(alice, 1000n)
    .send({ from: deployer })
    .wait();
});
```

---

## Contract Deployment Helpers

### Deploy Token with Minter

```typescript
import { Contract, DeployOptions } from '@aztec/aztec.js/contracts';

export async function deployTokenWithMinter(
  wallet: Wallet,
  deployer: AztecAddress,
  options?: DeployOptions
) {
  return Contract.deploy(
    wallet,
    TokenContractArtifact,
    ['PrivateToken', 'PT', 18, deployer, AztecAddress.ZERO],
    'constructor_with_minter',
  )
    .send({ ...options, from: deployer })
    .deployed();
}
```

### Deploy Token with Initial Supply

```typescript
export async function deployTokenWithInitialSupply(
  wallet: Wallet,
  deployer: AztecAddress,
  options?: DeployOptions
) {
  return Contract.deploy(
    wallet,
    TokenContractArtifact,
    ['PrivateToken', 'PT', 18, 0, deployer, deployer],
    'constructor_with_initial_supply',
  )
    .send({ ...options, from: deployer })
    .deployed();
}
```

---

## Complete Utils File Example

```typescript
// e2e/utils.ts

import { Fr, AztecAddress } from '@aztec/aztec.js';
import { createAztecNodeClient } from '@aztec/aztec.js/node';
import { poseidon2Hash } from '@aztec/foundation/crypto';
import { registerInitialSandboxAccountsInWallet, TestWallet } from '@aztec/test-wallet/server';
import { createStore } from '@aztec/kv-store/lmdb-v2';
import { getPXEConfig } from '@aztec/pxe/server';

import { TokenContract } from '../artifacts/Token.js';

const NODE_URL = process.env.AZTEC_NODE_URL || 'http://localhost:8080';
const node = createAztecNodeClient(NODE_URL);

// ============================================
// Setup
// ============================================

export const setupTestSuite = async () => {
  const store = await createStore('pxe', 2, { dataDirectory: 'store' });
  const l1Contracts = await node.getL1ContractAddresses();
  const wallet = await TestWallet.create(
    node,
    { ...getPXEConfig(), l1Contracts, proverEnabled: false },
    { store }
  );
  const accounts = await registerInitialSandboxAccountsInWallet(wallet);
  return { store, wallet, accounts };
};

// ============================================
// Constants
// ============================================

export const AMOUNT = 1000n;
export const wad = (n: number = 1) => AMOUNT * BigInt(n);

// ============================================
// AuthWit
// ============================================

export async function setPrivateAuthWit(caller, action, authorizer, wallet) {
  return wallet.createAuthWit(authorizer, { caller, action });
}

// ============================================
// Balance Assertions
// ============================================

export const expectTokenBalances = async (token, address, pub, priv) => {
  const addr = address.getAddress?.() ?? address;
  expect(await token.methods.balance_of_public(addr).simulate({ from: addr }))
    .toBe(typeof pub === 'bigint' ? pub : BigInt(pub));
  expect(await token.methods.balance_of_private(addr).simulate({ from: addr }))
    .toBe(typeof priv === 'bigint' ? priv : BigInt(priv));
};

// ============================================
// Crypto Helpers
// ============================================

export const truncateTo248Bits = (value: Fr): Fr => {
  const bytes = value.toBuffer();
  bytes[0] = 0;
  return Fr.fromBuffer(bytes);
};

export const generateSecret = () => Fr.random();
export const generateEntryId = () => truncateTo248Bits(Fr.random());
export const generateEntityId = () => truncateTo248Bits(Fr.random());
export const generateAuthwitNonce = () => Fr.random();

export const generateCommitment = async (entityId, amount, secret) => {
  return poseidon2Hash([entityId, new Fr(amount), secret]);
};

// ============================================
// Error Handling
// ============================================

export async function runTestStep<T>(stepName: string, fn: () => Promise<T>) {
  try {
    return await fn();
  } catch (error: any) {
    console.error(`Failed at: ${stepName}`);
    throw error;
  }
}
```

---

Back to [Testing Overview](./index.md)
