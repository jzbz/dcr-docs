---
description: "Set up and maintain BTCPay Server with the Decred plugin: Docker setup, plugin install, store settings, backups, upgrades and troubleshooting."
---

# Run BTCPay Server with Decred

This guide is for merchants and system administrators adding Decred (DCR) checkout to a self-hosted [BTCPay Server](https://btcpayserver.org/) instance using the [BTCPay Server Decred plugin](https://github.com/jzbz/btcpayserver-decred-plugin) ([BTCPay Plugin Builder listing](https://plugin-builder.btcpayserver.org/public/plugins/decred)). It covers initial wallet creation, hardened Docker deployment, plugin installation, multi-store configuration, confirmation policy, backups, upgrades and troubleshooting.

!!! info "Applies to"
    `BTCPayServer.Plugins.Decred` 1.2.0 or later ([jzbz/btcpayserver-decred-plugin](https://github.com/jzbz/btcpayserver-decred-plugin), latest checked tag `v1.2.2`), BTCPay Server 2.5.1 or later, community-maintained `dcrwallet` and `dcrctl` 2.1.7 container image (`ghcr.io/jzbz/decred:2.1.7`), and `btcpayserver-docker`. Checked December 2026.

## Before you start

- **A BTCPay Server 2.5.1 or later host.** If you do not have one yet, follow the [official BTCPay Server Docker deployment guide](https://docs.btcpayserver.org/Docker/). The plugin requires BTCPay Server `>=2.5.1`.
- **Root Secure Shell (SSH) access** to the Docker host, with `/etc/profile.d/btcpay-env.sh` loaded (`btcpay-fragments` and the `btcpay-*.sh` lifecycle scripts run as `root`).
- **An offline backup plan** for the wallet's 33-word seed phrase before any customer pays an invoice.
- **Accept the hot-wallet risk model.** The Docker setup keeps `dcrwallet` unlocked on an internet-connected host so BTCPay Server can create accounts and server administrators can send funds from the web user interface (UI). Keep only operating float in the server wallet and sweep excess DCR regularly to [cold storage](../../user/security/cold-storage.md).

## How the integration works

Unlike Bitcoin and NBXplorer-backed coins in BTCPay Server, the Decred plugin connects directly to `dcrwallet` over JavaScript Object Notation remote procedure call (JSON-RPC). In the Docker deployment, `dcrwallet` runs in light-wallet (simplified payment verification, SPV) mode against Decred peer-to-peer (P2P) nodes, so no `dcrd` full node, NBitcoin or NBXplorer service is required.

The diagram shows how `btcpayserver` talks to `dcrwallet` over the internal Docker network while keeping wallet unlock secrets out of the web container:

```mermaid
flowchart LR
    P["Decred P2P peers"] <-->|"SPV (P2P 9108)"| W["dcrwallet container<br>(.env.decred-rpc + .env.decred-wallet)"]
    B["btcpayserver + Decred plugin<br>(.env.decred-rpc only)"] -->|"JSON-RPC over TLS (9110)"| W
    C["Customer"] -->|"Pays invoice (DCR)"| B
    A["Server admin"] -->|"Accounts, receive, send"| B
    O["Store owner"] -->|"Enable DCR, confirmations"| B
```

Key architectural boundaries:

- **Shared wallet, isolated store permissions.** One `dcrwallet` instance serves the whole BTCPay Server host. Server administrators can create `dcrwallet` accounts, assign an account per store, generate receive addresses, inspect recent transactions and send funds. Non-admin store owners can only toggle DCR payments on or off and set the confirmation threshold; they cannot switch the assigned account, view wallet balances or spend funds.
- **Separated credentials.** The Docker fragment loads remote procedure call (RPC) credentials from `.env.decred-rpc` into both containers, and loads the wallet unlock passphrase from `.env.decred-wallet` into `dcrwallet` only. `docker-entrypoint.sh` writes Go-quoted initialization (INI) values under `[Application Options]` into a `0600` runtime config file (`/tmp/dcrwallet-runtime.conf`) and unsets the environment variables before executing `dcrwallet`, so secrets never appear in process arguments.
- **Polling and reconciliation.** The plugin polls `dcrwallet` every 15 seconds while the wallet is available (every 10 seconds when unavailable), with a 15-second timeout per RPC call. It tracks confirmations, marks conflicted transactions (`confirmations < 0`) unaccounted, and reconciles evicted or double-spent unconfirmed payments.

## 1. Create the Decred wallet

SSH into your BTCPay Server host as `root` and create the `dcrwallet` database once inside the `generated_dcr_wallet` Docker volume (the `generated_` prefix matches `btcpayserver-docker`'s Compose project directory, `Generated/`):

```bash
cd "$BTCPAY_BASE_DIRECTORY/btcpayserver-docker"
docker run -it --rm -v generated_dcr_wallet:/root/.dcrwallet \
  ghcr.io/jzbz/decred:2.1.7 dcrwallet --create
```

Follow the prompts:

1. Enter and confirm a strong **private passphrase**. You will store this same passphrase in `.env.decred-wallet` in step 2.
2. Answer `no` to adding an additional layer of encryption for public data (the Docker setup expects the default public passphrase).
3. Answer `no` to importing an existing seed (or `yes` if restoring a wallet), then write down the 33-word seed phrase and store it offline. Never store the seed on the BTCPay host.

!!! danger "Write down the seed phrase and remember the gap limit"
    The 33-word seed is the wallet backup; `dcrwallet --create` shows it once. Because BTCPay Server reserves a fresh address for every invoice using the `ignore` gap policy, the Docker fragment starts `dcrwallet` with `--gaplimit=200`. If you ever restore this wallet from seed, restore with `--gaplimit=200` (or higher if you had more than 200 unpaid invoices in a row) so later addresses are rediscovered.

## 2. Configure credentials and the custom Compose fragment

!!! warning "Do not use stock btcpayserver-docker's built-in decred fragment"
    Do not enable Decred with `BTCPAYGEN_CRYPTO*=dcr`. Stock `btcpayserver-docker`'s built-in `decred.yml` still pins `ghcr.io/bisoncraft/decred:2.1.5` (below the mandatory Decred 2.1.6 consensus release), hardcodes `btcpay` / `btcpay` RPC credentials and omits `--gaplimit=200`. If your server previously enabled upstream `dcr`, remove it from `BTCPAYGEN_CRYPTO*` or run `btcpay-fragments exclude decred` before adding `decred.custom`.

1. **Install the custom Compose fragment** as `decred.custom.yml`. `btcpayserver-docker` git-ignores `docker-compose-generator/docker-fragments/*.custom.yml`, so `btcpay-update.sh` (`git pull --force`) will not overwrite or conflict with it. Fetch from a release tag (check [releases](https://github.com/jzbz/btcpayserver-decred-plugin/releases) for the latest tag) and inspect the YAML before enabling it as `root`:

    ```bash
    cd "$BTCPAY_BASE_DIRECTORY/btcpayserver-docker"
    curl -fsSL https://raw.githubusercontent.com/jzbz/btcpayserver-decred-plugin/v1.2.2/docker-fragment/decred.yml \
      -o docker-compose-generator/docker-fragments/decred.custom.yml
    less docker-compose-generator/docker-fragments/decred.custom.yml
    ```

    `decred.yml` defaults to the community-maintained image `ghcr.io/jzbz/decred:2.1.7` (whose Dockerfile is in the plugin repository and verifies official Decred release checksums and PGP signatures at build time). To pin an immutable digest instead of a mutable tag, set `BTCPAY_DCR_IMAGE=ghcr.io/jzbz/decred:2.1.7@sha256:<DIGEST>` in `$BTCPAY_BASE_DIRECTORY/.env` (or build the image locally from the repository Dockerfile).

2. **Create the two `0600` credential files** next to `$BTCPAY_BASE_DIRECTORY/.env`. Keeping them outside `.env` prevents `btcpay-setup.sh` and `btcpay-update.sh` from stripping them when rewriting `.env`, and keeps the wallet passphrase out of the `btcpayserver` container:

    ```bash
    (
      umask 077
      cat <<'EOF' > "$BTCPAY_BASE_DIRECTORY/.env.decred-rpc"
    BTCPAY_DCR_RPC_USERNAME=btcpay
    BTCPAY_DCR_RPC_PASSWORD=<STRONG_RPC_PASSWORD>
    EOF
      cat <<'EOF' > "$BTCPAY_BASE_DIRECTORY/.env.decred-wallet"
    BTCPAY_DCR_WALLET_PASSPHRASE=<WALLET_PRIVATE_PASSPHRASE>
    EOF
    )
    ```

    Replace `<STRONG_RPC_PASSWORD>` with a generated random password and `<WALLET_PRIVATE_PASSPHRASE>` with the exact private passphrase set in step 1. Because Docker Compose `env_file` values are not shell-expanded, `$` and backticks pass through safely; if a value contains spaces, `#`, quotes or leading or trailing whitespace, wrap it in single quotes (`'...'`) per Docker Compose `env_file` syntax.

    The container entrypoint copies `/root/.dcrwallet/dcrwallet.conf` (if present) before writing `[Application Options]` and the credentials, so you can place extra wallet options (such as `spvconnect=<TRUSTED_NODE>:9108` or `txfee=0.0001`) in `/root/.dcrwallet/dcrwallet.conf` without losing credential injection.

3. **Enable the fragment and start `dcrwallet`:**

    ```bash
    btcpay-fragments add decred.custom
    ```

    On a brand-new server before the first `btcpay-setup.sh` run (when no saved deployment profile exists yet), select the fragment directly instead:

    ```bash
    export BTCPAYGEN_ADDITIONAL_FRAGMENTS="${BTCPAYGEN_ADDITIONAL_FRAGMENTS:+${BTCPAYGEN_ADDITIONAL_FRAGMENTS};}decred.custom"
    . ./btcpay-setup.sh -i
    ```

    This starts `btcpayserver_dcrwallet` running `ghcr.io/jzbz/decred:2.1.7` with `--spv --rpclisten=0.0.0.0:9110 --gaplimit=200` and sets `BTCPAY_DCR_WALLET_URI=https://dcrwallet:9110` on `btcpayserver`. Port `9110` is exposed only on the internal Docker Compose network (not published to host interfaces). Because the default fragment does not set `BTCPAY_DCR_RPC_CERT`, the plugin accepts `dcrwallet`'s self-signed TLS certificate across that internal Docker network; if you want strict certificate pinning inside Docker too, mount the `dcr_wallet` volume's `rpc.cert` read-only into `btcpayserver` and set `BTCPAY_DCR_RPC_CERT` to its container path (as in [Manual deployment](#5-manual-deployment-without-btcpayserver-docker)).

    To expose port `9110` on host loopback (`127.0.0.1:9110`) for local debugging, you can optionally install `docker-fragment/opt-decred-expose.yml` as `opt-decred-expose.custom.yml` and enable it with `btcpay-fragments add opt-decred-expose.custom`. Never bind port `9110` to a public interface.

## 3. Install the Decred plugin

### From BTCPay Plugin Builder (recommended)

1. Sign in to BTCPay Server as a server administrator.
2. Open the top-bar **Plugins** menu and click **Plugin Directory**.
3. Search for **Decred** (`BTCPayServer.Plugins.Decred`, published at [plugin-builder.btcpayserver.org/public/plugins/decred](https://plugin-builder.btcpayserver.org/public/plugins/decred)).
4. Confirm the version shown is **1.2.0** or later (requiring BTCPay Server `>=2.5.1`).
5. Click **Install**, then click **Restart now** in the banner at the top of the page.

!!! warning "Check the Plugin Builder version before installing"
    Older Plugin Builder builds such as `1.0.1` track an earlier repository and lack the security hardening, account assignment enforcement, UI updates and BTCPay Server 2.5.1 compatibility of `1.2.0`. If Plugin Builder shows an older version, install the verified release package from GitHub Releases below instead.

### From GitHub Releases (verified offline alternative)

To verify the maintainer's Pretty Good Privacy (PGP) signature and checksums yourself before uploading:

1. Download `BTCPayServer.Plugins.Decred.btcpay`, `SHA256SUMS` and `SHA256SUMS.asc` from [jzbz/btcpayserver-decred-plugin releases](https://github.com/jzbz/btcpayserver-decred-plugin/releases).
2. Verify the detached signature and SHA-256 digest on your workstation:

    ```bash
    gpg --verify SHA256SUMS.asc SHA256SUMS
    sha256sum -c --ignore-missing SHA256SUMS
    ```

    ```text title="Expected output (checksum check)"
    BTCPayServer.Plugins.Decred.btcpay: OK
    ```

3. In BTCPay Server, open **Plugins** > **Installed Plugins**, click **Upload plugin**, select `BTCPayServer.Plugins.Decred.btcpay`, and click **Restart now** when prompted.

## 4. Configure your store and confirmation policy

1. Open your store in BTCPay Server and click **Wallets** > **Decred** in the left sidebar.
2. Check the status indicator below the **Decred (DCR)** heading. While `dcrwallet` fetches block headers and compact filters, the page shows a progress bar (`Syncing… block <HEIGHT>`). Wait until the status dot turns green and reads `Synced at block <HEIGHT>`.
3. For a multi-store server, separate each store's accounting before enabling payments: under **Wallet**, enter a name in **Create Wallet Account** (for example `store-2`), click **Create Account**, and select that account in **Payment Settings** > **Account Name**.
4. Under **Payment Settings**, turn on **Enable DCR payments**.
5. Set **Confirmation Threshold** according to your risk tolerance (see the warning below), then click **Save** in the top header.

!!! warning "Do not settle high-value orders at 1 confirmation"
    Plugin 1.2.0 enforces a minimum of 1 confirmation and, when **Confirmation Threshold** is left blank, maps BTCPay Server's store speed policy (**Settings** > **General**) to `1` confirmation (`MediumSpeed`), `2` confirmations (`LowMediumSpeed`) or `6` confirmations (`LowSpeed`). On Decred, the next block's proof-of-stake voters can still **disapprove** the newest block's regular transactions and return them to the mempool ([Blocks, confirmations and reorganizations](../protocol/blocks-and-confirmations.md); [consequences of disapproval](../../whitepaper/10-blocks.md#sec:blocks-approval-consequences)). Set **Confirmation Threshold** to at least `2` for small orders and `6` (or higher) for high-value or irreversible deliveries.

### Exchange rates and block explorer

The plugin registers default rate rules that price DCR against Kraken:

```text
DCR_X = DCR_USD * USD_X
DCR_USD = kraken(DCR_USD)
```

You can adjust or add a fallback exchange under **Settings** > **Rates**. Transaction links in **Recent Transactions** and invoice **Decred Payments** tables point to `dcrdata.decred.org` on mainnet and `testnet.dcrdata.org` on non-mainnet networks.

## 5. Manual deployment without btcpayserver-docker

If you run BTCPay Server directly (systemd, custom Compose or bare metal) without `btcpayserver-docker`:

1. Run BTCPay Server 2.5.1 or later and `dcrwallet` 2.1.7 ([Set up the command-line wallet](../../user/wallets/command-line.md)). You can run `dcrwallet` in light mode (`--spv`) or against your own synced `dcrd` 2.1.7 for full consensus validation; in either case, set `gaplimit=200` (or higher) in `dcrwallet.conf`.
2. Export these environment variables for the BTCPay Server process:

| Variable | Required | Description | Example |
|---|---|---|---|
| `BTCPAY_DCR_WALLET_URI` | Yes | `dcrwallet` JSON-RPC endpoint (`https://` required when pinning a certificate) | `https://127.0.0.1:9110` |
| `BTCPAY_DCR_RPC_USERNAME` | Yes | `dcrwallet` JSON-RPC username | `btcpay` |
| `BTCPAY_DCR_RPC_PASSWORD` | Yes | `dcrwallet` JSON-RPC password (no built-in default) | `<STRONG_RPC_PASSWORD>` |
| `BTCPAY_DCR_RPC_CERT` | Optional | Path to `dcrwallet`'s `rpc.cert` Privacy-Enhanced Mail (PEM) file for Transport Layer Security (TLS) certificate pinning | `/etc/dcrwallet/rpc.cert` |

When `BTCPAY_DCR_RPC_CERT` is set, the plugin fails closed at startup if the file does not exist or if `BTCPAY_DCR_WALLET_URI` does not use `https://`, and accepts only that exact certificate. When unset, the plugin accepts `dcrwallet`'s self-signed TLS certificate, so keep the RPC endpoint on localhost or an isolated private network.

3. Install the plugin from **Plugins** > **Plugin Directory**, upload `BTCPayServer.Plugins.Decred.btcpay` under **Plugins** > **Installed Plugins**, or place the published plugin directory inside BTCPay Server's `Plugins/` directory, then restart BTCPay Server.

## 6. Manage funds, accounts and dcrctl

### Web UI actions (server administrators)

From **Wallets** > **Decred**, server administrators can:

- **Receive:** click **Receive** to generate a fresh address in the store's assigned account, shown as a QR code with **Address** and **Payment Link** (`decred:<ADDRESS>`) tabs.
- **Send:** click **Send** (or open **Wallets** > **Decred** > **Send**), enter a validated Decred **Destination Address** and **Amount (DCR)**, and click **Send Transaction**. The plugin sends from the store's assigned account (`sendfrom`), never always `default`. Clicking **Max** fills the full spendable balance without deducting the network fee, so reduce the amount slightly if `dcrwallet` reports insufficient funds.
- **Audit activity:** inspect the spendable, total and unconfirmed balances and the last 10 entries in **Recent Transactions**.

Sweep accumulated funds periodically from the hot server wallet to an offline wallet ([Cold storage with an offline wallet](../../user/security/cold-storage.md)).

### Direct wallet administration with dcrctl

The `ghcr.io/jzbz/decred:2.1.7` image includes `dcrctl`. To keep the RPC password off command lines and out of shell history, extract only the Go-quoted `username` and `password` entries from the running container's `/tmp/dcrwallet-runtime.conf` into a `0600` config file inside the persistent `/root/.dcrwallet` volume (the wallet unlock `pass` line is excluded):

```bash
docker exec btcpayserver_dcrwallet sh -c \
  'umask 077 && sed -n "s/^username=/rpcuser=/p; s/^password=/rpcpass=/p" /tmp/dcrwallet-runtime.conf > /root/.dcrwallet/dcrctl.conf'
```

With `--wallet`, `dcrctl` automatically uses port `9110` and verifies `/root/.dcrwallet/rpc.cert`. Define a shell function or run commands directly:

```bash
dcrctl_wallet() {
  docker exec btcpayserver_dcrwallet dcrctl --wallet --configfile=/root/.dcrwallet/dcrctl.conf "$@"
}

# Check sync state and wallet version
dcrctl_wallet syncstatus
dcrctl_wallet version

# Inspect balances across all accounts
dcrctl_wallet getbalance

# List recent transactions
dcrctl_wallet listtransactions "*" 20

# Consolidate many small invoice UTXOs in quiet periods
dcrctl_wallet consolidate 500 default

# Rescan the chain if transactions are missing after a restore
dcrctl_wallet rescanwallet
```

If you receive many small payments, running `consolidate` periodically merges up to 500 confirmed unspent transaction outputs (UTXOs) per transaction so future sweeps stay below Decred's 100,000-byte standard relay size limit.

## 7. Monitor health and logs

Check both `dcrwallet` and BTCPay Server during routine operations:

| Check | Command or location | Healthy result |
|---|---|---|
| Wallet sync in UI | **Wallets** > **Decred** (or BTCPay sync status modal) | Green dot, `Synced at block <HEIGHT>` matching [dcrdata.decred.org](https://dcrdata.decred.org/) within a block |
| Wallet sync via RPC | `dcrctl_wallet syncstatus` | `"synced": true` and `"headersfetchprogress": 1` |
| Wallet version | `dcrctl_wallet version` | `dcrwallet` major `2`, minor `1`, patch `7` (never below `2.1.6` on mainnet) |
| Wallet container logs | `docker logs --tail 100 btcpayserver_dcrwallet` | Active SPV peer sync, no `[ERR]` or passphrase errors |
| BTCPay Server logs | **Server Settings** > **Logs** or `docker logs --tail 100 generated_btcpayserver_1` | `Running plugin BTCPayServer.Plugins.Decred - 1.2.0`, `Supported chains: BTC,DCR`, `DCR wallet availability changed to True` |

When invoices are paid, BTCPay Server logs `Payment detected for invoice <ID>: <AMOUNT> DCR, tx <TXID>, <N> confirmations` within one 15-second polling cycle.

## 8. Back up and restore

Keep four things backed up:

| Item | Included in `btcpay-backup.sh`? | How to store it |
|---|---|---|
| 33-word Decred wallet seed | No (only `wallet.db` is in the volume) | Written offline in a secure location; recovers all funds |
| Account list in creation order and highest issued address index (`accountaddressindex <ACCOUNT> 0`) | No | Recorded offline alongside the seed for multi-store restores |
| BTCPay Server database and Docker volumes (`postgres.sql.gz`, `generated_dcr_wallet`, `secrets/`) | Yes | Run `btcpay-backup.sh` regularly and copy the archive off-host |
| Host Decred files (`decred.custom.yml`, `.env.decred-rpc`, `.env.decred-wallet`, optional `opt-decred-expose.custom.yml`) | No | Back up encrypted off-host so you can recreate the Compose stack cleanly |

!!! warning "Back up the Decred host files alongside btcpay-backup.sh"
    `btcpay-backup.sh` stops the stack, dumps PostgreSQL and archives `volumes/generated_*` (including `generated_dcr_wallet`), but it does **not** include `$BTCPAY_BASE_DIRECTORY/.env.decred-rpc`, `$BTCPAY_BASE_DIRECTORY/.env.decred-wallet` or `decred.custom.yml`. Copy those encrypted to your backup storage whenever you create or rotate them.

### Restore the Decred wallet from seed

If `generated_dcr_wallet` is lost and you must recover from the 33-word seed:

1. Stop BTCPay Server (`btcpay-down.sh`), remove any corrupted `generated_dcr_wallet` volume, and recreate the wallet interactively by answering `yes` to the existing seed prompt:

    ```bash
    docker run -it --rm -v generated_dcr_wallet:/root/.dcrwallet \
      ghcr.io/jzbz/decred:2.1.7 dcrwallet --create
    ```

2. Ensure `.env.decred-wallet` contains the private passphrase you chose during restore, then start the stack (`btcpay-up.sh`) so `dcrwallet` syncs with `--gaplimit=200`. If a store had more than 200 consecutive unpaid invoices, raise `--gaplimit` temporarily in `decred.custom.yml` before starting.
3. For multi-store deployments, `dcrwallet` names rediscovered accounts `account-1`, `account-2` and so on, and can miss accounts whose first `gaplimit` addresses were never paid. Rename or recreate accounts in the original creation order (`renameaccount` / `createnewaccount`), advance the recorded branch-0 index with `accountsyncaddressindex <ACCOUNT> 0 <INDEX>`, and run `rescanwallet`. See [Issue deposit addresses](../integrate/exchange.md#2-issue-deposit-addresses) and [Back up and restore your wallet](../../user/wallets/back-up-and-restore.md) for the full recovery sequence.

## 9. Maintain and upgrade

Three components update on separate schedules:

### Upgrade BTCPay Server

Before upgrading BTCPay Server across minor or major versions, check [jzbz/btcpayserver-decred-plugin releases](https://github.com/jzbz/btcpayserver-decred-plugin/releases) or [Plugin Builder](https://plugin-builder.btcpayserver.org/public/plugins/decred) to confirm a compatible plugin build exists. Then run the standard Docker updater as `root`:

```bash
btcpay-update.sh
```

Because `decred.custom.yml` is git-ignored and `.env.decred-rpc` and `.env.decred-wallet` live outside `.env`, `btcpay-update.sh` preserves your Decred setup automatically.

### Upgrade the Decred plugin

- **Plugin Builder:** open **Plugins** > **Installed Plugins**, click **Update** next to **Decred**, and click **Restart now**.
- **GitHub Releases:** download and verify the new `BTCPayServer.Plugins.Decred.btcpay` against `SHA256SUMS` and `SHA256SUMS.asc`, upload it via **Plugins** > **Installed Plugins** > **Upload plugin**, and click **Restart now**.

### Upgrade the dcrwallet container image

`ghcr.io/jzbz/decred:<VERSION>` is a community-maintained image (not an official Decred project build) that packages official `dcrwallet` and `dcrctl` binaries verified against Decred's release PGP key and SHA-256 manifest at build time. It updates on Decred's own release schedule, independent of the plugin version. Watch [decred-binaries releases](https://github.com/decred/decred-binaries/releases) and follow [Upgrading and mandatory releases](../../user/run/upgrades.md) — never run a `dcrwallet` older than 2.1.6 on mainnet.

When a new Decred release ships:

1. Refresh `decred.custom.yml` from the latest verified plugin release tag (replacing `<TAG>` below), inspect the changes, and update any pinned `BTCPAY_DCR_IMAGE` digest if you use one:

    ```bash
    cd "$BTCPAY_BASE_DIRECTORY/btcpayserver-docker"
    curl -fsSL "https://raw.githubusercontent.com/jzbz/btcpayserver-decred-plugin/<TAG>/docker-fragment/decred.yml" \
      -o docker-compose-generator/docker-fragments/decred.custom.yml
    less docker-compose-generator/docker-fragments/decred.custom.yml
    ```

2. Pull the new image, regenerate Compose and recreate the container:

    ```bash
    btcpay-update.sh
    ```

    If you want to update only the `dcrwallet` container without pulling a newer `btcpayserver-docker` commit, run `btcpay-fragments add decred.custom` (which regenerates Compose, pulls the new image and recreates changed containers).
3. Verify the running version with `dcrctl_wallet version` and confirm **Wallets** > **Decred** returns to green `Synced at block <HEIGHT>`.

### Rotate credentials

- **RPC credentials:** edit `$BTCPAY_BASE_DIRECTORY/.env.decred-rpc`, run `btcpay-up.sh` so Docker Compose recreates both `btcpayserver_dcrwallet` and `btcpayserver` with the new values, and re-run the `dcrctl.conf` command from step 6 if you use `dcrctl_wallet`.
- **Wallet private passphrase:** change the passphrase inside `dcrwallet` with `walletpassphrasechange` (never pass passphrases on a command line — pipe them via `promptsecret` or a temporary `0600` stdin file), update `$BTCPAY_BASE_DIRECTORY/.env.decred-wallet`, and run `btcpay-up.sh` to recreate `btcpayserver_dcrwallet`. Verify startup logs show no passphrase error.

## Check that it worked

- [ ] `docker ps` shows `btcpayserver_dcrwallet` running with `ghcr.io/jzbz/decred:2.1.7` (or newer).
- [ ] **Wallets** > **Decred** displays a green status dot with `Synced at block <HEIGHT>`.
- [ ] Creating a test invoice (**Invoices** > **Create Invoice**) in `DCR` or your store's fiat currency shows a `Ds...` Decred checkout address, `decred:` payment link and QR code.
- [ ] Paying a small test invoice detects the payment within 15 seconds and transitions to **Settled** only after your configured confirmation threshold.
- [ ] The invoice's **Decred Payments** section displays the destination, transaction link to dcrdata, confirmation count and paid amount.
- [ ] Your 33-word seed, account list, `.env.decred-rpc`, `.env.decred-wallet` and `decred.custom.yml` are backed up off-host.

## Troubleshooting

### Decred does not appear under Wallets

The plugin either failed to load or `BTCPAY_DCR_WALLET_URI` is empty or unset on the `btcpayserver` container. Check `docker logs generated_btcpayserver_1` for `Running plugin BTCPayServer.Plugins.Decred` and `Supported chains: BTC,DCR`, and confirm `decred.custom` appears in `btcpay-fragments show`.

### Wallet shows as unavailable

Check `docker logs btcpayserver_dcrwallet` first:

- `Incorrect passphrase in pass config setting.` means `BTCPAY_DCR_WALLET_PASSPHRASE` in `.env.decred-wallet` does not match the private passphrase set during `dcrwallet --create` (or needs single quotes in the `env_file` because of spaces or `#`).
- `BTCPAY_DCR_RPC_PASSWORD must be set when BTCPAY_DCR_RPC_USERNAME is set` (or vice versa) means `.env.decred-rpc` has only one of the two credentials.
- Hypertext Transfer Protocol (HTTP) `401` or non-JSON responses in BTCPay logs mean the two containers disagree on `.env.decred-rpc`; run `btcpay-up.sh` to recreate both from the same file.
- If `BTCPAY_DCR_RPC_CERT` is configured (manual deployments), confirm the pinned file matches the running `dcrwallet`'s current `rpc.cert`.

### Plugin fails to start with a certificate error

When `BTCPAY_DCR_RPC_CERT` is set, the plugin fails closed: the file must exist, be readable by BTCPay Server and contain a valid PEM certificate, and `BTCPAY_DCR_WALLET_URI` must start with `https://`.

### Plugin is disabled after a BTCPay Server upgrade

BTCPay Server disables a plugin automatically if its dependency condition (for example `BTCPayServer >=2.5.1`) is unmet or if it throws a fatal error on startup. Open **Plugins** > **Installed Plugins**, click **Disabled** to read the failure details, and install a matching plugin version before clicking **Restart now**. In manual deployments where a plugin stays stuck disabled, remove `Plugins/commands` inside BTCPay Server's data directory and restart.

### Invoice does not detect or settle a payment

- Wait up to 15 seconds for the next polling cycle (there is no manual rescan button in the plugin).
- Confirm `dcrwallet` is fully synced (`dcrctl_wallet syncstatus` shows `"synced": true`) — the plugin rejects new prompts and skips settlement while syncing.
- Check whether the transaction has met your **Confirmation Threshold** (or store speed policy) and was not disapproved by the next block or conflicted (`confirmations < 0` shows as **Conflicted** / **Replaced** in the invoice's **Decred Payments** table).

### Send fails with insufficient funds or wallet locked

- Clicking **Max** fills the full spendable balance without reserving the transaction fee; lower the amount slightly (for example by `0.001 DCR`) and retry.
- Unconfirmed incoming payments and immature stake or coinbase outputs are excluded from the spendable balance (`getbalance` shows `spendable` separately from `unconfirmed`).
- A locked wallet error means `dcrwallet` started without `BTCPAY_DCR_WALLET_PASSPHRASE` (or was locked manually via `dcrctl`).

### Payments are missing after restoring from seed

A default `dcrwallet` restore scans only 20 consecutive unused addresses per account. Ensure `dcrwallet` runs with `--gaplimit=200` (or higher if needed), recreate or rename multi-store accounts in their original creation order, sync branch-0 indexes with `accountsyncaddressindex`, and run `dcrctl_wallet rescanwallet`.

## Next steps

- [Blocks, confirmations and reorganizations](../protocol/blocks-and-confirmations.md): why Decred's next-block disapproval matters for merchant confirmation thresholds.
- [Integrate DCR into an exchange or service](../integrate/exchange.md): custom deposit and withdrawal handling when you need your own backend instead of BTCPay Server.
- [Upgrading and mandatory releases](../../user/run/upgrades.md): where Decred releases are announced and why nodes and wallets must stay at 2.1.6 or later.
- [Cold storage with an offline wallet](../../user/security/cold-storage.md): sweep accumulated merchant funds off the hot BTCPay host.
- [Operating Decred infrastructure](index.md): health checks, release channels and other Decred services.

*[HTTP]: Hypertext Transfer Protocol
*[INI]: initialization
*[JSON]: JavaScript Object Notation
*[JSON-RPC]: JavaScript Object Notation remote procedure call
*[P2P]: peer-to-peer
*[PEM]: Privacy-Enhanced Mail, a text format for certificates and keys
*[PGP]: Pretty Good Privacy
*[RPC]: remote procedure call
*[SPV]: simplified payment verification
*[SSH]: Secure Shell
*[TLS]: Transport Layer Security
*[UI]: user interface
*[UTXO]: unspent transaction output
*[UTXOs]: unspent transaction outputs
