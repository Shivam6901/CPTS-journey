# Level 01 Quick Reference

## Nmap (Simple First)
```bash
sudo nmap -sn 192.168.56.0/24     # Find live hosts on Host-Only lab
nmap -sV <TARGET_IP>              # Open ports + software versions
nmap -p- <TARGET_IP>              # Full 65,535 TCP ports (when needed)
```

## Web Fingerprinting
```bash
curl -sI http://<TARGET_IP>/
curl -s http://<TARGET_IP>/ | grep -i generator
whatweb http://<TARGET_IP>/
```

## Offline Exploit Search
```bash
searchsploit <app> <version>
searchsploit -m <ID>              # Copy exploit into current folder
```

## Basic Linux SUID Check
```bash
find / -perm -4000 -type f 2>/dev/null
```
