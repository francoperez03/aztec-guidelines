# Wallet Setup

This guide covers wallet initialization, PXE setup, and account creation for Aztec frontend applications.

## Overview

The wallet setup involves:
1. Creating an EmbeddedWallet (browser-based PXE)
2. Registering the PXE globally
3. Registering deployed contracts
4. Creating or connecting to an account

---

## EmbeddedWallet Initialization

### Creating the Wallet

```typescript
import { EmbeddedWallet } from '@/providers/aztec/embedded-wallet';

class AztecWalletProvider {
  private wallet: EmbeddedWallet | null = null;
  private pxe: PXE | null = null;
  private aztecNode: AztecNode | null = null;

  async initialize(): Promise<void> {
    // 1. Create EmbeddedWallet
    this.wallet = await EmbeddedWallet.initialize(this.nodeUrl);

    // 2. Extract PXE and AztecNode
    this.pxe = this.wallet.getPXE();
    this.aztecNode = this.wallet.getAztecNode();

    // 3. Register PXE globally for other services
    await pxeService.registerPXE(this.pxe, this.aztecNode);

    // 4. Register deployed contracts
    await this.registerDeployedContracts();
  }
}
```

### EmbeddedWallet Implementation

```typescript
import { BaseWallet } from '@aztec/aztec.js/wallet';
import { createAztecNodeClient } from '@aztec/aztec.js/node';
import { createPXE, getPXEConfig } from '@aztec/pxe/client';

export class EmbeddedWallet extends BaseWallet {
  private pxe: PXE;
  private aztecNode: AztecNode;
  private accounts: Map<string, Account> = new Map();

  static async initialize(nodeUrl: string): Promise<EmbeddedWallet> {
    // 1. Create AztecNode client
    const aztecNode = createAztecNodeClient(nodeUrl);

    // 2. Configure PXE
    const config = getPXEConfig();
    config.l1Contracts = await aztecNode.getL1ContractAddresses();
    config.proverEnabled = false;  // No proving in browser
    config.l2BlockBatchSize = 5;

    // 3. Create PXE
    const pxe = await createPXE(aztecNode, config);

    // 4. Register SponsoredFPC for fee payment
    const sponsoredContract = await EmbeddedWallet.getSponsoredFPCContract();
    await pxe.registerContract(sponsoredContract);

    return new EmbeddedWallet(pxe, aztecNode);
  }

  getPXE(): PXE {
    return this.pxe;
  }

  getAztecNode(): AztecNode {
    return this.aztecNode;
  }
}
```

---

## Account Creation

### Schnorr Account Pattern

```typescript
import { Fr } from '@aztec/aztec.js/fields';
import { deriveSigningKey, GrumpkinScalar } from '@aztec/stdlib';
import { SchnorrAccountContract } from '@aztec/accounts/schnorr';
import { AccountManager } from '@aztec/aztec.js/account';

async createAccount(): Promise<IWalletAccount> {
  // 1. Generate random keys
  const salt = Fr.random();
  const secretKey = Fr.random();
  const signingKey = deriveSigningKey(secretKey);

  // 2. Create Schnorr account contract
  const accountContract = new SchnorrAccountContract(signingKey);

  // 3. Create AccountManager
  const accountManager = await AccountManager.create(
    this.wallet!,      // EmbeddedWallet
    secretKey,         // For note decryption
    accountContract,   // Account type
    salt               // Unique salt
  );

  // 4. Get account instance and artifact
  const instance = accountManager.getInstance();
  const artifact = accountManager.getAccountContractArtifact();

  // 5. Register account with PXE BEFORE deployment
  await this.pxe!.registerAccount(secretKey, instance.salt);
  await this.wallet!.registerContract(instance, artifact, secretKey);

  // 6. Deploy account contract with sponsored fees
  const deployMethod = await accountManager.getDeployMethod();
  const deployOpts = {
    fee: {
      paymentMethod: new SponsoredFeePaymentMethod(sponsoredAddress),
    },
  };

  const receipt = await deployMethod.send(deployOpts).wait({ timeout: 120 });

  // 7. Store in localStorage for persistence
  const address = instance.address.toString();
  localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify({
    address,
    signingKey: signingKey.toString(),
    secretKey: secretKey.toString(),
    salt: salt.toString(),
  }));

  return new AztecAccount(this.wallet!, instance.address);
}
```

### Account Persistence

```typescript
interface AztecAccountData {
  address: string;      // Contract address
  signingKey: string;   // Hex string for signing
  secretKey: string;    // Hex string for decryption
  salt: string;         // Hex string for deterministic address
}

const LOCAL_STORAGE_KEY = 'aztec_account';

// Save on creation
function saveAccount(data: AztecAccountData): void {
  localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify(data));
}

// Load on reconnection
function loadAccount(): AztecAccountData | null {
  const stored = localStorage.getItem(LOCAL_STORAGE_KEY);
  if (!stored) return null;
  return JSON.parse(stored);
}

// Clear on disconnect
function clearAccount(): void {
  localStorage.removeItem(LOCAL_STORAGE_KEY);
}
```

