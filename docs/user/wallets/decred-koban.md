---
description: "Install and use Decred Koban, a pure-Rust desktop and WebAssembly wallet with SPV, StakeShuffle mixing, VSP staking, Tor and hardware wallet support."
---

# Decred Koban

[Decred Koban](https://github.com/jzbz/dcr-koban) (`dcr-koban`) is a community-built, pure-Rust desktop wallet for Decred powered by the Slint graphical toolkit, [`dcr-purse`](../../dev/operate/rust-stack.md#dcr-purse) and [`dcroxide`](../../dev/operate/rust-stack.md#dcroxide). A companion WebAssembly web wallet (`koban-wasm`) runs in the browser at [koban.dcr.pw/w/](https://koban.dcr.pw/w/), with a landing page and interactive simulator at [koban.dcr.pw](https://koban.dcr.pw/).

!!! info "Applies to"
    Decred Koban 0.1.0 (untagged `master` of [jzbz/dcr-koban](https://github.com/jzbz/dcr-koban) and [jzbz/koban.dcr.pw](https://github.com/jzbz/koban.dcr.pw)). Checked December 2026.

!!! warning "Pre-release community software"
    Decred Koban is an independent community project, not part of the official `github.com/decred` release bundle. Version 0.1.0 has no tagged GitHub release yet, and its underlying `dcr-purse` and `dcroxide` crates have not been externally audited. Test with small amounts or on testnet first.

## What Decred Koban includes

Decred Koban targets Decrediton's core wallet features in a single native binary without Electron, Lightning Network (`dcrlnd`) or DCRDEX / Bison Wallet integration:

- **Sync modes:** zero-config light wallet (SPV, simplified payment verification) using version 2 compact block filters by default, an optional managed [`dcroxide`](../../dev/operate/rust-stack.md#dcroxide) (or `dcrd`) full node, or an external node over JSON-RPC.
- **Built-in Tor:** embedded Rust Tor client (Arti) behind an authenticated loopback SOCKS5 bridge with per-connection circuit isolation and fail-closed clearnet blocking until circuits bootstrap, plus an external SOCKS5 option (default `127.0.0.1:9050`) and **Strict Privacy Mode** (which disables Politeia, `dcrtime` network calls, fiat exchange rates and block explorer links).
- **StakeShuffle privacy:** one-click automatic mixing that creates or adopts `mixed` and `unmixed` accounts, routes receives and change to `unmixed`, spends from `mixed` and excludes mixed outputs from unspent transaction output (UTXO) consolidation.
- **Staking and Auto-VSP:** automatic voting service provider (VSP) selection (filtering out closed VSPs, fees above 5%, uptime below 98% and network share above 20%), manual or custom VSP URLs, one-click ticket buying and **Liquid Reserve** automatic staking (default 500 DCR reserve, limit 1 ticket per block).
- **Governance:** Politeia proposal browsing and ticket-signed voting, plus consensus agenda and treasury spend (TSPEND) voting synced to active VSP-managed tickets.
- **Hardware wallets:** Trezor (over Trezor Bridge on `127.0.0.1:21325` or direct USB HID for `0x534c:0x0001` and `0x1209:0x53c1` devices running firmware with Decred support — official Trezor firmware supports Decred on Model One and Model T, not Safe 3, Safe 5 or Safe 7) and Ledger (Nano S, Nano S Plus, Nano X, Stax and Flex over USB HID with the Decred app) for pairing, on-device address verification, spending (including `OP_RETURN`) and message signing. Hardware-paired and watch-only wallets cannot stake or mix.
- **File timestamping (`dcrtime`):** hashes files locally in 64 KiB chunks (file contents never leave the device), submits SHA-256 digests to `dcrtime` for hourly on-chain anchoring, stores a local `timestamps.json` ledger, exports `.dcrtime.json` proofs and verifies Merkle inclusion online or offline.
- **Payment URIs and `OP_RETURN`:** accepts `decred:<ADDRESS>?amount=<DCR>&op_return=<HEX>` links (forwarding to an already-running instance) and supports zero-value `OP_RETURN` outputs.

## Desktop versus web wallet

| Capability | Desktop (`dcr-koban`) | Web ([koban.dcr.pw/w/](https://koban.dcr.pw/w/)) |
|---|---|---|
| Storage | `wallet.redb` in data folder | `wallet.redb` in browser Origin Private File System (OPFS), IndexedDB fallback |
| Chain sync | Direct SPV peers, managed `dcroxide` full node, or external RPC | Compact-filter Web-SPV over `/ws/p2p` (default relay [data.dcr.pw](https://data.dcr.pw/)) |
| StakeShuffle mixing | Yes (direct P2P or Tor) | Yes (over `/ws/p2p`) |
| Staking (VSP) | Manual and automatic Liquid Reserve staking | Manual ticket purchasing via Web-SPV is not implemented |
| Built-in Tor (Arti) | Yes | No (use Tor Browser or a VPN if needed) |
| Hardware wallets | Trezor and Ledger | No |
| Governance and `dcrtime` | Yes | Yes (proxied through the relay) |

Both versions share the same `wallet.redb` database format (`purse-store`), so a backup from one opens in the other. Neither opens Go `dcrwallet`'s `wallet.db` directly; migrating from Decrediton or `dcrwallet` works by restoring your recovery seed.

!!! warning "Web wallet threat model"
    The browser wallet at `koban.dcr.pw/w/` carries risks that a locally installed desktop binary does not:

    - **Server-delivered code:** every page load executes WebAssembly and JavaScript served by `koban.dcr.pw`, which you cannot PGP-verify before entering a seed. Do not enter seeds protecting significant mainnet funds in the browser.
    - **Relay metadata:** Web-SPV, governance and `dcrtime` traffic route through the default relay (`data.dcr.pw`), which observes your IP address and query metadata unless you use Tor Browser or a VPN.
    - **Browser storage eviction:** OPFS and IndexedDB storage can be wiped when you clear site data or when the browser reclaims disk space; always keep your seed written down offline.

## Install or build

Packaging manifests exist for Linux (Nix flake, Flatpak `pw.dcr.Koban`, Arch AUR `PKGBUILD`), macOS (universal `.app` bundle, Homebrew cask) and Windows (Inno Setup installer, winget). While version 0.1.0 remains untagged, build from source with Rust 1.100.0 or later (Edition 2024):

```bash
git clone https://github.com/jzbz/dcr-koban.git
cd dcr-koban
git log -1 --oneline
cargo run --locked --release -p koban-app
```

Check the checked-out commit hash (and verify a signed release tag once tagged releases are published). To also build the pinned `dcroxide` binary for Managed Full Node mode, run `./packaging/build-dcroxide.sh` (or point `KOBAN_DCROXIDE_BIN` at an existing `dcroxide` or `dcrd` binary).

## Seeds, compatibility and navigation

When you open Decred Koban, the multi-wallet launcher offers **My Wallets**, **Create New**, **Restore Seed**, **Watch-Only**, **Hardware** and **Interactive Demo**:

- **Default seed for new wallets:** 24-word BIP-39 mnemonic (with optional BIP-39 passphrase), deriving SLIP-0044 coin type 42 on mainnet (`m/44'/42'/0'`) and 1 on testnet and simnet. A 24-word BIP-39 seed cannot be restored in Decrediton, `dcrwallet`, Bison Wallet or `dcr-purse`; choose a 33-word Decred PGP seed under **Advanced** if you want portability with official wallets. Also, unlike a Decred wallet's private passphrase, an optional BIP-39 passphrase is part of key derivation — losing it permanently prevents the 24 words from recovering your funds.
- **Decrediton and `dcrwallet` seeds:** classic 33-word Decred PGP-wordlist seeds (and 64-character hex seeds) are supported under **Advanced** when creating a wallet and auto-detected on **Restore Seed** alongside 12-to-24-word BIP-39 phrases. PGP seeds do not accept a BIP-39 passphrase.
- **Backups:** never copy a live `wallet.redb` file by hand while the wallet is running. Use the built-in BLAKE-256-verified backup feature (stored under each wallet's `backups/` folder) in addition to keeping your seed on paper.

Inside an open wallet, the navigation rail holds nine sections (`Ctrl`+`1` through `9`, or `Cmd`+`1` through `9` on macOS): **Overview**, **Transactions** (Activity, Send DCR, Receive DCR), **Privacy**, **Staking**, **Governance** (Politeia Proposals, Consensus Agendas, Treasury Spends), **Accounts**, **Timestamps**, **Tools** and **Settings**. `Ctrl`/`Cmd`+`K` opens the command palette, `H` hides balances and `L` locks or unlocks the wallet.

### Data directories

By default (`KOBAN_DATA_DIR` overrides this):

| OS | Default folder |
|---|---|
| Linux and macOS | `$XDG_DATA_HOME/dcr-koban`, or `~/.local/share/dcr-koban` |
| Windows | `%APPDATA%\dcr-koban` |

Inside that folder live `settings.toml`, `logs/dcr-koban.log`, `arti/` (Tor state), `dcroxide/<network>/` (managed node data) and `wallets/<network>/<wallet>/wallet.redb`.

## Next steps

- [Choose a wallet](index.md): compare Decred Koban with Decrediton, Bison Wallet and the command-line suite.
- [Back up and restore your wallet](back-up-and-restore.md): keep seeds safe and practice recovery.
- [Run the Rust stack](../../dev/operate/rust-stack.md): details on `dcroxide` and `dcr-purse` underneath Decred Koban.
- [Use a hardware wallet](hardware-wallets.md): Trezor and Ledger security practices and limitations.

*[BIP-39]: Bitcoin Improvement Proposal 39 mnemonic standard
*[DCRDEX]: Decred's decentralized exchange protocol and server network
*[HID]: human interface device
*[OPFS]: Origin Private File System
*[P2P]: peer-to-peer
*[PGP]: Pretty Good Privacy
*[RPC]: remote procedure call
*[SLIP-0044]: SatoshiLabs Improvement Proposal 0044 registered coin types
*[SPV]: simplified payment verification
*[TSPEND]: treasury spend
*[URI]: Uniform Resource Identifier
*[UTXO]: unspent transaction output
*[VPN]: virtual private network
*[VSP]: voting service provider
