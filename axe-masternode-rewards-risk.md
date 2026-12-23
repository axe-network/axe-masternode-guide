![Axe masternode rewards and risks guide](assets/axe-masternode-guide-article-banner.png)

# Axe Masternode Rewards and Risks Explained

Protocol rules, operator costs, penalties, and the exit path for collateral.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Check the current release notes on the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you lock a node.

An Axe masternode can receive protocol rewards when it provides service. The network does not promise a fixed payout, and the collateral can lose value. Operators pay hosting and maintenance costs and can lose service through penalties. Treat the collateral as locked and at risk.

<!-- ARTICLE-BODY-BEGIN -->

## How masternode rewards work at the protocol level

Axe uses X11 proof-of-work and proof-of-service with masternodes. The protocol pays registered nodes that provide service, and governance uses one masternode as one vote. There is no treasury superblock budget, and the project states there is no developer fee or developer key. The protocol rules live in the open-source code.

The code sets the reward rule, not a marketing promise. The number of active nodes, uptime, and protocol changes affect what a node receives. Do not use a calculator result as a forecast. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md">Axe masternode collateral guide</a> explains the locked 1,000 AXE bond that makes a node eligible.

## The costs you pay as an operator

Every operator pays for a Linux server, bandwidth, storage, and the time to keep it running. A 20-40 GB SSD and 2-4 GB RAM server is the minimum baseline. Add monitoring and backup costs. Do not choose a server that suspends long-running processes or blocks custom ports.

There is no endorsed hosting provider list, so you manage the server directly. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-hosting.md">Axe masternode hosting checklist</a> lists the server, port, and monitoring tasks. Keep the provider account secure and separate from the wallet keys.

## Penalties and service risk

A node that misses proof-of-service checks can enter a penalty state and stop receiving service rewards. A full disk, a stopped daemon, a blocked port, or a wrong `externalip` are common causes. The POSE_BANNED state is a service penalty; it does not take the collateral from your wallet.

Read the status on a schedule. The system does not protect you from a host outage or a power cut. Plan a recovery path before you register, and keep the operator key backed up. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-deregister.md">Axe masternode deregistration steps</a> show how to end the node if the setup no longer fits your plans.

## Collateral value and access risk

The 1,000 AXE collateral stays locked while the node is registered. Its value can go down while it is locked, and you cannot spend it without ending the node. If you lose the owner key or the seed phrase, the collateral is unreachable. Keep the paper seed phrase offline and test the restore before you lock coins.

Do not borrow money or promise returns to other people to fund a node. Only use AXE you can leave locked. Read the project risk notice and make your own decision. The project provides software, not investment advice or custody.

## How to exit and unlock collateral

Move the collateral UTXO or revoke the operator service first with `protx revoke`, then unlock the coins in Coin Control. Confirm that the node leaves the active list. The same release keeps the wallet and server consistent. Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page when a new version appears.

After deregistration, the coins are normal wallet funds again. Plan the exit before you need it, especially if you rely on the node for income or governance. Keep a written record of the ProTxHash and collateral transaction.

## FAQ

### Is a masternode payout guaranteed?

No. Rewards depend on protocol rules, service, and network conditions. A node can miss rewards during downtime or penalties.

### How much can I earn from one masternode?

There is no fixed answer. The network does not publish a guaranteed return. Any calculator or forecast is an estimate, not a promise.

### Can I lose the collateral if the server is banned?

The collateral stays in your wallet when the node is banned. You can lose service rewards while the node is penalized and you must fix the server to recover.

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

- [understand Axe masternode collateral](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md)
- [plan Axe masternode hosting](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-hosting.md)
- [deregister an Axe masternode](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-deregister.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
