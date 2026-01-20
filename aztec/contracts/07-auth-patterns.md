# Auth Patterns

This guide covers authorization and permission patterns in Aztec contracts.

## Overview

Aztec uses **Authorization Witnesses (AuthWit)** instead of traditional approval patterns. AuthWit allows users to authorize specific actions without revealing sensitive information.

---

## Authorization Witnesses (AuthWit)

### Concept

- User creates an "authorization witness" off-chain
- This authorizes a specific contract to perform a specific action
- The authorization is verified on-chain during execution

### How It Works

1. User wants to allow Contract B to spend their tokens
2. User creates AuthWit: "I authorize Contract B to call Token.transfer(me, other, 100, nonce)"
3. Contract B calls Token.transfer with the same parameters
4. Token contract verifies the AuthWit exists

---

## Implementing AuthWit Validation

### Private Context Validation

```rust
use aztec::prelude::assert_current_call_valid_authwit;

#[contract_library_method]
fn _validate_from_private<let N: u32>(context: &mut PrivateContext, from: AztecAddress) {
    // If caller is the owner, no authwit needed
    if (!from.eq(context.msg_sender().unwrap())) {
        // Otherwise, verify authwit exists
        assert_current_call_valid_authwit::<N>(context, from);
    }
}
```

### Public Context Validation

```rust
use aztec::prelude::assert_current_call_valid_authwit_public;

#[contract_library_method]
unconstrained fn _validate_from_public(context: &mut PublicContext, from: AztecAddress) {
    if (!from.eq(context.msg_sender().unwrap())) {
        assert_current_call_valid_authwit_public(context, from);
    }
}
```

### Parameter Count

The `<N>` generic parameter is the number of function parameters:

```rust
// 4 parameters: from, to, amount, _nonce
fn transfer(from: AztecAddress, to: AztecAddress, amount: u128, _nonce: Field) {
    _validate_from_private::<4>(&mut context, from);
}

// 3 parameters: from, to, amount
fn simple_transfer(from: AztecAddress, to: AztecAddress, amount: u128) {
    _validate_from_private::<3>(&mut context, from);
}
```

---

## Using AuthWit in Functions

### Transfer with AuthWit

```rust
#[external("private")]
fn transfer_private_to_private(
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
    _nonce: Field,  // Required for AuthWit
) {
    // Validate: either caller is owner OR valid authwit exists
    _validate_from_private::<4>(&mut context, from);

    // Execute transfer
    let spent = storage.private_balances.at(from).sub(from, amount);
    spent.emit(from, MessageDelivery.CONSTRAINED_ONCHAIN);

    let received = storage.private_balances.at(to).add(to, amount);
    received.emit(to, MessageDelivery.CONSTRAINED_ONCHAIN);
}
```

### Public Transfer with AuthWit

```rust
#[external("public")]
fn transfer_public_to_public(
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
    _nonce: Field,
) {
    _validate_from_public(&mut context, from);

    let from_balance = storage.public_balances.at(from).read();
    assert(from_balance >= amount, "insufficient balance");

    storage.public_balances.at(from).write(from_balance - amount);
    _increase_public_balance(storage.public_balances, to, amount);
}
```

---

## Role-Based Access Control

### Admin Pattern

```rust
#[storage]
struct Storage<Context> {
    admin: PublicImmutable<AztecAddress, Context>,
    minter: PublicImmutable<AztecAddress, Context>,
}

// Validation helper
#[contract_library_method]
fn _validate_admin(sender: AztecAddress, admin: AztecAddress) {
    assert(admin.eq(sender), "caller is not admin");
}

#[contract_library_method]
fn _validate_minter(sender: AztecAddress, minter: AztecAddress) {
    assert(minter.eq(sender), "caller is not minter");
}

// Usage
#[external("public")]
fn mint_to_public(to: AztecAddress, amount: u128) {
    _validate_minter(context.msg_sender().unwrap(), storage.minter.read());

    _increase_public_balance(storage.public_balances, to, amount);
    let supply = storage.total_supply.read();
    storage.total_supply.write(supply + amount);
}

#[external("public")]
fn set_minter(new_minter: AztecAddress) {
    _validate_admin(context.msg_sender().unwrap(), storage.admin.read());
    // Note: Would need minter to be PublicMutable for this
    storage.minter.write(new_minter);
}
```

