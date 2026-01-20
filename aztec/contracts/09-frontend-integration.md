# Frontend Integration

This guide covers how to integrate Aztec.js with frontend applications, including wallet management, contract interaction, and fee abstraction.

## Overview

Aztec frontend integration involves:
- **PXE (Private eXecution Environment)**: Manages private state and proof generation
- **Wallets**: Handle key management and transaction signing
- **Contracts**: TypeScript bindings for Noir contracts
- **Fee Payment**: Sponsored or user-paid transaction fees

---

## Wallet Types

Aztec supports three wallet architectures:

| Type | PXE Location | Signing | Use Case |
|------|--------------|---------|----------|
| **Embedded** | App-managed | Internal | Full control, simple UX |
| **External Signer** | App-managed | External (MetaMask) | Use existing wallets |
| **Browser Wallet** | Extension | Extension | Azguard, full privacy |

```typescript
enum WalletType {
  EMBEDDED = 'embedded',
  EXTERNAL_SIGNER = 'external',
  BROWSER_WALLET = 'browser',
}
```

---

## Embedded Wallet

App manages both PXE and signing keys. Best for new users without existing wallets.

### Creating an Embedded Account

```typescript
import { AccountManager, Fr, EcdsaRAccountContract } from '@aztec/aztec.js';
import { randomBytes } from 'crypto';

async function createEmbeddedAccount(pxe: PXE) {
  // 1. Generate credentials
  const salt = Fr.fromBuffer(randomBytes(32));
  const secretKey = await poseidon2Hash([Fr.fromBuffer(randomBytes(32))]);
  const signingKey = Buffer.from(secretKey.toBuffer().subarray(0, 32));

  // 2. Create account contract
  const accountContract = new EcdsaRAccountContract(signingKey);

  // 3. Create account manager
  const accountManager = await AccountManager.create(
    pxe,
    secretKey,
    accountContract,
    salt
  );

  // 4. Register with PXE
  const account = await accountManager.getAccount();
  const instance = accountManager.getInstance();
  const artifact = await accountManager.getAccountContract().getContractArtifact();

  await pxe.registerContract(instance, artifact, accountManager.getSecretKey());

  // 5. Deploy account contract
  const deployMethod = await accountManager.getDeployMethod();
  await deployMethod
    .send({
      from: AztecAddress.ZERO,
      fee: { paymentMethod },
      skipClassPublication: true,
      skipInstancePublication: true,
    })
    .wait({ timeout: 120 });

  return account;
}
```

### Persisting Credentials

```typescript
interface StoredCredentials {
  address: string;
  signingKey: string;
  secretKey: string;
  salt: string;
}

function saveCredentials(credentials: StoredCredentials) {
  localStorage.setItem('aztec_account', JSON.stringify(credentials));
}

function loadCredentials(): StoredCredentials | null {
  const stored = localStorage.getItem('aztec_account');
  return stored ? JSON.parse(stored) : null;
}
```

---

## External Signer Wallet (MetaMask)

App manages PXE, but signing is delegated to an external wallet like MetaMask.

### EVMSigner Implementation

```typescript
import { recoverPublicKey, hashMessage } from 'viem';

export class EVMSigner {
  constructor(private walletClient: WalletClient) {}

  async getPublicKey(): Promise<{ x: Buffer; y: Buffer }> {
    const address = this.walletClient.account.address;

    // Sign deterministic message to recover public key
    const message = `Aztec account for ${address}`;
    const signature = await this.walletClient.signMessage({
      account: address,
      message,
    });

    // Recover uncompressed public key (65 bytes: 0x04 + x + y)
    const publicKey = await recoverPublicKey({
      hash: hashMessage(message),
      signature,
    });

    const pubKeyBytes = Buffer.from(publicKey.slice(2), 'hex');
    return {
      x: pubKeyBytes.subarray(1, 33),
      y: pubKeyBytes.subarray(33, 65),
    };
  }

  async deriveSecretKey(): Promise<Buffer> {
    const address = this.walletClient.account.address;
    const signature = await this.walletClient.signMessage({
      account: address,
      message: `Aztec secret key derivation for ${address}`,
    });

    // Use signature hash as secret key
    return Buffer.from(keccak256(signature).slice(2), 'hex');
  }

  deriveSalt(): Buffer {
    const address = this.walletClient.account.address;
    return Buffer.from(keccak256(address).slice(2), 'hex');
  }
}
```

### MetaMask Auth Witness Provider

