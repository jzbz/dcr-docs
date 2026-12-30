---
description: "Build on Decred in Rust with dcr-rs or in TypeScript and JavaScript with dcr-ts: primitives, HD derivation, transaction signing, airgap CBOR and caveats."
---

# Rust and TypeScript libraries

For applications outside Go, two community libraries implement Decred's consensus-critical encodings, addresses, hierarchical deterministic (HD) key derivation and transaction signing, tested byte-for-byte against `dcrd`:

- **[`dcr-rs`](https://github.com/jzbz/dcr-rs)** (`0.7.0` on [crates.io](https://crates.io/crates/dcr-rs)) — `#![no_std]` + `alloc` Rust crate (`#![forbid(unsafe_code)]`, Rust 1.85+, ISC license).
- **[`dcr-ts`](https://github.com/jzbz/dcr-ts)** (`0.6.1` on [npm](https://www.npmjs.com/package/dcr-ts)) — dual ESM and CommonJS TypeScript library for Node.js 20.19+ and ES2022 browsers (ISC license).

!!! info "Applies to"
    `dcr-rs` 0.7.0 and `dcr-ts` 0.6.1. Checked December 2026.

!!! warning "Not independently audited"
    Both libraries are pre-1.0 community packages and have not undergone an independent security audit. Their byte formats are pinned against `dcrd` test vectors, which checks wire compatibility but does not rule out logic, validation or side-channel bugs. Review each repository's `SECURITY.md` before signing mainnet transactions.

## Feature comparison

| Capability | `dcr-rs` 0.7.0 (Rust) | `dcr-ts` 0.6.1 (TypeScript / JS) |
|---|---|---|
| Environment | Rust 1.85+, `#![no_std]` + `alloc` (embedded/firmware ready) | Node.js `>=20.19.0`, ES2022 browsers, zero Node-only imports |
| BLAKE-256 (14-round), `HASH160`, Base58Check | Yes | Yes |
| Networks (`mainnet`, `testnet3`, `simnet`, `regnet`) | Yes | Yes |
| Addresses and output scripts (v0) | P2PKH (secp256k1), P2SH, stake-tagged scripts (`OP_SSTX`, `OP_SSGEN`, `OP_SSRTX`, `OP_SSTXCHANGE`), `SStx` commitments and `OP_RETURN` | All 7 v0 address types (ECDSA, Ed25519, Schnorr, P2SH, P2PK) plus `OP_RETURN` |
| WIF private keys (single BLAKE-256 checksum) | No | Yes (`Ecdsa`, `Ed25519`, `SchnorrSecp256k1`) |
| HD keys (`dprv`/`dpub`, `dcrd` leading-zero quirk + strict BIP-32) | Yes | Yes |
| Mnemonic seeds | BIP-39 (`mnemonic` feature); no 33-word PGP seeds | BIP-39 (`@scure/bip39`); no 33-word PGP seeds |
| Transaction wire serialization and parsing | Prefix, witness, full; `tx_hash()` | Prefix, witness, full; `txid()`, `witnessTxid()`, `fullTxid()` |
| Signature hashes | `SigHashAll` only | All types (`All`, `None`, `Single`, `AnyOneCanPay`) |
| Signing (RFC 6979 low-S ECDSA P2PKH) | Yes (`libsecp256k1` via `secp256k1` 0.29), plus compact recoverable Decred message signing | Yes (`@noble/curves` 2.4.0), plus batched signing and 64-byte compact signature assembly |
| Air-gapped CBOR v3 sign requests (KeyOS / Keystone) | Yes (`airgap` feature, `minicbor` 0.24): regular spends, `SStx` ticket purchases, mature stake-tree spends and message signing | No |
| Script VM, VSP/mixing protocols, RPC or coin selection | No (`SStx` and mature stake-tree signing only) | No |

## dcr-rs (Rust)

Add `dcr-rs` from crates.io (or pin a signed Git tag; do not mix crates.io and Git sources in one dependency graph):

```toml title="Cargo.toml"
[dependencies]
dcr-rs = "=0.7.0"
```

Default features are `["std", "mnemonic", "airgap", "digest-011"]`. For bare-metal or embedded targets, disable defaults (`default-features = false`, requiring `alloc`), enable one digest backend (`digest-011` by default for zeroize-on-drop HMAC/SHA-512 state, or legacy `digest-010` for workspaces pinned to older digest crates), and add `[profile.release] overflow-checks = true` in your top-level `Cargo.toml`.

### Modules

| Module | Contents |
|---|---|
| `blake256`, `hashing` | `Blake256`, `sum256`, `sum256d`, `hash160`, `check_encode`, `check_decode` (128-character limit) |
| `network`, `address` | `Network` (all 4 networks), `Address` (`decode`, `decode_for`, `from_pubkey`, `from_script`, `pk_script`), `p2pkh_script`, `p2sh_script`, stake-tagged and `SStx` commitment script helpers |
| `hd` | `ExtPrivKey` (`master_from_seed`, `from_phrase`, `from_entropy`, `account_key`, `address_key`, `derive_child`, `derive_child_bip32_std`, `neuter`), `ExtPubKey`, `PrivBranchDeriver`, `PubBranchDeriver`, `EphemeralSecret` |
| `tx`, `sighash`, `sign`, `message`, `amount` | `MsgTx`, `TxIn`, `TxOut`, `OutPoint`, `prefix_hash_all`, `signature_hash_all_cached`, `sign_p2pkh_input`, `sign_message`, `verify_message`, `format_amount` |
| `airgap` (optional) | CBOR `FORMAT_VERSION = 3` (`SignRequest`, `InputMeta`, `OutputMeta`, `ReviewSummary`, `TicketPurchaseSummary`, `MessageSignRequest`, `encode_sign_request`, `decode_sign_request`, `sign_request`, `sign_message_request`); verifies every input against `blake256(prev_tx_prefix)`, supports regular spends, `SStx` ticket purchases (with `reward_is_own` verification), mature stake-tree P2PKH spends and optional wire `network` binding, and rejects v1/v2 packages, invalid scripts and excessive fees |

### Example: Decode an address, derive a key and sign

```rust
use dcr_rs::secp256k1::Secp256k1;
use dcr_rs::sign::sign_p2pkh_input;
use dcr_rs::tx::{MAX_TX_IN_SEQUENCE, NULL_BLOCK_HEIGHT, NULL_BLOCK_INDEX};
use dcr_rs::{
    Address, Error, ExtPrivKey, MsgTx, Network, OutPoint, TxIn, TxOut, BRANCH_EXTERNAL,
};

fn build_and_sign() -> Result<(String, Vec<u8>), Error> {
    let secp = Secp256k1::new();

    // Decode and verify the recipient belongs to mainnet.
    let dest = Address::decode_for("DsUZxxoHJSty8DCfwfartwTYbuhmVct7tJu", Network::Mainnet)?;

    // Derive m/44'/42'/0'/0/0 using dcrd's HD derivation variant.
    let seed = [0x01u8; 32]; // 16-64 bytes; use ExtPrivKey::from_phrase for BIP-39
    let master = ExtPrivKey::master_from_seed(&seed, Network::Mainnet)?;
    let account = master.account_key(&secp, 0)?;
    let key = account.address_key(&secp, BRANCH_EXTERNAL, 0)?;
    let my_addr = key.p2pkh_address(&secp);
    let prevout_script =
        Address::from_pubkey(&key.compressed_pubkey(&secp), Network::Mainnet).pk_script();

    let mut tx = MsgTx {
        version: 1,
        tx_in: vec![TxIn {
            previous_outpoint: OutPoint {
                hash: [0x11u8; 32], // internal byte order
                index: 0,
                tree: 0,
            },
            sequence: MAX_TX_IN_SEQUENCE,
            value_in: 200_000_000,
            block_height: NULL_BLOCK_HEIGHT,
            block_index: NULL_BLOCK_INDEX,
            signature_script: Vec::new(),
        }],
        tx_out: vec![TxOut {
            value: 199_990_000,
            version: 0,
            pk_script: dest.pk_script(),
        }],
        lock_time: 0,
        expiry: 0,
    };

    tx.tx_in[0].signature_script =
        sign_p2pkh_input(&secp, &tx, 0, &prevout_script, &key.secret)?;
    Ok((my_addr, tx.serialize_full()))
}
```

### Caveats for dcr-rs

- **Derive hardened children from the seed, not a parsed `dprv`.** Matching `dcrd`'s `hdkeychain.Child`, leading zero bytes stripped from a derived private key (~1 in 256) are restored when serialized to `dprv` and parsed back with `from_base58`, which changes hardened descendants.
- **Check `.network` on parsed extended keys.** `ExtPrivKey::from_base58` and `ExtPubKey::from_base58` detect the network from the 4-byte prefix rather than taking an expected `Network`. Prefer `Address::decode_for` over `Address::decode` when the network is known.
- **Memory hygiene:** `ExtPrivKey`, `EphemeralSecret`, `Blake256`, HMAC/SHA-512 state (under default `digest-011`; not under legacy `digest-010`) and decode buffers zeroize on drop, but callers must still wipe any `String` returned by `to_base58()`, and `secp256k1::SecretKey` is `Copy`.

## dcr-ts (TypeScript and JavaScript)

Install from npm:

```bash
npm install --save-exact dcr-ts@0.6.1
```

`dcr-ts` pins `@noble/curves`, `@noble/hashes` and `@scure/bip39` (all `2.4.0`), ships ESM and CommonJS entry points with TypeScript definitions and exports `DcrError` (with stable `.code` strings and cross-realm `isDcrError` / `hasErrorCode`).

### Example: Decode, derive and sign in TypeScript

```ts
import {
  ExtendedKey,
  Transaction,
  addressToScript,
  decodeAddress,
  mainnet,
  mnemonicToMasterKey,
  outPointFromTxid,
  signP2PKHInput,
} from "dcr-ts";

// Decode and check the recipient address against mainnet.
const dest = decodeAddress("DsUZxxoHJSty8DCfwfartwTYbuhmVct7tJu", mainnet);
const destScript = addressToScript(dest.address, mainnet);

// PUBLIC TEST VECTOR — never send real funds to addresses derived from this mnemonic.
// Derive m/44'/42'/0'/0/0 using dcrd's HD derivation variant.
const master = mnemonicToMasterKey(
  "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
  mainnet,
);
const account = master.derivePath("m/44'/42'/0'");
const receive0 = account.derive(0).derive(0);
const watchOnlyXpub = account.neuter().toString(); // "dpub..."

// Build and sign a P2PKH transaction (SigHashAll, RFC 6979 low-S).
const prevScript = addressToScript(receive0.address(), mainnet);
const tx = new Transaction();
tx.addInput(outPointFromTxid("11".repeat(32), 0), { valueIn: 200_000_000n });
tx.addOutput(199_990_000n, destScript);

signP2PKHInput(tx, 0, prevScript, receive0.privateKeyBytes());
const rawTx: Uint8Array = tx.serialize();
const txid: string = tx.txid();
```

For multi-party computation (MPC), hardware security modules (HSMs) or hardware signers that produce raw 64-byte `r || s` signatures, use `compactSignatureToDer` and `signatureScriptFromCompact`.

### Caveats for dcr-ts

- **Check `output.version === 0` before trusting byte-only script helpers.** In Decred consensus, any output with `scriptVersion !== 0` skips script execution (acting as anyone-can-spend) whenever engine-construction checks pass; unparseable scripts remain unspendable. `addressFromPkScript(pkScript, network, scriptVersion)` enforces version 0, whereas `classifyScript`, `extractHash160` and `isPayToPubKeyHash` take only script bytes.
- **Cap untrusted inputs before calling unbounded decoders.** `decodeAddress`, `decodeWif` and `ExtendedKey.fromString` enforce length limits, but raw `base58Decode`, `checkDecode` (quadratic) and `Transaction.fromBytes` do not; bound untrusted input lengths first (use `maxBase58Length(n)` for Base58).
- **JavaScript memory cannot erase secrets.** Returned private key `Uint8Array`s and WIF / `dprv` strings remain in heap memory until garbage collection; treat process memory as sensitive.
- **Same `dcrd` HD quirk:** `derive` and `derivePath` match `dcrd` by default; `deriveBip32Std` and `derivePathBip32Std` provide strict BIP-32 when specifically required.

## Full-node and wallet Rust crates

If you need full consensus validation, P2P wire framing, script execution, compact filters, staking or StakeShuffle mixing in Rust, the [`dcroxide`](https://github.com/jzbz/dcroxide) and [`dcr-purse`](https://github.com/jzbz/dcr-purse) workspaces decompose those subsystems into focused crates (36 crates in `dcroxide`, 37 in `dcr-purse`, Rust 1.100.0 / Edition 2024, pinned by Git revision rather than published on crates.io). See [Run the Rust stack](../operate/rust-stack.md).

## Next steps

- [dcrd Go modules](../go/index.md): the reference Go library modules.
- [Add Decred to a wallet](../integrate/wallet-support.md): derivation, SPV sync, fee estimation, staking and mixing checklist.
- [Keys, addresses and seeds](../protocol/keys-and-addresses.md): exact encoding rules and `dcrd` test vectors.
- [Transactions for builders](../protocol/transactions.md): wire layout, fraud proofs, maturity and standardness rules.

*[BIP-32]: Bitcoin Improvement Proposal 32 hierarchical deterministic wallets
*[BIP-39]: Bitcoin Improvement Proposal 39 mnemonic standard
*[CBOR]: Concise Binary Object Representation
*[ECDSA]: Elliptic Curve Digital Signature Algorithm
*[ESM]: ECMAScript Modules
*[HD]: hierarchical deterministic
*[HSMs]: hardware security modules
*[MPC]: multi-party computation
*[P2PK]: pay-to-public-key
*[P2PKH]: pay-to-pubkey-hash
*[P2SH]: pay-to-script-hash
*[PGP]: Pretty Good Privacy
*[RPC]: remote procedure call
*[SLIP-0044]: SatoshiLabs Improvement Proposal 0044 registered coin types
*[SPV]: simplified payment verification
*[VM]: virtual machine
*[WIF]: Wallet Import Format
