# Linux CLI Cheat Sheet (Beginners & Networking)

A quick, copy-paste reference covering essential Linux terminal commands for everyday navigation, file management, permissions, system monitoring, and **networking troubleshooting**.

---

## 1. Navigation & File Management

| Command | What It Does | Example |
| :--- | :--- | :--- |
| `pwd` | Prints your current directory path | `pwd` |
| `ls -la` | Lists all files (including hidden) with permissions and sizes | `ls -la` |
| `cd` | Changes directory (`cd ..` goes up one level, `cd ~` goes home) | `cd /var/log` |
| `mkdir -p` | Creates a folder (and parent folders if needed) | `mkdir -p projects/demo` |
| `cp` | Copies files (`-r` for directories) | `cp file.txt backup.txt` |
| `mv` | Moves or renames files and folders | `mv old.txt new.txt` |
| `rm` | Deletes a file (`rm -rf` deletes a folder and contents — use carefully) | `rm temp.txt` |
| `touch` | Creates an empty file (or updates its timestamp) | `touch notes.md` |

---

## 2. Viewing, Searching & Text Tools

| Command | What It Does | Example |
| :--- | :--- | :--- |
| `cat` | Displays the entire contents of a short file | `cat notes.md` |
| `less` | Opens a long file for scrollable viewing (press `q` to quit) | `less /var/log/syslog` |
| `head` / `tail` | Shows the first or last 10 lines (`tail -f` watches live logs) | `tail -f app.log` |
| `grep` | Searches for text inside files (`-i` ignores case, `-r` searches folders) | `grep -i "error" app.log` |
| `find` | Finds files by name or pattern | `find . -name "*.md"` |
| `|` (pipe) | Sends the output of one command into another | `ls -la | grep ".txt"` |
| `>` / `>>` | Redirects output to a file (`>` overwrites, `>>` appends) | `echo "hi" >> notes.md` |

---

## 3. Permissions & System Info

| Command | What It Does | Example |
| :--- | :--- | :--- |
| `sudo` | Runs a command with administrator (root) privileges | `sudo apt update` |
| `chmod` | Changes file/script permissions (`+x` makes a script executable) | `chmod +x deploy.sh` |
| `chown` | Changes file owner and group | `sudo chown user:user file` |
| `ps aux` | Lists all running processes | `ps aux | grep python` |
| `top` / `htop` | Live view of CPU, memory, and running processes | `top` |
| `df -h` | Shows available disk space in human-readable format | `df -h` |
| `free -h` | Shows RAM and swap memory usage | `free -h` |
| `history` | Lists previously run commands | `history | grep ssh` |

---

## 4. Networking Troubleshooting Commands

| Command | What It Does | Example |
| :--- | :--- | :--- |
| `ip a` | Shows network interfaces and assigned IP addresses | `ip a` |
| `ip route` | Displays the routing table and default gateway | `ip route` |
| `ping -c 4` | Tests basic reachability and latency to a host | `ping -c 4 8.8.8.8` |
| `traceroute` / `tracepath` | Shows every router hop between you and a destination | `traceroute google.com` |
| `dig` / `nslookup` | Queries DNS records to verify domain resolution | `dig studentstips.com` |
| `ss -tulnp` | Lists open/listening TCP & UDP ports and processes | `ss -tulnp` |
| `curl -I` | Fetches HTTP response headers from a URL | `curl -I https://studentstips.com` |
| `ssh` | Connects securely to a remote server | `ssh user@192.168.1.10` |
| `scp` | Securely copies files over SSH | `scp file.txt user@host:/tmp/` |
| `nc -zv` | Tests if a specific TCP port is open on a host | `nc -zv google.com 443` |

---

## 5. Quick Troubleshooting Workflow

When a website or server isn't responding, check bottom-up:

```bash
# 1. Confirm you have an IP address and default gateway
ip a && ip route

# 2. Check basic internet connectivity (bypasses DNS)
ping -c 4 8.8.8.8

# 3. Verify DNS resolution works
dig google.com +short

# 4. Check if the target port is reachable (e.g., HTTPS port 443)
nc -zv google.com 443

# 5. Inspect the HTTP status code
curl -I [https://google.com](https://google.com)
```

---

> Explore more free guides and career resources at [StudentsTips](https://github.com/studentstips/StudentsTips) | [studentstips.com](https://studentstips.com)