---

## Account Connection (Reconnection)

### Reconnecting Existing Account

```typescript
async connect(): Promise<IWalletAccount> {
  // 1. Load account data from localStorage
  const stored = localStorage.getItem(LOCAL_STORAGE_KEY);
  if (!stored) {
    throw new Error('No account found');
  }
  const parsed: AztecAccountData = JSON.parse(stored);

  // 2. Reconstruct signing key from hex
  const signingKeyBuffer = Buffer.from(parsed.signingKey.replace('0x', ''), 'hex');
  const signingPrivateKey = GrumpkinScalar.fromBuffer(signingKeyBuffer);

  // 3. Reconstruct other keys
  const secretKey = Fr.fromString(parsed.secretKey);
  const salt = Fr.fromString(parsed.salt);
  const address = AztecAddress.fromString(parsed.address);

  // 4. Create Schnorr account contract
  const accountContract = new SchnorrAccountContract(signingPrivateKey);

  // 5. Create AccountManager (links to existing account)
  const accountManager = await AccountManager.create(
    this.wallet!,
    secretKey,
    accountContract,
    salt
  );

  // 6. Get instance and register with PXE
  const instance = accountManager.getInstance();
  const artifact = accountManager.getAccountContractArtifact();

  await this.pxe!.registerAccount(secretKey, instance.salt);
  await this.wallet!.registerContract(instance, artifact, secretKey);

  // 7. Return account wrapper
  return new AztecAccount(this.wallet!, address);
}
```

---

## Contract Registration

### Registering Deployed Contracts

```typescript
async registerDeployedContracts(): Promise<void> {
  const contracts = [
    {
      address: process.env.NEXT_PUBLIC_TOKEN_CONTRACT_ADDRESS!,
      artifact: TokenContract.artifact,
      name: 'Token',
    },
    {
      address: process.env.NEXT_PUBLIC_VAULT_CONTRACT_ADDRESS!,
      artifact: VaultContract.artifact,
      name: 'Vault',
    },
    {
      address: process.env.NEXT_PUBLIC_BRIDGE_CONTRACT_ADDRESS!,
      artifact: BridgeContract.artifact,
      name: 'Bridge',
    },
  ];

  for (const contract of contracts) {
    await this.registerContract(contract);
  }
}

private async registerContract(contract: {
  address: string;
  artifact: ContractArtifact;
  name: string;
}): Promise<void> {
  const aztecAddress = AztecAddress.fromString(contract.address);

  // Fetch contract instance from AztecNode
  const contractInstance = await this.aztecNode!.getContract(aztecAddress);

  if (!contractInstance) {
    console.warn(`Contract ${contract.name} not found on chain`);
    return;
  }

  // Register with PXE
  await this.pxe!.registerContract({
    instance: contractInstance,
    artifact: contract.artifact,
  });
}
```

### Ensuring Contracts are Registered

```typescript
async ensureContractsRegistered(contracts: Array<{
  address: string;
  artifact: ContractArtifact;
  name: string;
}>): Promise<void> {
  for (const contract of contracts) {
    const address = AztecAddress.fromString(contract.address);

    try {
      // Check if already registered
      const existing = await this.pxe!.getContractInstance(address);
      if (existing) continue;
    } catch {
      // Not registered, fetch and register
    }

    const instance = await this.aztecNode!.getContract(address);
    if (instance) {
      await this.pxe!.registerContract({
        instance,
        artifact: contract.artifact,
      });
    }
  }
}
```

---

## SponsoredFPC (Fee Payment)

### What is SponsoredFPC?

SponsoredFPC (Sponsored Fee Payment Contract) allows transactions to be paid by a third party instead of the user.

```typescript
import { SponsoredFeePaymentMethod } from '@aztec/aztec.js/fee';

// Get sponsored FPC address from environment
const sponsoredAddress = AztecAddress.fromString(
  process.env.NEXT_PUBLIC_SPONSORED_FPC_ADDRESS!
);

// Use in transaction
const sendOpts = {
  from: userAddress,
  fee: {
    paymentMethod: new SponsoredFeePaymentMethod(sponsoredAddress),
  },
};

await contract.methods.someMethod().send(sendOpts).wait();
```

### Default Fee Options

```typescript
// In EmbeddedWallet
async getDefaultFeeOptions(
  from: AztecAddress,
  userFeeOptions?: UserFeeOptions
): Promise<FeeOptions> {
  // Default to sponsored fees
  return {
    paymentMethod: new SponsoredFeePaymentMethod(this.sponsoredAddress),
    gasSettings: GasSettings.default(),
  };
}
```

