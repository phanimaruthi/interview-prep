# Linux Notes · Phase 2: Files, Permissions & Users

[◀ Previous: Fundamentals](01-fundamentals.md) · [⬅ Back to index](README.md) · [Next: Text Processing & Shell Usage ▶](03-text-processing-and-shell-usage.md)

### File Permissions

```bash
-rwxr-xr-- 1 john dev 1024 Dec 10 file.sh
| \_/\_/\_/
|  u  g  o      (user, group, others)
+-- file type: - file, d dir, l link, c char dev,
               b block dev, s socket, p pipe
```

r=4, w=2, x=1, so `rwxr-xr--` = **754**.

For **directories**: r = list contents, w = create/delete files inside, x = enter (`cd`) the directory.

> 💡 **Remember:** "4-2-1 = Read-Write-eXecute". User-Group-Others = "UGO".

### chmod, chown and chgrp

```bash
chmod 755 file          # numeric
chmod u+x,g-w file      # symbolic
chmod -R 644 dir/       # recursive
chown user:group file   # change owner and group
chgrp dev file          # change group only
```

### umask

umask is the mask that removes permissions from newly created files.

Default base: files **666**, directories **777**.

umask `022` gives files 644 and dirs 755.

> 💡 **Remember:** umask subtracts (technically it masks bits).

### SUID, SGID and the Sticky Bit

| Bit | Numeric | Effect | Example |
|---|---|---|---|
| SUID | 4000 | Runs as the file **owner** | `/usr/bin/passwd` (`rws`) |
| SGID | 2000 | Runs as the group; on a dir, new files inherit the dir's group | Shared team dirs |
| Sticky | 1000 | On a dir, only the owner can delete their own files | `/tmp` (`rwt`) |

```bash
chmod 4755 file                  # SUID
chmod +t /shared                 # sticky
find / -perm -4000 2>/dev/null   # find SUID files (security audit)
```

> 💡 **Remember:** "Sticky /tmp, SUID passwd".

### Hard Links vs Soft Links

| | Hard link | Soft link |
|---|---|---|
| Command | `ln a b` | `ln -s a b` |
| Inode | **Same** inode | Different inode |
| Original deleted | Still works | **Broken** (dangling) |
| Across filesystems | No | Yes |
| Link to directory | No | Yes |

> 💡 **Remember:** Hard link = another name for the same data. Soft link = a shortcut/pointer to a name.

### Inodes

A data structure that stores file **metadata**: permissions, owner, size, timestamps, link count, and pointers to data blocks. It does **not** store the filename, which lives in the directory entry.

`ls -i` shows inode numbers. `df -i` shows inode usage. A disk can be "full" because it ran out of inodes even when space is free, for example from millions of tiny files.

### User-Related Files

| File | Contents |
|---|---|
| `/etc/passwd` | User accounts: `name:x:UID:GID:comment:home:shell` |
| `/etc/shadow` | Encrypted passwords and aging (root-readable only) |
| `/etc/group` | Groups |
| `/etc/gshadow` | Group passwords |
| `/etc/sudoers` | sudo rules (edit with `visudo`!) |

> 💡 **Remember:** passwd = who you are, shadow = the secret.

### User Management Commands

```bash
useradd -m -s /bin/bash john   # create with home dir
passwd john                    # set password
usermod -aG docker john        # ADD to group (-a is critical, else it REPLACES groups!)
userdel -r john                # delete with home
groupadd dev
id john                        # show uid, gid, groups
su - john                      # switch user (login shell)
sudo command                   # run as root
chage -l john                  # password aging info
```

### UID Ranges

- 0 = root
- 1-999 = system/service accounts
- 1000+ = regular users

### su vs sudo

`su` switches user and needs the **target** user's password. `sudo` runs one command as root using **your** password, is controlled by `/etc/sudoers`, and is logged.

[◀ Previous: Fundamentals](01-fundamentals.md) · [⬅ Back to index](README.md) · [Next: Text Processing & Shell Usage ▶](03-text-processing-and-shell-usage.md)
