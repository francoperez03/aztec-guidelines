# Types & Utilities

This guide covers type definitions, address handling, and utility functions for Aztec frontend development.

## Core Aztec Types

### Address Types

```typescript
import { AztecAddress } from '@aztec/stdlib/aztec-address';
import { EthAddress } from '@aztec/aztec.js/addresses';

// Aztec Address (32 bytes, for Aztec contracts and accounts)
const aztecAddr = AztecAddress.fromString('0x1234...');
const aztecAddrFromBigInt = AztecAddress.fromBigInt(123456n);
const isZero = aztecAddr.isZero();
const addressString = aztecAddr.toString();
const addressBigInt = aztecAddr.toBigInt();

// Ethereum Address (20 bytes, for L1 contracts)
const ethAddr = EthAddress.fromString('0x1234...');
```

### Field Elements

```typescript
import { Fr } from '@aztec/aztec.js/fields';

// Field element (254-bit prime field element)
const field = Fr.random();
const fieldFromString = Fr.fromString('0x1234...');
const fieldFromBigInt = new Fr(123456n);
const fieldFromNumber = new Fr(123456);

// Conversions
const bigint = field.toBigInt();
const buffer = field.toBuffer();
const string = field.toString();
```

### Grumpkin Scalar (Signing Keys)

```typescript
import { GrumpkinScalar, deriveSigningKey } from '@aztec/stdlib';

// Generate signing key from secret
const secretKey = Fr.random();
const signingKey = deriveSigningKey(secretKey);

// Reconstruct from buffer
const keyBuffer = Buffer.from(signingKeyHex.replace('0x', ''), 'hex');
const signingPrivateKey = GrumpkinScalar.fromBuffer(keyBuffer);
```

---

## Wallet Interfaces

### IWalletAccount

```typescript
interface IWalletAccount {
  getAddress(): AztecAddress;
}
```

### IWalletProvider

```typescript
interface IWalletProvider {
  connect(options?: unknown): Promise<IWalletAccount>;
  disconnect(): void;
  clearAccount(): void;
  getAccount(): IWalletAccount | null;
  isConnected(): boolean;
  getProviderName(): string;
  hasExistingAccount(): boolean;
  getAccountStatus(): 'none' | 'exists' | 'connected';
}
```

### IExtendedWalletProvider

```typescript
interface IExtendedWalletProvider extends IWalletProvider {
  createAccount(options?: unknown): Promise<IWalletAccount>;

  sendTransaction(
    interaction: ContractFunctionInteraction,
    authWitnesses?: AuthWitness[],
    from?: AztecAddress
  ): Promise<void>;

  simulateTransaction(
    interaction: ContractFunctionInteraction
  ): Promise<unknown>;

  registerContract?(
    artifact: ContractArtifact,
    deployer: AztecAddress,
    salt: Fr,
    args: unknown[]
  ): Promise<void>;
}
```

---

## Wallet State Types

```typescript
type WalletConnectionStatus =
  | 'disconnected'
  | 'connecting'
  | 'connected'
  | 'error';

type AccountStatus =
  | 'checking'
  | 'none'
  | 'exists'
  | 'connected';

type WalletType = 'aztec' | 'ethereum' | 'metamask';

interface WalletInfo {
  address: string;
  type: WalletType;
  chainId?: number;
  pxe?: PXE;
  accounts?: string[];
}

interface WalletState {
  status: WalletConnectionStatus;
  accountStatus: AccountStatus;
  wallet: WalletInfo | null;
  error: string | null;
}
```

---

## Aztec Configuration

```typescript
interface AztecWalletConfig {
  nodeUrl?: string;
  proverEnabled?: boolean;
  accountType?: 'ecdsa' | 'schnorr';
}

interface AztecAccountData {
  address: string;       // Contract address (hex)
  signingKey: string;    // Signing private key (hex)
  secretKey: string;     // Decryption key (hex)
  salt: string;          // Account salt (hex)
}

// Environment configuration
const aztecConfig = {
  pxeUrl: process.env.NEXT_PUBLIC_PXE_URL || 'http://localhost:8080',
  proverEnabled: true,
  accountType: 'schnorr' as const,
  contracts: {
    vault: process.env.NEXT_PUBLIC_VAULT_CONTRACT_ADDRESS || '',
    token: process.env.NEXT_PUBLIC_TOKEN_CONTRACT_ADDRESS || '',
    bridge: process.env.NEXT_PUBLIC_BRIDGE_CONTRACT_ADDRESS || '',
  },
};
```

