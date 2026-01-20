# PXE Management

This guide covers PXE operation queuing, error handling, and the IndexedDB cleanup patterns.

## Why Operation Queuing?

PXE (Private Execution Environment) has limitations:
- **No concurrent operations**: IndexedDB transactions conflict
- **Long-running syncs**: Can take 30+ seconds
- **Browser resource limits**: Memory and storage constraints

The solution: **Sequential operation queue** that ensures only one PXE operation runs at a time.

---

## OperationQueue

### Implementation

```typescript
// services/pxe/pxeManager/OperationQueue.ts

type QueuedOperation<T> = () => Promise<T>;

interface QueueStatus {
  length: number;
  currentOperation: string | null;
  isProcessing: boolean;
}

type QueueListener = (status: QueueStatus) => void;

class OperationQueue {
  private queue: Array<{
    operation: () => Promise<unknown>;
    resolve: (value: unknown) => void;
    reject: (error: unknown) => void;
    description?: string;
  }> = [];

  private isProcessing = false;
  private currentOperation: string | null = null;
  private listeners: Set<QueueListener> = new Set();

  async enqueue<T>(
    operation: QueuedOperation<T>,
    description?: string
  ): Promise<T> {
    return new Promise((resolve, reject) => {
      this.queue.push({
        operation,
        resolve: resolve as (value: unknown) => void,
        reject,
        description,
      });

      this.notifyListeners();
      this.processQueue();
    });
  }

  private async processQueue(): Promise<void> {
    if (this.isProcessing || this.queue.length === 0) {
      return;
    }

    this.isProcessing = true;

    while (this.queue.length > 0) {
      const item = this.queue.shift()!;
      this.currentOperation = item.description || null;
      this.notifyListeners();

      try {
        const result = await item.operation();
        item.resolve(result);
      } catch (error) {
        item.reject(error);
        // Continue processing even on error
      }
    }

    this.currentOperation = null;
    this.isProcessing = false;
    this.notifyListeners();
  }

  getStatus(): QueueStatus {
    return {
      length: this.queue.length + (this.isProcessing ? 1 : 0),
      currentOperation: this.currentOperation,
      isProcessing: this.isProcessing,
    };
  }

  onStatusChange(listener: QueueListener): () => void {
    this.listeners.add(listener);
    listener(this.getStatus());

    return () => {
      this.listeners.delete(listener);
    };
  }

  private notifyListeners(): void {
    const status = this.getStatus();
    this.listeners.forEach(listener => listener(status));
  }

  clear(): void {
    // Reject all pending operations
    this.queue.forEach(item => {
      item.reject(new Error('Queue cleared'));
    });
    this.queue = [];
    this.notifyListeners();
  }
}

export const operationQueue = new OperationQueue();
```

---

## PXEManager

Combines operation queue with operation history tracking.

### Implementation

