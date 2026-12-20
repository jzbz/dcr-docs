---
description: "Run Decred Pulse on Umbrel, Docker Compose, ZimaOS or TrueNAS SCALE for a self-hosted Decred node, watch-only or full wallet, explorer and dashboard."
---

# Decred Pulse (Umbrel and Docker)

[Decred Pulse](https://github.com/karamble/dcrpulse) (`dcrpulse`) is a community-maintained, self-hosted web dashboard and Docker stack for running Decred infrastructure on home servers such as Umbrel, ZimaOS, TrueNAS SCALE or any Docker host.

!!! info "Applies to"
    Umbrel App Store `dcrpulse` 1.0.3-patch.1 ([getumbrel/umbrel-apps](https://github.com/getumbrel/umbrel-apps/tree/master/dcrpulse)) and upstream [karamble/dcrpulse](https://github.com/karamble/dcrpulse) v2.0.0. Checked December 2026.

!!! danger "Check the dcrd version in the Umbrel App Store before relying on mainnet consensus"
    As of December 2026, the live Umbrel App Store package (`dcrpulse` 1.0.3-patch.1) still pins `dcrd` and `dcrwallet` 2.1.3. Because Decred 2.1.6 fixed a mandatory consensus vulnerability ([Upgrading and mandatory releases](upgrades.md)), do not rely on the 1.0.3-patch.1 Umbrel package for mainnet consensus until the store updates to v2.0.0 (which builds `dcrd` and `dcrwallet` 2.1.7). Use upstream `karamble/dcrpulse` v2.0.0 via Docker Compose, ZimaOS or TrueNAS until the Umbrel App Store release catches up.

## What Decred Pulse runs

Decred Pulse has two release generations:

| Deployment | Daemons included | `dcrd` / `dcrwallet` version | Default web port |
|---|---|---|---|
| Umbrel App Store (`1.0.3-patch.1`, live) | `dcrd` (`--txindex`), `dcrwallet` (`--gaplimit=400`, watch-only `xpub` import), database-free explorer dashboard | 2.1.3 (**outdated; below 2.1.6**) | `8735` (via Umbrel `app_proxy`) |
| Upstream `karamble/dcrpulse` `v2.0.0` (Docker Compose, ZimaOS, TrueNAS, staged Umbrel) | `dcrd` (`--txindex`), `dcrwallet` (`--gaplimit=20`), `dcrlnd` (v0.8.1), `dcrdex` / `bisonw` (v1.0.6), `brclientd` (Bison Relay), `tor`, dashboard | 2.1.7 | `8080` (Docker Compose, `127.0.0.1`), `8735` (Umbrel / ZimaOS), `30735` (TrueNAS) |

In v2.0.0, every daemon beyond `dcrd` is optional and stays idle until you configure it. You can also pause `dcrd` in light-wallet (SPV, simplified payment verification) mode without deleting the chain data on disk.

### Main features

- **Node monitor and database-free explorer:** tracks sync progress, peers, mempool, treasury spends (TSPENDs), blocks, transactions and addresses directly from `dcrd`'s remote procedure call (RPC) server with no PostgreSQL database.
- **Wallet management:** in v1, watch-only tracking via extended public key (`xpub`) import; in v2.0.0, full seed wallets as well as watch-only accounts, StakeShuffle mixing, VSP staking, automatic ticket buying, consensus/treasury/Politeia governance voting, offline signing, shared multisig over Bison Relay and `dcrtime` timestamping.
- **Integrated apps (v2.0.0):** embedded Lightning (`dcrlnd`), DCRDEX (`bisonw`), Bison Relay (`brclientd`), optional Tor routing for all daemons (including optional inbound `.onion` for `dcrd` and `dcrlnd`), 12 Umbrel home-screen widgets (staged in `dcrpulse-umbrel/`) and an opt-in Model Context Protocol (MCP) server for AI agents (disabled by default; requires setting the dashboard password first).

## Requirements

- **Disk:** at least 30 GB for a mainnet full node with `--txindex` (50 GB or more recommended for growth and optional services).
- **Memory:** 4 GB RAM or more recommended for the full v2.0.0 stack.
- **Initial sync:** typically 4 to 8 hours on mainnet before the explorer and wallet finish catching up.

## Run on Umbrel

1. Open the Umbrel App Store and search for **Decred Pulse** (`dcrpulse`).
2. Before installing or upgrading, check the app's version and release notes in the store to confirm it has moved past `1.0.3-patch.1` to v2.0.0 (which bundles `dcrd` 2.1.7).
3. Install the app. Umbrel exposes the dashboard on port `8735` behind its app proxy and stores persistent data under the app's `data` root.

!!! tip "Standalone Bison Wallet on Umbrel"
    The Umbrel App Store also lists **Bison Wallet** (`dcrdex`, port `5758`, version `1.0.5-patch.1` in December 2026) if you want only DCRDEX trading without running `dcrd`. Decred Pulse v2.0.0 bundles Bison Wallet 1.0.6 directly inside its stack.

## Run v2.0.0 with Docker Compose

Until the Umbrel App Store publishes v2.0.0, you can run the current release (with `dcrd` and `dcrwallet` 2.1.7) on any Linux host with Docker and Docker Compose:

```bash
git clone https://github.com/karamble/dcrpulse.git
cd dcrpulse
cp env.example .env
```

Edit `.env` to set strong random values for `DCRD_RPC_PASS`, `DCRWALLET_RPC_PASS` and `DCRDEX_RPC_PASS`, then pull and start the stack:

```bash
docker compose pull
docker compose up -d
docker compose logs -f dcrd
```

The dashboard binds to `http://127.0.0.1:8080` by default (with `dcrd` peer-to-peer on port `9108` and RPC ports `9109`, `9110` and `9111` bound to `127.0.0.1`). Use the bundled Makefile helpers to inspect it:

```bash
make sync-status
make dcrctl CMD="getblockcount"
```

!!! warning "Do not expose the dashboard unencrypted without a password"
    The dashboard speaks plain HTTP and binds to `127.0.0.1` by default. If you change `DASHBOARD_HOST_BIND` to expose it on a local network or behind a reverse proxy, set a dashboard app password first and terminate Transport Layer Security (TLS) at the proxy.

### ZimaOS and TrueNAS SCALE

Upstream `karamble/dcrpulse` v2.0.0 also ships a ZimaOS (`x-casaos`) manifest under `dcrpulse-zimaos/` (port `8735`, `amd64` and `arm64`) and a TrueNAS SCALE community-train app definition under `dcrpulse-truenas/` (default web port `30735`, not yet merged into `truenas/apps`).

## Next steps

- [Run a full node](full-node.md): run standalone `dcrd` directly on Linux, macOS or Windows.
- [Upgrading and mandatory releases](upgrades.md): why nodes must stay at 2.1.6 or later.
- [Run the Rust stack](../../dev/operate/rust-stack.md): alternative pure-Rust node, wallet, explorer and timestamping daemons.
- [Use the block explorer](../wallets/block-explorer.md): inspect blocks and transactions on public explorers or your own node.

*[DCRDEX]: Decred's decentralized exchange protocol and server network
*[MCP]: Model Context Protocol
*[RAM]: random-access memory
*[RPC]: remote procedure call
*[SPV]: simplified payment verification
*[TLS]: Transport Layer Security
*[TSPEND]: treasury spend
*[VSP]: voting service provider
