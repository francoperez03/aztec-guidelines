# Frontend Architecture

This guide covers the layered architecture and design patterns for Aztec frontend integration.

## Layer Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         PRESENTATION LAYER                       │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    React Components                          │ │
│  │    Modals, Forms, Buttons, Status displays                   │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                              │                                    │
│                              ▼                                    │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    React Hooks                               │ │
│  │    useWallet, useTokenInfo, useVault, usePXEManager          │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                              │                                    │
│                              ▼                                    │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    React Context                             │ │
│  │    WalletContext, OperationHistoryContext, PXELoadingContext │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                          SERVICE LAYER                           │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Facade Services                           │ │
│  │    WalletService, TokenService, VaultService                 │ │
│  │    (Simplified API, graceful degradation)                    │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                              │                                    │
│                              ▼                                    │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Providers                                 │ │
│  │    AztecWalletProvider, TokenProvider, VaultProvider         │ │
│  │    (Actual contract interactions)                            │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        INFRASTRUCTURE LAYER                      │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │    WalletConnectionManager    │    PXEManager               │ │
│  │    (Connection lifecycle)     │    (Operation queue)        │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                              │                                    │
│                              ▼                                    │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    Aztec.js                                  │ │
│  │    EmbeddedWallet, PXE, AccountManager, Contract classes     │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## Design Patterns

### 1. Singleton Pattern

Used for global state management across the application.

```typescript
// WalletConnectionManager - Single connection instance
class WalletConnectionManager {
  private static instance: WalletConnectionManager;

  private constructor() {}

  static getInstance(): WalletConnectionManager {
    if (!WalletConnectionManager.instance) {
      WalletConnectionManager.instance = new WalletConnectionManager();
    }
    return WalletConnectionManager.instance;
  }

  // Connection state
  private currentConnector: WalletConnector | null = null;
  private account: IWalletAccount | null = null;
  private currentProvider: IWalletProvider | null = null;
}

export const walletConnectionManager = WalletConnectionManager.getInstance();
```

**Used by:**
- `WalletConnectionManager` - Active wallet connection
- `PXEManager` - Operation queue
- `PXEService` - PXE instance access
- `OperationHistoryManager` - Operation tracking

### 2. Registry Pattern

Enables multiple wallet provider implementations.

```typescript
// WalletRegistry - Provider registration
class WalletRegistry {
  private providers = new Map<string, IWalletProvider>();

  register(name: string, provider: IWalletProvider): void {
    this.providers.set(name, provider);
  }

  get(name: string): IWalletProvider | undefined {
    return this.providers.get(name);
  }

  getAvailable(): string[] {
    return Array.from(this.providers.keys());
  }
}

export const walletRegistry = new WalletRegistry();

// Registration on module load
walletRegistry.register('aztec', new AztecWalletProvider(config));
```

**Benefits:**
- Support multiple wallet types (Aztec native, Azguard, etc.)
- Easy to add new providers
- Decouples UI from specific implementations

### 3. Facade Pattern

Simplifies complex subsystems into clean APIs.

```typescript
// VaultService - Simplified facade
class VaultService implements IVaultService {
  private readonly vaultProvider: IVaultProvider;

  // Simple API for components
  async createEntry(params: SimpleEntryParams): Promise<string> {
    // Check preconditions
    if (!walletService.isConnected()) {
      throw new Error('Wallet must be connected to place bets');
    }

    // Transform simple params to full params
    const fullParams = await this.transformEntryParams(params);

    // Delegate to provider
    return this.vaultProvider.createEntry(fullParams);
  }

  // Internal complexity hidden
  private async transformEntryParams(simple: SimpleEntryParams): Promise<EntryParams> {
    const secret = Fr.random();
    const commitment = await generateCommitment(simple.entityId, simple.amount, secret);
    const betId = generateEntryId();
    const authwitNonce = generateAuthwitNonce();

    return {
      ...simple,
      commitment: commitment.toString(),
      entryId: betId.toString(),
      authwitNonce: authwitNonce.toString(),
      secret: secret.toString(),
    };
  }
}
```

