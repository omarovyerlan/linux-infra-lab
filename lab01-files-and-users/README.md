# Lab 1 — Files and users

Goal: navigate the Linux filesystem confidently and understand how users are represented at the system level.

## What I did

- Explored the Linux FHS (`/etc`, `/var`, `/home`, `/usr`, `/tmp`, `/root`, `/proc`, `/sys`) on a fresh Ubuntu 24.04 VM (node1).
- Practiced file operations: `mkdir`, `touch`, `cp`, `mv`, `echo >`, `cat`.
- Identified file types from `ls -l` output (`-` regular file, `d` directory, `l` symlink) — e.g. `/bin -> usr/bin` (usrmerge).
- Inspected the current user with `whoami` and `id` (uid/gid/groups).
- Read `/etc/passwd` and broke down its 7 colon-separated fields (user:password-placeholder:uid:gid:comment:home:shell).
- Confirmed root-only access to `/etc/shadow`, then read it with `sudo` and parsed its fields (password hash field `!` = no password set, SSH-key-only auth).

## Key takeaways

- `/etc/passwd` is world-readable and holds no real password data; the actual hash lives in `/etc/shadow`, readable only by root.
- Group membership (e.g. `sudo` group) is what grants a regular user the ability to run commands as root via `sudo`.
- Symlinks (`l` in `ls -l`) point elsewhere on disk — modern Ubuntu uses this to merge `/bin`, `/sbin`, `/lib` into their `/usr` equivalents.
