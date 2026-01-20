# Contract Interaction

This guide covers how to interact with Aztec contracts from the frontend, including loading contracts, simulations, and transactions.

## Loading Contract Instances

### Using Auto-Generated Contract Classes

Contract classes are auto-generated from Noir contracts using `aztec-nargo codegen`:

```typescript
import { TokenContract } from '@/lib/contracts/Token';
import { VaultContract } from '@/lib/contracts/Vault';
import { AztecAddress } from '@aztec/stdlib/aztec-address';

// Get contract instance
const tokenAddress = AztecAddress.fromString(process.env.NEXT_PUBLIC_TOKEN_CONTRACT_ADDRESS!);
const token = await TokenContract.at(tokenAddress, wallet);

// Now you can call methods
const balance = await token.methods.balance_of_private(owner).simulate({ from: owner });
```

### Contract Class Structure

```typescript
// Auto-generated Token.ts
export class TokenContract extends ContractBase {
  // Type-safe method declarations
  public declare methods: {
    balance_of_private: ((owner: AztecAddressLike) => ContractFunctionInteraction) &
      Pick<ContractMethod, 'selector'>;

    transfer_private_to_private: ((
      from: AztecAddressLike,
      to: AztecAddressLike,
      amount: bigint | number,
      nonce: FieldLike
    ) => ContractFunctionInteraction) & Pick<ContractMethod, 'selector'>;

    mint_to_private: ((
      to: AztecAddressLike,
      amount: bigint | number
    ) => ContractFunctionInteraction) & Pick<ContractMethod, 'selector'>;

    // ... more methods
  };

  // Static factory
  public static async at(
    address: AztecAddress,
    wallet: Wallet
  ): Promise<TokenContract> {
    return Contract.at(address, TokenContract.artifact, wallet);
  }

  // Artifact for registration
  public static readonly artifact: ContractArtifact = TokenContractArtifact;
}
```

---

## Reading State (Simulations)

### Basic Simulation

Simulations read contract state without creating transactions:

```typescript
// Read public balance
const publicBalance = await token.methods
  .balance_of_public(owner)
  .simulate({ from: owner });

// Read private balance (requires owner context)
const privateBalance = await token.methods
  .balance_of_private(owner)
  .simulate({ from: owner });
```

### Simulation Options

```typescript
interface SimulateOptions {
  from: AztecAddress;           // Caller context (required for private)
  skipFeeEnforcement?: boolean; // Skip fee validation for read-only
}

// Read-only simulation (skip fees)
const balance = await token.methods
  .balance_of_private(owner)
  .simulate({
    from: owner,
    skipFeeEnforcement: true,  // No fees for reads
  });
```

### Queued Simulations

Use `pxeManager.enqueue()` to prevent concurrent PXE issues:

```typescript
import { pxeManager } from '@/services/pxe/pxeManager';

const balance = await pxeManager.enqueue(async () => {
  const token = await TokenContract.at(tokenAddress, wallet);
  return token.methods
    .balance_of_private(owner)
    .simulate({
      from: owner,
      skipFeeEnforcement: true,
    });
}, 'Loading private balance');
```

---

## Writing State (Transactions)

### Basic Transaction

```typescript
// Send transaction and wait for confirmation
await token.methods
  .transfer_private_to_private(from, to, amount, nonce)
  .send({ from })
  .wait({ timeout: 120 });
```

### Transaction Options

```typescript
interface SendOptions {
  from: AztecAddress;
  fee?: {
    paymentMethod: FeePaymentMethod;
    gasSettings?: GasSettings;
  };
}

// With sponsored fees
await token.methods
  .mint_to_private(recipient, amount)
  .send({
    from: minter,
    fee: {
      paymentMethod: new SponsoredFeePaymentMethod(sponsoredAddress),
    },
  })
  .wait({ timeout: 120 });
```

### Wait Options

```typescript
interface WaitOptions {
  timeout?: number;          // Max wait time in seconds
  interval?: number;         // Polling interval
  proven?: boolean;          // Wait for proof
}

// Wait with timeout
const receipt = await tx.wait({ timeout: 120 });

// Check receipt
if (receipt.status === TxStatus.SUCCESS) {
  console.log('Transaction succeeded');
  console.log('Block:', receipt.blockNumber);
}
```

---

## Using WalletConnectionManager

### Centralized Transaction Sending