**Benefits:**
- Components use simple interfaces
- Complexity encapsulated in providers
- Graceful degradation when disconnected

### 4. Observer Pattern

State changes propagate through listeners.

```typescript
// PXEManager - State change notifications
class PXEManager {
  private listeners: Set<StateListener> = new Set();
  private state: PXEManagerState = { /* initial */ };

  onStateChange(listener: StateListener): () => void {
    this.listeners.add(listener);
    listener(this.state); // Immediate callback with current state

    return () => {
      this.listeners.delete(listener);
    };
  }

  private updateState(newState: Partial<PXEManagerState>): void {
    this.state = { ...this.state, ...newState };
    this.listeners.forEach(listener => listener(this.state));
  }
}

// React integration
function usePXEManager(): PXEManagerState {
  const [state, setState] = useState(pxeManager.getState());

  useEffect(() => {
    return pxeManager.onStateChange(setState);
  }, []);

  return state;
}
```

**Used by:**
- `PXEManager` - Queue status updates
- `OperationHistoryManager` - Operation lifecycle
- `WalletContext` - Connection state

### 5. Queue Pattern

Sequential operation execution (PXE limitation).

```typescript
// OperationQueue - Sequential execution
class OperationQueue {
  private queue: Array<() => Promise<unknown>> = [];
  private isProcessing = false;

  async enqueue<T>(
    operation: QueuedOperation<T>,
    description?: string
  ): Promise<T> {
    return new Promise((resolve, reject) => {
      this.queue.push(async () => {
        try {
          const result = await operation();
          resolve(result);
        } catch (error) {
          reject(error);
        }
      });

      this.processQueue();
    });
  }

  private async processQueue(): Promise<void> {
    if (this.isProcessing || this.queue.length === 0) return;

    this.isProcessing = true;

    while (this.queue.length > 0) {
      const operation = this.queue.shift()!;
      try {
        await operation();
      } catch (error) {
        // Continue processing even on error
        console.error('Operation failed:', error);
      }
    }

    this.isProcessing = false;
  }
}
```

**Why needed:**
- PXE doesn't support concurrent operations
- IndexedDB transactions conflict
- Ensures consistent state

---

## File Organization

```
app/
├── lib/
│   ├── wallet/
│   │   ├── WalletConnectionManager.ts   # Singleton
│   │   ├── WalletRegistry.ts            # Registry
│   │   └── providers.ts                 # Provider registration
│   ├── contracts/
│   │   ├── Token.ts                     # Auto-generated
│   │   └── Vault.ts                  # Auto-generated
│   └── aztec/
│       └── pxeErrorHandler.ts           # Error utilities
│
├── providers/
│   └── aztec/
│       ├── AztecWalletProvider.ts       # IWalletProvider impl
│       └── embedded-wallet.ts           # EmbeddedWallet
│
├── services/
│   ├── wallet/
│   │   └── walletService.ts             # Facade
│   ├── token/
│   │   ├── TokenService.ts              # Facade
│   │   └── TokenProvider.ts             # Implementation
│   ├── vault/
│   │   ├── VaultService.ts              # Facade
│   │   └── VaultProvider.ts             # Implementation
│   ├── pxe/
│   │   ├── pxeService.ts                # Singleton
│   │   └── pxeManager/
│   │       ├── PXEManager.ts            # Queue + History
│   │       └── OperationQueue.ts        # Queue
│   └── operations/
│       └── OperationHistoryManager.ts   # History tracking
│
├── context/
│   ├── WalletContext.tsx                # Wallet state
│   ├── OperationHistoryContext.tsx      # Operations
│   └── PXELoadingContext.tsx            # Loading UI
│
├── hooks/
│   ├── useWallet.ts                     # Wallet hook
│   ├── useTokenInfo.ts                  # Token data
│   ├── useTokenActions.ts               # Token ops
│   ├── useVault.ts                      # Vault ops
│   ├── useAztecConnection.ts            # Connection health
│   └── pxe/
│       ├── usePXEManager.ts             # Queue state
│       └── usePXEQueue.ts               # Queue only
│
└── types/
    └── wallet.ts                        # Interfaces
```

