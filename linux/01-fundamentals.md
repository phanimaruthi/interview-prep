# Linux Notes · Phase 1: Fundamentals

[⬅ Back to index](README.md) · [Next: Files, Permissions & Users ▶](02-files-permissions-and-users.md)

### What is Linux (and how it differs from Unix)

Linux is an open-source, Unix-like operating system **kernel** created by Linus Torvalds in 1991. A full "Linux OS" is a distribution: the kernel plus GNU tools plus a package manager. Unix is the original proprietary OS from AT&T, with descendants such as AIX, HP-UX and Solaris.

> 💡 **Remember:** Linux = free Unix clone. Kernel + GNU = distro.

### Main Components of Linux

- **Kernel**: talks to the hardware and manages CPU, memory, devices and processes.
- **Shell**: the command interpreter (bash, zsh, sh).
- **System utilities and libraries**: ls, cp, glibc.
- **Applications**.

> 💡 **Remember:** Hardware → Kernel → Shell → User (layers like an onion).

### Linux Directory Structure (FHS)

| Dir | Purpose |
|---|---|
| `/` | Root of everything |
| `/bin`, `/usr/bin` | User commands |
| `/sbin` | System/admin commands |
| `/etc` | Configuration files |
| `/home` | User home directories |
| `/root` | Root user's home |
| `/var` | Variable data: logs (`/var/log`), spool, cache |
| `/tmp` | Temp files (often cleared on reboot) |
| `/boot` | Kernel and bootloader files |
| `/dev` | Device files |
| `/proc` | Virtual FS with process and kernel info |
| `/sys` | Virtual FS with device and kernel info |
| `/opt` | Optional/third-party software |
| `/lib` | Shared libraries |
| `/mnt`, `/media` | Mount points |

> 💡 **Remember:** "etc = Editable Text Config", "var = varies", "proc = process".

### Absolute vs Relative Paths

An absolute path starts from `/` (`/home/user/file.txt`). A relative path starts from the current directory (`../docs/file.txt`).

`.` = current directory, `..` = parent, `~` = home, `-` = previous directory (`cd -`).

### Navigation and File Commands

```bash
pwd            # print working directory
ls -la         # list all including hidden, long format
cd /path       # change directory
mkdir -p a/b/c # create nested dirs
touch file     # create empty file / update timestamp
cp -r src dst  # copy recursively
mv old new     # move/rename
rm -rf dir     # remove recursively, force (dangerous!)
rmdir dir      # remove empty dir only
```

### Viewing File Contents

| Command | Use |
|---|---|
| `cat` | Whole file |
| `less` / `more` | Page by page (`less` can scroll back) |
| `head -n 10` | First 10 lines |
| `tail -n 10` | Last 10 lines |
| `tail -f` | Follow live (logs!) |

> 💡 **Remember:** "less is more", because less does more than more.

### Shells

A shell is a program that interprets your commands. Examples: `bash` (the default on most distros), `sh`, `zsh`, `ksh`, `fish`.

Check your current shell with `echo $SHELL`. List the available shells with `cat /etc/shells`.

### Getting Help for Commands

`man ls`, `ls --help`, `info ls`, `whatis ls`, `apropos copy` (searches man pages by keyword).

### Hidden Files

Files whose names start with a `.`, such as `.bashrc` and `.ssh/`. Show them with `ls -a`.

### which, whereis, type and locate

- `which python`: the path of the executable that will run
- `whereis python`: binary, source and man page locations
- `type ls`: whether it is an alias, builtin or file
- `locate file`: fast search using a DB (update it with `updatedb`)

[⬅ Back to index](README.md) · [Next: Files, Permissions & Users ▶](02-files-permissions-and-users.md)
