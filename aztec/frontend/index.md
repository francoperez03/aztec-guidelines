# Aztec Frontend Integration Guide

Best practices for building React applications that interact with Aztec contracts.

## Sections

### Core Setup
- [Architecture](./01-architecture.md) - Layered architecture and design patterns
- [Wallet Setup](./02-wallet-setup.md) - EmbeddedWallet, PXE, account creation
- [Contract Interaction](./03-contract-interaction.md) - Calling contracts, simulate vs send

### Advanced Patterns
- [AuthWit from Frontend](./04-authwit-frontend.md) - Authorization witnesses
- [State Management](./05-state-management.md) - Context, hooks, services
- [PXE Management](./06-pxe-management.md) - Operation queue, error handling
- [Types & Utilities](./07-types-utilities.md) - Type conversions, helpers

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      React Components                        │
│                   (UI, modals, forms)                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      React Hooks                             │
│    useWallet, useTokenInfo, useVault, usePXEManager          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    React Context                             │
│    WalletContext, OperationHistoryContext, PXELoadingContext │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Services (Facade)                         │
│       WalletService, TokenService, VaultService              │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Providers (Implementation)                │
│    AztecWalletProvider, TokenProvider, VaultProvider         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Aztec.js / PXE                            │
│       EmbeddedWallet, PXE, AccountManager, Contracts         │
└─────────────────────────────────────────────────────────────┘
```

---

## Key Concepts

### PXE (Private Execution Environment)
The PXE runs in the browser and manages:
- Private key storage
- Note discovery and decryption
- Transaction simulation and building
- Contract state synchronization

### EmbeddedWallet
Browser-based wallet implementation that:
- Initializes PXE with configuration
- Manages account contracts (Schnorr)
- Handles fee payment (SponsoredFPC)
- Provides access to AztecNode

### AccountManager
Manages account lifecycle:
- Key generation (salt, secretKey, signingKey)
- Account contract deployment
- PXE registration

---

## Quick Start

### 1. Initialize Wallet Provider

```typescript
import { AztecWalletProvider } from '@/providers/aztec/AztecWalletProvider';

const provider = new AztecWalletProvider({
  nodeUrl: 'http://localhost:8080'
});

await provider.initialize();
```

### 2. Create or Connect Account

```typescript
// Check for existing account
if (provider.hasExistingAccount()) {
  const account = await provider.connect();
} else {
  const account = await provider.createAccount();
}

const address = account.getAddress();
```

### 3. Interact with Contracts

```typescript
import { TokenContract } from '@/lib/contracts/Token';

// Get contract instance
const token = await TokenContract.at(tokenAddress, wallet);

// Read state (simulation)
const balance = await token.methods
  .balance_of_private(owner)
  .simulate({ from: owner, skipFeeEnforcement: true });

// Write state (transaction)
await token.methods
  .transfer_private_to_private(from, to, amount, nonce)
  .send({ from })
  .wait({ timeout: 120 });
```

### 4. Use React Hooks

```typescript
import { useWallet } from '@/hooks/useWallet';
import { useTokenInfo } from '@/hooks/useTokenInfo';

function MyComponent() {
  const { isConnected, wallet, connectWallet } = useWallet();
  const { tokenInfo, isLoading } = useTokenInfo(tokenAddress);

  if (!isConnected) {
    return <button onClick={connectWallet}>Connect</button>;
  }

  return <div>Balance: {tokenInfo?.privateBalance}</div>;
}
```

---

## Environment Configuration

```bash
# .env.local
NEXT_PUBLIC_PXE_URL=http://localhost:8080
NEXT_PUBLIC_TOKEN_CONTRACT_ADDRESS=0x...
NEXT_PUBLIC_VAULT_CONTRACT_ADDRESS=0x...
NEXT_PUBLIC_BRIDGE_CONTRACT_ADDRESS=0x...
```

---

## Design Patterns Used

| Pattern | Implementation | Purpose |
|---------|----------------|---------|
| Singleton | WalletConnectionManager, PXEManager | Single instance for global state |
| Registry | WalletRegistry | Multiple wallet provider support |
| Facade | TokenService, VaultService | Simplified API for components |
| Observer | Context subscriptions, event buses | State change notifications |
| Queue | OperationQueue | Sequential PXE operations |

---

## Common Imports

```typescript
// Aztec addresses and types
import { AztecAddress } from '@aztec/stdlib/aztec-address';
import { Fr } from '@aztec/aztec.js/fields';
import { AuthWitness } from '@aztec/aztec.js/authorization';

// Contract types (auto-generated)
import { TokenContract } from '@/lib/contracts/Token';
import { VaultContract } from '@/lib/contracts/Vault';

// Services
import { walletService } from '@/services/wallet/walletService';
import { pxeManager } from '@/services/pxe/pxeManager';

// Hooks
import { useWallet } from '@/hooks/useWallet';
import { useTokenInfo } from '@/hooks/useTokenInfo';
import { usePXEManager } from '@/hooks/pxe/usePXEManager';
```

---

Next: [Architecture](./01-architecture.md)
