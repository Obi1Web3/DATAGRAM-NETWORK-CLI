<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=2800&pause=700&color=39FF14&center=true&vCenter=true&width=700&lines=root%40obi1web3%3A~%24+cd+DATAGRAM-NETWORK-CLI;Loading+node+diagnostics;Checking+telemetry;Node+readiness+scan." alt="Datagram Network CLI" />

# Datagram Network — Node Setup & Readiness CLI

[![Network](https://img.shields.io/badge/Datagram-Alpha_Testnet-00C853?style=for-the-badge)](https://github.com/Obi1Web3/DATAGRAM-NETWORK-CLI)
[![Category](https://img.shields.io/badge/DePIN-Web3_Infrastructure-2962FF?style=for-the-badge)](https://github.com/Obi1Web3/DATAGRAM-NETWORK-CLI)
[![Release](https://img.shields.io/badge/Release-v0.2.0--alpha-orange?style=for-the-badge)](https://github.com/Obi1Web3/DATAGRAM-NETWORK-CLI/releases)
[![License](https://img.shields.io/github/license/Obi1Web3/DATAGRAM-NETWORK-CLI?style=for-the-badge)](LICENSE)

**CLI setup guide, automated PowerShell node readiness diagnostics, and telemetry verification scripts for Datagram Network node operators.**

</div>

---

## Overview

This repository provides a repeatable way to prepare, verify, and monitor a **Datagram Network** node. It includes a Linux Bash readiness checker, a Windows PowerShell diagnostic script, and a step-by-step setup guide for the Early Alpha testnet.

The goal is simple: catch missing dependencies, insufficient resources, blocked ports, and unreachable telemetry **before** you start the node.

## Quick Start & Automated Diagnostics

Run the pre-flight node readiness check on an **Ubuntu/Linux VPS** or **Windows** machine.

**Linux / Ubuntu VPS (Bash):**

```bash
git clone [https://github.com/Obi1Web3/DATAGRAM-NETWORK-CLI.git](https://github.com/Obi1Web3/DATAGRAM-NETWORK-CLI.git)
cd DATAGRAM-NETWORK-CLI
./scripts/check-datagram-node.sh
```

**Windows (PowerShell):**

```powershell
git clone [https://github.com/Obi1Web3/DATAGRAM-NETWORK-CLI.git](https://github.com/Obi1Web3/DATAGRAM-NETWORK-CLI.git)
cd DATAGRAM-NETWORK-CLI
.\scripts\check-datagram-node.ps1
```

### Sample Diagnostic Output

```text
[✓] OS & Environment Check   : Windows / PowerShell Verified
[✓] CPU & Memory Allocation  : Meets Datagram Alpha Specs
[✓] Network & Port Check     : Inbound/Outbound Connectivity Reachable
[✓] Runtime & CLI Check      : Dependencies Installed & Ready
[✓] Telemetry Endpoint       : Datagram Alpha Testnet Reachable
-----------------------------------------------------------------------
STATUS: NODE READY FOR DEPLOYMENT
```

---

## Datagram Network — Node Setup Guide (Early Alpha)

Datagram is an AI-powered Hyper-Fabric Network that connects DePINs (Decentralized Physical Infrastructure Networks), enabling real-time data processing and intelligent bandwidth allocation across industries such as telecom, gaming, and AI.

This guide helps you install and run the **Datagram Node CLI** as an **Early Alpha Tester**.

### Minimum System Requirements

| Component | Requirement |
| --------- | ----------- |
| CPU       | 4 Cores     |
| RAM       | 4 GB        |

### Before You Install

- A Linux VPS running Ubuntu 20.04 or newer
- Basic terminal access
- Discord, Telegram, and X accounts
- A Datagram Dashboard account
- Your Datagram API key from **Wallet → Licenses**

## Step-by-Step Installation

### 1. Complete Community Tasks

- Follow [@DGramNetwork](https://x.com/DGramNetwork) on X and like or repost the Alpha Testnet video.
- Join the [Telegram group](https://t.me/datagramnetwork).
- Join the [Discord server](https://discord.gg/dcM6PF33fu).
- Run your node before submitting the Early Alpha Tester form.

### 2. Register Your Account

- Create or sign in to your Datagram Dashboard account.
- Go to **Wallet → Licenses**.
- Copy your API key.

### 3. Update Packages and Install `screen`

```bash
sudo apt update && sudo apt install screen -y
```

### 4. Install the Datagram CLI

```bash
wget [https://github.com/Datagram-Group/datagram-cli-release/releases/latest/download/datagram-cli-x86_64-linux](https://github.com/Datagram-Group/datagram-cli-release/releases/latest/download/datagram-cli-x86_64-linux) && \
sudo mv datagram-cli-x86_64-linux /usr/local/bin/datagram-cli && \
sudo chmod +x /usr/local/bin/datagram-cli
```

Verify the installation:

```bash
datagram-cli --version
```

### 5. Run the Node

Replace `YOUR_API_KEY` with the key from your dashboard:

```bash
screen -dmS datagram datagram-cli run -- -key YOUR_API_KEY
```

### 6. Check Node Logs

```bash
screen -r datagram
```

To detach without stopping the node, press `Ctrl + A`, then `D`.

### 7. Windows and macOS

Use the PowerShell diagnostic script on Windows:

```powershell
.\scripts\check-datagram-node.ps1
```

For macOS, run the equivalent commands from the Bash section in a terminal, replacing the Linux binary with the macOS build from the official releases page.

### 8. Confirm Participation

Submit the Early Alpha Tester form with your X and Discord details after your node has been running successfully.

## Rewards

- Your node begins earning points after roughly six hours of uptime.
- Keep it running continuously to maximize rewards.

## FAQ

**Where do I find the API key?**

Dashboard → **Wallet** → **Licenses**.

**Does the node need to run 24/7?**

Yes, continuous uptime is recommended for optimal rewards.

**The diagnostic script reports a failed port check. What should I do?**

Confirm your VPS firewall and provider security group allow the required inbound and outbound traffic.

**The CLI cannot reach telemetry. What should I check?**

Verify outbound connectivity, DNS resolution, and that you are using a supported region.

## Official Documentation

- [Datagram local machine setup — Ubuntu/Linux](https://doc.datagram.network/setup-datagram/partner-substrate-setup/local-machine-ubuntu-linux)

## Security Notes

- Never commit your API key to the repository.
- Do not paste your key into screenshots, issues, or pull requests.
- Treat the Early Alpha testnet as experimental software.
- Run the node only on infrastructure you control.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request with a clear description.

## License

See the [LICENSE](LICENSE) file for details.
