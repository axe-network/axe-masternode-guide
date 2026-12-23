![Axe masternode not registered fix guide](assets/axe-masternode-guide-article-banner.png)

# Axe Masternode Not Registered: How to Fix It

Check the status word, the collateral UTXO, and the protx fields.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Confirm the current build from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you change registration data.

A masternode that does not register usually has one of three causes: the status is waiting for the server, the collateral is not one exact 1,000 AXE output, or a protx field is wrong. Read the status first, then check the collateral and the registration transaction in that order.

<!-- ARTICLE-BODY-BEGIN -->

## Check what the status actually says

Open the Masternodes tab in Axe Wallet or run `axe-cli masternodelist status` and `axe-cli protx info <proTxHash>`. PRE_ENABLED and NEW_START_REQUIRED mean the registration exists but the server is not answering yet. A missing status or a failed submit means the registration transaction did not land. EXPIRED and POSE_BANNED point to service problems, not a bad collateral.

Write the exact status word down before you change anything. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source if you need a current client to read the status correctly.

## Confirm the collateral UTXO and wallet

The collateral must be exactly 1,000 AXE in one UTXO. Open Coin Control and check the output amount and address. If the amount is split, combine it first. If the wallet shows two outputs, do not register until you select the single 1,000 AXE output. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md">Axe masternode collateral guide</a> explains how the lock works and how Coin Control selects the output.

Make sure the wallet has a small fee amount and is fully synced. A registration from an unsynced wallet can be built against the wrong UTXO set. Close other wallets that use the same keys before you retry.

## Recheck the protx fields and submit

Run the registration steps again in a clean order. Confirm the collateral hash and index, the server IP and port, the owner address, the operator public key, the voting address, the operator reward share, and the payout address. One wrong character in the IP address or key stops the submit.

Use <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-register-protx.md">the Axe masternode protx guide</a> for the exact prepare and submit order. Sign with the collateral address, copy the signature exactly, and keep the returned ProTxHash. Do not send a second registration with the same collateral to another node.

## Make the server answer after registration

On the server, confirm `externalip` matches the address you registered and `masternodeblsprivkey` holds the operator key. Start or restart the daemon, then check that the process stays up and connects to peers. Open TCP/UDP port 9937 and leave RPC port 9337 on localhost.

If the node stays PRE_ENABLED, check the clock and the firewall before you re-register. A server that cannot answer service checks will not reach ENABLED. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md">Axe masternode status guide</a> explains each state and the next action.

## Avoid duplicate nodes and stale records

One collateral backs one node. If you copied a config to a second server, shut one down before you register. Two servers with the same operator key confuse the service checks and can cause a ban. Keep one ProTxHash and one server record per collateral output.

Write down the ProTxHash, collateral transaction, server address, and key locations. Do not share the owner key, operator key, or seed phrase with anyone who offers to fix the registration. The project cannot recover funds or reverse a transfer.

## FAQ

### Does PRE_ENABLED mean the registration failed?

No. It means the registration exists while the network waits for the server to answer. Start the daemon, check the ports, and wait for the state to move to ENABLED.

### Can I reuse a ProTxHash after a failed submit?

If `protx register_submit` failed, the transaction did not register. You can prepare a new transaction after you fix the field. If the transaction confirmed, do not register the same collateral again.

### Why can the wallet not see my collateral?

The wallet may be unsynced or the 1,000 AXE may be in more than one output. Sync the wallet and check the UTXO in Coin Control before you retry.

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

- [register an Axe masternode with protx](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-register-protx.md)
- [understand Axe masternode collateral](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md)
- [check Axe masternode status](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
