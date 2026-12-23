![Axe masternode setup guide](assets/axe-masternode-guide-article-banner.png)

# How to Set Up an Axe Masternode

Prepare the server, create keys, lock collateral, register, and check status.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Install the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> on the server before configuring it.

An Axe masternode setup has five parts: prepare the server, install the software, create the operator keys, send 1,000 AXE collateral, and register with `protx`. Finish with the `axe.conf` keys and a status check. Keep the collateral wallet on the same release as the server.

<!-- ARTICLE-BODY-BEGIN -->

## Prepare the server and install the software

Start with a Linux server that meets the requirements: Ubuntu 20.04 or 22.04 LTS, 1-2 vCPU, 2 GB RAM (4 GB with swap recommended), and 20-40 GB SSD. Set a static IPv4 address, open TCP/UDP port 9937, and keep RPC port 9337 on localhost. Close unnecessary services before you add the node.

Install the current Axe Core build on the server and confirm the version. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source for the files and hashes.

Read the <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md">Axe masternode requirements</a> first if the server specification is still open.

## Create the operator keys and send collateral

Create the operator BLS key and the owner and voting addresses with the local wallet tools. The operator key goes into `axe.conf` as `masternodeblsprivkey`. The owner and voting keys stay in the owner wallet. Keep the owner wallet offline when you finish the setup.

Send exactly 1,000 AXE to a collateral address you control and wait for the transaction to confirm. The collateral must be one UTXO of 1,000 AXE. Do not spend it later. If you are unsure where the UTXO sits, the <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md">Axe masternode collateral guide</a> shows how to check it.

## Register the node with protx

Use deterministic masternode registration through `protx register_prepare` and `protx register_submit` in `axe-cli` or the Debug Console. The prepare step collects the collateral hash, collateral index, server IP and port, owner address, operator public key, voting address, reward share, payout address, and fee source. You then sign the message with the collateral address and submit the serialized transaction.

Copy every value carefully; one wrong character in the IP address or key can make the registration fail. If the command is rejected, <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-register-protx.md">the protx registration guide</a> lists the fields and the common fixes. Do not retry with the same collateral on a second node.

## Finish axe.conf and check the status

On the server, set `masternodeblsprivkey` to the operator key and `externalip` to the server IP address and port in `axe.conf`. Start or restart the daemon. Then check the node from `axe-cli masternodelist status` and `axe-cli protx info <proTxHash>` or from the wallet Masternodes tab.

The expected state is ENABLED. PRE_ENABLED, EXPIRED, NEW_START_REQUIRED, and POSE_BANNED each point to a different fix. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md">Axe masternode status guide</a> explains each value and where to see it in the wallet.

## Keep the node online after setup

Enable shadow monitoring, keep the disk below full, and update the server and the collateral wallet together. Check the node after every update and after any network outage. A node that stops responding can receive a penalty and drop to a banned state.

Do not share the owner key, the operator key, or the wallet passphrase with anyone. Nobody who asks for a private key or a seed phrase is helping you. Keep the provider console separate from the wallet keys and write down what you changed for your own records.

## FAQ

### How long does an Axe masternode setup take?

Plan for a few hours if the server is ready. The registration takes minutes, but the sync and confirmation wait can add time.

### Can I move the collateral wallet after registration?

Keep the collateral UTXO in place. Moving or spending it deregisters the masternode. Use the wallet only for status checks or governance until you are ready to end the node.

### Where do I enable the Masternodes tab?

Open Settings > Options > Wallet in Axe Wallet and enable Show Masternodes Tab. The tab then shows My Masternodes and All Masternodes.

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
- [check Axe masternode requirements](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md)
- [check Axe masternode status](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