```typescript
// services/pxe/pxeManager/PXEManager.ts

interface PXEManagerState {
  queue: QueueStatus;
  busy: boolean;
  message: string;
}

type StateListener = (state: PXEManagerState) => void;

class PXEManager {
  private operationQueue: OperationQueue;
  private listeners: Set<StateListener> = new Set();
  private state: PXEManagerState;

  constructor() {
    this.operationQueue = new OperationQueue();
    this.state = {
      queue: { length: 0, currentOperation: null, isProcessing: false },
      busy: false,
      message: 'Ready',
    };

    // Subscribe to queue changes
    this.operationQueue.onStatusChange((queueStatus) => {
      this.updateState({
        queue: queueStatus,
        busy: queueStatus.isProcessing || queueStatus.length > 0,
        message: queueStatus.currentOperation || 'Ready',
      });
    });
  }

  async enqueue<T>(
    operation: QueuedOperation<T>,
    description?: string
  ): Promise<T> {
    const operationDesc = description || 'Processing';

    // Track in operation history
    const operationId = operationHistoryManager.addOperation(operationDesc);
    operationHistoryManager.updateStatus(operationId, 'in-progress');

    // Emit start event
    operationEventBus.emit({
      type: 'START',
      operationId,
      description: operationDesc,
    });

    try {
      const result = await this.operationQueue.enqueue(operation, operationDesc);

      // Track success
      operationHistoryManager.updateStatus(operationId, 'success');
      operationEventBus.emit({
        type: 'SUCCESS',
        operationId,
        data: result,
      });

      return result;
    } catch (error: any) {
      const errorMessage = error.message || 'Unknown error';

      // Track error
      operationHistoryManager.updateStatus(operationId, 'error', errorMessage);
      operationEventBus.emit({
        type: 'ERROR',
        operationId,
        error: errorMessage,
      });

      // Handle IndexedDB errors specially
      if (this.isIndexedDBError(errorMessage)) {
        handlePXEIndexedDBError(error, {
          operation: operationDesc,
          operationId,
          queueLength: this.state.queue.length,
        });
      }

      throw error;
    }
  }

  private isIndexedDBError(message: string): boolean {
    return (
      message.includes('TransactionInactiveError') ||
      message.includes('IDBCursor') ||
      message.includes('IndexedDB')
    );
  }

  getState(): PXEManagerState {
    return this.state;
  }

  onStateChange(listener: StateListener): () => void {
    this.listeners.add(listener);
    listener(this.state);

    return () => {
      this.listeners.delete(listener);
    };
  }

  private updateState(newState: Partial<PXEManagerState>): void {
    this.state = { ...this.state, ...newState };
    this.listeners.forEach(listener => listener(this.state));
  }
}

export const pxeManager = new PXEManager();
```

---

## Operation History Manager

Tracks all operations for UI feedback.

```typescript
// services/operations/OperationHistoryManager.ts

interface Operation {
  id: string;
  description: string;
  status: 'pending' | 'in-progress' | 'success' | 'error';
  startTime: Date;
  endTime?: Date;
  error?: string;
  metadata?: Record<string, unknown>;
}

type OperationListener = (operations: Operation[]) => void;

class OperationHistoryManager {
  private operations: Map<string, Operation> = new Map();
  private listeners: Set<OperationListener> = new Set();
  private maxOperations = 50;

  addOperation(description: string, metadata?: Record<string, unknown>): string {
    const id = crypto.randomUUID();

    const operation: Operation = {
      id,
      description,
      status: 'pending',
      startTime: new Date(),
      metadata,
    };

    this.operations.set(id, operation);
    this.enforceLimit();
    this.notifyListeners();

    return id;
  }

  updateStatus(
    id: string,
    status: Operation['status'],
    error?: string
  ): void {
    const operation = this.operations.get(id);
    if (!operation) return;

    operation.status = status;
    if (error) operation.error = error;
    if (status === 'success' || status === 'error') {
      operation.endTime = new Date();
    }

    this.notifyListeners();
  }

  getOperations(): Operation[] {
    return Array.from(this.operations.values())
      .sort((a, b) => {
        // In-progress first, then pending, then by time
        if (a.status === 'in-progress' && b.status !== 'in-progress') return -1;
        if (b.status === 'in-progress' && a.status !== 'in-progress') return 1;
        if (a.status === 'pending' && b.status !== 'pending') return -1;
        if (b.status === 'pending' && a.status !== 'pending') return 1;
        return b.startTime.getTime() - a.startTime.getTime();
      });
  }

  clearCompleted(): void {
    for (const [id, op] of this.operations) {
      if (op.status === 'success' || op.status === 'error') {
        this.operations.delete(id);
      }
    }
    this.notifyListeners();
  }

  onOperationsChange(listener: OperationListener): () => void {
    this.listeners.add(listener);
    listener(this.getOperations());

    return () => {
      this.listeners.delete(listener);
    };
  }

  private enforceLimit(): void {
    if (this.operations.size <= this.maxOperations) return;

    // Remove oldest completed operations
    const sorted = this.getOperations();
    const toRemove = sorted
      .filter(op => op.status === 'success' || op.status === 'error')
      .slice(this.maxOperations);

    toRemove.forEach(op => this.operations.delete(op.id));
  }

  private notifyListeners(): void {
    const operations = this.getOperations();
    this.listeners.forEach(listener => listener(operations));
  }
}

export const operationHistoryManager = new OperationHistoryManager();
```

---

## PXE Service (Singleton Access)

Global access to the PXE instance.

