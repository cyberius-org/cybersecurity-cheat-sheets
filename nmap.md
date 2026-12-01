# Nmap Cheat Sheet

> **Only scan/test systems you own or have written permission to test.**

Nmap finds which hosts are up, which ports are open, which services and versions answer, and roughly which OS a host runs. This sheet groups the commands you'll use most by task, then shows how to read the output.

Replace `target` with an IP address or hostname from your own lab. Examples use `192.168.56.0/24`, a range VirtualBox host-only networks commonly use.

## Contents

- [Before you start](#before-you-start)
- [Commands by task](#commands-by-task)
- [A three-pass first scan](#a-three-pass-first-scan)
- [Read the output](#read-the-output)
- [The six port states](#the-six-port-states)
- [Beginner-friendly NSE scripts](#beginner-friendly-nse-scripts)
- [Nmap, Zenmap or an online scanner](#nmap-zenmap-or-an-online-scanner)
- [Common mistakes](#common-mistakes)

## Before you start

| Check | How |
|---|---|
| Is Nmap installed? | `nmap --version` (usually preinstalled on Kali) |
| Install on Kali | `sudo apt install nmap` |
| Zenmap (GUI) on Kali | `sudo apt install zenmap` |
| Zenmap on other Linux (since 7.99) | `pip install zenmap-*.whl` |
| Windows / macOS | installer / disk image from nmap.org (Zenmap included) |
| Options summary | `nmap` with no arguments |

**Windows:** paste the commands into PowerShell but leave out `sudo`. If `-sS`, `-sU` or `-O` complain about privileges, open the terminal as administrator (required when Npcap was installed in admin-only mode).

**Practice target:** `scanme.nmap.org` is run by the Nmap Project for learners. A few scans a day is fine; don't hammer it, and it's not a target for SSH brute-force tools. Keep long scans and NSE practice in your own lab.

## Commands by task

### Discover hosts

| I want to… | Command | Good to know |
|---|---|---|
| See which hosts are up | `nmap -sn 192.168.56.0/24` | no port scan after discovery; `/24` = 256 addresses; older guides call it `-sP` |
| Scan a host that ignores pings | `nmap -Pn target` | skips discovery, treats every address as up; slow on ranges with many offline hosts |

### Choose ports

| I want to… | Command | Good to know |
|---|---|---|
| Default port scan | `nmap target` | the 1,000 most common TCP ports |
| Specific ports | `nmap -p 22,80,443 target` | ranges work too: `-p 1-1024` |
| Every TCP port | `nmap -p- target` | ports 1–65,535; slower, best in your own lab |
| Quick scan | `nmap -F target` | 100 most common ports instead of 1,000 |

### Scan types

| I want to… | Command | Good to know |
|---|---|---|
| Fast, stealthier TCP scan | `sudo nmap -sS target` | SYN ("half-open"); default when you have raw-packet privileges |
| Scan without admin rights | `nmap -sT target` | full TCP connect; default without privileges; slower, more likely to be logged |
| UDP services (DNS, SNMP, DHCP) | `sudo nmap -sU --top-ports 100 target` | much slower than TCP; `open\|filtered` is common |

### Identify what's running

| I want to… | Command | Good to know |
|---|---|---|
| Services and versions | `nmap -sV target` | product names and versions you can look up |
| Guess the OS | `sudo nmap -O target` | fingerprints the TCP/IP stack; needs privileges; an estimate |
| Default scripts | `nmap -sC target` | same as `--script=default`; some are considered intrusive |
| "Everything" at once | `sudo nmap -A target` | `-O` + `-sV` + `-sC` + `--traceroute`; **never without permission** |

### Timing and output

| I want to… | Command | Good to know |
|---|---|---|
| Speed things up | `nmap -T4 target` | templates `-T0` (paranoid) to `-T5` (insane); `-T3` is the default |
| Save results | `nmap -oA lab-scan target` | normal + XML + grepable at once; `-oN` = text only, `-oX` = XML for other tools |
| See why a port got its state | `nmap --reason --open target` | `--reason` shows the deciding response; `--open` hides closed/filtered |

Timing tip from the Reference Guide: `-T4` for reasonably modern and reliable networks; `-T5` trades some accuracy for speed.

## A three-pass first scan

Wide and light first, narrow and detailed last. Sends far fewer probes than `-A` against a whole subnet.

```bash
# Pass 1 - who's up?
nmap -sn 192.168.56.0/24
# Pass 2 - what's open?
sudo nmap -sS -p- -T4 192.168.56.110
# Pass 3 - what's running? (save output: it becomes your notes)
sudo nmap -sV -O -p 22,80,443,5432 -oA lab 192.168.56.110
```

- In pass 3, port 443 is listed on purpose even though it's closed: OS detection is far more effective with at least one open **and** one closed TCP port.
- Over the internet, run pass 3 with a short port list against `scanme.nmap.org`; keep full-range scans for your own lab.

## Read the output

Illustrative result (not a captured scan): an Ubuntu 24.04 VM scanned from Kali.

```text
$ sudo nmap -sV -O 192.168.56.110
Host is up (0.00038s latency).
Not shown: 997 closed tcp ports (reset)
PORT     STATE    SERVICE    VERSION
22/tcp   open     ssh        OpenSSH 9.6p1 Ubuntu 3ubuntu13.5 (Ubuntu Linux; protocol 2.0)
80/tcp   open     http       nginx 1.24.0 (Ubuntu)
5432/tcp filtered postgresql
MAC Address: 08:00:27:5B:21:9E (Oracle VirtualBox virtual NIC)
Running: Linux 4.X|5.X
OS details: Linux 4.15 - 5.19
Network Distance: 1 hop
```

Ask four questions of every result:

| Question | Where to look | In this example |
|---|---|---|
| Is it on my network? | `Network Distance`, latency, `MAC Address` line (only shown for your local segment) | 1 hop, sub-millisecond, 08:00:27 = VirtualBox NIC |
| What's listening? | `open` rows + `VERSION` (from `-sV`) | OpenSSH on 22, nginx on 80; 997 ports answered with a reset and are folded into `Not shown` |
| What's blocked? | `filtered` rows | 5432: probes vanish, probably at a firewall. "postgresql" is only the registered service name; Nmap never spoke to it |
| What OS? | `OS details` | `Linux 4.15 - 5.19` is the closest match, but Ubuntu 24.04 shipped with kernel 6.8: family right, version off. Treat `-O` as a hint |

**Next step:** the versions are your to-do list. Match them against advisories and CVE records. Distributions often backport security fixes without changing the upstream version number, so a banner is a lead to verify, not proof of a vulnerability.

## The six port states

| State | Meaning | What to do next |
|---|---|---|
| `open` | an application is actively accepting connections | identify it with `-sV` |
| `closed` | reachable and answering, but nothing listens | proves the host is up and the port isn't filtered |
| `filtered` | packet filtering stops probes; Nmap can't tell if it's open | note where you scanned from; try another network segment |
| `unfiltered` | reachable, open/closed unknown; only from an ACK scan (`-sA`) | rescan with a SYN or connect scan |
| `open\|filtered` | can't tell open from filtered; common with UDP | confirm with `-sV` |
| `closed\|filtered` | can't tell closed from filtered; only from the idle scan (`-sI`) | safe to ignore as a beginner |

The same port can read `open` from inside the network and `filtered` from the internet. Always record where you scanned from.

## Beginner-friendly NSE scripts

The Nmap Scripting Engine (NSE) runs Lua scripts on top of a scan. Pick scripts by category and by the service you actually found; start with ones tagged `safe`.

```bash
# One script: list the SSH server's algorithms (needs -v, otherwise you only get counts)
nmap -v --script ssh2-enum-algos -p 22 192.168.56.110
# Boolean selection: only scripts in BOTH the default and safe categories
nmap --script "default and safe" -p 22,80 192.168.56.110
```

- `ssh2-enum-algos` (categories `safe`, `discovery`): with `-v` it lists key-exchange, host-key, encryption, MAC and compression algorithms; handy for spotting outdated settings on your own server.
- `"default and safe"` skips the default scripts considered intrusive.
- "Safe" lowers risk without removing it, and scripts are not run in a sandbox: run third-party scripts only if you trust the author or have read the code.

## Nmap, Zenmap or an online scanner

| | Nmap (CLI) | Zenmap | Online port scanner |
|---|---|---|---|
| Scans from | your machine | your machine (runs Nmap) | someone else's server |
| Sees your LAN | yes | yes | no, only what's reachable from the internet |
| Depth | all options, NSE, every output format | Nmap's options via profiles and a command creator | depends on the service |
| Best for | labs, inventory, pentest recon, scripting | learning flags, comparing scans over time | checking what your router exposes |

Point online scanners only at addresses that are yours.

## Common mistakes

- **Running `-A` against a whole subnet.** Slow and noisy; the default scripts include intrusive ones. Use the three passes instead.
- **Reading `filtered` as "a service is running".** It means "unknown".
- **Trusting `-O` and version banners as facts.** They are leads; verify before reporting a vulnerability.
- **Running `-O` with no closed port in the list.** OS detection gets less reliable.
- **Using `ssh2-enum-algos` without `-v`.** You get counts, not the algorithm names.
- **Forgetting to save output.** `-oA` files double as notes, feed the pentest report, and let defenders search last week's results when an advisory lands.
- **Scanning shared networks without asking.** A landlord's Wi-Fi, an office, a campus or a cloud provider's ranges belong to someone else.

---

Full guide with explanations: https://cyberius.org/blog/nmap-commands-cheat-sheet/