---

## Utility Functions

### Hex Normalization

```typescript
/**
 * Normalizes a value to 0x-prefixed 64-character hex string
 * Used for Field values, nonces, IDs
 */
function normalizeHex64(value: string | bigint): string {
  if (typeof value === 'bigint') {
    return '0x' + value.toString(16).padStart(64, '0');
  }

  // Remove 0x prefix if present
  let hex = value.startsWith('0x') || value.startsWith('0X')
    ? value.slice(2)
    : value;

  // Pad to 64 characters
  hex = hex.padStart(64, '0');

  return '0x' + hex.toLowerCase();
}

// Usage
normalizeHex64(123n);              // '0x000...007b'
normalizeHex64('abc');             // '0x000...0abc'
normalizeHex64('0x123');           // '0x000...0123'
```

### Type Conversion

```typescript
/**
 * Converts various types to bigint
 */
function toBigInt(value: unknown): bigint {
  if (typeof value === 'bigint') {
    return value;
  }

  if (typeof value === 'number') {
    return BigInt(value);
  }

  if (typeof value === 'string') {
    return BigInt(value);
  }

  // Handle Fr, AztecAddress, etc.
  if (value && typeof (value as any).toBigInt === 'function') {
    return (value as any).toBigInt();
  }

  // Fallback to toString
  if (value && typeof (value as any).toString === 'function') {
    return BigInt((value as any).toString());
  }

  throw new Error(`Cannot convert ${typeof value} to bigint`);
}
```

### Amount Formatting

```typescript
/**
 * Converts amount to wei (18 decimals)
 */
function toWei(amount: number | string | bigint): bigint {
  const value = typeof amount === 'bigint' ? amount : BigInt(amount);
  return value * BigInt(10 ** 18);
}

/**
 * Converts wei to human-readable amount
 */
function fromWei(wei: bigint, decimals = 18): string {
  const divisor = BigInt(10 ** decimals);
  const whole = wei / divisor;
  const remainder = wei % divisor;

  if (remainder === 0n) {
    return whole.toString();
  }

  const remainderStr = remainder.toString().padStart(decimals, '0');
  const trimmed = remainderStr.replace(/0+$/, '');

  return `${whole}.${trimmed}`;
}

// Usage
toWei(100);                  // 100000000000000000000n
fromWei(100000000000000000000n);  // '100'
fromWei(123456789012345678901n);  // '123.456789012345678901'
```

---

## Cryptographic Utilities

### Commitment Generation

```typescript
import { poseidon2Hash } from '@aztec/foundation/crypto';

/**
 * Generates commitment: poseidon2Hash([entityId, amount, secret])
 * Matches contract logic
 */
async function generateCommitment(
  entityId: Fr,
  amount: bigint,
  secret: Fr
): Promise<Fr> {
  return poseidon2Hash([entityId, new Fr(amount), secret]);
}

// Usage
const secret = Fr.random();
const commitment = await generateCommitment(
  Fr.fromString(entityId),
  1000n,
  secret
);
```

### Nullifier Computation

```typescript
/**
 * Computes nullifier: poseidon2Hash([entityId, commitment, recipient])
 */
async function computeNullifier(
  entityId: Fr,
  commitment: Fr,
  recipient: Fr
): Promise<Fr> {
  return poseidon2Hash([entityId, commitment, recipient]);
}
```

### ID Generators

```typescript
/**
 * Generates random entry ID
 */
function generateEntryId(): Fr {
  return Fr.random();
}

/**
 * Generates random entity ID
 */
function generateEntityId(): Fr {
  return Fr.random();
}

/**
 * Generates random authwit nonce
 */
function generateAuthwitNonce(): Fr {
  return Fr.random();
}

/**
 * Generates random secret for commitments
 */
function generateSecret(): Fr {
  return Fr.random();
}
```

