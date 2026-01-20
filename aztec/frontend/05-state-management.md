# State Management

This guide covers React Context, hooks, and state management patterns for Aztec frontend applications.

## Context Providers

### WalletContext

The main context for wallet connection state.

```typescript
// context/WalletContext.tsx

interface WalletContextType {
  status: WalletConnectionStatus;
  accountStatus: AccountStatus;
  wallet: WalletInfo | null;
  error: string | null;
  connectWallet: (connector: WalletConnector) => Promise<void>;
  createAccount: (connector: WalletConnector) => Promise<void>;
  disconnectWallet: () => void;
  clearAccount: () => void;
  resetWallet: () => void;
}

type WalletConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'error';
type AccountStatus = 'checking' | 'none' | 'exists' | 'connected';

interface WalletInfo {
  address: string;
  type: WalletType;
  pxe?: PXE;
}
```

### WalletContext Implementation

```typescript
const WalletContext = createContext<WalletContextType | null>(null);

function walletReducer(state: WalletState, action: WalletAction): WalletState {
  switch (action.type) {
    case 'CONNECT_START':
      return { ...state, status: 'connecting', error: null };

    case 'CONNECT_SUCCESS':
      return {
        ...state,
        status: 'connected',
        accountStatus: 'connected',
        wallet: action.wallet,
        error: null,
      };

    case 'CONNECT_ERROR':
      return {
        ...state,
        status: 'error',
        error: action.error,
      };

    case 'DISCONNECT':
      return {
        ...state,
        status: 'disconnected',
        accountStatus: 'none',
        wallet: null,
        error: null,
      };

    // ... more cases
  }
}

export function WalletProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(walletReducer, initialState);

  // Auto-detect existing account on mount
  useEffect(() => {
    const checkExistingAccount = async () => {
      dispatch({ type: 'CHECK_ACCOUNT_START' });

      const hasAccount = await walletService.hasExistingAccount('aztec');

      if (hasAccount) {
        // Auto-reconnect
        try {
          const wallet = await walletService.connect('aztec');
          dispatch({ type: 'CONNECT_SUCCESS', wallet });
        } catch (error) {
          dispatch({ type: 'CHECK_ACCOUNT_SUCCESS', accountStatus: 'exists' });
        }
      } else {
        dispatch({ type: 'CHECK_ACCOUNT_SUCCESS', accountStatus: 'none' });
      }
    };

    checkExistingAccount();
  }, []);

  const connectWallet = async (connector: WalletConnector) => {
    dispatch({ type: 'CONNECT_START' });
    try {
      const wallet = await walletService.connect(connector);
      dispatch({ type: 'CONNECT_SUCCESS', wallet });
    } catch (error: any) {
      dispatch({ type: 'CONNECT_ERROR', error: error.message });
    }
  };

  const createAccount = async (connector: WalletConnector) => {
    dispatch({ type: 'CREATE_ACCOUNT_START' });
    try {
      const wallet = await walletService.createAccount(connector);
      dispatch({ type: 'CREATE_ACCOUNT_SUCCESS', wallet });
    } catch (error: any) {
      dispatch({ type: 'CREATE_ACCOUNT_ERROR', error: error.message });
    }
  };

  return (
    <WalletContext.Provider value={{ ...state, connectWallet, createAccount, ... }}>
      {children}
    </WalletContext.Provider>
  );
}
```

---

### OperationHistoryContext

Tracks async operations for UI feedback.

```typescript
// context/OperationHistoryContext.tsx

interface Operation {
  id: string;
  description: string;
  status: 'pending' | 'in-progress' | 'success' | 'error';
  startTime: Date;
  endTime?: Date;
  error?: string;
  metadata?: {
    type?: 'entry' | 'claim' | 'mint' | 'transfer' | 'query';
    amount?: string;
    entityId?: string;
  };
}

interface OperationHistoryContextType {
  operations: Operation[];
  currentOperation: Operation | null;
  operationCount: number;
  clearCompleted: () => void;
}
```

### OperationHistoryContext Usage

