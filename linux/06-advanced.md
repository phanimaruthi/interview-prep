# Linux Notes · Phase 6: Advanced (Boot, Storage, Kernel, Performance)

[◀ Previous: Networking](05-networking.md) · [⬅ Back to index](README.md) · [Next: Shell Scripting & Troubleshooting Scenarios ▶](07-shell-scripting-and-troubleshooting-scenarios.md)

### Linux Boot Process ⭐

1. **BIOS/UEFI**: POST (hardware check), finds the boot device
2. **MBR/GPT**: locates the bootloader
3. **GRUB2**: shows the boot menu and loads the **kernel** (`vmlinuz`) plus **initramfs**
4. **Kernel**: initialises hardware, mounts initramfs (temporary root with drivers), then mounts the real root FS
5. **init/systemd (PID 1)**: starts services
6. **Target/runlevel**: `multi-user.target` or `graphical.target`
7. **Login prompt**

> 💡 **Remember:** "Big Monkeys Grab Kiwis In Trees" = BIOS, MBR, GRUB, Kernel, Init, Target.

### Runlevels and systemd Targets

| Runlevel | Target | Meaning |
|---|---|---|
| 0 | poweroff.target | Halt |
| 1 | rescue.target | Single user |
| 3 | multi-user.target | CLI with networking |
| 5 | graphical.target | GUI |
| 6 | reboot.target | Reboot |

`systemctl get-default`, `systemctl set-default multi-user.target`, `systemctl isolate rescue.target`

### Resetting a Forgotten Root Password

At GRUB press `e`, append `rd.break` (or `init=/bin/bash`) to the `linux` line, then Ctrl+X.

```bash
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel    # if SELinux is enabled
exit; reboot
```

### LVM: PV, VG and LV

LVM (Logical Volume Manager) gives you flexible disks that can be resized and span several physical disks.

- **PV** Physical Volume: a disk or partition (`pvcreate /dev/sdb`)
- **VG** Volume Group: a pool of PVs (`vgcreate datavg /dev/sdb`)
- **LV** Logical Volume: a "partition" carved from the VG (`lvcreate -L 10G -n datalv datavg`)

**Extend on the fly:**

```bash
lvextend -L +5G /dev/datavg/datalv
resize2fs /dev/datavg/datalv     # ext4
xfs_growfs /mountpoint           # xfs (can grow, can NOT shrink)
# or simply: lvextend -r -L +5G ...  (-r resizes the FS too)
```

Inspect with `pvs`, `vgs`, `lvs` and `pvdisplay`.

> 💡 **Remember:** Disks (PV) → poured into a Bucket (VG) → scooped into Cups (LV).

### Adding a New Disk and Mounting It Permanently

```bash
lsblk                          # identify /dev/sdb
fdisk /dev/sdb   (or parted)   # partition -> /dev/sdb1
mkfs.ext4 /dev/sdb1            # make filesystem
mkdir /data; mount /dev/sdb1 /data
blkid                          # get the UUID
# add to /etc/fstab:
UUID=xxxx  /data  ext4  defaults  0 2
mount -a                       # test fstab (do this before rebooting!)
```

fstab fields: **device, mountpoint, fstype, options, dump, fsck-order**.

> 💡 **Remember:** A wrong fstab entry means the system boots into emergency mode, so always run `mount -a` first.

### Filesystem Types

