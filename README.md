# Linux Beginners Setup & Scripts

<p align="left">
  <img src="https://img.shields.io/badge/Shell-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/OS-Debian_%7C_Ubuntu_%7C_Linux_Mint-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
</p>

A lightweight collection of beginner-friendly Bash scripts and shell aliases to streamline package updates, broken-dependency repair, and Snap setup on **Debian** and **Linux Mint**.

## Contents

| File | Purpose |
| :--- | :--- |
| `bash.sh` | Interactive setup script that installs `.bash_aliases` and `.alias/` helpers, then optionally guides Snap installation for Debian or Linux Mint. |
| `.bash_aliases` | Defines convenient `update` and `fix` shell aliases pointing to `~/.alias/`. |
| `.alias/update.sh` | Runs system package updates and upgrades. |
| `.alias/fix.sh` | Fixes broken package states / dependencies. |
| `debian-snap.sh` | Installs `snapd` and `snap-store` on Debian. |
| `mint-snap.sh` | Backs up `nosnap.pref`, installs `snapd`, and installs `snap-store` on Linux Mint. |

## Usage

Review each script before executing, then make the main script executable and run it:

```bash
chmod +x bash.sh
./bash.sh
```

> **Note:** `mint-snap.sh` moves `/etc/apt/preferences.d/nosnap.pref` to `~/Documents/nosnap.backup` so Snap can be installed on Linux Mint.