```typescript
export function OperationHistoryProvider({ children }: { children: React.ReactNode }) {
  const [operations, setOperations] = useState<Operation[]>([]);

  useEffect(() => {
    // Subscribe to operation history manager
    const unsubscribe = operationHistoryManager.onOperationsChange((ops) => {
      setOperations(ops);
    });

    return unsubscribe;
  }, []);

  const currentOperation = operations.find(
    op => op.status === 'in-progress' || op.status === 'pending'
  );

  return (
    <OperationHistoryContext.Provider value={{
      operations,
      currentOperation,
      operationCount: operations.length,
      clearCompleted: () => operationHistoryManager.clearCompleted(),
    }}>
      {children}
    </OperationHistoryContext.Provider>
  );
}
```

---

### PXELoadingContext

Manages PXE initialization loading state.

```typescript
// context/PXELoadingContext.tsx

interface PXELoadingContextType {
  isLoading: boolean;
  message: string;
  queueLength: number;
}

export function PXELoadingProvider({ children }: { children: React.ReactNode }) {
  const [state, setState] = useState<PXELoadingContextType>({
    isLoading: false,
    message: '',
    queueLength: 0,
  });

  useEffect(() => {
    const unsubscribe = pxeManager.onStateChange((pxeState) => {
      setState({
        isLoading: pxeState.busy,
        message: pxeState.message,
        queueLength: pxeState.queue.length,
      });
    });

    return unsubscribe;
  }, []);

  return (
    <PXELoadingContext.Provider value={state}>
      {children}
    </PXELoadingContext.Provider>
  );
}
```

---

## React Hooks

### useWallet

Primary hook for wallet state.

```typescript
// hooks/useWallet.ts

export function useWallet(): WalletContextType {
  const context = useContext(WalletContext);
  if (!context) {
    throw new Error('useWallet must be used within WalletProvider');
  }
  return context;
}

// Usage in components
function MyComponent() {
  const {
    status,
    accountStatus,
    wallet,
    error,
    connectWallet,
    createAccount,
    disconnectWallet,
  } = useWallet();

  if (status === 'connecting') {
    return <LoadingSpinner />;
  }

  if (status === 'connected') {
    return <div>Connected: {wallet?.address}</div>;
  }

  return <button onClick={() => connectWallet('aztec')}>Connect</button>;
}
```

---

### useTokenInfo

Fetches token metadata with caching and debouncing.

```typescript
// hooks/useTokenInfo.ts

interface UseTokenInfoReturn {
  tokenInfo: TokenInfo | null;
  isLoading: boolean;
  isError: boolean;
  error: Error | null;
  refetch: () => Promise<void>;
}

export function useTokenInfo(
  tokenAddress: string,
  options?: { includePrivateBalance?: boolean }
): UseTokenInfoReturn {
  const [tokenInfo, setTokenInfo] = useState<TokenInfo | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  const { isConnected, wallet } = useWallet();

  const fetchTokenInfo = useCallback(
    debounce(async () => {
      if (!tokenAddress) return;

      setIsLoading(true);
      setError(null);

      try {
        const info = await tokenService.getTokenInfo(tokenAddress);

        if (isConnected && options?.includePrivateBalance && wallet) {
          const balance = await tokenService.getPrivateBalance(
            tokenAddress,
            AztecAddress.fromString(wallet.address)
          );
          info.privateBalance = balance;
        }

        setTokenInfo(info);
      } catch (err) {
        setError(err as Error);
      } finally {
        setIsLoading(false);
      }
    }, 200),
    [tokenAddress, isConnected, wallet?.address]
  );

  useEffect(() => {
    fetchTokenInfo();
  }, [fetchTokenInfo]);

  return {
    tokenInfo,
    isLoading,
    isError: !!error,
    error,
    refetch: fetchTokenInfo,
  };
}
```

---

### useTokenActions

Manages token operations with loading states.