---

## Data Flow Examples

### Creating an Entry

```
1. CreateEntryModal (Component)
      │
      ▼ calls
2. useVault().createEntry(params)
      │
      ▼ delegates to
3. VaultService.createEntry(simpleParams)
      │
      ├─ transforms params (generates commitment, entryId, etc.)
      │
      ▼ delegates to
4. VaultProvider.createEntry(fullParams)
      │
      ├─ pxeManager.enqueue() ─────────────────────┐
      │                                             │
      ▼ inside queue                                │
5. ensureContractsRegistered()                     │
      │                                             │
      ▼                                             │
6. wallet.createAuthWit(from, {caller, action})    │
      │                                             │
      ▼                                             │
7. walletConnectionManager.sendTransaction()       │
      │                                             │
      ▼                                             │
8. contractInteraction.send().wait()               │
      │                                             │
      ▼ resolves promise ◄─────────────────────────┘
9. Result propagates back to component
```

### Wallet Connection

```
1. ConnectWalletButton (Component)
      │
      ▼ dispatches
2. WalletContext.connectWallet('aztec')
      │
      ▼ calls
3. WalletService.connect('aztec')
      │
      ▼ gets from registry
4. WalletRegistry.get('aztec')
      │
      ▼ returns
5. AztecWalletProvider
      │
      ├─ initialize() if first time
      │     │
      │     ▼
      │   EmbeddedWallet.initialize(nodeUrl)
      │     │
      │     ▼
      │   pxeService.registerPXE(pxe, node)
      │     │
      │     ▼
      │   registerDeployedContracts()
      │
      ▼ connect()
6. Load account from localStorage
      │
      ▼
7. AccountManager.create() + register with PXE
      │
      ▼
8. Return IWalletAccount
      │
      ▼
9. WalletContext.dispatch({ type: 'CONNECT_SUCCESS', wallet })
      │
      ▼
10. useWallet() consumers re-render with new state
```

---

## Best Practices

### 1. Always Use Services, Not Providers Directly

```typescript
// Good - Use facade service
import { vaultService } from '@/services/vault/VaultService';
await vaultService.createEntry(params);

// Bad - Direct provider access
import { vaultProvider } from '@/services/vault/VaultProvider';
await vaultProvider.createEntry(params); // Missing validations!
```

### 2. Queue All PXE Operations

```typescript
// Good - Use pxeManager
await pxeManager.enqueue(async () => {
  return await contract.methods.someMethod().simulate();
}, 'Loading data');

// Bad - Direct call (may conflict)
await contract.methods.someMethod().simulate();
```

### 3. Handle Disconnected State

```typescript
// Good - Graceful degradation
class TokenService {
  async getBalance(): Promise<bigint> {
    if (!walletService.isConnected()) {
      return 0n; // Fallback value
    }
    return this.tokenProvider.getBalance();
  }
}

// Bad - Throws when disconnected
class TokenService {
  async getBalance(): Promise<bigint> {
    return this.tokenProvider.getBalance(); // Throws if no wallet!
  }
}
```

### 4. Use Hooks in Components

```typescript
// Good - Use hooks
function MyComponent() {
  const { isConnected, wallet } = useWallet();
  const { operations } = useOperationHistory();

  // React to state changes automatically
}

// Bad - Direct service access in components
function MyComponent() {
  const [connected, setConnected] = useState(false);

  useEffect(() => {
    setConnected(walletService.isConnected());
    // No reactivity to state changes!
  }, []);
}
```

---

Next: [Wallet Setup](./02-wallet-setup.md)
