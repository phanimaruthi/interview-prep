# Linux Notes · Phase 4: Processes, Services & System Monitoring

[◀ Previous: Text Processing & Shell Usage](03-text-processing-and-shell-usage.md) · [⬅ Back to index](README.md) · [Next: Networking ▶](05-networking.md)

### Processes vs Threads

A process is a running instance of a program, with its own PID and memory space. A thread is a lightweight unit inside a process that **shares** the process's memory.

### Process States

**R** Running, **S** Sleeping (interruptible), **D** Uninterruptible sleep (usually waiting on I/O), **T** Stopped, **Z** Zombie.

> 💡 **Remember:** "RSDTZ"

### Zombie and Orphan Processes

- **Zombie**: the process has finished, but its parent hasn't read its exit status (`wait()`). It uses no resources except a PID-table entry. You **can't kill** a zombie: kill or fix the parent instead.
- **Orphan**: the parent died while the child is still running. The child is adopted by **init/systemd (PID 1)**.

> 💡 **Remember:** Zombie = dead but not buried. Orphan = alive with no parent.

### Viewing Processes

```bash
ps aux                  # all processes (BSD style)
ps -ef                  # all processes (System V style)
ps -ef | grep nginx
pgrep nginx             # PID by name
top / htop              # live view
pstree                  # tree view
```

### Signals and kill

| Signal | No. | Meaning |
|---|---|---|
| SIGHUP | 1 | Hang up / reload config |
| SIGINT | 2 | Ctrl+C |
| SIGKILL | 9 | Force kill (can't be caught) |
| SIGTERM | 15 | Graceful stop (**default**) |
| SIGSTOP | 19 | Pause (Ctrl+Z sends SIGTSTP) |

```bash
kill PID; kill -9 PID; killall nginx; pkill -f pattern
```

> 💡 **Remember:** Always try 15 before 9: be polite first.

### Foreground and Background Jobs

```bash
cmd &          # run in background
jobs           # list jobs
fg %1 / bg %1  # bring to foreground / resume in background
Ctrl+Z         # suspend
nohup cmd &    # survive logout
disown         # detach a job from the shell
```

`screen` and `tmux` keep sessions alive after you disconnect.

### nice and renice

Priority runs from -20 (highest) to 19 (lowest). The default is 0. Only root can set negative values.

`nice -n 10 cmd`, `renice -n 5 -p PID`

> 💡 **Remember:** The nicer you are (higher number), the less CPU you take.

### Reading the top Output

- **load average**: 1, 5 and 15 minutes (see Load Average below)
- **%us** user, **%sy** system, **%id** idle, **%wa** I/O wait (high = disk bottleneck), **%st** steal (VM)
- Memory: total/free/used/buff/cache
- Keys: `P` sort by CPU, `M` sort by memory, `k` kill, `1` per-CPU view

### Load Average

The average number of processes that are **running or waiting** (R + D state) over 1, 5 and 15 minutes.

Compare it to the CPU core count (`nproc`): a load of 4.0 on 4 cores is 100% utilised, and above that means things are queuing.

### Checking Memory

`free -h`, `cat /proc/meminfo`, `vmstat 1`.

Key point: **"available"** matters, not "free". Linux uses spare RAM for buffers and cache and gives it back when it's needed.

### Checking Disk Usage

```bash
df -h                    # filesystem usage
df -i                    # inode usage
du -sh /var/log          # dir size
du -sh * | sort -h       # biggest items
lsblk                    # block devices tree
```

> 💡 **Remember:** df = Disk Free (filesystem view), du = Disk Usage (file/dir view).

### systemd and systemctl

systemd is the init system and service manager (PID 1) on modern distros.

```bash
systemctl start|stop|restart|reload nginx
systemctl enable|disable nginx      # at boot
systemctl status nginx
systemctl is-active nginx
systemctl list-units --type=service
systemctl daemon-reload             # after editing unit files
systemctl --failed
journalctl -u nginx -f              # service logs, follow
journalctl -xe                      # recent errors with explanation
journalctl --since "1 hour ago"
```

Unit files live in `/etc/systemd/system/` (admin) and `/usr/lib/systemd/system/` (packages).

### cron and at

```bash
* * * * * command
| | | | +-- day of week (0-7, Sun=0 or 7)
| | | +---- month (1-12)
| | +------ day of month (1-31)
| +-------- hour (0-23)
+---------- minute (0-59)
```

`0 2 * * * /backup.sh` runs daily at 2 AM. `*/5 * * * *` runs every 5 minutes.

`crontab -e` (edit), `crontab -l` (list), `/etc/crontab`, `/etc/cron.d/`.

`at` runs a job **once**: `echo "cmd" | at 10:00`.

> 💡 **Remember:** "Minute Hour Day Month Weekday", or "My Horse Drinks Milk Weekly".

### Log Files

`/var/log/messages` (RHEL) or `/var/log/syslog` (Debian/Ubuntu), `/var/log/secure` or `/var/log/auth.log` (logins), `/var/log/dmesg`, plus `journalctl` and `dmesg` (kernel ring buffer).

Log rotation is handled by `logrotate` (`/etc/logrotate.conf`).

[◀ Previous: Text Processing & Shell Usage](03-text-processing-and-shell-usage.md) · [⬅ Back to index](README.md) · [Next: Networking ▶](05-networking.md)