### Multi-Role Pattern

```rust
#[storage]
struct Storage<Context> {
    admin: PublicImmutable<AztecAddress, Context>,
    operators: Map<AztecAddress, PublicMutable<bool, Context>, Context>,
}

#[contract_library_method]
fn _require_operator(operators: Map<...>, sender: AztecAddress) {
    assert(operators.at(sender).read(), "not an operator");
}

#[external("public")]
fn add_operator(operator: AztecAddress) {
    _validate_admin(context.msg_sender().unwrap(), storage.admin.read());
    storage.operators.at(operator).write(true);
}

#[external("public")]
fn operator_action(data: Field) {
    _require_operator(storage.operators, context.msg_sender().unwrap());
    // ... operator logic
}
```

---

## Common Patterns

### Owner-Only Functions

```rust
#[external("public")]
fn resolve_entity(entity_id: Field, outcome: bool) {
    let entity = storage.entities.at(entity_id).read();

    // Only entity owner can resolve
    assert(
        entity.owner.eq(context.msg_sender().unwrap()),
        "only entity owner can resolve"
    );

    // ... resolution logic
}
```

### Contract-to-Contract Authorization

When your contract needs to spend user's tokens:

```rust
#[external("private")]
fn deposit(from: AztecAddress, amount: u128, _nonce: Field) {
    // User must have created AuthWit for this contract to call
    // Token.transfer_private_to_private(from, this, amount, _nonce)

    Token::at(storage.token.read())
        .transfer_private_to_private(from, context.this_address(), amount, _nonce)
        .call(&mut context);

    // Now deposit the tokens
    storage.deposits.at(from).add(from, amount);
}
```

### Self-Transfer (No AuthWit Needed)

```rust
#[external("private")]
fn withdraw(to: AztecAddress, amount: u128) {
    let from = context.this_address();  // Contract is the owner

    // No AuthWit needed - we own the tokens
    Token::at(storage.token.read())
        .transfer_private_to_private(from, to, amount, 0)  // nonce = 0
        .call(&mut context);
}
```

---

## Testing AuthWit

### Creating AuthWit in Tests

```rust
use aztec::test::helpers::authwit as authwit_cheatcodes;

#[test]
unconstrained fn transfer_on_behalf_of_other() {
    let (mut env, token, owner, spender) = setup();

    // Create call interface for the transfer
    let transfer_call = Token::at(token)
        .transfer_private_to_private(owner, spender, 100, 0);

    // Add AuthWit: owner authorizes spender to execute transfer
    authwit_cheatcodes::add_private_authwit_from_call_interface(
        env,
        owner,      // Authorizer (from)
        spender,    // Caller (who will execute)
        transfer_call,
    );

    // Now spender can execute the transfer
    env.call_private(spender, transfer_call);

    // Verify
    utils::check_private_balance(env, token, owner, 0);
    utils::check_private_balance(env, token, spender, 100);
}
```

### Testing Without AuthWit (Should Fail)

```rust
#[test(should_fail_with = "invalid authwit")]
unconstrained fn transfer_without_authwit_fails() {
    let (mut env, token, owner, attacker) = setup();

    // Attacker tries to transfer owner's tokens without AuthWit
    env.call_private(
        attacker,  // Wrong caller
        Token::at(token).transfer_private_to_private(owner, attacker, 100, 0),
    );
    // This should fail
}
```

---

## Security Considerations

### 1. Always Validate Authorization