```typescript
import { AuthWitnessProvider, AuthWitness, Fr } from '@aztec/aztec.js';
import { WalletClient, Hex } from 'viem';

export class MetaMaskAuthWitnessProvider implements AuthWitnessProvider {
  constructor(
    private walletClient: WalletClient,
    private account: Hex
  ) {}

  async createAuthWit(messageHash: Fr): Promise<AuthWitness> {
    // Sign raw bytes (MetaMask adds Ethereum prefix)
    const signature = await this.walletClient.signMessage({
      account: this.account,
      message: { raw: messageHash.toBuffer() },
    });

    // Parse 65-byte signature
    const sigHex = signature.slice(2);
    const r = Buffer.from(sigHex.slice(0, 64), 'hex');
    const s = Buffer.from(sigHex.slice(64, 128), 'hex');

    // Convert to Field array (one per byte)
    const witnessFields: Fr[] = [];
    for (let i = 0; i < 32; i++) witnessFields.push(new Fr(r[i]));
    for (let i = 0; i < 32; i++) witnessFields.push(new Fr(s[i]));

    return new AuthWitness(messageHash, witnessFields);
  }
}
```

### Creating External Signer Account

```typescript
async function createExternalSignerAccount(
  pxe: PXE,
  evmSigner: EVMSigner
) {
  // Get public key from signature
  const { x, y } = await evmSigner.getPublicKey();

  // Create auth witness provider
  const authProvider = new MetaMaskAuthWitnessProvider(
    evmSigner.walletClient,
    evmSigner.walletClient.account.address
  );

  // Create account contract (custom for Ethereum signatures)
  const accountContract = new EcdsaKEthSignerAccountContract(
    x,
    y,
    authProvider
  );

  // Derive deterministic keys from wallet
  const secretKeyBuffer = await evmSigner.deriveSecretKey();
  const secretKey = await poseidon2Hash([Fr.fromBuffer(secretKeyBuffer)]);
  const salt = Fr.fromBuffer(evmSigner.deriveSalt());

  // Create and deploy account
  const accountManager = await AccountManager.create(
    pxe,
    secretKey,
    accountContract,
    salt
  );

  // ... register and deploy as before
}
```

---

## React Integration Patterns

### Universal Wallet Provider

Manages multiple wallet types through a single context:

```typescript
// types.ts
interface WalletContextType {
  account: AccountWithSecretKey | null;
  connector: WalletConnector | null;
  walletType: WalletType | null;
  isConnected: boolean;
}

interface NetworkContextType {
  currentNetwork: NetworkConfig;
  switchNetwork: (network: string) => void;
}

// UniversalWalletProvider.tsx
export const UniversalWalletContext = createContext<UniversalWalletContextType | undefined>(undefined);

export const UniversalWalletProvider: React.FC<Props> = ({ config, children }) => {
  const [account, setAccount] = useState<AccountWithSecretKey | null>(null);
  const [connector, setConnector] = useState<WalletConnector | null>(null);
  const [walletType, setWalletType] = useState<WalletType | null>(null);

  // Initialize PXE on network change
  const pxe = useSharedPXE({ config: network.currentConfig });

  const connect = useCallback(async (type: WalletType) => {
    switch (type) {
      case WalletType.EMBEDDED:
        // Create embedded account
        break;
      case WalletType.EXTERNAL_SIGNER:
        // Connect MetaMask, derive account
        break;
      case WalletType.BROWSER_WALLET:
        // Connect Azguard
        break;
    }
  }, [pxe]);

  const disconnect = useCallback(() => {
    setAccount(null);
    setConnector(null);
    setWalletType(null);
  }, []);

  return (
    <UniversalWalletContext.Provider value={{
      account,
      connector,
      walletType,
      isConnected: !!account,
      connect,
      disconnect,
      pxe,
    }}>
      {children}
    </UniversalWalletContext.Provider>
  );
};
```

### useUniversalWallet Hook

```typescript
export const useUniversalWallet = () => {
  const context = useContext(UniversalWalletContext);

  if (!context) {
    throw new Error('useUniversalWallet must be used within UniversalWalletProvider');
  }

  return context;
};

// Usage
function MyComponent() {
  const { account, isConnected, connect, disconnect } = useUniversalWallet();

  if (!isConnected) {
    return <button onClick={() => connect(WalletType.EMBEDDED)}>Connect</button>;
  }

  return <div>Connected: {account.getAddress().toString()}</div>;
}
```

---

## Contract Interaction

### useWriteContract Hook

Type-safe hook for contract writes:

```typescript
interface WriteContractParams<TContract, TMethod> {
  contract: ContractArtifact;
  address: string;
  functionName: TMethod;
  args: Parameters<TContract['methods'][TMethod]>;
}

export const useWriteContract = () => {
  const { connector, account } = useUniversalWallet();
  const [isPending, setIsPending] = useState(false);

  const writeContract = useCallback(
    async <TContract extends ContractBase>(
      params: WriteContractParams<TContract, keyof TContract['methods']>
    ) => {
      setIsPending(true);

      try {
        const wallet = connector.getWallet();
        const contractAddress = AztecAddress.fromString(params.address);

        const contract = await Contract.at(
          contractAddress,
          params.contract,
          wallet
        );

        const method = contract.methods[params.functionName as string];
        const paymentMethod = await connector.getSponsoredFeePaymentMethod();

        const result = await method(...params.args)
          .send({
            from: account.getAddress(),
            fee: { paymentMethod },
          })
          .wait({ timeout: 900 });

        return { success: true, data: result };
      } catch (error) {
        return { success: false, error: error.message };
      } finally {
        setIsPending(false);
      }
    },
    [connector, account]
  );

  return { writeContract, isPending };
};
```

### Simulate Before Execute Pattern

```typescript
export const useDynamicContractCaller = (artifact: ContractArtifact) => {
  const { connector, account } = useUniversalWallet();

  const simulate = useCallback(
    async (address: string, method: string, args: unknown[]) => {
      const wallet = connector.getWallet();
      const contract = await Contract.at(
        AztecAddress.fromString(address),
        artifact,
        wallet
      );

      // Simulate without sending transaction
      const result = await contract.methods[method](...args).simulate({
        from: account.getAddress(),
      });

      return result;
    },
    [connector, account, artifact]
  );

  const execute = useCallback(
    async (address: string, method: string, args: unknown[]) => {
      const wallet = connector.getWallet();
      const contract = await Contract.at(
        AztecAddress.fromString(address),
        artifact,
        wallet
      );

      const paymentMethod = await connector.getSponsoredFeePaymentMethod();

      const result = await contract.methods[method](...args)
        .send({
          from: account.getAddress(),
          fee: { paymentMethod },
        })
        .wait();

      return result;
    },
    [connector, account, artifact]
  );

  return { simulate, execute };
};
```

### useContractDeployer Hook

```typescript
export const useContractDeployer = () => {
  const { connector, account } = useUniversalWallet();

  const deploy = useCallback(
    async (artifact: ContractArtifact, constructorArgs: unknown[]) => {
      const wallet = connector.getWallet();
      const salt = Fr.random();

      const deployMethod = new DeployMethod(
        PublicKeys.default(),
        wallet,
        artifact,
        (instance, w) => Contract.at(instance.address, artifact, w),
        constructorArgs
      );

      const paymentMethod = await connector.getSponsoredFeePaymentMethod();

      const receipt = await deployMethod
        .send({
          from: account.getAddress(),
          contractAddressSalt: salt,
          fee: { paymentMethod },
          universalDeploy: true,
        })
        .wait({ timeout: 900 });

      return receipt.contract.address;
    },
    [connector, account]
  );

  return { deploy };
};
```

---

## Fee Abstraction

### Sponsored Fee Payment

Use a Fee Payment Contract (FPC) to sponsor user transactions:

```typescript
import { SponsoredFeePaymentMethod } from '@aztec/aztec.js';

async function getSponsoredFeePaymentMethod(pxe: PXE): Promise<FeePaymentMethod> {
  // FPC address (deployed by protocol or your app)
  const fpcAddress = AztecAddress.fromString(
    '0x1586f476995be97f07ebd415340a14be48dc28c6c661cc6bdddb80ae790caa4e'
  );

  return new SponsoredFeePaymentMethod(fpcAddress);
}

// Usage in transaction
const paymentMethod = await getSponsoredFeePaymentMethod(pxe);

await contract.methods.transfer(to, amount)
  .send({
    from: account.getAddress(),
    fee: { paymentMethod },  // Sponsor pays fees
  })
  .wait();
```

### User-Paid Fees

For users paying their own fees:

```typescript
import { PrivateFeePaymentMethod, FeeJuice } from '@aztec/aztec.js';

async function getUserFeePaymentMethod(
  account: AccountWithSecretKey,
  feeJuiceAddress: AztecAddress
): Promise<FeePaymentMethod> {
  return new PrivateFeePaymentMethod(
    feeJuiceAddress,
    account.getAddress()
  );
}
```

---

## Shared PXE Service

Singleton PXE instance for performance:

```typescript
class SharedPXEService {
  private static instances: Map<string, SharedPXEInstance> = new Map();

  static async getInstance(
    nodeUrl: string,
    networkName: string
  ): Promise<SharedPXEInstance> {
    const key = `${nodeUrl}:${networkName}`;

    if (!this.instances.has(key)) {
      const pxe = await createPXEClient(nodeUrl);
      const wallet = await createWallet(pxe);

      this.instances.set(key, {
        pxe,
        wallet,
        getSponsoredFeePaymentMethod: () => getSponsoredFeePaymentMethod(pxe),
      });
    }

    return this.instances.get(key)!;
  }

  static clearInstance(nodeUrl: string, networkName: string) {
    const key = `${nodeUrl}:${networkName}`;
    this.instances.delete(key);
  }
}
```

### useSharedPXE Hook

```typescript
export const useSharedPXE = (options: UseSharedPXEOptions) => {
  const { config, autoInitialize = false } = options;
  const [instance, setInstance] = useState<SharedPXEInstance | null>(null);
  const [isInitializing, setIsInitializing] = useState(false);

  const initialize = useCallback(async () => {
    setIsInitializing(true);
    try {
      const pxeInstance = await SharedPXEService.getInstance(
        config.nodeUrl,
        config.name
      );
      setInstance(pxeInstance);
      return pxeInstance;
    } finally {
      setIsInitializing(false);
    }
  }, [config]);

  useEffect(() => {
    if (autoInitialize) {
      initialize();
    }
  }, [autoInitialize, initialize]);

  return {
    pxe: instance?.pxe ?? null,
    wallet: instance?.wallet ?? null,
    isInitializing,
    initialize,
  };
};
```

---

## Best Practices

### 1. Lazy PXE Initialization

Don't initialize PXE until needed:

```typescript
// Good - lazy initialization
const useExternalSignerWallet = () => {
  const pxe = useSharedPXE({ autoInitialize: false }); // Lazy!

  const connect = async () => {
    await pxe.initialize(); // Initialize when connecting
    // ...
  };
};

// Bad - eager initialization
const useEmbeddedWallet = () => {
  const pxe = useSharedPXE({ autoInitialize: true }); // Blocks app load
};
```

### 2. Contract Registry Pattern

Register contracts with lazy loading:

```typescript
interface ContractConfig {
  name: string;
  artifact: () => Promise<ContractArtifact>;
  address?: string;
  lazyRegister: boolean;
}

const contractRegistry: ContractConfig[] = [
  {
    name: 'token',
    artifact: () => import('./artifacts/Token').then(m => m.TokenContractArtifact),
    address: '0x...',
    lazyRegister: true,
  },
  {
    name: 'dripper',
    artifact: () => import('./artifacts/Dripper').then(m => m.DripperContractArtifact),
    lazyRegister: false, // Register immediately
  },
];
```

### 3. Error Handling

```typescript
const useWriteContract = () => {
  const writeContract = async (params) => {
    try {
      const result = await contract.methods[method](...args)
        .send({ fee: { paymentMethod } })
        .wait({ timeout: 900 });

      return { success: true, data: result };
    } catch (error) {
      // Handle specific error types
      if (error.message.includes('insufficient balance')) {
        return { success: false, error: 'Insufficient balance' };
      }
      if (error.message.includes('timeout')) {
        return { success: false, error: 'Transaction timed out' };
      }
      return { success: false, error: error.message };
    }
  };
};
```

### 4. React Query Integration

```typescript
import { useQuery, useMutation } from '@tanstack/react-query';

export const useTokenBalance = (tokenAddress: string, owner: string) => {
  const { connector, account } = useUniversalWallet();

  return useQuery({
    queryKey: ['tokenBalance', tokenAddress, owner],
    queryFn: async () => {
      const contract = await Contract.at(
        AztecAddress.fromString(tokenAddress),
        TokenArtifact,
        connector.getWallet()
      );

      const balance = await contract.methods
        .balance_of_private(AztecAddress.fromString(owner))
        .simulate({ from: account.getAddress() });

      return balance as bigint;
    },
    enabled: !!connector && !!account,
    staleTime: 60_000,
  });
};
```

---

## Network Configuration

```typescript
// config/networks.ts
export const NETWORK_CONFIGS = {
  devnet: {
    name: 'devnet',
    nodeUrl: 'https://devnet.aztec-labs.com/',
    chainId: 31337,
  },
  sandbox: {
    name: 'sandbox',
    nodeUrl: 'http://localhost:8080',
    chainId: 31337,
  },
};

// config/walletKit.ts
export const walletKitConfig = {
  connectors: [
    embedded(),
    evmWallet('metamask'),
    evmWallet('rabby'),
  ],
  networks: Object.values(NETWORK_CONFIGS),
};
```

---

Next: [Testing](./testing/index.md)
