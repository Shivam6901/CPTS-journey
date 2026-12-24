# Level 1 commands

```bash
# find target IP on host-only network
sudo nmap -sn 192.168.56.0/24

# basic port + version scan
nmap -sV <ip>

# check full tcp ports if nothing interesting shows up
nmap -p- <ip>

# quick web tech check
curl -sI http://<ip>/
whatweb http://<ip>/

# offline exploit search
searchsploit <name> <version>
searchsploit -m <id>

# SUID binaries
find / -perm -4000 -type f 2>/dev/null
```