---

## Entry Parameter Generation

```typescript
interface EntryParams {
  entityId: string;
  outcome: number;
  amount: number;
  tokenAddress: string;
  commitment: string;
  entryId: string;
  authwitNonce: string;
  secret: string;
}

interface SimpleEntryParams {
  entityId: string;
  outcome: number;
  amount: number;
  tokenAddress: string;
}

/**
 * Transforms simple entry params to full params
 * Generates cryptographic values
 */
async function transformEntryParams(simple: SimpleEntryParams): Promise<EntryParams> {
  const secret = generateSecret();
  const commitment = await generateCommitment(
    Fr.fromString(simple.entityId),
    BigInt(simple.amount) * BigInt(10 ** 18),
    secret
  );
  const betId = generateEntryId();
  const authwitNonce = generateAuthwitNonce();

  return {
    entityId: simple.entityId,
    outcome: simple.outcome,
    amount: simple.amount,
    tokenAddress: simple.tokenAddress,
    commitment: commitment.toString(),
    entryId: betId.toString(),
    authwitNonce: authwitNonce.toString(),
    secret: secret.toString(),
  };
}
```

---

## Error Formatting

```typescript
/**
 * Safely stringify values including BigInt
 */
function stringifyValue(value: unknown): string {
  if (typeof value === 'bigint') {
    return `${value.toString()}n`;
  }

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

/**
 * Formats error for display
 */
function formatError(error: unknown): string {
  if (!error) return 'Unknown error';

  if (error instanceof Error) {
    return error.message;
  }

  return String(error);
}
```

---

## Local Storage Helpers

```typescript
const ACCOUNT_STORAGE_KEY = 'aztec_account';
const ENTRIES_STORAGE_KEY = 'aztec_user_entries';

/**
 * Saves account data to localStorage
 */
function saveAccountData(data: AztecAccountData): void {
  localStorage.setItem(ACCOUNT_STORAGE_KEY, JSON.stringify(data));
}

/**
 * Loads account data from localStorage
 */
function loadAccountData(): AztecAccountData | null {
  const stored = localStorage.getItem(ACCOUNT_STORAGE_KEY);
  if (!stored) return null;

  try {
    return JSON.parse(stored);
  } catch {
    return null;
  }
}

/**
 * Clears account data
 */
function clearAccountData(): void {
  localStorage.removeItem(ACCOUNT_STORAGE_KEY);
}

/**
 * Stores entry data for later processing
 */
interface StoredEntry {
  entityId: string;
  entryId: string;
  commitment: string;
  secret: string;
  amount: string;
  outcome: number;
  timestamp: number;
}

function storeEntry(userAddress: string, entry: StoredEntry): void {
  const key = `${ENTRIES_STORAGE_KEY}_${userAddress}`;
  const existing = JSON.parse(localStorage.getItem(key) || '[]');
  existing.push(entry);
  localStorage.setItem(key, JSON.stringify(existing));
}

function getUserEntries(userAddress: string): StoredEntry[] {
  const key = `${ENTRIES_STORAGE_KEY}_${userAddress}`;
  return JSON.parse(localStorage.getItem(key) || '[]');
}

function getEntryByEntryId(userAddress: string, entryId: string): StoredEntry | null {
  const entries = getUserEntries(userAddress);
  return entries.find(e => e.entryId === entryId) || null;
}
```

---

## Contract Artifacts

### Auto-Generated Types

