![Axe masternode protx registration guide](assets/axe-masternode-guide-article-banner.png)

# How to Register an Axe Masternode with protx

Prepare the collateral, sign the registration, submit it, and verify the hash.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Use the current build from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> for the wallet and `axe-cli`.

Register the masternode with `protx register_prepare`, sign the message with the collateral address, then send the result to `protx register_submit`. The registration creates a ProTxHash that identifies the node. Check that hash with `protx info` before you relax.

<!-- ARTICLE-BODY-BEGIN -->

## Gather the collateral and key details

You need the 1,000 AXE collateral transaction hash and index, the server IP address and port, the owner address, the operator public key, the voting address, the operator reward share, and the payout address. Have the fee source address ready for the registration fee. Keep the owner wallet encrypted and offline when you are done.

The registration is part of deterministic masternode registration. The wallet owns the collateral and keys; the server only holds the operator key and `externalip`. If your collateral is still several outputs, combine it before you start. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-collateral-lock.md">Axe masternode collateral guide</a> explains why one UTXO matters.

## Run protx register_prepare

Open `axe-cli` with the wallet that holds the collateral, or use the Debug Console in Axe Wallet. Run the prepare command with the values in order:

```text
protx register_prepare collateralHash collateralIndex ipAndPort ownerKeyAddr operatorPubKey votingKeyAddr operatorReward payoutAddress feeSourceAddress
```

The command returns a serialized transaction and a message to sign. Copy both values exactly. Do not edit the transaction by hand. If the command refuses the collateral, check that the hash and index point to the single 1,000 AXE output and that the wallet has a fee source.

## Sign the registration and submit it

Sign the returned message with the private key for the collateral address. Use `signmessage` in the wallet, then copy the signature. Pass the transaction and signature to:

```text
protx register_submit tx sig
```

The submit step broadcasts the registration. Keep the output, especially the ProTxHash. If the command fails, the transaction did not register the node; check every field before you try again. Do not send a second registration with the same collateral to another server.

## Verify the ProTxHash and node state

Run `axe-cli protx info <proTxHash>` and `axe-cli masternodelist status`. The node should move to PRE_ENABLED and then ENABLED once the server is running and the service is recognized. In the wallet, enable Settings > Options > Wallet > Show Masternodes Tab and check My Masternodes for the same entry.

If the node stays unregistered or shows NEW_START_REQUIRED, the <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-not-registered.md">Axe masternode not registered guide</a> gives the field checks.

For status words such as POSE_BANNED or EXPIRED, read the <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md">Axe masternode status guide</a> before you change anything.

## Keep the registration details in one record

Write down the ProTxHash, collateral transaction, server IP and port, owner address, voting address, payout address, and operator key location. Store the record away from the server. If you need support later, share the ProTxHash and public addresses only, never the owner key or seed phrase.

Keep the node software and wallet on the same release. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source for updates. If a release changes the registration format, update both sides before you adjust the node.

## FAQ

### What does protx register_prepare do?

It builds the registration transaction and a message to sign from the collateral and key details. It does not broadcast the registration.

### Can I use the Debug Console instead of axe-cli?

Yes. The Debug Console in Axe Wallet accepts the same protx commands when the wallet holds the collateral.

### What if I sent the registration to the wrong server IP?

Check `externalip` in `axe.conf` and the ProTxHash details. Fix the service address with the operator key and confirm the node status.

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
- [fix Axe masternode not registered](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-not-registered.md)
- [check Axe masternode status](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-status-check.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
