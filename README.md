# Aztec Development Guidelines

This documentation provides best practices and patterns for building privacy-preserving applications on Aztec Network with cross-chain capabilities.

## Quick Navigation

### Aztec Development

| Section | Description |
|---------|-------------|
| [Contracts Overview](./aztec/contracts/index.md) | Getting started with Aztec Noir contracts |
| [Project Structure](./aztec/contracts/01-project-structure.md) | Directory layout, Nargo.toml, modules |
| [Data Types](./aztec/contracts/02-data-types.md) | Field, addresses, structs, notes |
| [Storage & State](./aztec/contracts/03-storage-state.md) | Public/private state management |
| [Functions](./aztec/contracts/04-functions.md) | Decorators, contexts, patterns |
| [Cross-Contract Calls](./aztec/contracts/05-cross-contract-calls.md) | Calling other contracts |
| [Events & Logging](./aztec/contracts/06-events-logging.md) | Events and note emissions |
| [Auth Patterns](./aztec/contracts/07-auth-patterns.md) | AuthWit, permissions |

### Testing

| Section | Description |
|---------|-------------|
| [Testing Overview](./aztec/contracts/testing/index.md) | Testing strategy |
| [Unit Tests](./aztec/contracts/testing/01-unit-tests.md) | Test patterns and examples |
| [Test Utilities](./aztec/contracts/testing/02-test-utilities.md) | Helpers and assertions |

### Frontend Integration

| Section | Description |
|---------|-------------|
| [Frontend Overview](./aztec/frontend/index.md) | Getting started with Aztec frontend |
| [Architecture](./aztec/frontend/01-architecture.md) | Layered architecture and design patterns |
| [Wallet Setup](./aztec/frontend/02-wallet-setup.md) | EmbeddedWallet, PXE, account creation |
| [Contract Interaction](./aztec/frontend/03-contract-interaction.md) | Calling contracts from frontend |
| [AuthWit Frontend](./aztec/frontend/04-authwit-frontend.md) | Authorization witnesses in UI |
| [State Management](./aztec/frontend/05-state-management.md) | React context, hooks, state patterns |
| [PXE Management](./aztec/frontend/06-pxe-management.md) | Operation queue, sync handling |
| [Types & Utilities](./aztec/frontend/07-types-utilities.md) | Type definitions, crypto helpers |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         AZTEC NETWORK                           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │   Token     │    │   Vault     │    │      Bridge         │ │
│  │  Contract   │◄──►│  Contract   │◄──►│     Contract        │ │
│  │ (Privacy)   │    │  (Storage)  │    │  (Cross-chain)      │ │
│  └─────────────┘    └─────────────┘    └──────────┬──────────┘ │
└──────────────────────────────────────────────────┼──────────────┘
                                                   │ Messages
┌──────────────────────────────────────────────────┼──────────────┐
│                      EVM (Arbitrum)              │              │
│  ┌─────────────────┐    ┌────────────────────────▼────────────┐ │
│  │  MainContract   │◄───│      BridgeReceiver                │ │
│  │     Core        │    │   (Message Processing)              │ │
│  └────────┬────────┘    └─────────────────────────────────────┘ │
│           │                                                     │
│  ┌────────▼────────┐                                           │
│  │    Treasury     │                                           │
│  │ (USDC Custody)  │                                           │
│  └─────────────────┘                                           │
└─────────────────────────────────────────────────────────────────┘
```

## Key Concepts

### Privacy Model
- **Private State**: Only visible to the owner (notes, balances)
- **Public State**: Visible on-chain (totals, metadata)
- **Nullifiers**: Prevent double-spending without revealing amounts

### Cross-Chain Flow
1. User creates entry on Aztec (private)
2. Bridge sends message to EVM
3. EVM contract processes entry/claim
4. Treasury handles USDC custody

---

## Getting Started

### Smart Contracts
1. Start with [Project Structure](./aztec/contracts/01-project-structure.md) to understand how contracts are organized
2. Learn [Data Types](./aztec/contracts/02-data-types.md) specific to Aztec
3. Understand [Storage & State](./aztec/contracts/03-storage-state.md) for public/private management
4. Master [Functions](./aztec/contracts/04-functions.md) patterns and decorators
5. Review [Testing](./aztec/contracts/testing/index.md) best practices

### Frontend
1. Understand the [Architecture](./aztec/frontend/01-architecture.md) and design patterns
2. Set up [Wallet](./aztec/frontend/02-wallet-setup.md) with EmbeddedWallet and PXE
3. Learn [Contract Interaction](./aztec/frontend/03-contract-interaction.md) patterns
4. Master [AuthWit](./aztec/frontend/04-authwit-frontend.md) for authorization flows
5. Implement [State Management](./aztec/frontend/05-state-management.md) with React hooks