```typescript
// lib/contracts/Token.ts (auto-generated)
import { loadContractArtifact } from '@aztec/aztec.js/abi';
import TokenContractArtifactJson from '../target/token_contract-Token.json';

export const TokenContractArtifact = loadContractArtifact(
  TokenContractArtifactJson as NoirCompiledContract
);

export class TokenContract extends ContractBase {
  public static readonly artifact = TokenContractArtifact;

  public static async at(
    address: AztecAddress,
    wallet: Wallet
  ): Promise<TokenContract> {
    return Contract.at(address, TokenContract.artifact, wallet);
  }

  public declare methods: {
    balance_of_private: (owner: AztecAddressLike) => ContractFunctionInteraction;
    balance_of_public: (owner: AztecAddressLike) => ContractFunctionInteraction;
    transfer_private_to_private: (
      from: AztecAddressLike,
      to: AztecAddressLike,
      amount: bigint | number,
      nonce: FieldLike
    ) => ContractFunctionInteraction;
    mint_to_private: (
      to: AztecAddressLike,
      amount: bigint | number
    ) => ContractFunctionInteraction;
    // ... more methods
  };

  public static events = {
    Transfer: { /* ... */ },
    Mint: { /* ... */ },
  };
}
```

---

## Type Guards

```typescript
/**
 * Checks if value is an AztecAddress
 */
function isAztecAddress(value: unknown): value is AztecAddress {
  return value instanceof AztecAddress;
}

/**
 * Checks if value is a Fr (Field element)
 */
function isFr(value: unknown): value is Fr {
  return value instanceof Fr;
}

/**
 * Checks if value has getAddress method
 */
function hasGetAddress(value: unknown): value is { getAddress(): AztecAddress } {
  return (
    typeof value === 'object' &&
    value !== null &&
    typeof (value as any).getAddress === 'function'
  );
}

// Usage
function getAddress(value: AztecAddress | { getAddress(): AztecAddress }): AztecAddress {
  if (isAztecAddress(value)) {
    return value;
  }
  if (hasGetAddress(value)) {
    return value.getAddress();
  }
  throw new Error('Invalid address type');
}
```

---

## Common Import Patterns

```typescript
// Aztec types
import { AztecAddress } from '@aztec/stdlib/aztec-address';
import { Fr } from '@aztec/aztec.js/fields';
import { AuthWitness } from '@aztec/aztec.js/authorization';
import { TxStatus } from '@aztec/aztec.js';

// Account contracts
import { SchnorrAccountContract } from '@aztec/accounts/schnorr';
import { AccountManager } from '@aztec/aztec.js/account';

// Contract interaction
import { Contract, ContractBase, ContractFunctionInteraction } from '@aztec/aztec.js/contracts';

// Crypto
import { poseidon2Hash } from '@aztec/foundation/crypto';
import { deriveSigningKey, GrumpkinScalar } from '@aztec/stdlib';

// PXE
import { createPXE, getPXEConfig } from '@aztec/pxe/client';
import type { PXE } from '@aztec/pxe/server';

// Node
import { createAztecNodeClient } from '@aztec/aztec.js/node';
import type { AztecNode } from '@aztec/aztec.js';

// Fee payment
import { SponsoredFeePaymentMethod } from '@aztec/aztec.js/fee';
```

---

## Best Practices

### 1. Use Type-Safe Addresses

```typescript
// Good - Type-safe
const address = AztecAddress.fromString(addressString);
const contract = await TokenContract.at(address, wallet);

// Bad - Stringly-typed
const contract = await TokenContract.at(addressString as any, wallet);
```

### 2. Handle BigInt Properly

```typescript
// Good - BigInt for amounts
const amount = BigInt(inputValue) * BigInt(10 ** 18);

// Bad - Number (loses precision)
const amount = Number(inputValue) * 10 ** 18;
```

### 3. Normalize Hex Values

```typescript
// Good - Normalized
const entityId = normalizeHex64(rawEntityId);
const entryId = normalizeHex64(Fr.random().toString());

// Bad - Inconsistent formats
const entityId = rawEntityId; // May or may not have 0x prefix
```

### 4. Store Secrets Securely

```typescript
// Good - Store in localStorage with encryption
function storeSecret(entryId: string, secret: Fr): void {
  const key = `entry_secret_${entryId}`;
  localStorage.setItem(key, secret.toString());
}

// Bad - Expose secrets in state/logs
console.log('Secret:', secret.toString()); // Don't log secrets!
```

---

Back to [Frontend Overview](./index.md)
