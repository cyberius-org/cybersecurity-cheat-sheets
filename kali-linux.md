# Kali Linux Cheat Sheet: Install and First Tools

> **Only scan/test systems you own or have written permission to test.**

Kali Linux is a free, Debian-based distribution built for penetration testing and security auditing. This sheet covers picking a setup, verifying the download, installing in VirtualBox or WSL, your first hour, and which tools to learn first. Kali ships a numbered snapshot roughly once a quarter (Kali 2026.3 as of Nov 24, 2026), so file names below use `<version>`: replace it with the current release shown on https://www.kali.org/get-kali/ (pick the numbered release, not a Weekly build).

## Contents

- [Pick a setup](#pick-a-setup)
- [Hardware check](#hardware-check)
- [Download the right file](#download-the-right-file)
- [Verify the checksum](#verify-the-checksum)
- [VirtualBox in six steps](#virtualbox-in-six-steps)
- [VirtualBox troubleshooting](#virtualbox-troubleshooting)
- [WSL on Windows](#wsl-on-windows)
- [Mac](#mac)
- [First hour](#first-hour)
- [Tools to learn first](#tools-to-learn-first)
- [Live USB and NetHunter](#live-usb-and-nethunter)
- [Common mistakes](#common-mistakes)

## Pick a setup

| Option | Best if you… | Gain | Catch |
|---|---|---|---|
| Virtual machine (VirtualBox, VMware, UTM) | have 8 GB of RAM or more | separate from your main system; snapshots undo mistakes | limited direct access to hardware; Wi-Fi tests usually need a USB adapter |
| WSL on Windows 10/11 | live in the terminal on Windows | no VM to manage | no direct hardware access; Kali userland only, not Kali's kernel; minimal install |
| Live USB | want Kali on any PC without touching its disk | direct hardware access | changes vanish on reboot unless you add persistence |
| NetHunter (Android) | want to test from a phone | Kali tools on a supported device | full features only on supported rooted devices |
| In the browser (e.g. the CyberBox) | can't or don't want to install anything | no download, no setup | needs an internet connection |

Installing on your disk (incl. dual boot) works too, but the installer can wipe the disk: back up first. Kali itself recommends starting in a VM.

## Hardware check

| What | Where |
|---|---|
| Virtualization on (Windows) | Task Manager → Performance → CPU → "Virtualization: Enabled"; otherwise enable Intel VT-x or AMD-V in BIOS/UEFI |
| Chip (Mac) | Apple menu → About This Mac: "Apple M…" = ARM64 path; "Intel" = amd64 images |
| Disk | at least 20 GB free for Kali, plus room for the download |

| Setup | Minimum (Kali's install guide) |
|---|---|
| Xfce desktop | 2 GB RAM, 20 GB disk (your host OS needs its own share on top) |
| Headless (no desktop) | 128 MB RAM (512 MB recommended), 2 GB disk |
| Resource-heavy apps like Burp Suite | at least 8 GB RAM recommended |

Rule of thumb for a VM next to your normal system: 8 GB works, 16 GB is comfortable. On 4 GB, start with WSL or the browser.

## Download the right file

Download **only** from https://www.kali.org/get-kali/ (skip "Kali Pro" builds, forum mirrors and links under videos).

| Goal | Section on get-kali | File | Size of 2026.3 |
|---|---|---|---|
| Learn in a VM (recommended start) | Pre-built VMs → VirtualBox | `kali-linux-<version>-virtualbox-amd64.7z` | 3.6 GB |
| Install by hand, VM or disk | Installer Images | `kali-linux-<version>-installer-amd64.iso` | 4.7 GB |
| Mac with Apple Silicon | Installer Images → Apple Silicon (ARM64) | `kali-linux-<version>-installer-arm64.iso` | 3.7 GB |
| Boot from USB | Live Boot (torrent only) | `kali-linux-<version>-live-amd64.iso` | 5.5 GB |
| Kali inside Windows | WSL | none: one command | — |

## Verify the checksum

Compare the hash character by character with the value behind the **sum** button on kali.org. These commands only read the file:

```bash
# Linux
sha256sum kali-linux-<version>-virtualbox-amd64.7z
# macOS
shasum -a 256 kali-linux-<version>-virtualbox-amd64.7z
```

```powershell
# Windows (PowerShell)
Get-FileHash .\kali-linux-<version>-virtualbox-amd64.7z -Algorithm SHA256
```

Replace `<version>` with the release you downloaded (e.g. `2026.3`). Command Prompt alternative: `certutil -hashfile <file> sha256`.

| Result | Meaning |
|---|---|
| Hashes match | the file is the one kali.org lists (not corrupted, not swapped) |
| Hashes differ | broken or not Kali's: delete and download again |
| Download served from a mirror | normal; always compare against the value on kali.org |

A hash can't prove the page you copied it from was the real kali.org. For that, check the GPG signature on `SHA256SUMS` with the official Kali key (Windows: Gpg4win, current version).

## VirtualBox in six steps

1. **Install VirtualBox** (free, GPL v3) and make sure Intel VT-x or AMD-V is on in BIOS/UEFI.
2. **Download** `kali-linux-<version>-virtualbox-amd64.7z` from Pre-built VMs (the numbered release, not a Weekly build).
3. **Verify** the SHA256 checksum (above).
4. **Unpack** with `7z x` on Linux or the official 7-Zip app on Windows.
5. **Add the VM:** Machine → Add → select the `.vbox` file → review settings.
6. **Boot and log in** as `kali` / `kali` (default for pre-built images), then update.

**Building from the ISO instead** (Kali's own VM settings):

| Setting | Value |
|---|---|
| Type / version | Linux / Debian (64-bit) |
| Memory | 2048 MB |
| Processors | 2 |
| Disk | VDI, dynamically allocated, 80 GB |
| Video memory | 128 MB, 3D acceleration **off** |

Attach the ISO via "Optical Disk Selector" → Add, press Start, run the installer. It should detect the VM and add guest tools such as `virtualbox-guest-x11` on its own.

## VirtualBox troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| VM slow, freezes or won't start | Hyper-V features compete with VirtualBox | turn off Hyper-V Platform, Virtual Machine Platform and Windows Hypervisor Platform, reboot; Core Isolation / Memory Integrity also use Hyper-V. Turning these off lowers Windows protection: switch them back on when you're done, or use WSL 2 instead |
| Error about VT-x/AMD-V | virtualization off in firmware | enable Intel VT-x or AMD-V in BIOS/UEFI |
| Copy/paste does nothing | shared clipboard off | Devices → Shared Clipboard → Bidirectional |
| Screen won't resize (self-built VM) | guest tools need a reinstall | `sudo apt update && sudo apt install -y --reinstall virtualbox-guest-x11`, then reboot |

WSL 2 runs on Virtual Machine Platform, so in practice you pick VirtualBox **or** WSL 2 for a given work session.

## WSL on Windows

Best for command-line tools on Windows 10/11 when you don't need Wi-Fi or USB hardware. Open Command Prompt **as administrator** (or install the Kali Linux app from the Microsoft Store):

```cmd
wsl --install --distribution kali-linux
```

It starts as a minimal install. Add Kali's traditional default tool set and the Win-KeX desktop (this changes the system):

```bash
sudo apt update && sudo apt install -y kali-linux-large kali-win-kex
kex --win -s
```

## Mac

| Chip | Route |
|---|---|
| Intel | amd64 images; the pre-built VirtualBox route should work as on a PC |
| Apple Silicon (M-series) | pre-built VirtualBox image is amd64 only: download the ARM64 installer and install it in a virtualization app such as UTM (Kali documents the setup) |

## First hour

| Do | How |
|---|---|
| Update the system (changes packages) | `sudo apt update && sudo apt -y full-upgrade` |
| Change the default password | `passwd` |
| Take a snapshot right after the update | VirtualBox: Machine → Take Snapshot |
| Add tool groups later, not everything at once | `kali-tweaks` (desktop images already ship with `kali-linux-default`) |
| Install a single new tool | `sudo apt install` + package name |

**Don't:** add random repositories or PPAs (Kali offers no support for them), install `kali-linux-everything`, or point tools at anything you don't own or have written permission to test.

## Tools to learn first

| Task | Learn first | Add later | Metapackage |
|---|---|---|---|
| Hosts, open ports, service versions | Nmap | RustScan (added in 2026.3)\* | `kali-tools-information-gathering` |
| Web applications | Burp Suite | sqlmap, gobuster, nikto, katana and dalfox (added in 2026.3)\* | `kali-tools-web` |
| Find and run exploits | searchsploit (Exploit-DB) | Metasploit Framework | `kali-tools-exploitation` |
| Password hashes, login tests | John the Ripper | hashcat, Hydra | `kali-tools-passwords` |
| Network traffic | Wireshark | — | `kali-tools-sniffing-spoofing` |
| Wi-Fi audit | aircrack-ng | — | `kali-tools-802-11` |

\* RustScan, katana and dalfox are in the network repositories: if your image doesn't have them, install with `sudo apt install`.

Why this order: almost every lab starts with a scan (Nmap), many targets are web apps (Burp Suite), searchsploit turns service versions into known vulnerabilities, and Wi-Fi tools need a compatible wireless adapter. Full catalog: https://www.kali.org/tools/

**Suggested learning path:**

1. Terminal: OverTheWire Bandit, level 0: `ssh -l bandit0 -p 2220 bandit.labs.overthewire.org` (password `bandit0`).
2. Scanning: a second VM you own on a host-only network, scanned from Kali.
3. Web apps: PortSwigger Web Security Academy (free).
4. Whole machines: lab platforms where scanning, web testing and exploitation come together.

## Live USB and NetHunter

You need real hardware mostly for Wi-Fi testing; for everything else a VM is enough.

**Live USB:**

- 8 GB+ drive, the Live image (torrent only), Etcher or Rufus to write it.
- Antivirus alerts while writing are expected (Kali's tools get flagged).
- Boot: pick the drive in the one-time boot menu, or set USB first in BIOS/UEFI. Still won't start? Secure Boot may need to be switched off.
- Changes are lost on reboot unless you add a persistence partition; heavy disk I/O runs slower.

**NetHunter editions (by phone):**

| Phone | Edition |
|---|---|
| Unrooted, unmodified | NetHunter Rootless |
| Rooted, custom recovery | NetHunter Lite (no custom kernel) |
| Rooted, supported device with NetHunter kernel | full NetHunter (only edition with Wi-Fi injection and HID attacks) |

## Common mistakes

- **Downloading from anywhere but kali.org**, or skipping the checksum.
- **Keeping the default `kali` / `kali` password.**
- **Installing on bare metal first**: the installer can wipe the disk.
- **Running VirtualBox with Hyper-V features on** (slow or frozen VM).
- **Expecting WSL to see Wi-Fi or USB hardware.**
- **Installing `kali-linux-everything`** or adding third-party repositories.
- **Skipping snapshots**: a snapshot rolls back in seconds instead of a reinstall.
- **Testing networks you don't own** (café Wi-Fi, a company site outside a bug bounty scope). "Not understanding what you were doing" won't work as an excuse.

---

Full guide with explanations: https://cyberius.org/blog/kali-linux-install-tools/
