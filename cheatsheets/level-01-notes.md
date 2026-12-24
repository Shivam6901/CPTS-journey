# Level 01 Cheatsheet ⚡

Quick commands used across DC-1 & Basic Pentesting 1.

```bash
# Find target IP on Host-Only lab
sudo nmap -sn 192.168.56.0/24

# Simple port + version scan
nmap -sV <ip>

# Full TCP scan (when standard ports aren't enough)
nmap -p- <ip>

# Quick web fingerprinting
curl -sI http://<ip>/
curl -s http://<ip>/ | grep -i generator
whatweb http://<ip>/

# Offline exploit search & copy
searchsploit <app> <version>
searchsploit -m <id>

# Linux SUID binaries check
find / -perm -4000 -type f 2>/dev/null
```
