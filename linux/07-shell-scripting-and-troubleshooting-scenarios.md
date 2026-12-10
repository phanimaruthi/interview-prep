# Linux Notes · Phase 7: Shell Scripting & Troubleshooting Scenarios

[◀ Previous: Advanced (Boot, Storage, Kernel, Performance)](06-advanced.md) · [⬅ Back to index](README.md) · [Next: Quick Revision Cheat Sheet ▶](08-quick-revision-cheat-sheet.md)

### Script Structure and Special Variables

```bash
#!/bin/bash
set -euo pipefail   # exit on error, on undefined vars, and on pipe failures
name=$1
echo "Script: $0, Args: $#, All: $@, Last exit: $?, PID: $$"
```

| Var | Meaning |
|---|---|
| `$0` | Script name |
| `$1..$9` | Arguments |
| `$#` | Arg count |
| `$@` / `$*` | All args (quote `"$@"` to keep them separate) |
| `$?` | Exit status of the last command (0 = success) |
| `$$` | Current PID |
| `$!` | PID of the last background job |

### Conditions, Loops and Functions

```bash
if [ -f "$file" ]; then echo exists; elif [ -d "$file" ]; then echo dir; else echo no; fi
# -f file, -d dir, -e exists, -z empty string, -n non-empty
# -eq -ne -gt -lt -ge -le (numbers), == != (strings)

for i in {1..5}; do echo $i; done
while read -r line; do echo "$line"; done < file.txt

case $1 in start) echo s;; stop) echo t;; *) echo usage;; esac

greet() { echo "Hi $1"; return 0; }
```

### Example: Disk Usage Alert Script

```bash
#!/bin/bash
df -h --output=pcent,target | tail -n +2 | while read use mnt; do
  pct=${use%\%}
  if [ "$pct" -gt 80 ]; then
    echo "ALERT: $mnt is at $use" | mail -s "Disk alert" admin@example.com
  fi
done
```

### Scenario: Disk Is 100% Full

1. `df -h`: which filesystem is full?
2. `du -sh /* 2>/dev/null | sort -h`, then drill down
3. Common culprits: `/var/log`, core dumps, old kernels, docker images, `/tmp`
4. **df says full but du doesn't add up?** A deleted file is still held open by a process: run `lsof | grep deleted`, then restart that process (or truncate with `> /proc/PID/fd/N`)
5. Check inodes: `df -i`
6. Fix the cause: logrotate, cleanup jobs

> 💡 **Remember:** "Deleted but still open" is the favourite trick question.

### Scenario: Server Is Slow

`uptime` (load) → `top` (CPU/mem hog? high `%wa`?) → `free -h` (swapping?) → `iostat -x` (disk) → `ss -s` / network checks → `dmesg -T` (hardware/OOM errors) → `journalctl -p err` → check the application logs.

### Scenario: Service Won't Start

`systemctl status svc` → `journalctl -u svc -xe` → check the config syntax (`nginx -t`, `apachectl configtest`) → is the port already in use (`ss -tulnp | grep :80`)? → permissions and ownership → SELinux (`ausearch -m avc`) → disk full?

### Scenario: Can't SSH into the Server

Is the host up (`ping`)? Is the port open (`nc -zv host 22`)? Is sshd running? Firewall or security group? Is `/etc/hosts.deny` blocking you? Wrong key permissions (`~/.ssh` 700, `authorized_keys` 600)? User shell set to `/sbin/nologin`? Is the disk full? Debug with `ssh -vvv`.

### Scenario: "Permission denied" When Running a Script

Missing `x` bit (`chmod +x`)? Filesystem mounted `noexec`? Wrong interpreter in the shebang? Windows line endings (`\r`: fix with `dos2unix`)? SELinux?

### Scenario: Finding Which Process Uses a Port

`ss -tulnp | grep :8080`, `lsof -i :8080` or `fuser 8080/tcp`.

### Scenario: Users Deleting Each Other's Files in a Shared Directory

Set the sticky bit: `chmod +t /shared` (or `chmod 1777 /shared`).

### Scenario: New Files in a Directory Must Belong to One Group

`chgrp dev /project && chmod g+s /project` (SGID on the directory).

### Scenario: High Load Average but Idle CPU

Processes are stuck in **D state** (uninterruptible I/O wait): a slow disk, a hung NFS mount or storage problems. Check with `ps aux | awk '$8 ~ /D/'`, `iostat`, and the `%wa` value.

### Scenario: Finding the 10 Largest Files

```bash
find / -type f -exec du -h {} + 2>/dev/null | sort -rh | head -10
du -ah / 2>/dev/null | sort -rh | head -10
```

### Scenario: Checking Who Logged In and What They Did

`who`, `w`, `last` (login history), `lastb` (failed logins), `history`, and `/var/log/secure` or `/var/log/auth.log`.

### Scenario: System Won't Boot After an fstab Edit

Boot into emergency/rescue mode → `mount -o remount,rw /` → fix `/etc/fstab` → `mount -a` to verify → reboot. (The `nofail` option prevents this for non-critical mounts.)

[◀ Previous: Advanced (Boot, Storage, Kernel, Performance)](06-advanced.md) · [⬅ Back to index](README.md) · [Next: Quick Revision Cheat Sheet ▶](08-quick-revision-cheat-sheet.md)