ext4 (common, can shrink), XFS (the RHEL default, good with large files, can't shrink), Btrfs (snapshots), swap, tmpfs (RAM-backed), NFS (network).

### Swap

Swap is disk space used as overflow when RAM is full. It's slow.

```bash
fallocate -l 2G /swapfile; chmod 600 /swapfile
mkswap /swapfile; swapon /swapfile
# fstab: /swapfile none swap sw 0 0
```

`vm.swappiness` (0-100) controls how eagerly the kernel swaps.

### RAID Levels

| Level | Min disks | Description |
|---|---|---|
| RAID 0 | 2 | Striping: fast, **no redundancy** |
| RAID 1 | 2 | Mirroring: 50% capacity |
| RAID 5 | 3 | Striping plus parity, survives 1 disk failure |
| RAID 6 | 4 | Double parity, survives 2 failures |
| RAID 10 | 4 | Mirror plus stripe: fast and redundant |

Software RAID tool: `mdadm`.

### The /proc Filesystem

/proc is a virtual filesystem the kernel generates in memory.

`/proc/cpuinfo`, `/proc/meminfo`, `/proc/loadavg`, `/proc/PID/` (per-process: `status`, `fd/`, `cmdline`), `/proc/sys/` (tunable kernel parameters).

### sysctl (Kernel Parameters)

sysctl tunes kernel parameters at runtime.

```bash
sysctl -a
sysctl -w net.ipv4.ip_forward=1   # temporary
# permanent: /etc/sysctl.conf or /etc/sysctl.d/*.conf, then sysctl -p
```

Common parameters: `vm.swappiness`, `net.core.somaxconn`, `fs.file-max`.

### Kernel Modules

`lsmod` (list), `modprobe module` (load with dependencies), `modprobe -r` (remove), `modinfo`. `uname -r` shows the kernel version.

### ulimit

ulimit sets per-user resource limits: open files, processes and so on.

`ulimit -a`, `ulimit -n 65535`. Make it permanent in `/etc/security/limits.conf`.

The classic error is "Too many open files", fixed by raising `nofile`.

### SELinux

SELinux is Mandatory Access Control (MAC) layered on top of normal permissions. Modes: **Enforcing**, **Permissive** (logs only), **Disabled**.

```bash
getenforce; setenforce 0
ls -Z                     # view contexts
restorecon -Rv /path      # fix contexts
chcon / semanage fcontext
ausearch -m avc           # denials (/var/log/audit/audit.log)
```

> 💡 **Remember:** If you get "Permission denied" even though the permissions look correct, suspect SELinux.

### Performance Troubleshooting Toolkit

| Resource | Tools |
|---|---|
| CPU | `top`, `htop`, `mpstat -P ALL`, `pidstat` |
| Memory | `free -h`, `vmstat`, `/proc/meminfo`, `smem` |
| Disk I/O | `iostat -xz 1`, `iotop`, `%wa` in top |
| Network | `ss`, `iftop`, `nload`, `sar -n DEV`, `tcpdump` |
| Process | `strace -p PID` (syscalls), `lsof -p PID` (open files), `perf` |
| History | `sar` (sysstat) |

> 💡 **Remember:** Use the USE method: for every resource check Utilisation, Saturation and Errors.

### The OOM Killer

When memory runs out, the kernel kills a process, picking it by `oom_score`. Check for it with `dmesg | grep -i oom` or `journalctl -k | grep -i killed`. Adjust a process's likelihood with `/proc/PID/oom_score_adj` (-1000 protects it).

### lsof

lsof lists open files (in Linux everything is a file): `lsof -i :80` (who uses port 80), `lsof -u john`, `lsof -p PID`, `lsof +D /dir`, `lsof | grep deleted`.

### Package Management

| | RHEL/CentOS | Debian/Ubuntu |
|---|---|---|
| Low-level | `rpm -ivh`, `rpm -qa` | `dpkg -i`, `dpkg -l` |
| High-level | `yum` / `dnf install` | `apt install` |
| Update | `dnf update` | `apt update && apt upgrade` |
| Which package owns a file | `rpm -qf /path` | `dpkg -S /path` |

High-level tools resolve dependencies; low-level tools don't.

[◀ Previous: Networking](05-networking.md) · [⬅ Back to index](README.md) · [Next: Shell Scripting & Troubleshooting Scenarios ▶](07-shell-scripting-and-troubleshooting-scenarios.md)
