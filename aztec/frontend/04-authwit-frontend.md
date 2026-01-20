# AuthWit from Frontend

This guide covers creating and using Authorization Witnesses (AuthWit) from the frontend to authorize contract-to-contract calls.

## What is AuthWit?

AuthWit (Authorization Witness) allows a user to authorize a contract to perform actions on their behalf, such as transferring their tokens. This is Aztec's equivalent to ERC-20 `approve()`.

```
User (Alice) → creates AuthWit → authorizes Vault → to call Token.transfer(Alice, Vault, 100)
```

---

## Creating AuthWit

### Basic Pattern

```typescript
import { AuthWitness } from '@aztec/aztec.js/authorization';

// 1. Build the action to authorize
const transferAction = tokenContract.methods.transfer_private_to_private(
  fromAddress,      // Token owner (Alice)
  toAddress,        // Recipient (Vault)
  amount,           // Amount to transfer
  nonce             // AuthWit nonce
);

// 2. Create auth witness
const authwit = await wallet.createAuthWit(
  fromAddress,      // Authorizer (who owns the tokens)
  {
    caller: vaultAddress,  // Who will execute the call
    action: transferAction // The action being authorized
  }
);

// 3. Use auth witness in transaction
await vaultContract.methods
  .deposit(fromAddress, amount, nonce)
  .with({ authWitnesses: [authwit] })
  .send({ from: fromAddress })
  .wait();
```

### Helper Function

```typescript
async function setPrivateAuthWit(
  caller: AztecAddress,
  action: ContractFunctionInteraction,
  authorizer: AztecAddress,
  wallet: Wallet
): Promise<AuthWitness> {
  return wallet.createAuthWit(authorizer, {
    caller,
    action,
  });
}

// Usage
const authwit = await setPrivateAuthWit(
  vaultAddress,     // Caller (the contract that will execute)
  transferAction,   // The action being authorized
  aliceAddress,     // Authorizer (token owner)
  wallet
);
```

---

## Complete Example: Creating an Entry

The Vault contract needs to transfer tokens from the user. Here's how to authorize it:

```typescript
class VaultProvider {
  async createEntry(params: EntryParams): Promise<string> {
    return pxeManager.enqueue(async () => {
      const wallet = await this.getWallet();
      const fromAddress = this.account!.getAddress();

      // Get contract instances
      const vaultContract = await VaultContract.at(
        AztecAddress.fromString(this.contractAddress),
        wallet
      );
      const tokenContract = await TokenContract.at(
        AztecAddress.fromString(params.tokenAddress),
        wallet
      );

      // Get admin address (where tokens go)
      const adminAddress = await vaultContract.methods
        .get_admin()
        .simulate({ from: fromAddress, skipFeeEnforcement: true });

      // Convert amount to wei (18 decimals)
      const amountInE18 = BigInt(params.amount) * BigInt(10 ** 18);

      // 1. Build the transfer action to authorize
      const transferAction = tokenContract.methods.transfer_private_to_private(
        fromAddress,                       // From: user
        adminAddress,                      // To: vault admin
        amountInE18,                       // Amount
        Fr.fromString(params.authwitNonce) // Nonce for replay protection
      );

      // 2. Create auth witness
      const authwit = await wallet.createAuthWit(fromAddress, {
        caller: AztecAddress.fromString(this.contractAddress), // Vault will call
        action: transferAction,
      });

      // 3. Build the entry interaction
      const interaction = vaultContract.methods.createEntry(
        Fr.fromString(params.entityId),
        params.outcome,
        amountInE18,
        Fr.fromString(params.commitment),
        Fr.fromString(params.entryId),
        Fr.fromString(params.authwitNonce),
        fromAddress,
      );

      // 4. Send with auth witness
      await walletConnectionManager.sendTransaction(
        interaction,
        [authwit],       // Pass auth witness
        fromAddress
      );

      return 'Entry created successfully';
    }, 'Creating entry');
  }
}
```

---

## Private vs Public AuthWit

### Private AuthWit

Used for private function calls:

```typescript
// Private auth witness (default)
const authwit = await wallet.createAuthWit(authorizer, {
  caller: contractAddress,
  action: privateTransferAction,
});
```

### Public AuthWit

Used for public function calls:

```typescript
// Public auth witness
async function setPublicAuthWit(
  caller: AztecAddress,
  action: ContractFunctionInteraction,
  authorizer: AztecAddress,
  wallet: TestWallet
): Promise<void> {
  const validateAction = await wallet.setPublicAuthWit(
    authorizer,
    { caller, action },
    true  // approved
  );

  // Public authwit requires a transaction
  await validateAction.send().wait();
}
```

**Key Difference:**
- Private AuthWit: Included in transaction payload, verified privately
- Public AuthWit: Requires separate on-chain transaction to set approval

---

## Using AuthWit with WalletConnectionManager

### SendTransaction with AuthWitnesses

```typescript
class WalletConnectionManager {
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

    const sendOpts = {
      from: from ?? this.connectedAddress!,
      fee: {
        paymentMethod: new SponsoredFeePaymentMethod(this.sponsoredAddress),
      },
    };

    await contractInteraction.send(sendOpts).wait({ timeout: 120 });
  }
}
```

### AztecWalletProvider Implementation

```typescript
class AztecWalletProvider {
  async sendTransaction(
    interaction: ContractFunctionInteraction,
    authWitnesses?: AuthWitness[],
    from?: AztecAddress
  ): Promise<void> {
    let contractInteraction = interaction;

    // Chain auth witnesses using .with()
    if (authWitnesses && authWitnesses.length > 0) {
      contractInteraction = contractInteraction.with({ authWitnesses });
    }

    const sendOpts = {
      from: from ?? this.connectedAddress!,
      fee: {
        paymentMethod: new SponsoredFeePaymentMethod(this.sponsoredAddress),
      },
    };

    await contractInteraction.send(sendOpts).wait({ timeout: 120 });
  }
}
```