```typescript
import { walletConnectionManager } from '@/lib/wallet/WalletConnectionManager';

class VaultProvider {
  async createEntry(params: EntryParams): Promise<string> {
    return pxeManager.enqueue(async () => {
      const wallet = await this.getWallet();
      const vault = await VaultContract.at(vaultAddress, wallet);

      // Build interaction
      const interaction = vault.methods.createEntry(
        Fr.fromString(params.entityId),
        params.outcome,
        params.amount,
        Fr.fromString(params.commitment),
        Fr.fromString(params.entryId),
        Fr.fromString(params.authwitNonce),
        params.from,
      );

      // Send via connection manager
      await walletConnectionManager.sendTransaction(
        interaction,
        authWitnesses,  // Optional auth witnesses
        params.from     // Sender address
      );

      return 'Transaction sent';
    }, 'Creating entry');
  }
}
```

### WalletConnectionManager Implementation

```typescript
class WalletConnectionManager {
  async sendTransaction(
    interaction: ContractFunctionInteraction,
    authWitnesses?: AuthWitness[],
    from?: AztecAddress
  ): Promise<void> {
    const provider = this.currentProvider as IExtendedWalletProvider;

    if (!provider) {
      throw new Error('No wallet connected');
    }

    return provider.sendTransaction(interaction, authWitnesses, from);
  }

  async simulateTransaction(
    interaction: ContractFunctionInteraction
  ): Promise<unknown> {
    const provider = this.currentProvider as IExtendedWalletProvider;

    if (!provider) {
      throw new Error('No wallet connected');
    }

    return provider.simulateTransaction(interaction);
  }
}
```

---

## Provider Implementation

### AztecWalletProvider Transaction Handling

```typescript
class AztecWalletProvider implements IExtendedWalletProvider {
  async sendTransaction(
    interaction: ContractFunctionInteraction,
    authWitnesses?: AuthWitness[],
    from?: AztecAddress
  ): Promise<void> {
    let contractInteraction = interaction;

    // Apply auth witnesses if provided
    if (authWitnesses && authWitnesses.length > 0) {
      contractInteraction = contractInteraction.with({ authWitnesses });
    }

    // Build send options with sponsored fees
    const sendOpts = {
      from: from ?? this.connectedAddress!,
      fee: {
        paymentMethod: new SponsoredFeePaymentMethod(this.sponsoredAddress),
      },
    };

    // Send and wait
    await contractInteraction.send(sendOpts).wait({ timeout: 120 });
  }

  async simulateTransaction(
    interaction: ContractFunctionInteraction
  ): Promise<unknown> {
    return interaction.simulate({
      from: this.connectedAddress!,
    });
  }
}
```

---

## Service Layer Pattern

### Facade Service

```typescript
// VaultService - Simplified API
class VaultService {
  private readonly vaultProvider: VaultProvider;

  async createEntry(params: SimpleEntryParams): Promise<string> {
    // 1. Check preconditions
    if (!walletService.isConnected()) {
      throw new Error('Wallet must be connected');
    }

    // 2. Transform simple params to full params
    const fullParams = await this.transformParams(params);

    // 3. Delegate to provider
    return this.vaultProvider.createEntry(fullParams);
  }

  private async transformParams(simple: SimpleEntryParams): Promise<EntryParams> {
    // Generate cryptographic parameters
    const secret = Fr.random();
    const commitment = await generateCommitment(
      Fr.fromString(simple.entityId),
      BigInt(simple.amount),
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
}
```

### Provider Implementation

```typescript
// VaultProvider - Actual contract interaction
class VaultProvider {
  async createEntry(params: EntryParams): Promise<string> {
    return pxeManager.enqueue(async () => {
      // 1. Ensure contracts are registered
      await this.ensureContractsRegistered([
        { address: params.tokenAddress, artifact: TokenContract.artifact, name: 'Token' },
        { address: this.contractAddress, artifact: VaultContract.artifact, name: 'Vault' },
      ]);

      // 2. Get wallet and contracts
      const wallet = await this.getWallet();
      const vaultContract = await VaultContract.at(
        AztecAddress.fromString(this.contractAddress),
        wallet
      );
      const tokenContract = await TokenContract.at(
        AztecAddress.fromString(params.tokenAddress),
        wallet
      );

      // 3. Get admin address from vault
      const adminAddress = await vaultContract.methods
        .get_admin()
        .simulate({ from: params.from, skipFeeEnforcement: true });

      // 4. Create auth witness for token transfer
      const amountInE18 = BigInt(params.amount) * BigInt(10 ** 18);
      const transferAction = tokenContract.methods.transfer_private_to_private(
        params.from,
        adminAddress,
        amountInE18,
        Fr.fromString(params.authwitNonce)
      );
      const authwit = await wallet.createAuthWit(params.from, {
        caller: AztecAddress.fromString(this.contractAddress),
        action: transferAction,
      });

      // 5. Build entry interaction
      const interaction = vaultContract.methods.createEntry(
        Fr.fromString(params.entityId),
        params.outcome,
        amountInE18,
        Fr.fromString(params.commitment),
        Fr.fromString(params.entryId),
        Fr.fromString(params.authwitNonce),
        params.from,
      );

      // 6. Send transaction
      await walletConnectionManager.sendTransaction(interaction, [authwit], params.from);

      return 'Entry created successfully';
    }, 'Creating entry');
  }
}
```