```rust
// Good - validates authorization
fn transfer(from: AztecAddress, to: AztecAddress, amount: u128, _nonce: Field) {
    _validate_from_private::<4>(&mut context, from);
    // ... transfer
}

// Bad - anyone can transfer anyone's tokens!
fn transfer(from: AztecAddress, to: AztecAddress, amount: u128) {
    // Missing validation!
    // ... transfer
}
```

### 2. Use Correct Parameter Count

```rust
// Function has 4 parameters
fn my_function(a: Field, b: Field, c: u128, _nonce: Field) {
    _validate_from_private::<4>(&mut context, from);  // Correct
    _validate_from_private::<3>(&mut context, from);  // Wrong! AuthWit won't match
}
```

### 3. Include Nonce for Replay Protection

```rust
// Good - includes nonce
fn transfer(from, to, amount, _nonce: Field) { }

// Risky - no nonce, same authwit could be reused
fn transfer(from, to, amount) { }
```

### 4. Validate Zero Addresses

```rust
fn transfer(from: AztecAddress, to: AztecAddress, amount: u128, _nonce: Field) {
    assert(!from.is_zero(), "invalid from address");
    assert(!to.is_zero(), "invalid to address");
    _validate_from_private::<4>(&mut context, from);
    // ...
}
```

---

## Best Practices

### 1. Consistent Validation Helper

```rust
// Define once, use everywhere
#[contract_library_method]
fn _validate_from_private<let N: u32>(context: &mut PrivateContext, from: AztecAddress) {
    if (!from.eq(context.msg_sender().unwrap())) {
        assert_current_call_valid_authwit::<N>(context, from);
    }
}
```

### 2. Document Authorization Requirements

```rust
/// Transfers tokens from one address to another
/// @notice If `from` != caller, requires AuthWit from `from`
/// @param from Source address
/// @param to Destination address
/// @param amount Amount to transfer
/// @param _nonce AuthWit nonce (used for replay protection)
#[external("private")]
fn transfer_private_to_private(
    from: AztecAddress,
    to: AztecAddress,
    amount: u128,
    _nonce: Field,
) { }
```

### 3. Centralize Role Checks

```rust
// Define role validation helpers
#[contract_library_method]
fn _only_admin(context: &mut PublicContext, admin: AztecAddress) {
    assert(context.msg_sender().unwrap().eq(admin), "not admin");
}

#[contract_library_method]
fn _only_owner(context: &mut PublicContext, owner: AztecAddress) {
    assert(context.msg_sender().unwrap().eq(owner), "not owner");
}
```

### 4. Fail Early with Clear Messages

```rust
fn process(from: AztecAddress, amount: u128) {
    // Validate first
    assert(!from.is_zero(), "invalid address");
    assert(amount > 0, "amount must be positive");
    _validate_from_private::<2>(&mut context, from);

    // Then execute
    // ...
}
```

---

## Account Contracts

Account contracts are specialized contracts that handle transaction authentication. They allow custom signature schemes and external wallet integration.

### Account Contract Structure