```typescript
// hooks/useTokenActions.ts

interface UseTokenActionsReturn {
  mintToPrivate: (recipient: AztecAddress, amount: bigint) => Promise<string>;
  refreshBalance: () => Promise<void>;
  isMinting: boolean;
  isRefreshing: boolean;
  mintError: Error | null;
  balanceError: Error | null;
  lastTxHash: string | null;
  clearErrors: () => void;
}

export function useTokenActions(tokenAddress: string): UseTokenActionsReturn {
  const [isMinting, setIsMinting] = useState(false);
  const [isRefreshing, setIsRefreshing] = useState(false);
  const [mintError, setMintError] = useState<Error | null>(null);
  const [balanceError, setBalanceError] = useState<Error | null>(null);
  const [lastTxHash, setLastTxHash] = useState<string | null>(null);

  const mintToPrivate = async (recipient: AztecAddress, amount: bigint) => {
    setIsMinting(true);
    setMintError(null);

    try {
      const txHash = await tokenService.mintToPrivate(tokenAddress, recipient, amount);
      setLastTxHash(txHash);
      return txHash;
    } catch (error) {
      setMintError(error as Error);
      throw error;
    } finally {
      setIsMinting(false);
    }
  };

  const refreshBalance = async () => {
    setIsRefreshing(true);
    setBalanceError(null);

    try {
      await tokenService.refreshBalance(tokenAddress);
    } catch (error) {
      setBalanceError(error as Error);
    } finally {
      setIsRefreshing(false);
    }
  };

  return {
    mintToPrivate,
    refreshBalance,
    isMinting,
    isRefreshing,
    mintError,
    balanceError,
    lastTxHash,
    clearErrors: () => {
      setMintError(null);
      setBalanceError(null);
    },
  };
}
```

---

### useVault

Manages vault operations.

```typescript
// hooks/useVault.ts

interface UseVaultReturn {
  createEntry: (params: SimpleEntryParams) => Promise<string>;
  isLoading: boolean;
  error: Error | null;
  clearError: () => void;
}

export function useVault(): UseVaultReturn {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  const createEntry = async (params: SimpleEntryParams): Promise<string> => {
    setIsLoading(true);
    setError(null);

    try {
      const result = await vaultService.createEntry(params);
      return result;
    } catch (err) {
      setError(err as Error);
      throw err;
    } finally {
      setIsLoading(false);
    }
  };

  return {
    createEntry,
    isLoading,
    error,
    clearError: () => setError(null),
  };
}
```

---

### useAztecConnection

Monitors Aztec connection health.

```typescript
// hooks/useAztecConnection.ts

interface UseAztecConnectionReturn {
  status: AztecConnectionStatus;
  isConnected: boolean;
  isConnecting: boolean;
  error: AztecConnectionError | null;
  canRetry: boolean;
  retry: () => Promise<void>;
  healthInfo: {
    status: AztecConnectionStatus;
    isConnected: boolean;
    error: AztecConnectionError | null;
    canRetry: boolean;
    retryCount: number;
    maxRetries: number;
  };
}

export function useAztecConnection(): UseAztecConnectionReturn {
  const { status, error, resetWallet, connectWallet } = useWallet();
  const [retryCount, setRetryCount] = useState(0);

  const maxRetries = 3;
  const canRetry = retryCount < maxRetries && status === 'error';

  const retry = async () => {
    if (!canRetry) return;

    setRetryCount(prev => prev + 1);
    resetWallet();

    await new Promise(resolve => setTimeout(resolve, 1000));
    await connectWallet('aztec');
  };

  return {
    status,
    isConnected: status === 'connected',
    isConnecting: status === 'connecting',
    error: error ? { message: error, code: 'CONNECTION_ERROR' } : null,
    canRetry,
    retry,
    healthInfo: {
      status,
      isConnected: status === 'connected',
      error: error ? { message: error, code: 'CONNECTION_ERROR' } : null,
      canRetry,
      retryCount,
      maxRetries,
    },
  };
}
```

---

### usePXEManager

Access PXE manager state.

