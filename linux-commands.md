# Linux Commands Cheat Sheet

The Linux commands you actually type on a Debian, Ubuntu or Kali server, grouped by the question each one answers. The running example: an nginx web shop in `/var/www/shop` returns "502 Bad Gateway", and you log in as `admin`, a regular account that may use `sudo`.

Code blocks contain only commands, ready to copy. Addresses such as 192.0.2.x, 198.51.100.x and 203.0.113.x are reserved for documentation.

## Contents

- [At a glance](#at-a-glance)
- [First minute on a server](#first-minute-on-a-server)
- [Find files and text](#find-files-and-text)
- [Read a log file](#read-a-log-file)
- [Pipes and redirects](#pipes-and-redirects)
- [Change files safely](#change-files-safely)
- [Permissions and users](#permissions-and-users)
- [Services and processes](#services-and-processes)
- [Network](#network)
- [Packages (apt)](#packages-apt)
- [Double-check before Enter](#double-check-before-enter)
- [Read-only security review](#read-only-security-review)
- [macOS differences](#macos-differences)

## At a glance

| Question | Commands |
|---|---|
| Where am I and what is this machine? | `whoami`, `hostname`, `uname -r`, `uptime`, `df -h`, `free -h` |
| Where's the file I need? | `pwd`, `ls -la`, `cd`, `find`, `grep -r`, `du -sh` |
| What does the log say? | `tail`, `less`, `grep`, `awk`, `cut`, `sort`, `uniq -c`, `wc -l` |
| How do I change it without breaking it? | `cp`, `mv`, `mkdir -p`, `nano`, `vim`, `ln -s`, `tar` |
| Who's allowed to do what? | `ls -l`, `chmod`, `chown`, `id`, `sudo -l`, `usermod -aG` |
| Is the service up? | `systemctl`, `journalctl`, `ps`, `top`, `kill` |
| Is it listening and reachable? | `ss -tulpn`, `curl -I`, `ip a`, `ping`, `dig` |
| Is the software current? | `apt update`, `apt list --installed`, `apt upgrade`, `apt install` |
| How do I chain and save results? | `\|`, `>`, `>>`, `2>`, `2>/dev/null`, `tee` |
| Help! | `man`, `--help`, Tab completion, Ctrl+R history search |

## First minute on a server

None of these change anything. A full disk alone can take a site down, so `df -h` belongs here.

| Command | Tells you | Example |
|---|---|---|
| `ssh` | opens a shell on the remote machine; check the key fingerprint on first contact | `ssh -l admin 203.0.113.10` |
| `whoami`, `id` | your account and its groups | `id` |
| `sudo -l` | which commands you may run as root | `sudo -l` |
| `hostname`, `uname -r` | machine name, kernel version (compare it with advisories) | `uname -r` |
| `uptime` | time since boot, users, load averages | `uptime` |
| `df -h` | disk usage per file system | `df -h /` |
| `free -h` | RAM and swap | `free -h` |
| `history` | what was typed on this account before you | `history \| tail -5` |

## Find files and text

Paths starting with `/` are absolute; `~` is your home, `..` the parent. Dot files (`.env`, `.ssh`, `.bash_history`) are hidden from a plain `ls`, and that's where secrets tend to sit, so use `ls -la`.

| Task | Command |
|---|---|
| Change directory / print it (`cd -` jumps back) | `cd /var/www/shop`, `pwd` |
| List everything, incl. dot files | `ls -la` |
| Human-readable sizes | `ls -lh /var/log/nginx/access.log.1` |
| All regular files below a directory | `find /var/www/shop -type f` |
| Directories only | `find /var/www/shop -type d` |
| By name (keep the quotes; `-iname` ignores case) | `find /var/www/shop -name "*.conf"` |
| Files over 500 MB | `sudo find /var/log -type f -size +500M` |
| Changed in the last 120 minutes (`-mtime` = days) | `find /var/www/shop -mmin -120` |
| Biggest directories last | `sudo du -sh /var/log/* \| sort -h \| tail -3` |
| Search inside files, with line numbers | `grep -rn "8080" /var/www/shop` |
| Files containing a text | `grep -rl "text" /path` |
| Ignore case | `grep -i "db_host" config/app.env` |
| Lines that do **not** match | `grep -v "^DB_" config/app.env` |
| Full path of a program | `which curl` |

**Shell rules that trip people up:**

- Case matters: `config/App.env` and `config/app.env` are different files; `LS` isn't a command.
- Wildcards expand before the command runs: `ls config/*.conf`; `?` is one character, so `ls /var/log/nginx/access.log.?` matches `access.log.1` but not `access.log.10`.
- Tab completes paths, Ctrl+R searches history, `alias ll='ls -la'` saves keystrokes for the session.
- Ctrl+C stops a command, Ctrl+Z pauses it (`fg` resumes), Ctrl+D on an empty line closes the shell (on SSH: logs you out).

## Read a log file

On Debian/Ubuntu, nginx logs are readable only by root, `www-data` and the `adm` group. Work on a copy in your home directory:

```bash
cd ~
sudo cp /var/log/nginx/access.log .
sudo chown admin: access.log
# status codes, how many of each, biggest first ($9 = status in nginx "combined" format)
awk '{print $9}' access.log | sort | uniq -c | sort -nr
# for the 502s only: which URL ($7 = requested path)
grep '" 502 ' access.log | awk '{print $7}' | sort | uniq -c
```

- `sort` before `uniq -c` is not optional: `uniq` only merges repeats on **neighboring** lines.
- Swap `$9` for `$1` to rank client IPs instead.
- Permanent fix for log access (from your next login): `sudo usermod -aG adm admin`.

| Task | Command |
|---|---|
| Last N lines (`head` = first) | `tail -n 1 access.log` |
| Follow live (Ctrl+C stops) | `sudo tail -f /var/log/nginx/error.log` |
| Scroll (`/text` search, `G` end, `q` quit) | `less access.log` |
| Count matching lines | `grep -c '" 502 ' access.log` |
| Matches with line numbers | `grep -n "wp-login" access.log` |
| Count lines | `wc -l access.log` |
| Split on a delimiter, keep a field | `cut -d' ' -f9 access.log \| sort \| uniq -c \| sort -nr \| head -2` |

Error messages in another language? Prefix the command: `LC_ALL=C ls /var/www/shop/backup` gives the original English wording.

## Pipes and redirects

| Syntax | Does | Example |
|---|---|---|
| `\|` | hands output to the next command | `history \| tail -5` |
| `<` | feeds a file to a command's input | `wc -l < access.log` |
| `>` | saves output, **replacing** the file | `grep '" 502 ' access.log > errors-502.txt` |
| `>>` | appends | `date >> incident-notes.txt` |
| `tee -a` | shows output **and** appends it | `grep -c '" 502 ' access.log \| tee -a incident-notes.txt` |
| `2>` | saves error messages (stream 2) | `ls /var/www/shop/backup 2> ls-errors.txt` |
| `2>/dev/null` | throws errors away | `find / -name "nginx.conf" 2>/dev/null` |
| `> file 2>&1` | output and errors into one file | `sudo nginx -t > check.txt 2>&1` |

## Change files safely

Copy before you edit, then run the service's own syntax check before reloading (`sudo nginx -t` for nginx).

| Task | Command |
|---|---|
| Copy, ask before overwriting (`-r` for directories) | `sudo cp -i config/upstream.conf config/upstream.conf.bak` |
| Edit (nano: Ctrl+O save, Ctrl+X exit; vim: `i`, Esc, `:wq` / `:q!`) | `sudo nano config/upstream.conf` |
| Move/rename (`-n` never overwrites) | `sudo mv config/upstream.conf.bak /root/` |
| Create directory and parents | `mkdir -p ~/incident/2026-11-24` |
| Empty file / refresh timestamp | `touch ~/incident/2026-11-24/notes.txt` |
| Print a short file | `cat config/upstream.conf` |
| Symbolic link (how Debian's nginx enables sites) | `sudo ln -s /etc/nginx/sites-available/shop /etc/nginx/sites-enabled/` |
| Pack a `.tar.gz` (run from `/var/www`: `cd /var/www` first) | `sudo tar -czf ~/shop-backup.tar.gz shop/` |
| List an archive (`-xzf` unpacks) | `tar -tzf ~/shop-backup.tar.gz \| head -3` |
| Delete, asking per file (**destructive**, no trash) | `rm -i ~/incident/2026-11-24/notes.txt` |
| Remove an empty directory | `rmdir ~/incident/2026-11-24` |
| Identify content regardless of extension | `file deploy.sh` |

## Permissions and users

`ls -l` shows e.g. `-rw-r-----`: type, then read/write/execute for owner, group, others. Each digit = read 4 + write 2 + execute 1.

| Mode | Letters | Typical use |
|---|---|---|
| `755` | `rwxr-xr-x` | scripts and directories everyone may use |
| `644` | `rw-r--r--` | ordinary files |
| `640` | `rw-r-----` | config read by the web server's group |
| `600` | `rw-------` | private keys, password files |
| `700` | `rwx------` | a directory only you enter, e.g. `~/.ssh` |

On directories: no `x` = can't `cd` in; no `r` = can't list names; adding/deleting files needs `w` and `x`.

**Find and fix a world-writable config:**

```bash
cd /var/www/shop
find /var/www/shop -type f -perm -0002
ls -l config/app.env
sudo chown root:www-data config/app.env
sudo chmod 640 config/app.env
find /var/www/shop -type f -perm -0002 | wc -l
```

| Task | Command |
|---|---|
| Let the owner run a script | `chmod u+x deploy.sh` |
| Change owner and group (needs root; only folders the app must write to, never the whole site) | `sudo chown -R www-data:www-data public/uploads/` |
| Run one command as root | `sudo systemctl reload nginx` |
| Full root shell (type `exit` when done) | `sudo -i` |
| Create a user with home directory | `sudo useradd -m -s /bin/bash dana` |
| Set that user's password | `sudo passwd dana` |
| Add to a supplementary group (keep the `-a`!) | `sudo usermod -aG www-data dana` |
| Change your own password | `passwd` |

On Kali, root has no password by default, so `su -` fails there and `sudo -i` is the way in.

## Services and processes

| Task | Command |
|---|---|
| State, PID, memory, newest log lines | `systemctl status nginx` |
| Units that failed to start | `systemctl --failed` |
| One unit's log (`-f` follows live) | `sudo journalctl -u nginx --since "30 min ago"` |
| Re-read configuration (`restart` = stop + start) | `sudo systemctl reload nginx` |
| Start at every boot and now | `sudo systemctl enable --now nginx` |
| Processes sorted by memory | `ps aux --sort=-%mem \| head -4` |
| PIDs and command lines by name | `pgrep -a nginx` |
| Live view (`M` sort by memory, `q` quit) | `top` |
| Ask a process to stop (SIGTERM; `kill -9` forces) | `sudo kill 2214` |

## Network

| Task | Command |
|---|---|
| Listening TCP/UDP sockets with owning process | `sudo ss -tulpn` |
| Older equivalent (needs the `net-tools` package on current Debian/Ubuntu) | `netstat -tulpn` |
| HTTP response headers only | `curl -I https://example.com` |
| Download under its own name, follow redirects, fail on HTTP errors | `curl -fLO https://cdimage.kali.org/current/SHA256SUMS` |
| Interfaces and addresses, one line each | `ip -br a` |
| Routing table, default gateway | `ip r` |
| Send N echo requests and stop | `ping -c 3 example.com` |
| Short DNS answer | `dig +short example.com MX` |
| Copy a file over SSH | `scp -o User=admin 203.0.113.10:~/shop-backup.tar.gz .` |

`ss` only sees sockets on your own machine. Checking another host's ports is a job for Nmap, and only on hosts you're allowed to scan.

## Packages (apt)

Debian, Ubuntu and Kali. Install only from your distribution's official repositories.

| Task | Command |
|---|---|
| Refresh package lists (installs nothing) | `sudo apt update` |
| Installed version of a package | `apt list --installed 2>/dev/null \| grep ^nginx` |
| What an upgrade would change | `apt list --upgradable` |
| Install updates without removing packages | `sudo apt upgrade` |
| Upgrade that may remove packages (read the list) | `sudo apt full-upgrade` |
| Install | `sudo apt install htop` |
| Package details | `apt show nginx` |
| Uninstall incl. config files (`autoremove` drops unused deps) | `sudo apt purge htop` |

`apt` is for the keyboard; `apt-get` / `apt-cache` keep backward compatibility, so use them in scripts.
Fedora / RHEL use DNF: `sudo dnf install packagename`, `dnf search keyword`, `sudo dnf remove packagename`.

## Double-check before Enter

| Command | What can go wrong | Safer habit |
|---|---|---|
| `rm -rf path` | recursive, never prompts, no trash; a stray space in `rm -rf /var/www/shop /old` deletes the live site | `ls` with the exact same argument first; `rm -I` asks once |
| `command > file` | the shell empties the file first: `sort access.log > access.log` leaves an empty log | write to a new file; `set -o noclobber` |
| `cp` / `mv` onto an existing name | silent replace | `cp -i`, `mv -i`, `mv -n` |
| `chmod -R 777` | everyone gets read/write/execute on everything below | grant only the right that's needed (e.g. `640`) |
| `dd of=/dev/…`, `mkfs` | wrong device name = erased disk | check names with `lsblk`, then again |
| `usermod -G group user` | without `-a`, drops all other supplementary groups, `sudo` included | always `usermod -aG` |
| `kill -9` | SIGKILL can't be caught; no cleanup | plain `kill` first |
| `systemctl stop ssh`, `reboot`, firewall changes over SSH | can lock you out | know your way back in (provider console) |
| `curl … \| sh` | runs an unread script, often as root | download, read, then run |

## Read-only security review

| Question | Command | Healthy result |
|---|---|---|
| Which programs run with owner's rights (SUID)? | `find / -perm -4000 -type f 2>/dev/null` | short, familiar list (`passwd`, `sudo`, `su`, …) |
| Which files can every user modify? | `find / -xdev -type f -perm -0002 2>/dev/null` | nothing under `/etc`, `/var/www`, script folders; fix with `chmod o-w` |
| Are password hashes protected? | `ls -l /etc/passwd /etc/shadow` | `/etc/shadow` has no `r` for others |
| Anything listening that shouldn't be? | `sudo ss -tulpn` | only ports you can justify; otherwise `sudo systemctl stop name` + `sudo systemctl disable name` (never stop `ssh` on a box you reach over SSH) |
| Someone guessing SSH passwords? | `sudo journalctl -u ssh --since today \| grep -c "Failed password"` | a low number |
| Did any of them get in? | `sudo journalctl -u ssh --since today \| grep "Accepted"` | only logins you expect |
| What changed in the last hour? | `sudo find /etc /var/www -type f -mmin -60` | only files you edited |
| What runs on a schedule? | `crontab -l`, `sudo ls /etc/cron.d /etc/cron.daily`, `systemctl list-timers` | jobs you can explain |
| Is this download genuine? | `sha256sum -c SHA256SUMS --ignore-missing` | `OK` for each file you have |

Failed SSH logins per IP (counts from the right, so `$(NF-3)` is always the address):

```bash
sudo journalctl -u ssh --since today | grep "Failed password" | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head
```

Where rsyslog still writes `/var/log/auth.log`: `sudo grep "Failed password" /var/log/auth.log`.

Run audits only on your own machines, your lab, or systems whose owner authorized you in writing.

## macOS differences

| On Linux | On macOS (BSD tools) |
|---|---|
| `ip a`, `ss -tulpn` | `ifconfig`, `netstat -an` or `lsof -i` |
| `free -h`, `systemctl`, `journalctl` | Activity Monitor, `launchctl`, `log` |
| `apt` | none built in; third-party managers such as Homebrew |
| `sha256sum` | `shasum -a 256` |
| case-sensitive file names | case-insensitive by default |

---

Full guide with explanations: https://cyberius.org/blog/linux-commands-cheat-sheet/
