![Axe masternode PoSe ban fix guide](assets/axe-masternode-guide-article-banner.png)

# Axe Masternode PoSe Ban: How to Fix It

Read the state, fix the node, then send the update_service recovery.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Update and restart the current build from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> on the server.

A POSE_BANNED node stopped answering proof-of-service checks. Fix the server or network fault first, restart the daemon, then broadcast `protx update_service` with the ProTxHash, server address, and operator key. The ban is a service penalty, not a loss of collateral.

<!-- ARTICLE-BODY-BEGIN -->

## Find the ban state in the wallet or CLI

Open the Axe Wallet Masternodes tab, or run `axe-cli masternodelist status` and `axe-cli protx info <proTxHash>`. The status word POSE_BANNED means the network recorded missed service checks. Check the PoSe score and the last paid block in My Masternodes so you know how long the node has been failing.

Write down the ProTxHash and the server IP address before you change anything. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md">Axe masternode status guide</a> explains the other states, such as EXPIRED and NEW_START_REQUIRED, which need different fixes.

## Fix the server fault before recovery

A ban usually starts with a node that could not answer: the daemon was down, the disk was full, the clock drifted, or the network port was blocked. Check free disk space, the process list, `axe.conf`, and the server clock. Restart the daemon and confirm it connects to peers and follows blocks.

Check that TCP/UDP port 9937 is open and that `externalip` matches the server address. Clear old logs if the disk is tight and add monitoring so the same fault does not repeat. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-hosting.md">Axe masternode hosting checklist</a> lists the disk, port, and uptime checks.

## Send protx update_service

After the daemon runs cleanly, broadcast the service update from the owner wallet or `axe-cli`:

```text
protx update_service <proTxHash> <ipAndPort> <operatorKey> "" <feeSourceAddress>
```

The empty string keeps the current service address when you are only refreshing the registration. Use the operator key that belongs to this node and a fee source wallet with a small balance. The command needs a confirmed registration and a synced wallet.

Wait for the update to confirm, then check `protx info` and the node status again. The node can move through PRE_ENABLED before it returns to ENABLED. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-setup-guide.md">Axe masternode setup guide</a> shows the config keys and the expected startup order.

## Stop the same fault returning

Watch the server after recovery. Set an alert for disk use, process exit, and peer count. Keep the operator key secure and the owner wallet offline. Do not share the ProTxHash with a person who asks for the operator key or a seed phrase.

Keep the server and the collateral wallet on the same release. Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page for updates. If the network changes protocol rules, update before the node falls behind and triggers another penalty.

## Know when a ban is not the real problem

If the node stays banned after a clean restart and update_service, check the server IP and the registration details. A wrong `externalip` or a changed host address looks like a dead node to the network. Fix the address and send update_service again when the node is reachable.

Do not move the 1,000 AXE collateral to fix a ban. Moving it deregisters the node and takes the collateral out of the lock. Fix service first, and use deregistration only when you truly want to end the node.

## FAQ

### Does POSE_BANNED mean I lost my collateral?

No. The collateral stays locked in your wallet. The ban blocks the node from service until the fault is fixed and the service update confirms.

### How long does recovery take after update_service?

The update needs a confirmed transaction and the node must answer service checks. Watch `protx info` and the Masternodes tab until the state returns to ENABLED.

### Can I fix a ban without the operator key?

No. The update_service command needs the operator key for the node. Keep that key backed up on the server and in a secure offline copy.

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

- [check Axe masternode status](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md)
- [plan Axe masternode hosting](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-hosting.md)
- [set up an Axe masternode](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-setup-guide.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