```typescript
// hooks/pxe/usePXEManager.ts

interface PXEManagerState {
  queue: {
    length: number;
    currentOperation: string | null;
    isProcessing: boolean;
  };
  busy: boolean;
  message: string;
}

export function usePXEManager(): PXEManagerState {
  const [state, setState] = useState<PXEManagerState>(pxeManager.getState());

  useEffect(() => {
    return pxeManager.onStateChange(setState);
  }, []);

  return state;
}

// Usage
function OperationStatus() {
  const { busy, message, queue } = usePXEManager();

  if (!busy) return null;

  return (
    <div className="operation-status">
      <Spinner />
      <span>{message}</span>
      {queue.length > 1 && (
        <span className="queue-count">+{queue.length - 1} queued</span>
      )}
    </div>
  );
}
```

---

### usePXEQueue

Queue-specific hook.

```typescript
// hooks/pxe/usePXEQueue.ts

interface QueueStatus {
  length: number;
  currentOperation: string | null;
  isProcessing: boolean;
}

export function usePXEQueue(): QueueStatus {
  const { queue } = usePXEManager();
  return queue;
}

// Usage
function QueueIndicator() {
  const { length, isProcessing } = usePXEQueue();

  if (length === 0) return null;

  return (
    <div className="queue-indicator">
      {isProcessing ? <Spinner /> : null}
      <span>{length} operation(s) pending</span>
    </div>
  );
}
```

---

### useOperationHistory

Access operation history.

```typescript
// hooks/useOperationHistory.ts

export function useOperationHistory() {
  const context = useContext(OperationHistoryContext);
  if (!context) {
    throw new Error('useOperationHistory must be used within OperationHistoryProvider');
  }
  return context;
}

// Usage
function OperationPanel() {
  const { operations, currentOperation, clearCompleted } = useOperationHistory();

  return (
    <div className="operation-panel">
      {currentOperation && (
        <div className="current-operation">
          <Spinner /> {currentOperation.description}
        </div>
      )}

      <div className="history">
        {operations.map(op => (
          <OperationItem key={op.id} operation={op} />
        ))}
      </div>

      <button onClick={clearCompleted}>Clear completed</button>
    </div>
  );
}
```

---

## Provider Setup

### App Provider Hierarchy

```typescript
// app/layout.tsx or providers/index.tsx

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <WalletProvider>
      <PXEManagerProvider>
        <OperationHistoryProvider>
          <PXELoadingProvider>
            {children}
          </PXELoadingProvider>
        </OperationHistoryProvider>
      </PXEManagerProvider>
    </WalletProvider>
  );
}
```

---

## Best Practices

### 1. Use Hooks, Not Direct Service Access

```typescript
// Good - Use hooks
function MyComponent() {
  const { isConnected } = useWallet();
  const { tokenInfo } = useTokenInfo(address);
}

// Bad - Direct service access
function MyComponent() {
  const [connected, setConnected] = useState(false);

  useEffect(() => {
    setConnected(walletService.isConnected());
  }, []);
}
```

### 2. Handle Loading States

```typescript
// Good - Show loading states
function TokenBalance() {
  const { tokenInfo, isLoading } = useTokenInfo(address);

  if (isLoading) return <Skeleton />;
  return <div>{tokenInfo?.privateBalance}</div>;
}

// Bad - No loading state
function TokenBalance() {
  const { tokenInfo } = useTokenInfo(address);
  return <div>{tokenInfo?.privateBalance}</div>; // May flash null
}
```

### 3. Handle Errors Gracefully

```typescript
// Good - Error handling with retry
function CreateEntryButton() {
  const { createEntry, isLoading, error, clearError } = useVault();

  const handleClick = async () => {
    try {
      await createEntry(params);
    } catch {
      // Error is captured in hook state
    }
  };

  return (
    <>
      <button onClick={handleClick} disabled={isLoading}>
        {isLoading ? 'Creating entry...' : 'Create Entry'}
      </button>
      {error && (
        <ErrorMessage
          message={error.message}
          onDismiss={clearError}
          onRetry={handleClick}
        />
      )}
    </>
  );
}
```

### 4. Debounce Expensive Operations

```typescript
// Good - Debounced fetch
const fetchData = useCallback(
  debounce(async () => {
    // Expensive operation
  }, 200),
  [dependencies]
);

// Bad - Fetch on every render
useEffect(() => {
  fetchExpensiveData();
}, [data]); // Fires too often
```

---

Next: [PXE Management](./06-pxe-management.md)