```typescript
// services/pxe/pxeService.ts

class PXEService {
  private pxe: PXE | null = null;
  private aztecNode: AztecNode | null = null;

  async registerPXE(pxe: PXE, aztecNode?: AztecNode): Promise<void> {
    this.pxe = pxe;
    this.aztecNode = aztecNode ?? null;
  }

  getPXE(): PXE {
    if (!this.pxe) {
      throw new Error(
        'PXE not initialized. Make sure wallet is connected.'
      );
    }
    return this.pxe;
  }

  getAztecNode(): AztecNode {
    if (!this.aztecNode) {
      throw new Error(
        'AztecNode not initialized. Make sure wallet is connected.'
      );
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

---

## IndexedDB Error Handling

### Error Detection

```typescript
// lib/aztec/pxeErrorHandler.ts

export function isIndexedDBTransactionError(error: unknown): boolean {
  if (!(error instanceof Error)) return false;

  const errorIndicators = [
    'TransactionInactiveError',
    'IDBCursor',
    'IndexedDB',
    'QuotaExceededError',
    'VersionError',
    'AbortError',
    'InvalidStateError',
    'ConstraintError',
  ];

  return errorIndicators.some(indicator =>
    error.message.includes(indicator) || error.name.includes(indicator)
  );
}
```

### IndexedDB Cleanup

```typescript
export async function cleanPXEIndexedDB(dbName = 'pxe_data'): Promise<void> {
  // Get all PXE-related databases
  const databases = await indexedDB.databases();
  const pxeDatabases = databases.filter(db =>
    db.name?.includes('pxe') ||
    db.name?.includes('aztec') ||
    db.name?.includes('idb')
  );

  // Delete each database
  for (const db of pxeDatabases) {
    if (db.name) {
      await new Promise<void>((resolve, reject) => {
        const request = indexedDB.deleteDatabase(db.name!);
        request.onsuccess = () => resolve();
        request.onerror = () => reject(request.error);
        request.onblocked = () => {
          console.warn(`Database ${db.name} delete blocked`);
          resolve();
        };
      });
    }
  }
}
```

### Error Handler

```typescript
export async function handlePXEIndexedDBError(
  error: Error,
  context?: {
    operation?: string;
    operationId?: string;
    queueLength?: number;
  }
): Promise<void> {
  if (!isIndexedDBTransactionError(error)) {
    return;
  }

  console.error('IndexedDB error detected:', {
    error: error.message,
    ...context,
  });

  // Show user-friendly notification
  const shouldClean = await showErrorNotification({
    title: 'Database Error',
    message:
      'A database error occurred. This can happen during long sync operations.\n\n' +
      'Would you like to clear the local database and refresh?',
    confirmLabel: 'Clear & Refresh',
    cancelLabel: 'Ignore',
  });

  if (shouldClean) {
    await cleanPXEIndexedDB();
    window.location.reload();
  }
}
```

---

## Usage Patterns

### Basic Queue Usage

```typescript
// Always queue PXE operations
const result = await pxeManager.enqueue(async () => {
  const pxe = pxeService.getPXE();
  return pxe.getContractInstance(address);
}, 'Loading contract');
```

### In Services/Providers

```typescript
class TokenProvider {
  async getBalance(address: string, owner: AztecAddress): Promise<bigint> {
    return pxeManager.enqueue(async () => {
      const wallet = await this.getWallet();
      const contract = await TokenContract.at(
        AztecAddress.fromString(address),
        wallet
      );

      return contract.methods
        .balance_of_private(owner)
        .simulate({ from: owner, skipFeeEnforcement: true });
    }, 'Loading balance');
  }
}
```

### With Error Handling

```typescript
async function loadContractData(): Promise<ContractData> {
  try {
    return await pxeManager.enqueue(async () => {
      // Long-running operation
      return await fetchContractData();
    }, 'Loading contract data');
  } catch (error: any) {
    if (error.message.includes('TransactionInactiveError')) {
      // Handle IndexedDB error
      await handlePXEIndexedDBError(error);
      throw new Error('Database error. Please refresh and try again.');
    }
    throw error;
  }
}
```

---

## UI Components

### Operation Status Indicator

```typescript
function OperationStatus() {
  const { busy, message, queue } = usePXEManager();

  if (!busy) return null;

  return (
    <div className="fixed bottom-4 right-4 bg-white shadow-lg rounded-lg p-4">
      <div className="flex items-center gap-2">
        <Spinner className="h-4 w-4" />
        <span className="font-medium">{message}</span>
      </div>
      {queue.length > 1 && (
        <div className="text-sm text-gray-500 mt-1">
          +{queue.length - 1} operations queued
        </div>
      )}
    </div>
  );
}
```

### Operation History Panel

```typescript
function OperationHistoryPanel() {
  const { operations, currentOperation, clearCompleted } = useOperationHistory();
  const [isExpanded, setIsExpanded] = useState(false);

  return (
    <div className="fixed bottom-4 right-4">
      {/* Collapsed view */}
      {!isExpanded && (
        <button
          onClick={() => setIsExpanded(true)}
          className="bg-white shadow-lg rounded-full p-3"
        >
          {currentOperation ? (
            <Spinner className="h-5 w-5" />
          ) : (
            <span className="text-sm">{operations.length}</span>
          )}
        </button>
      )}

      {/* Expanded view */}
      {isExpanded && (
        <div className="bg-white shadow-lg rounded-lg w-80 max-h-96 overflow-hidden">
          <div className="p-3 border-b flex justify-between items-center">
            <span className="font-medium">Operations</span>
            <button onClick={() => setIsExpanded(false)}>
              <XIcon className="h-4 w-4" />
            </button>
          </div>

          <div className="overflow-y-auto max-h-64 p-2">
            {operations.map(op => (
              <OperationItem key={op.id} operation={op} />
            ))}
          </div>

          <div className="p-2 border-t">
            <button
              onClick={clearCompleted}
              className="text-sm text-gray-500 hover:text-gray-700"
            >
              Clear completed
            </button>
          </div>
        </div>
      )}
    </div>
  );
}

