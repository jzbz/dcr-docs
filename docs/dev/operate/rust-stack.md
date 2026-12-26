---
description: "Build, configure and operate the pure-Rust Decred infrastructure stack: dcroxide, dcr-purse, dcrdata-rs and dcrtime-rs."
---

# Run the Rust stack: dcroxide, dcr-purse, dcrdata-rs and dcrtime-rs

Four community-maintained Rust projects reimplement Decred's core Go daemons from scratch with `redb` embedded storage and pure-Rust cryptography (Edition 2024, Rust `1.100.0` pinned in each repository):

| Daemon | Replaces | Storage | Default ports (mainnet) | Live / installer |
|---|---|---|---|---|
| [`dcroxide`](https://github.com/jzbz/dcroxide) | `dcrd` | `redb` 5.0 + `blocks_ffldb` | P2P `9108`, RPC/WS `9109` | Beta; community Linux systemd installer at `https://node.dcr.pw/dcroxide.sh` (inspect before running) |
| [`dcr-purse`](https://github.com/jzbz/dcr-purse) | `dcrwallet` | `redb` 5.0 (`wallet.redb`) | JSON-RPC `9110`, gRPC `9111` | Drop-in for `dcrctl` and Decrediton (`--custombinpath`) |
| [`dcrdata-rs`](https://github.com/jzbz/dcrdata-rs) | `dcrdata` | `redb` 5.0 + LZ4 block segments | HTTP/WS `127.0.0.1:8888` | Live mainnet instance at [data.dcr.pw](https://data.dcr.pw/) |
| [`dcrtime-rs`](https://github.com/jzbz/dcrtime-rs) | `dcrtime` | `redb` 5.0 (`dcrtime.redb`) | HTTPS `49152` (testnet `59152`) | Drop-in REST API v1/v2 for `dcrtime` clients and Politeia |

!!! info "Applies to"
    Untagged `master` (crate version `0.1.0`) of `jzbz/dcroxide`, `jzbz/dcr-purse`, `jzbz/dcrdata-rs` and `jzbz/dcrtime-rs`. Checked December 2026.

!!! warning "Beta / pre-release and unaudited"
    None of these four repositories have formal tagged releases or independent third-party security audits yet. `dcroxide` is in **beta** (running on mainnet and verified across Decred's consensus, staking, mixing, mining and RPC workflows), while `dcr-purse` remains pre-release and explicitly warns against holding mainnet funds. Release builds of `dcroxide` and `dcr-purse` set `panic = "abort"`, so always run persistent instances under a supervisor such as systemd (`Restart=on-failure`).

## dcroxide

`dcroxide` is a 36-crate pure-Rust full-node daemon (**beta**) targeting parity with `dcrd` 2.2.0-pre (pinned to master `fb1f4b70`: P2P wire protocol 12 including `addrv2` Tor v3 and StakeShuffle mixpool relay; JSON-RPC 8.3.0 with all 77 handlers and WebSocket notifications; Decrediton pipe IPC; 3,570 tests across 505 suites and 30 `cargo-fuzz` targets). It ships four binaries (`dcroxide`, `addblock`, `promptsecret` and `gencerts`), a Nix flake (`flake.nix`), and Arch AUR / Homebrew packaging templates (`packaging/`).

### Build and run

```bash
git clone https://github.com/jzbz/dcroxide.git
cd dcroxide
cargo build --locked --profile dist -p dcroxide-node
./target/dist/dcroxide --testnet --appdata=~/.dcroxide-test --norpc
```

- **Ports and home directory:** uses the exact same default ports as `dcrd` (`9108`/`9109` mainnet, `19108`/`19109` testnet3, `18555`/`19556` simnet, `18655`/`18656` regnet), with its own home directory (`~/.dcroxide` on Linux/BSD, `~/Library/Application Support/Dcroxide` on macOS, `%LOCALAPPDATA%\Dcroxide` on Windows) and `dcroxide.conf`. It reads `DCROXIDE_*` environment variables (`DCROXIDE_APPDATA`, `DCROXIDE_ALT_DNSNAMES`, `DCROXIDE_DB_CACHE` default 1024 MiB, `DCROXIDE_DB_OVERLAY` default 300 MiB, `DCROXIDE_BLOCK_WINDOW`, `DCROXIDE_PREVERIFY`) and ignores `DCRD_*`.
- **Database incompatibility:** never point `dcroxide` at a Go `dcrd` data directory; it refuses existing LevelDB `blocks_ffldb/metadata/` directories at startup and uses `metadata.redb` (chain DB version 15) alongside flat block files.
- **Operational differences from `dcrd`:** accepts the same `go-flags` CLI/INI options (86 cross-platform options plus Windows service flags; `--tlscurve` and `gencerts` default to `P-521`, with `P-256` and `P-384` supported), refuses RSA and P-224 `rpc.key` files (pure-Rust `dcroxide-tlscrypto` signs with ECDSA P-256/P-384/P-521, Ed25519 and TLS 1.3 ML-DSA), runs no Go `pprof` server (`startprofiler` returns an unsupported error), and currently serializes WebSocket RPC calls per connection rather than running up to `rpcmaxconcurrentreqs` concurrently. In full-sync benchmarks against `dcrd` 2.1.7, `dcroxide` synced ~11.9x faster (~4.2 minutes vs ~50 minutes to 1.12M blocks over a LAN link) with a slightly larger peak memory and disk footprint (~2.5 GiB peak RAM, ~28 GiB on disk at ~1.12M blocks).
- **Tor and Arti installer:** `dcroxide` supports external SOCKS5 proxies (`--proxy`, `--onion`, `--torisolation`) just like `dcrd`. For Linux systemd deployments, `https://node.dcr.pw/dcroxide.sh` is an unsigned community script that compiles `dcroxide` and the Rust `arti` Tor daemon (2.9.0) from source for dual clearnet + Tor v3 `.onion` P2P — download and inspect the script before running it as `root`, or build from source yourself. Note that the installer sets `banduration=1s` and `maxsameip=32` because inbound Arti onion peers arrive from `127.0.0.1`, which also weakens ban duration and per-IP Sybil/DoS limits globally for clearnet peers (though `dcroxide`, like `dcrd`, already exempts loopback from per-host connection permits). For audited Go `dcrd` releases, use [node.dcr.pw](https://node.dcr.pw/).

## dcr-purse

`dcr-purse` is a 37-crate pure-Rust wallet daemon (`unsafe_code = "forbid"`, builds with zero C/C++ compiler) targeting parity with `dcrwallet` 2.2.0-pre: JSON-RPC 11.0.0, gRPC 10.0.0 (all 11 `walletrpc` services, 88 RPCs over mandatory mTLS), Decrediton pipe IPC, consensus RPC sync (`dcrd` or `dcroxide`), SPV sync (`--spv`, protocol 11), VSP and solo staking/voting, automated ticket buying, and StakeShuffle mixing with an in-process pure-Rust solver (`purse-mixsolver`, removing the external `csppsolver`/FLINT dependency). It ships `dcr-purse` plus offline utilities `purse-backup`, `treasurykey` and `repaircfilters`.

### Build, run and back up

```bash
git clone https://github.com/jzbz/dcr-purse.git
cd dcr-purse
PURSE_RELEASE_BUILD=1 cargo build --locked --profile dist -p dcr-purse -p purse-tools
./target/dist/dcr-purse --testnet --create
mkdir -p ~/.dcr-purse
(umask 077 && cat <<'EOF' > ~/.dcr-purse/dcr-purse.conf
[Application Options]
testnet=1
spv=1
username=<RPC_USER>
password=<RPC_PASS>
EOF
)
./target/dist/dcr-purse --promptpass
```

`<RPC_USER>` and `<RPC_PASS>` are the credentials you choose for JSON-RPC (`dcrctl --testnet --wallet`). Keeping them in `dcr-purse.conf` (`chmod 600`) avoids exposing RPC passwords in process arguments and shell history.

- **Ports and home directory:** uses the same default ports as `dcrwallet` (`9110`/`9111` mainnet, `19110`/`19111` testnet3, `19557`/`19558` simnet), with home directory `~/.dcr-purse` (`~/Library/Application Support/Dcr-purse` on macOS, `%LOCALAPPDATA%\Dcr-purse` on Windows), `dcr-purse.conf` and `<network>/wallet.redb`. On localhost, when `--cafile` is unset, it checks `dcrd`'s `rpc.cert` and then `dcroxide`'s `rpc.cert`.
- **Migration from Go `dcrwallet`:** `dcr-purse` never opens or imports Go `wallet.db`. Migrate in either direction by restoring the 33-word PGP seed (or `xpub` for watching-only wallets) and re-applying non-seed settings (account names, per-account passphrases, imported keys/scripts, VSP links via `--vsp.sync` and vote policies).
- **Live backups:** never raw-copy a running `wallet.redb` file. While running, call the added JSON-RPC method `dcrctl --wallet backupwallet <NAME>.redb` (writes inside `<appdata>/<network>/backups/`), then verify or restore offline with `purse-backup verify` and `purse-backup restore`.
- **Decrediton backend:** symlink or copy `dcr-purse` as `dcrwallet` (`dcrwallet.exe` on Windows) into a directory passed to `decrediton --custombinpath=<DIR>`. On unmodified Decrediton 2.1.7, wallet cards show "Setup incomplete" because Decrediton checks for `wallet.db` on disk, but clicking opens `wallet.redb` normally over gRPC.
- **Compact filters below birthday:** `dcr-purse` stores all headers but persists v2 compact filters only at and above the wallet birthday height; SPV rescans below the birthday fetch filters on demand without storing them.

## dcrdata-rs

`dcrdata-rs` builds a single pure-Rust `dcrdata` binary (5 crates, `unsafe_code = "forbid"`) that combines a Decred block explorer, staking/treasury/governance tracker, Web-SPV and StakeShuffle `/ws/p2p` WebSocket relay, and a global IPv4/IPv6 + Tor v3 `.onion` P2P network mapper (live on mainnet at [data.dcr.pw](https://data.dcr.pw/)). It syncs directly over Decred P2P with **no `dcrd`, no PostgreSQL and no Node.js**.

### Build and run

```bash
git clone https://github.com/jzbz/dcrdata-rs.git
cd dcrdata-rs
cargo build --release --locked
./target/release/dcrdata --data-dir ./dcrdata-state serve
```

- **Storage and footprint:** stores `chain.redb`, append-only 128 MiB LZ4-compressed block segments (`blocks/blkNNNNN.dat`), flat 180-byte wire headers (`spv_headers.dat`), `crawler.redb` and embedded Arti Tor cache (`arti/`) inside `--data-dir` (default `./data`). Full mainnet footprint is roughly 25–35 GB (compared with 140–180+ GB for Go `dcrd` + `dcrdata` + PostgreSQL).
- **Subcommands and ports:** `serve` (default HTTP/WS bind `127.0.0.1:8888`, configured via CLI flags or `DCRDATA_*` env vars — no config file), `sync` (headless sync), `crawl` (P2P network map crawl), `status` and `rollback --to-height <HEIGHT>` (within the 200-block undo log). Because `redb` holds an exclusive lock, stop `serve` before running `status` or `rollback`.
- **File descriptor limit:** raise `LimitNOFILE=65535` (`ulimit -n 65535`) on Linux when running concurrent sync, Arti Tor and 256-way crawling.
- **API differences vs Go `dcrdata`:** serves its native `/api/v1/*` API, `/ws` live feed, `/ws/p2p` allowlisted SPV/StakeShuffle P2P relay, and focused Go `/api/*` and `/insight/api/*` compatibility routes; it does **not** implement Go `dcrdata`'s `/ps` hub or `/api/tx/{txid}/out`. See [dcrdata API](../api/dcrdata-api.md#dcrdata-rs-pure-rust-alternative). Note also that `dcrdata-rs` verifies PoW, checkpoints, Merkle roots and broadcast input scripts, but is an explorer rather than a full historical consensus-validating node.

## dcrtime-rs

`dcrtime-rs` is a 7-crate, 100% pure-Rust rewrite of `decred/dcrtime` (`unsafe_code = "forbid"`, zero C/assembly dependencies) shipping three binaries: `dcrtimed` (HTTPS Store/Proxy daemon plus offline admin subcommands), `dcrtime` (client CLI) and `dcrtime_checker` (independent proof and on-chain anchor verifier).

### Build and run

Store mode can anchor hourly Merkle roots (`:00:10 UTC`, 0-value `OP_RETURN <32-byte root>`) using either an external `dcrwallet`/`dcr-purse` gRPC wallet (mTLS) or an **embedded `dcr-purse` SPV wallet** that needs no `dcrd` at all:

```bash
git clone https://github.com/jzbz/dcrtime-rs.git
cd dcrtime-rs
cargo build --release --locked

# One-time embedded wallet creation (testnet; initwallet currently takes --walletpass on the CLI,
# so run on a single-user host and avoid saving the command to shell history)
./target/release/dcrtimed initwallet --testnet --walletpass '<WALLET_PASS>'

# Store credentials in a 0600 config file before starting the daemon
mkdir -p ~/.dcrtimed
(umask 077 && cat <<'EOF' > ~/.dcrtimed/dcrtimed.conf
testnet=1
embeddedwallet=1
enablecollections=1
walletpass=<WALLET_PASS>
apitoken=<API_TOKEN>
EOF
)
./target/release/dcrtimed
```

`<WALLET_PASS>` encrypts the embedded wallet (`wallet.redb`) and `<API_TOKEN>` protects `/v1/balance` and `/v2/balance`. Reading both from `dcrtimed.conf` (`chmod 600`) keeps secrets out of the daemon's process arguments; note that `docs/sample-dcrtimed.conf` currently shows `;walletpassphrase=`, whereas `dcrtimed` expects `walletpass=` (matching `--walletpass`).

- **Ports and directories:** listens over HTTPS (auto-generated self-signed P-521 `https.cert` / `https.key`) on port `49152` (mainnet) or `59152` (testnet3 and simnet), with appdata in `~/.dcrtimed` (`dcrtimed.conf`, `data/<network>/dcrtime.redb`, `wallet/<network>/wallet.redb`, `logs/<network>/dcrtimed.log`). Front a private Store with a public Proxy via `--storehost` and `--storecert`.
- **API and migration:** wire-compatible with Go `dcrtime` REST API v1 and v2 (making it a drop-in backend for `politeiad` and `dcrtime` clients), fixes 10 upstream bugs (including proxy `/v2/last-digests` routing and hardened Merkle branch checks), and imports Go `dcrtime_dumpdb` NDJSON dumps directly via `dcrtimed dumpdb --restore`.
- **Verifier caveat:** online `dcrtime_checker` and `dcrtimed fsck` query `GET /api/tx/{txid}/out` (defaulting to `explorer.dcrdata.org` / `testnet.dcrdata.org`), which requires a Go `dcrdata` instance rather than `dcrdata-rs` (or pass `-offline` / `--offline`). Stop `dcrtimed` before running offline admin subcommands (`dumpdb`, `fsck`, `unflush`, `timestamp`).

## Next steps

- [Run dcrd in production](production-node.md): production checklist for the reference Go node.
- [Decred Pulse (Umbrel and Docker)](../../user/run/decred-pulse.md): turnkey Docker/Umbrel deployment of the official Go stack.
- [Rust and TypeScript libraries](../libraries/rust-and-typescript.md): `dcr-rs` and `dcr-ts` for application and signer development.
- [Ports, paths and prefixes](../reference/index.md): default ports and data directories across Go and Rust programs.

*[ACID]: atomicity, consistency, isolation, durability
*[CLI]: command-line interface
*[IPC]: inter-process communication
*[JSON-RPC]: JavaScript Object Notation remote procedure call
*[LZ4]: lossless fast compression algorithm
*[mTLS]: mutual Transport Layer Security
*[NDJSON]: newline-delimited JSON
*[P2P]: peer-to-peer
*[PGP]: Pretty Good Privacy
*[PoW]: proof of work
*[RAM]: random-access memory
*[REST]: representational state transfer
*[RPC]: remote procedure call
*[SPV]: simplified payment verification
*[TLS]: Transport Layer Security
*[VSP]: voting service provider
*[WS]: WebSocket