---

## PXE Service (Global Access)

### PXE Singleton

```typescript
class PXEService {
  private pxe: PXE | null = null;
  private aztecNode: AztecNode | null = null;

  async registerPXE(pxe: PXE, aztecNode?: AztecNode): Promise<void> {
    this.pxe = pxe;
    this.aztecNode = aztecNode ?? null;
  }

  getPXE(): PXE {
    if (!this.pxe) {
      throw new Error('PXE not initialized');
    }
    return this.pxe;
  }

  getAztecNode(): AztecNode {
    if (!this.aztecNode) {
      throw new Error('AztecNode not initialized');
    }
    return this.aztecNode;
  }

  isInitialized(): boolean {
    return this.pxe !== null;
  }

  clearPXE(): void {
    this.pxe = null;
    this.aztecNode = null;
  }
}

export const pxeService = new PXEService();
```

### Usage in Services

```typescript
// In VaultProvider
import { pxeService } from '@/services/pxe/pxeService';

async createEntry(params: EntryParams): Promise<string> {
  const pxe = pxeService.getPXE();
  const aztecNode = pxeService.getAztecNode();

  // Use PXE and AztecNode...
}
```

---

## Complete Initialization Flow

```typescript
class AztecWalletProvider implements IExtendedWalletProvider {
  private initialized = false;

  async initialize(): Promise<void> {
    if (this.initialized) return;

    try {
      // 1. Create EmbeddedWallet with PXE
      this.wallet = await EmbeddedWallet.initialize(this.nodeUrl);
      this.pxe = this.wallet.getPXE();
      this.aztecNode = this.wallet.getAztecNode();

      // 2. Register PXE globally
      await pxeService.registerPXE(this.pxe, this.aztecNode);

      // 3. Register deployed contracts
      await this.registerDeployedContracts();

      this.initialized = true;
    } catch (error) {
      console.error('Failed to initialize wallet:', error);
      throw error;
    }
  }

  async connect(): Promise<IWalletAccount> {
    await this.ensureInitialized();

    if (this.hasExistingAccount()) {
      return this.reconnectExistingAccount();
    }

    throw new Error('No existing account found');
  }

  async createAccount(): Promise<IWalletAccount> {
    await this.ensureInitialized();
    return this.deployNewAccount();
  }

  private async ensureInitialized(): Promise<void> {
    if (!this.initialized) {
      await this.initialize();
    }
  }
}
```

---

## Error Handling

### Common Initialization Errors

```typescript
// Sync failures
if (errorMessage.includes('No local block hash') ||
    errorMessage.includes('Failed to get a note')) {
  throw new Error(
    'Network synchronization failed. This can happen when the testnet is very active.\n\n' +
    'Solutions:\n' +
    '1. Wait a moment and try again\n' +
    '2. Refresh the page to restart sync\n' +
    '3. Clear browser data if problem persists'
  );
}

// Contract not found
if (errorMessage.includes('Contract not found')) {
  throw new Error(
    'Contract not deployed. Check that the contract address is correct ' +
    'and the sandbox is running.'
  );
}
```

### IndexedDB Cleanup

```typescript
// For corrupted PXE state
async function cleanPXEIndexedDB(): Promise<void> {
  const databases = await indexedDB.databases();
  const pxeDatabases = databases.filter(db =>
    db.name?.includes('pxe') || db.name?.includes('aztec')
  );

  for (const db of pxeDatabases) {
    if (db.name) {
      indexedDB.deleteDatabase(db.name);
    }
  }
}
```

---

## Best Practices

### 1. Initialize Once

```typescript
// Good - Initialize on first use
class AztecWalletProvider {
  private initPromise: Promise<void> | null = null;

  async ensureInitialized(): Promise<void> {
    if (!this.initPromise) {
      this.initPromise = this.initialize();
    }
    return this.initPromise;
  }
}

// Bad - Multiple initializations
await provider.initialize();
await provider.initialize(); // Redundant!
```

### 2. Check Connection Before Operations

```typescript
// Good - Check connection
if (!walletService.isConnected()) {
  throw new Error('Wallet must be connected');
}
const result = await vaultService.createEntry(params);

// Bad - Assume connected
const result = await vaultService.createEntry(params); // May throw!
```

### 3. Handle Account Not Found

```typescript
// Good - Graceful handling
if (provider.hasExistingAccount()) {
  await provider.connect();
} else {
  // Prompt user to create account
  showCreateAccountModal();
}

// Bad - Assume account exists
await provider.connect(); // Throws if no account!
```

---

Next: [Contract Interaction](./03-contract-interaction.md)
