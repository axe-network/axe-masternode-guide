![Axe masternode collateral guide](assets/axe-masternode-guide-article-banner.png)

# How Axe Masternode Collateral Works

The 1,000 AXE lock, one UTXO, cold voting, and the exit path.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Keep the collateral wallet on the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a>.

Axe masternode collateral is 1,000 AXE locked in a single UTXO. The registration ties that UTXO to the node. Moving or spending the collateral ends the masternode. A separate voting address lets the owner vote without touching the locked coins.

<!-- ARTICLE-BODY-BEGIN -->

## What the 1,000 AXE collateral is for

The collateral is a bond that makes a masternode operator responsible for the service. It stays locked while the node is registered. If you spend the UTXO or move it to another address, the network sees the node as no longer backed and removes it from the active list.

Keep the collateral in a wallet you control. Do not send it to a hosting provider, an exchange, or a stranger who offers to run the node. The <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-requirements.md">Axe masternode requirements guide</a> lists the server and collateral rules before you begin.

## Keep collateral in one UTXO

Send exactly 1,000 AXE to your collateral address and wait for the transaction to confirm. Do not combine it with other coins, and do not split it into smaller outputs. Registration expects one output with the exact amount. Check the transaction in the wallet before you run `protx register_prepare`.

If you later receive more AXE to the same address, the wallet can still show a separate UTXO, but accidental spending mixes outcomes. Use Coin Control to select only the collateral UTXO when you move other funds. The wallet includes manual Coin Control for this reason.

## Change the voting address without moving collateral

The owner key and operator key are separate from the voting address. Governance voting uses a dedicated `votingAddress` registered on-chain, so the owner can vote from cold storage without exposing the collateral or the operator key. Keep the owner key offline and use the voting key only for governance.

Do not reuse the operator key on a public chat or a server profile. The operator key signs blocks and PoSe pings. If it leaks, an attacker can disrupt the node. Store it on the server with tight permissions and keep a backup in a secure place.

## Unlock collateral by ending the node

To end a masternode, move the 1,000 AXE collateral UTXO or revoke the operator service first with `protx revoke`, then unlock and move the collateral in Coin Control. Use the <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-deregister.md">Axe masternode deregistration steps</a> so the node leaves the active list cleanly.

Do not move collateral while you still expect the node to run. After deregistration, the coins are normal wallet funds again. The value can change while the collateral is locked, so read the <a href="https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-rewards-risk.md">Axe masternode rewards and risks guide</a> before you commit.

## Keep records and check the status

Write down the collateral transaction hash, the output index, the owner address, the voting address, the payout address, and the operator key location. Use the wallet Masternodes tab or `axe-cli protx info` to check status. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source when you update the wallet or server.

If you see the node in a penalty state, do not move the collateral as the first fix. A ban is a service issue, not a spend issue. Fix the server first and confirm status before you consider deregistration.

## FAQ

### Does staking or voting spend the collateral?

No. Voting uses the separate voting address. The collateral stays locked until you move it or deregister the node.

### Can I run two masternodes with one 1,000 AXE output?

No. Each masternode needs its own exact 1,000 AXE collateral output. Split the coins and register each node separately.

### Is the collateral safe if my server is hacked?

The server holds the operator key, not the owner key or the collateral. Keep the owner wallet offline and treat the operator key as a server credential.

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
- [deregister an Axe masternode](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-deregister.md)
- [review Axe masternode rewards and risks](https://github.com/axe-network/axe-masternode-guide/blob/HEAD/axe-masternode-rewards-risk.md)
- [open the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