```rust
use dep::aztec::macros::aztec;

#[aztec]
pub contract EcdsaKEthSignerAccount {
    use dep::aztec::{
        authwit::{account::AccountActions, entrypoint::app::AppPayload},
        context::PrivateContext,
        macros::{
            functions::{external, initializer, noinitcheck, nophasecheck, view},
            storage::storage,
        },
        messages::message_delivery::MessageDelivery,
        oracle::{auth_witness::get_auth_witness, notes::{get_sender_for_tags, set_sender_for_tags}},
        state_vars::SinglePrivateImmutable,
    };
    use dep::keccak256::keccak256;
    use crate::ecdsa_public_key_note::EcdsaPublicKeyNote;

    #[storage]
    struct Storage<Context> {
        signing_public_key: SinglePrivateImmutable<EcdsaPublicKeyNote, Context>,
    }

    // Constructor stores public key (not private key!)
    #[external("private")]
    #[initializer]
    fn constructor(signing_pub_key_x: [u8; 32], signing_pub_key_y: [u8; 32]) {
        let pub_key_note = EcdsaPublicKeyNote { x: signing_pub_key_x, y: signing_pub_key_y };

        let original_sender = unsafe { get_sender_for_tags().unwrap_or(self.address) };
        unsafe { set_sender_for_tags(self.address) };

        storage.signing_public_key
            .initialize(pub_key_note)
            .emit(context.msg_sender(), MessageDelivery.CONSTRAINED_ONCHAIN);

        unsafe { set_sender_for_tags(original_sender) };
    }

    // Main entrypoint for all transactions
    #[external("private")]
    #[noinitcheck]
    #[nophasecheck]
    fn entrypoint(app_payload: AppPayload, fee_payment_method: u8, cancellable: bool) {
        unsafe { set_sender_for_tags(self.address) };
        let actions = AccountActions::init(self.context, is_valid_impl);
        actions.entrypoint(app_payload, fee_payment_method, cancellable);
    }

    // Verify auth witness for other contracts
    #[external("private")]
    #[noinitcheck]
    #[view]
    fn verify_private_authwit(inner_hash: Field) -> Field {
        let actions = AccountActions::init(self.context, is_valid_impl);
        actions.verify_private_authwit(inner_hash)
    }

    // Core signature verification logic
    #[contract_library_method]
    fn is_valid_impl(context: &mut PrivateContext, outer_hash: Field) -> bool {
        // Implementation below...
    }
}
```

### Ethereum Signature Verification (MetaMask Compatible)

This pattern verifies Ethereum `personal_sign` signatures in Noir:

```rust
#[contract_library_method]
fn is_valid_impl(context: &mut PrivateContext, outer_hash: Field) -> bool {
    // 1. Load public key from storage
    let storage = Storage::init(context);
    let public_key = storage.signing_public_key.get_note();

    // 2. Load signature from oracle (64 bytes = r[32] + s[32])
    let witness: [Field; 64] = unsafe { get_auth_witness(outer_hash) };
    let mut signature: [u8; 64] = [0; 64];
    for i in 0..64 {
        signature[i] = witness[i] as u8;
    }

    // 3. Convert Aztec hash to bytes
    let outer_hash_bytes: [u8; 32] = outer_hash.to_be_bytes();

    // 4. Construct Ethereum message prefix
    // "\x19Ethereum Signed Message:\n32" = 28 bytes
    let eth_prefix: [u8; 28] = [
        0x19, 0x45, 0x74, 0x68, 0x65, 0x72, 0x65, 0x75, 0x6d, 0x20,  // "\x19Ethereum "
        0x53, 0x69, 0x67, 0x6e, 0x65, 0x64, 0x20, 0x4d, 0x65, 0x73,  // "Signed Mes"
        0x73, 0x61, 0x67, 0x65, 0x3a, 0x0a, 0x33, 0x32,              // "sage:\n32"
    ];

    // 5. Concatenate prefix + hash (60 bytes total)
    let mut prefixed_message: [u8; 60] = [0; 60];
    for i in 0..28 {
        prefixed_message[i] = eth_prefix[i];
    }
    for i in 0..32 {
        prefixed_message[28 + i] = outer_hash_bytes[i];
    }

    // 6. Hash with keccak256 (Ethereum's hash function)
    let eth_signed_message_hash: [u8; 32] = keccak256(prefixed_message, 60);

    // 7. Verify secp256k1 signature
    std::ecdsa_secp256k1::verify_signature(
        public_key.x,
        public_key.y,
        signature,
        eth_signed_message_hash,
    )
}
```

### TypeScript Account Contract Integration

