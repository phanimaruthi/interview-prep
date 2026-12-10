# Linux Notes · Quick Revision Cheat Sheet

[◀ Previous: Shell Scripting & Troubleshooting Scenarios](07-shell-scripting-and-troubleshooting-scenarios.md) · [⬅ Back to index](README.md)

| Topic | Remember |
|---|---|
| Permissions | 4-2-1, UGO, SUID 4 / SGID 2 / Sticky 1 |
| File descriptors | 0 in, 1 out, 2 err, so `> f 2>&1` |
| Signals | 15 polite, 9 force, 1 reload |
| Process states | R S D T Z. Zombie means fix the parent |
| Boot | BIOS → MBR → GRUB → Kernel → initramfs → systemd → target |
| LVM | PV → VG → LV, `lvextend -r` |
| Cron | Min Hour DoM Month DoW |
| df vs du mismatch | `lsof \| grep deleted` |
| Load average | Load > cores = overloaded. High load + idle CPU = I/O (D state) |
| Text tools | grep finds, sed edits, awk handles columns |

[◀ Previous: Shell Scripting & Troubleshooting Scenarios](07-shell-scripting-and-troubleshooting-scenarios.md) · [⬅ Back to index](README.md)
