![Axe masternode hosting checklist](assets/axe-masternode-guide-article-banner.png)

# Axe Masternode Hosting Checklist

Pick a server, open the right ports, monitor uptime, and plan updates.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Install the current build from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> on the server.

Host an Axe masternode on a Linux server that meets the minimum specification and stays online. The project does not endorse hosting providers, so you own the server choice, the updates, and the security. Open TCP/UDP 9937, keep RPC 9337 local, and monitor disk and process health.

<!-- ARTICLE-BODY-BEGIN -->

## Choose a server that meets the minimum specification

Use a Linux server with Ubuntu 20.04 or 22.04 LTS, 1-2 vCPU, 2 GB RAM (4 GB with swap recommended), and 20-40 GB SSD storage. The server needs a static IPv4 address and reliable uptime. Choose a provider that lets you open custom ports and does not suspend long-running network services.

Compare the full list in <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md">Axe masternode requirements</a> before you pay for a plan. A server that barely meets the RAM and disk minimum will age badly as the chain grows. Keep a spare snapshot or rebuild plan so a host failure does not lock you out.

## Open the right ports and keep RPC local

Open TCP and UDP port 9937 for mainnet peer traffic. Keep the RPC port 9337 bound to localhost and do not expose it to the internet. If the provider has a cloud firewall, add a rule for 9937 on both protocols and test it from another machine.

Check that `externalip` in `axe.conf` matches the server address and port. A host that changes your address or blocks the port will fail service checks. Use SSH keys instead of a password and keep the provider console separate from the wallet keys. The server holds the operator key; the owner wallet stays offline.

## Set up monitoring before you register

Watch the daemon process, free disk space, peer count, and system clock. A node that stops answering can enter a banned state, and a full disk is a common cause. Set an alert for disk use and process exit so you can react before the network records missed checks.

Open the Masternodes tab or run `axe-cli masternodelist status` after the first start. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md">Axe masternode status guide</a> explains the status words and the PoSe score. Keep a log of updates and configuration changes on the server.

## Plan updates and check status after changes

Update the server and the collateral wallet together. Stop the daemon cleanly, replace the binaries, start it again, and check that the node returns to ENABLED. Do not update during a chain event or while the network is far ahead. Keep the old binary until the new one runs.

The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source for files and hashes.

After an update, compare `protx info` and the Masternodes tab with the expected state. If the node falls into POSE_BANNED, read the <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-pose-ban-fix.md">PoSe ban recovery steps</a> before you move collateral.

## Protect the operator key and the owner wallet

The operator key signs service messages and sits on the server. Restrict file permissions so only the daemon user can read `axe.conf`. Keep a secure offline backup of the key. The owner key and seed phrase stay off the server and never go into a support chat.

A hosting provider or moderator will never need your seed phrase or owner key. If someone asks for them, stop. The project cannot recover funds from a stolen key or reverse a transaction.

## FAQ

### Does the project recommend a hosting provider?

No. There is no endorsed hosting list. Operators self-host on a standard Linux VPS or manage a node directly with `axe-cli` and the wallet tab.

### Can I host a masternode at home?

Yes, if the connection gives you a static IPv4 address, open port 9937, and reliable uptime. A residential connection that changes address needs a fix before service stays stable.

### Should RPC port 9337 be open to the internet?

No. Keep RPC on localhost and use SSH when you need to run `axe-cli`. An open RPC port exposes the node.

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

- [check Axe masternode requirements](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md)
- [fix an Axe masternode PoSe ban](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-pose-ban-fix.md)
- [check Axe masternode status](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
