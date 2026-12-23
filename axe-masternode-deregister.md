![Axe masternode deregistration guide](assets/axe-masternode-guide-article-banner.png)

# How to Deregister an Axe Masternode

Revoke the service, move the 1,000 AXE collateral, and confirm the exit.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Use current axe-cli from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you revoke or move collateral.

To deregister an Axe masternode, revoke the operator service with `protx revoke` or move the 1,000 AXE collateral UTXO. Most operators revoke first, then unlock and move the collateral in Coin Control. Confirm the node leaves the active list after the transaction confirms.

<!-- ARTICLE-BODY-BEGIN -->

## Decide whether to revoke operator service first

You have two ways to end a node. Moving the 1,000 AXE collateral ends the registration because the bond is gone. Revoking the operator service first tells the network the node is stopping while the collateral is still in place. Revoking first is cleaner when you still hold the operator key and want a clear exit.

Do not move the collateral until you are sure you want the node off. The collateral is a single UTXO and moving it removes the node from the active list. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md">Axe masternode collateral guide</a> explains how the UTXO lock works.

## Send protx revoke

Use the owner wallet or `axe-cli` to send the revoke command:

```text
protx revoke <proTxHash> <operatorKey> <reason> <feeSourceAddress>
```

Use the operator key for this node and a wallet with a small fee balance. The reason is a short text value you can read later. Wait for the transaction to confirm, then check the status in the Masternodes tab or with `protx info`.

If you no longer have the operator key, move the collateral directly. The network still removes the node when the collateral UTXO is spent. Do not send a new registration with the same collateral to another server.

## Move the 1,000 AXE collateral with Coin Control

Open Coin Control in Axe Wallet and select the single 1,000 AXE collateral UTXO. Send it to a new address you control. Check the address and amount twice before you confirm, because a transfer cannot be reversed. Keep the new address record with your wallet notes.

After the transaction confirms, check the Masternodes tab. The node should leave the active list. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md">Axe masternode status guide</a> explains the status view in the wallet and `axe-cli`. Stop the server daemon after the exit so it does not keep running with a stale config.

## Confirm the node left the active list

Run `axe-cli masternodelist status` on a synced node or check All Masternodes in the wallet. If the node still shows after a confirmed collateral move, wait for more confirmations and check the transaction. Do not resend the collateral or create a second registration.

Keep the old ProTxHash, server address, and transaction record for your books. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-rewards-risk.md">Axe masternode rewards and risks guide</a> covers the costs and exit reasons. The 1,000 AXE is normal spendable funds again after the removal confirms.

## Close the server and keep the records

Stop `axed` and remove the node config from the server. Delete the operator key from the host if you no longer need it. Keep the owner wallet and seed phrase in safe storage. If you plan to run another node later, create fresh keys and a fresh collateral output.

Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page for the wallet version you keep. Never share the owner key, operator key, or seed phrase with a buyer or a helper. A buyer of the collateral cannot unlock it without the wallet keys.

## FAQ

### Does moving the collateral need protx revoke first?

No. Moving the collateral UTXO ends the node. Revoking first gives a cleaner service stop when you hold the operator key.

### Can I reuse the same collateral output for a new node?

No. A spent collateral output cannot back a new node. Send the coins to a new address and use a new output if you register again.

### How long does deregistration take?

The revoke and collateral move need network confirmations. Check the status after confirmation and wait for more blocks if the node still shows.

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
- [check Axe masternode status](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md)
- [review Axe masternode rewards and risks](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-rewards-risk.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
