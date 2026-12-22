![Unitus Wallet profile banner](assets/unitus-wallet-desktop-node-profile-banner.png)

# Unitus Wallet

The open-source desktop wallet and full node project for the UNITUS (UIS) network.

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


## What Unitus Wallet does

Unitus Wallet gives you a desktop application that holds your UIS private keys, creates receiving addresses, sends transfers and runs a full node beside the wallet window. The node validates every block against the network rules, so your balance comes from your own copy of the chain. UNITUS is a fair-launch, multi-algorithm proof-of-work coin with no premine and no initial coin offering. The network uses five algorithms: Lyra2REv2, Skein, Argon2d, X11 and Yescrypt, and every one can be merge-mined. The project is volunteer-run, and the desktop builds are published for Windows, macOS and Linux with SHA-256 checksums on the release page. The guides in this account show how to install, configure, secure, troubleshoot and mine with the wallet, using plain steps that match the menu names and files in the application. UNITUS launched in 2014 with coins issued through mining, and its code base is rebased on Bitcoin Core 0.14.2. The network has no proof of stake. The project is funded by volunteers and does not sell coins. The network targets one block a minute overall, and each of the five algorithms targets one block every five minutes. Mined rewards need 180 confirmations before they can be spent, and every transfer pays a fee of at least 0.01 UIS. These facts shape the guides in this account: sync, rewards and fee topics appear where they affect the screen you use.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Download, install, update and fix the wallet | [unitus-wallet-guides](https://github.com/unitus-coin/unitus-wallet-guides) | [Unitus Wallet download](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md) |
| Run, configure and troubleshoot a full node | [unitus-node-guides](https://github.com/unitus-coin/unitus-node-guides) | [Run a Unitus node](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-setup.md) |
| Mine UIS, choose an algorithm and join a pool | [unitus-mining-guides](https://github.com/unitus-coin/unitus-mining-guides) | [How to mine Unitus](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/how-to-mine-unitus.md) |
| Main application source and releases | [unitus-wallet](https://github.com/unitus-coin/unitus-wallet) | [Latest release](https://github.com/unitus-coin/unitus-wallet/releases/latest) |
| CPU miner builds and settings | [unitus-cpuminer](https://github.com/unitus-coin/unitus-cpuminer) | [Unitus cpuminer setup](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-cpuminer.md) |
| Packaging files for desktop releases | [unitus-installer](https://github.com/unitus-coin/unitus-installer) | [Release page](https://github.com/unitus-coin/unitus-wallet/releases/latest) |

## Popular questions

### How do I install Unitus Wallet safely?
Download the installer for your system from the release page, compare its SHA-256 value with the checksum on that page, then run it. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-checksum.md">checksum verification guide</a> shows the exact command for Windows, macOS and Linux.

### Why does the wallet show an incomplete balance?
On first start the node downloads and checks the whole blockchain. The balance becomes reliable only after the sync finishes. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md">sync guide</a> explains the height and peer fields, and the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-not-syncing.md">stalled sync fix guide</a> lists the first checks when progress stops.

### Where is my wallet file and how do I back it up?
The wallet file sits in the per-user data directory, next to the configuration file and the debug log. Close the wallet before you copy the file, then keep the copy on a drive you control. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">backup guide</a> lists the folder for each system.

### Can I mine UIS on a home computer?
Yes. UNITUS uses five proof-of-work algorithms, and Argon2d and Yescrypt suit ordinary CPUs. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md">mining algorithms guide</a> compares the options, and the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-cpuminer.md">cpuminer guide</a> covers the miner settings.

## Repositories

The [unitus-wallet](https://github.com/unitus-coin/unitus-wallet) repository is the main application repository with source, releases and the download page. The [unitus-wallet-guides](https://github.com/unitus-coin/unitus-wallet-guides) repository collects wallet installation, sync, security, backup, restore and troubleshooting guides. The [unitus-node-guides](https://github.com/unitus-coin/unitus-node-guides) repository explains full node setup, configuration, peers, RPC, block reward, block time, testnet and the explorer. The [unitus-mining-guides](https://github.com/unitus-coin/unitus-mining-guides) repository covers mining setup for all five algorithms, cpuminer, merge mining, pools, rewards and the calculator. The [unitus-cpuminer](https://github.com/unitus-coin/unitus-cpuminer) repository holds CPU miner build information and algorithm settings. The [unitus-installer](https://github.com/unitus-coin/unitus-installer) repository holds build and packaging files for the desktop releases.

## About and license

Unitus Wallet is the official open-source desktop wallet and full node for the UNITUS (UIS) network. The software is governed by the open-source license in the unitus-wallet repository; read the license file before you redistribute the software or include it in another product. Never share the wallet file, private keys, recovery words or passphrase with anyone.

## How to install Unitus Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe">unitus-wallet-v0.14.2.4-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg">unitus-wallet-v0.14.2.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip">unitus-wallet-v0.14.2.4-linux.zip</a>.
2. Extract the archive with your archive tool.
3. Open a terminal in the folder with the extracted files.
4. Make the program file executable: `chmod +x <program-file>`.
5. Start the program: `./<program-file>`.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```bash
sha256sum unitus-wallet-v0.14.2.4-linux.zip
```

