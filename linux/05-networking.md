# Linux Notes · Phase 5: Networking

[◀ Previous: Processes, Services & System Monitoring](04-processes-services-and-system-monitoring.md) · [⬅ Back to index](README.md) · [Next: Advanced (Boot, Storage, Kernel, Performance) ▶](06-advanced.md)

### Networking Commands (Old vs New)

| Task | Old (net-tools) | New (iproute2) |
|---|---|---|
| IP addresses | `ifconfig` | `ip a` |
| Routes | `route -n` | `ip r` |
| Open ports | `netstat -tulnp` | `ss -tulnp` |
| ARP | `arp -a` | `ip neigh` |

`-tulnp` = TCP, UDP, Listening, Numeric, Process.

### Troubleshooting Connectivity

Work up the layers:

1. `ip a`: is the interface up and does it have an IP?
2. `ping gateway`, then `ping 8.8.8.8`: L3 reachability
3. `ping google.com`: DNS (if the IP works but the name doesn't, it's DNS)
4. `traceroute` / `tracepath` / `mtr`: where it breaks
5. `telnet host port` / `nc -zv host port`: is the port open?
6. `curl -v http://host`: application layer
7. Check the firewall (`iptables -L`, `firewall-cmd`, `ufw status`)

> 💡 **Remember:** Bottom-up: Interface → Gateway → Internet → DNS → Port → App.

### DNS Files and Commands

- `/etc/hosts`: local static name mapping (checked first by default)
- `/etc/resolv.conf`: DNS servers
- `/etc/nsswitch.conf`: lookup order (`hosts: files dns`)
- Tools: `dig domain`, `nslookup domain`, `host domain`

### Common Ports

| Port | Service | Port | Service |
|---|---|---|---|
| 22 | SSH | 443 | HTTPS |
| 21 | FTP | 3306 | MySQL |
| 23 | Telnet | 5432 | PostgreSQL |
| 25 | SMTP | 6379 | Redis |
| 53 | DNS | 8080 | Alt-HTTP |
| 80 | HTTP | 2049 | NFS |
| 123 | NTP | 161 | SNMP |

### SSH Key Authentication

```bash
ssh-keygen -t ed25519           # generate key pair
ssh-copy-id user@host           # put pub key in remote ~/.ssh/authorized_keys
ssh -i key user@host -p 2222
scp file user@host:/path        # copy
rsync -avz src/ user@host:/dst  # efficient sync (transfers only changes)
```

The private key stays with you (chmod 600). The server proves you hold it with a challenge.

Hardening in `/etc/ssh/sshd_config`: `PermitRootLogin no`, `PasswordAuthentication no`, change the port, `AllowUsers`.

### Firewalls

- **iptables**: tables (filter, nat, mangle), chains (INPUT, OUTPUT, FORWARD), targets (ACCEPT, DROP, REJECT). Example: `iptables -A INPUT -p tcp --dport 22 -j ACCEPT`
- **firewalld** (RHEL): `firewall-cmd --add-port=80/tcp --permanent && firewall-cmd --reload`
- **ufw** (Ubuntu): `ufw allow 22`
- **nftables**: the modern replacement for iptables

> 💡 **Remember:** DROP = silently ignore, REJECT = say "no" back.

### curl vs wget

`wget` downloads files (recursive, resumable). `curl` transfers data for testing APIs and supports many protocols, headers and methods: `curl -X POST -H "Content-Type: application/json" -d '{}' url`, `curl -I url` (headers only).

[◀ Previous: Processes, Services & System Monitoring](04-processes-services-and-system-monitoring.md) · [⬅ Back to index](README.md) · [Next: Advanced (Boot, Storage, Kernel, Performance) ▶](06-advanced.md)
