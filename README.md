![Axe masternode guide hub](assets/axe-wallet-setup-guide-hub-banner.png)

# Axe Masternode Guide

Run, register, monitor and retire an Axe masternode with 1,000 AXE collateral.

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


> Lock the collateral in one UTXO, protect the BLS secret key and check the node status before you change anything.

## What this masternode guide covers

This guide set explains how an Axe masternode works and how to run one on a Linux server. It covers the 1,000 AXE collateral, the server size and ports, the `axe.conf` keys, deterministic DIP3 registration with `protx`, the Masternodes tab, PoSe scoring and the steps to deregister. The guides use the current Axe Core release and the `axe-cli` commands that ship with it.

The set includes 10 guides. Start with requirements and hosting if you are planning a node, then use setup and registration when the server is ready. The later guides help you check status, recover from a PoSe ban, fix an unregistered node, understand rewards and close the node safely. Every guide names the expected status value or command output, so you can compare your node with the guide.

## Masternode guides in order

### Plan the server and collateral

Read the [Axe masternode requirements](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md) to check the 1,000 AXE collateral, the 1-2 vCPU server size, the disk space and the static IPv4 requirement.

Use the [Axe masternode hosting checklist](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-hosting.md) to prepare Ubuntu 20.04 or 22.04 LTS, open TCP and UDP port 9937 and keep RPC port 9337 on localhost.

Study the [Axe masternode collateral guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md) to see how the 1,000 AXE UTXO locks, why it must stay in one output and what happens if you move it.

### Set up and register the node

Follow the [Axe masternode setup guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-setup-guide.md) to install Axe Core on the server, write `axe.conf` and start `axed` with the BLS operator key.

Use the [Axe masternode protx registration guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-register-protx.md) to run `protx register_prepare` and `protx register_submit` and keep the operator key separate from the collateral wallet.

### Check, fix and close the node

Use the [Axe masternode status check](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md) to read ENABLED, PRE_ENABLED, EXPIRED, NEW_START_REQUIRED and POSE_BANNED from the Masternodes tab or `protx info`.

Follow the [Axe masternode PoSe ban fix](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-pose-ban-fix.md) to repair the server or network, restart `axed` and broadcast `protx update_service` after a ban.

Fix a node that never appears as registered with the [Axe masternode not registered guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-not-registered.md) and its config, key and transaction checks.

Read the [Axe masternode rewards and risks guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-rewards-risk.md) to understand payouts, uptime, collateral price risk and the cost of a server.

Follow the [Axe masternode deregistration guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-deregister.md) to revoke the operator service or move the collateral and release the 1,000 AXE.

## Masternode problems and first fixes

A node that shows POSE_BANNED needs a server and network check before you touch the collateral. Start from the [current Axe Core release](https://github.com/axe-network/axe-core-wallet/releases/latest), then follow the [PoSe recovery steps](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-pose-ban-fix.md).

If the node shows NEW_START_REQUIRED after registration, a config key or registration field is usually wrong. The [not registered guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-not-registered.md) lists the values to compare; the [status guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md) explains the status words.

If payouts stop, compare the node status with the [rewards and risks guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-rewards-risk.md) and check the collateral UTXO with the [collateral guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md).

## Masternode questions

### How much collateral does an Axe masternode need?

An Axe masternode locks 1,000 AXE in a single UTXO on the collateral address. The [requirements guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md) lists the full server and network specification.

### Can I run the masternode from my desktop wallet?

You keep the collateral keys in the desktop wallet and run `axed` on a separate Linux server. The [setup guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-setup-guide.md) explains how the wallet and server work together.

### What does POSE_BANNED mean?

The proof-of-service check marked the node as failing its network duties. Fix the server or connection, then use the [PoSe ban recovery steps](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-pose-ban-fix.md) to restart the service.

### How do I stop a masternode and get the collateral back?

Move the 1,000 AXE collateral UTXO or revoke the operator service first. The [deregistration guide](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-deregister.md) shows both routes and the order of steps.

## How to install Axe Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe">axe-core-wallet-v1.7.0.1-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `f54c4d124c80f6998144c1d751d7baff97900a78972e4af050397919474efc28`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg">axe-core-wallet-v1.7.0.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `983079d63f51fd793bca01723e58a1b9ff30e64d7c945b910a8158ea582e9c7f`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip && unzip -o app.zip && chmod +x axe-qt && ./axe-qt
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip">axe-core-wallet-v1.7.0.1-linux.zip</a>.
2. Extract the archive.
3. Run `axe-qt`.

Check the download: run the command below and compare the result with `e87a1265b9360574890b5dc864301c6904af1dae1ba8bc3ea1f5e6ae7fce7172`.

```bash
sha256sum app.zip
```


## About this masternode hub and license

The Axe Masternode Guide is the operations hub for the AXE proof-of-service network. The guides use the owner release page for the node software and keep every key on your own hardware. This repository is released under the MIT licence, and the main app source is available under the same licence in [axe-core-wallet](https://github.com/axe-network/axe-core-wallet).