```typescript
// EcdsaKEthSignerAccountContract.ts
import { AccountContract, AuthWitnessProvider, AccountInterface } from '@aztec/aztec.js';
import { EcdsaKEthSignerAccountContractArtifact } from './artifacts';

export class EcdsaKEthSignerAccountContract implements AccountContract {
  constructor(
    private publicKeyX: Buffer,
    private publicKeyY: Buffer,
    private authWitnessProvider: AuthWitnessProvider
  ) {
    if (publicKeyX.length !== 32 || publicKeyY.length !== 32) {
      throw new Error('Public key coordinates must be 32 bytes each');
    }
  }

  getContractArtifact() {
    return Promise.resolve(EcdsaKEthSignerAccountContractArtifact);
  }

  async getInitializationFunctionAndArgs() {
    return {
      constructorName: 'constructor',
      constructorArgs: [
        Array.from(this.publicKeyX),  // Convert to number array for Noir
        Array.from(this.publicKeyY),
      ],
    };
  }

  getInterface(address: CompleteAddress, chainInfo: ChainInfo): AccountInterface {
    return new DefaultAccountInterface(
      this.authWitnessProvider,
      address,
      chainInfo
    );
  }

  getAuthWitnessProvider(): AuthWitnessProvider {
    return this.authWitnessProvider;
  }
}
```

### MetaMask Auth Witness Provider

```typescript
// MetaMaskAuthWitnessProvider.ts
import { AuthWitnessProvider, AuthWitness, Fr } from '@aztec/aztec.js';
import { WalletClient, Hex } from 'viem';

export class MetaMaskAuthWitnessProvider implements AuthWitnessProvider {
  constructor(
    private walletClient: WalletClient,
    private account: Hex
  ) {}

  async createAuthWit(messageHash: Fr): Promise<AuthWitness> {
    // Convert Fr to 32-byte buffer
    const messageBytes = messageHash.toBuffer();

    // Sign with MetaMask (adds Ethereum prefix automatically)
    const signature = await this.walletClient.signMessage({
      account: this.account,
      message: { raw: messageBytes },
    });

    // Parse signature (65 bytes: r[32] + s[32] + v[1])
    const sigHex = signature.slice(2);
    const r = Buffer.from(sigHex.slice(0, 64), 'hex');
    const s = Buffer.from(sigHex.slice(64, 128), 'hex');

    // Convert to Field array (one Field per byte)
    const witnessFields: Fr[] = [];
    for (let i = 0; i < 32; i++) {
      witnessFields.push(new Fr(r[i]));
    }
    for (let i = 0; i < 32; i++) {
      witnessFields.push(new Fr(s[i]));
    }

    return new AuthWitness(messageHash, witnessFields);
  }
}
```

### Public Key Recovery from Signature

To derive the public key without storing private keys:

```typescript
// EVMSigner.ts
import { recoverPublicKey } from 'viem';

export class EVMSigner {
  async getPublicKey(): Promise<{ x: Buffer; y: Buffer }> {
    const address = this.evmService.getAddress();
    const walletClient = this.evmService.getWalletClient();

    // Sign a deterministic message to recover public key
    const message = `Aztec account for ${address}`;
    const signature = await walletClient.signMessage({
      account: address,
      message,
    });

    // Recover uncompressed public key (65 bytes: 0x04 + x[32] + y[32])
    const publicKey = await recoverPublicKey({
      hash: hashMessage(message),
      signature,
    });

    // Extract x and y coordinates
    const pubKeyBytes = Buffer.from(publicKey.slice(2), 'hex');
    return {
      x: pubKeyBytes.subarray(1, 33),   // Skip 0x04 prefix
      y: pubKeyBytes.subarray(33, 65),
    };
  }
}
```

### Key Points for Account Contracts

1. **Never store private keys** - Only store public key coordinates
2. **Use external wallets** - MetaMask, Rabby, etc. handle signing
3. **Match signature format** - Ethereum uses `personal_sign` with keccak256
4. **Skip checks for performance** - Use `#[noinitcheck]` and `#[nophasecheck]`
5. **Validate cryptographically** - All signature verification is constrained

---

Next: [Proof Verification](./08-proof-verification.md)