---

## Reading Contract Data

### TokenProvider Example

```typescript
class TokenProvider {
  async getTokenName(address: string): Promise<string> {
    return pxeManager.enqueue(async () => {
      const wallet = await this.getWallet();
      const contract = await TokenContract.at(
        AztecAddress.fromString(address),
        wallet
      );
      const from = this.account!.getAddress();

      return contract.methods.name().simulate({ from });
    }, 'Loading token name');
  }

  async getPrivateBalance(tokenAddress: string, owner: AztecAddress): Promise<bigint> {
    return pxeManager.enqueue(async () => {
      const wallet = await this.getWallet();
      const contract = await TokenContract.at(
        AztecAddress.fromString(tokenAddress),
        wallet
      );

      const balance = await contract.methods
        .balance_of_private(owner)
        .simulate({
          from: owner,
          skipFeeEnforcement: true,
        });

      return BigInt(balance.toString());
    }, 'Loading private balance');
  }

  async getPublicBalance(tokenAddress: string, owner: AztecAddress): Promise<bigint> {
    return pxeManager.enqueue(async () => {
      const wallet = await this.getWallet();
      const contract = await TokenContract.at(
        AztecAddress.fromString(tokenAddress),
        wallet
      );

      const balance = await contract.methods
        .balance_of_public(owner)
        .simulate({
          from: owner,
          skipFeeEnforcement: true,
        });

      return BigInt(balance.toString());
    }, 'Loading public balance');
  }
}
```

---

## Error Handling

### Transaction Errors

```typescript
async function sendWithErrorHandling(
  interaction: ContractFunctionInteraction,
  from: AztecAddress
): Promise<void> {
  try {
    await interaction.send({ from }).wait({ timeout: 120 });
  } catch (error: any) {
    const message = error.message || '';

    if (message.includes('insufficient balance')) {
      throw new Error('Not enough tokens for this operation');
    }

    if (message.includes('timeout')) {
      throw new Error('Transaction timed out. The network may be congested.');
    }

    if (message.includes('AuthWit')) {
      throw new Error('Authorization failed. Please try again.');
    }

    throw error;
  }
}
```

### Simulation Errors

```typescript
async function simulateWithFallback(
  contract: TokenContract,
  owner: AztecAddress
): Promise<bigint> {
  try {
    return await contract.methods
      .balance_of_private(owner)
      .simulate({ from: owner, skipFeeEnforcement: true });
  } catch (error) {
    console.warn('Failed to get balance, returning 0:', error);
    return 0n;
  }
}
```

---

## Best Practices

### 1. Always Use PXE Manager Queue

```typescript
// Good - Queued operations
await pxeManager.enqueue(async () => {
  await contract.methods.someMethod().simulate({ from });
}, 'Description');

// Bad - Direct call (may conflict with other operations)
await contract.methods.someMethod().simulate({ from });
```

### 2. Use skipFeeEnforcement for Reads

```typescript
// Good - Skip fees for read-only
const balance = await contract.methods.balance_of_private(owner)
  .simulate({ from: owner, skipFeeEnforcement: true });

// Bad - Unnecessary fee validation
const balance = await contract.methods.balance_of_private(owner)
  .simulate({ from: owner });
```

### 3. Handle BigInt Properly

```typescript
// Good - Convert to bigint for arithmetic
const amountInE18 = BigInt(params.amount) * BigInt(10 ** 18);

// Bad - String or number operations on large values
const amountInE18 = params.amount * 10 ** 18; // Loses precision!
```

### 4. Always Specify From Address

```typescript
// Good - Explicit from
await contract.methods.transfer(from, to, amount, nonce)
  .send({ from })
  .wait();

// Bad - Relies on default (may be wrong)
await contract.methods.transfer(from, to, amount, nonce)
  .send()
  .wait();
```

---

Next: [AuthWit from Frontend](./04-authwit-frontend.md)