function OperationItem({ operation }: { operation: Operation }) {
  const statusColors = {
    pending: 'bg-gray-100',
    'in-progress': 'bg-blue-100',
    success: 'bg-green-100',
    error: 'bg-red-100',
  };

  return (
    <div className={`p-2 rounded mb-1 ${statusColors[operation.status]}`}>
      <div className="flex items-center gap-2">
        {operation.status === 'in-progress' && (
          <Spinner className="h-3 w-3" />
        )}
        {operation.status === 'success' && (
          <CheckIcon className="h-3 w-3 text-green-600" />
        )}
        {operation.status === 'error' && (
          <XIcon className="h-3 w-3 text-red-600" />
        )}
        <span className="text-sm">{operation.description}</span>
      </div>
      {operation.error && (
        <div className="text-xs text-red-600 mt-1">{operation.error}</div>
      )}
    </div>
  );
}
```

---

## Best Practices

### 1. Always Queue PXE Operations

```typescript
// Good - Queued
await pxeManager.enqueue(async () => {
  return await pxe.getContractInstance(address);
}, 'Loading contract');

// Bad - Direct call may conflict
await pxe.getContractInstance(address);
```

### 2. Provide Descriptive Operation Names

```typescript
// Good - Clear descriptions
await pxeManager.enqueue(operation, 'Loading token balance');
await pxeManager.enqueue(operation, 'Creating entry for Entity #123');
await pxeManager.enqueue(operation, 'Registering contract');

// Bad - Vague descriptions
await pxeManager.enqueue(operation, 'Loading');
await pxeManager.enqueue(operation, 'Processing');
```

### 3. Handle IndexedDB Errors

```typescript
// Good - Detect and handle DB errors
try {
  await pxeManager.enqueue(operation, 'Syncing');
} catch (error) {
  if (isIndexedDBTransactionError(error)) {
    await handlePXEIndexedDBError(error);
  }
  throw error;
}
```

### 4. Clean Up on Disconnect

```typescript
// Good - Clear state on disconnect
function disconnectWallet() {
  pxeService.clearPXE();
  operationQueue.clear();
  operationHistoryManager.clearCompleted();
}
```

---

Next: [Types & Utilities](./07-types-utilities.md)
