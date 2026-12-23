![Axe masternode requirements guide](assets/axe-masternode-guide-article-banner.png)

# Axe Masternode Requirements and Collateral

Server size, network ports, and the 1,000 AXE collateral you must lock.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Run the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> on the server and the collateral wallet.

An Axe masternode needs a Linux server with a static IPv4 address, the right ports, and 1,000 AXE locked in a single UTXO. The minimum server is 1-2 vCPU, 2 GB RAM, and 20-40 GB SSD on Ubuntu 20.04 or 22.04 LTS. Operators also cover hosting costs and keep the node online.

<!-- ARTICLE-BODY-BEGIN -->

## What an Axe masternode needs before you start

A masternode is a server that runs the AXE software continuously and provides network services. You need a wallet with 1,000 AXE, a Linux server, and enough time to maintain the node. The server must have a static IPv4 address and stay online; a node that sleeps or runs out of disk can enter a penalty state.

Use the current release for both the wallet and the node software. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page lists the files and hashes. Do not mix old clients on the server and the collateral wallet, because the registration and status commands expect a compatible version.

## Server size, ports, and network access

The minimum server specification is 1-2 vCPU, 2 GB RAM (4 GB with swap recommended), and 20-40 GB SSD storage on Ubuntu 20.04 or 22.04 LTS. The node needs a static IPv4 address and open TCP/UDP port 9937 for mainnet peer traffic. The RPC port 9337 must stay on localhost and should not be exposed to the internet.

Keep the server time synced and check that the hosting provider does not block the ports. A host firewall must allow inbound and outbound traffic on 9937. Do not open the RPC port to the world; use SSH or a local terminal when you run `axe-cli` commands.

## The 1,000 AXE collateral in one UTXO

The collateral is 1,000 AXE locked in a single UTXO. You send that amount to your own collateral address and register the UTXO with the node. Do not split the amount across several UTXOs or add a second input, because the registration expects one exact collateral output.

Keep the collateral wallet safe and encrypted. Do not spend the collateral after registration, because moving it ends the masternode. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md">Axe masternode collateral guide</a> explains how the lock works and how a separate voting address lets you vote without moving the collateral.

## Costs, duties, and operator responsibility

Running a masternode costs hosting, bandwidth, and maintenance time. The network does not promise a fixed payout, and the collateral can lose value. Read the risks before you lock coins. You are responsible for uptime, software updates, and securing the operator key. There is no endorsed hosting provider list; operators self-host on a standard Linux VPS or manage the node directly.

The node also carries a proof-of-service duty. Missed service or downtime can reduce your score and lead to a ban. Use the <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-hosting.md">Axe masternode hosting checklist</a> to plan monitoring and disk space before you register.

## Plan the setup and next steps

A masternode is not a one-click task. You install the daemon, create the operator keys, send the collateral, register the node with `protx`, and configure `axe.conf`. Follow the <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-setup-guide.md">Axe masternode setup guide</a> in order, and keep the wallet and server on the same release.

If you only want to hold and send AXE, you do not need a masternode. A desktop wallet is enough for normal use. Run a masternode only when you can keep a server online and accept the risk to the collateral.

## FAQ

### Can I run a masternode from home?

You can run it on any compatible Linux server with a static IPv4 address and open port 9937. A home connection needs a stable address and reliable uptime.

### Do I need more than 1,000 AXE for a masternode?

No. The collateral is exactly 1,000 AXE in one UTXO. Keep extra coins in a separate wallet or separate UTXO.

### Is a masternode reward guaranteed?

No. Rewards depend on the protocol and network conditions, and penalties can reduce or stop service. Do not lock collateral based on a promised payout.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [set up an Axe masternode](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-setup-guide.md)
- [understand Axe masternode collateral](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md)
- [plan Axe masternode hosting](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-hosting.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
