![Axe masternode status check guide](assets/axe-masternode-guide-article-banner.png)

# How to Check Axe Masternode Status

Read the Masternodes tab or axe-cli and act on the status word.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Use the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> for the GUI tab and command line.

Axe Wallet shows masternode status in the Masternodes tab and in `axe-cli`. My Masternodes lists collateral status, PoSe score, payout address, and last paid block. Read the status word, then match it to the next action.

<!-- ARTICLE-BODY-BEGIN -->

## Open the Masternodes tab in Axe Wallet

Open Settings > Options > Wallet and enable Show Masternodes Tab. The Masternodes tab appears in the main window. My Masternodes shows your nodes with collateral status, PoSe score, payout address, and last paid block. All Masternodes shows the network list.

Keep the wallet on the current release so the status words match the network. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page lists the current files. The tab is a status view; registering, updating, or revoking a node still uses the protx steps in the wallet console or `axe-cli`.

## Read status in axe-cli

Run `axe-cli masternodelist status` for a network list and `axe-cli protx info <proTxHash>` for one node. The ProTxHash identifies the registration; keep it with the collateral record. If the daemon is not running, `axe-cli` cannot answer, so check the server process first.

On the server, confirm the daemon stays up and peer traffic works. If the wallet shows a node but the server is offline, the status will reveal the problem quickly. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-setup-guide.md">Axe masternode setup guide</a> lists the config keys and ports that the status depends on.

## Understand ENABLED, PRE_ENABLED, and POSE_BANNED

ENABLED means the node is registered and answering service checks. PRE_ENABLED appears while the network waits for the server to prove itself; start the daemon and check the ports. POSE_BANNED means missed service checks; fix the server and send the recovery command. EXPIRED and NEW_START_REQUIRED point to stale or stopped service.

Do not treat every bad status as a collateral problem. Your 1,000 AXE stays locked in the wallet while the node status changes. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-pose-ban-fix.md">Axe masternode PoSe ban fix</a> explains the recovery command for a banned node.

## Compare status with the setup state

A healthy node has three parts: a synced daemon, the correct `externalip` and operator key in `axe.conf`, and a registered ProTxHash. Compare those pieces when the status is wrong. Check that the server clock is accurate and the disk has free space.

If the wallet shows a different version or cannot read the status, update both the wallet and the server. The <a href="https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md">Axe Wallet desktop features guide</a> shows how to open the Masternodes tab and read the wallet status bar. Keep one node record per collateral UTXO.

## Watch the PoSe score between checks

Look at the PoSe score and last paid block on a schedule. A falling score can warn you before a ban. Check disk use, uptime, and peer count at the same time. A server that runs out of disk during a chain growth can miss service and drop out of ENABLED.

Do not share the ProTxHash with a person who asks for the operator key or the seed phrase. A support helper only needs the public status and the server address. Never send the owner wallet or its seed phrase.

## FAQ

### Where is the status shown in the wallet?

Enable Settings > Options > Wallet > Show Masternodes Tab. The Masternodes tab then shows My Masternodes and All Masternodes.

### What does NEW_START_REQUIRED mean?

The registration exists but the server has not started or reported service. Start the daemon and check the config before you retry.

### Can I check status without the GUI?

Yes. Use `axe-cli masternodelist status` and `axe-cli protx info <proTxHash>` on the server or a local node.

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

- [fix an Axe masternode PoSe ban](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-pose-ban-fix.md)
- [set up an Axe masternode](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-setup-guide.md)
- [review Axe Wallet desktop features](https://github.com/axe-network/axe-wallet-guide/blob/HEAD/axe-wallet-desktop-features.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