---

## Multiple AuthWitnesses

When a single transaction requires multiple authorizations:

```typescript
// Example: Transfer from multiple sources
async function multiTransfer(
  token: TokenContract,
  wallet: Wallet,
  sources: Array<{ from: AztecAddress; amount: bigint; nonce: Fr }>
): Promise<void> {
  const authWitnesses: AuthWitness[] = [];

  for (const source of sources) {
    const action = token.methods.transfer_private_to_private(
      source.from,
      destinationAddress,
      source.amount,
      source.nonce
    );

    const authwit = await wallet.createAuthWit(source.from, {
      caller: aggregatorContract,
      action,
    });

    authWitnesses.push(authwit);
  }

  // Send with all auth witnesses
  await aggregatorContract.methods
    .aggregateTransfers(sources)
    .with({ authWitnesses })
    .send({ from: initiator })
    .wait();
}
```

---

## Nonce Management

### Purpose of Nonce

The nonce prevents replay attacks - each AuthWit can only be used once.

```typescript
// Generate unique nonce for each AuthWit
import { Fr } from '@aztec/aztec.js/fields';

function generateAuthwitNonce(): Fr {
  return Fr.random();
}

// Use in transfer
const nonce = generateAuthwitNonce();

const transferAction = token.methods.transfer_private_to_private(
  from,
  to,
  amount,
  nonce  // Must match in both action and actual call
);
```

### Nonce in Entry Flow

```typescript
// Generate nonce once
const authwitNonce = Fr.random();

// 1. Use in transfer action (for AuthWit)
const transferAction = token.methods.transfer_private_to_private(
  from,
  admin,
  amount,
  authwitNonce  // Same nonce
);

// 2. Pass to vault.createEntry() - vault will use same nonce when calling transfer
const interaction = vault.methods.createEntry(
  entityId,
  outcome,
  amount,
  commitment,
  entryId,
  authwitNonce,  // Same nonce passed to contract
  from
);
```

---

## Contract Side

For reference, here's how the contract uses the AuthWit:

```rust
// In vault contract (Noir)
#[external("private")]
fn create_entry(
    entity_id: Field,
    outcome: u8,
    amount: u128,
    commitment: Field,
    entry_id: Field,
    authwit_nonce: Field,
    from: AztecAddress,
) {
    // Validate authorization if caller != from
    _validate_from_private::<7>(&mut context, from);

    // Transfer tokens (this call is authorized by the AuthWit)
    Token::at(storage.token.read())
        .transfer_private_to_private(from, admin, amount, authwit_nonce)
        .call(&mut context);

    // ... rest of entry logic
}
```

---

## Error Handling

### AuthWit Validation Errors

```typescript
try {
  await vaultContract.methods
    .deposit(from, amount, nonce)
    .with({ authWitnesses: [authwit] })
    .send({ from })
    .wait();
} catch (error: any) {
  if (error.message?.includes('AuthWit')) {
    console.error('Authorization failed:', error);
    throw new Error(
      'Authorization failed. This can happen if:\n' +
      '1. The nonce was already used\n' +
      '2. The action parameters don\'t match\n' +
      '3. The caller address is wrong'
    );
  }
  throw error;
}
```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Invalid AuthWit | Nonce already used | Generate new nonce |
| AuthWit mismatch | Parameters don't match | Ensure action params match contract call |
| Wrong caller | Caller address incorrect | Check contract address |

---

## Best Practices

### 1. Generate Fresh Nonces

```typescript
// Good - Fresh nonce for each operation
const nonce = Fr.random();

// Bad - Reusing nonces
const STATIC_NONCE = Fr.fromString('0x123'); // Will fail on second use!
```

### 2. Match Parameters Exactly

```typescript
// Good - Parameters match exactly
const transferAction = token.methods.transfer_private_to_private(
  from,
  to,
  amount,    // Same amount as in vault.createEntry()
  nonce      // Same nonce as passed to vault.createEntry()
);

// Bad - Parameters don't match
const transferAction = token.methods.transfer_private_to_private(
  from,
  to,
  differentAmount,  // Wrong! AuthWit will fail
  nonce
);
```

### 3. Use Correct Caller Address

```typescript
// Good - Caller is the contract that will execute
const authwit = await wallet.createAuthWit(from, {
  caller: vaultContractAddress,  // Vault calls token.transfer
  action: transferAction,
});

// Bad - Wrong caller
const authwit = await wallet.createAuthWit(from, {
  caller: userAddress,  // Wrong! User doesn't call token.transfer
  action: transferAction,
});
```

### 4. Handle Auth in Service Layer

```typescript
// Good - Encapsulate AuthWit logic in provider
class VaultProvider {
  async createEntry(params: EntryParams): Promise<string> {
    // Provider handles AuthWit creation internally
    const authwit = await this.createEntryAuthWit(params);
    // ... send transaction
  }

  private async createEntryAuthWit(params: EntryParams): Promise<AuthWitness> {
    // AuthWit logic encapsulated
  }
}

// Bad - AuthWit creation in components
function CreateEntryButton() {
  const handleCreateEntry = async () => {
    // Don't create AuthWit here - too complex for UI layer
    const authwit = await wallet.createAuthWit(...);
  };
}
```

---

Next: [State Management](./05-state-management.md)
