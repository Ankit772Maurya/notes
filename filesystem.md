# Linux Administration – Notes 01: Filesystem

## 1. Important Linux directories

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/home` | User home directories |
| `/root` | Root user's home |
| `/etc` | Configuration files |
| `/var` | Variable data |
| `/var/log` | System logs |
| `/tmp` | Temporary files |
| `/usr` | Applications and utilities |
| `/boot` | Boot files |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/mnt` | Temporary mount point |

## 2. Linux paths

- **Absolute path:** Starts with `/`, e.g. `/home/user/file.txt`.
- **Relative path:** Starts from the current directory.
- `.` = current directory
- `..` = parent directory
- `~` = current user's home directory

```bash
pwd
cd /
cd ~
cd ..
```

## 3. Disk and directory usage

| Command | Purpose |
|---|---|
| `lsblk` | List disks and partitions |
| `lsblk -f` | Show filesystem types and UUIDs |
| `df -h` | Disk space usage |
| `df -Th` | Disk usage and filesystem type |
| `df -i` | Inode usage |
| `du -sh /var` | Total directory size |
| `du -h --max-depth=1 /var` | Size of immediate subdirectories |
| `blkid` | Show filesystem UUIDs and types |

**Remember:** `df` checks filesystem usage; `du` checks directory/file usage.

## 4. Hard links vs. symbolic links

```bash
ln file.txt hardlink
ln -s file.txt symlink
ls -li
```

- **Hard link:** Another filename for the same inode.
- **Symbolic link:** Stores a path to another file.
- If the original filename is deleted, a hard link can still access the data; a symlink may become broken.
- `ls -li` displays inode numbers.

## 5. Permissions

| Permission | Value | Meaning |
|---|---:|---|
| Read (`r`) | 4 | Read |
| Write (`w`) | 2 | Modify |
| Execute (`x`) | 1 | Execute / directory traversal |

```bash
chmod 755 script.sh
chmod u+x script.sh
chown user file.txt
chgrp developers file.txt
ls -l
```

`755` means:
- Owner: `rwx`
- Group: `r-x`
- Others: `r-x`

## 6. Users and groups

```bash
whoami
id
who
sudo adduser developer
sudo passwd developer
sudo groupadd developers
sudo usermod -aG developers developer
sudo userdel developer
sudo userdel -r developer
```

- `id`: Displays user and group IDs.
- `usermod -aG`: Adds supplementary groups without replacing existing ones.
- `usermod -G` alone: Replaces the supplementary group list.
- New group membership usually requires a new login session.
- `userdel -r`: Deletes the user and their home directory/mail spool.

## 7. Disk partitioning and mounting

Typical workflow:

```bash
lsblk
sudo fdisk /dev/sdb
sudo mkfs.ext4 /dev/sdb1
sudo mkdir /data
sudo mount /dev/sdb1 /data
df -h
```

- `fdisk` / `cfdisk`: Partition disks.
- `mkfs.ext4`: Create an ext4 filesystem.
- `mount`: Attach a filesystem to a directory.
- `umount`: Detach a mounted filesystem.
- `findmnt`: Inspect mounted filesystems.

> **Warning:** `mkfs` can destroy existing filesystem data. Always verify the target device first.

## 8. Persistent mounting – `/etc/fstab`

`/etc/fstab` defines filesystems that should be mounted automatically.

Example:

```fstab
UUID=abcd-1234 /data ext4 defaults 0 2
```

Fields: `UUID | mount point | filesystem | options | dump | fsck order`

Useful commands:

```bash
sudo blkid
sudo nano /etc/fstab
sudo findmnt --verify
sudo mount -a
findmnt /data
```

- Prefer UUID instead of `/dev/sdb1`, because device names can change.
- `mount -a` attempts to mount applicable fstab entries.
- Incorrect fstab entries can cause boot problems.
- `nofail` can help with optional disks, but should not be used blindly.

## 9. Disk-full troubleshooting

```bash
df -h
df -i
sudo du -h --max-depth=1 /
sudo du -h --max-depth=1 /var
sudo du -sh /var/log
tail -f /var/log/syslog
```

- `df -h`: Check whether disk space is exhausted.
- `df -i`: Check inode exhaustion.
- `du`: Find which directories consume space.
- `tail -f`: Watch a log file live.

**Important:** A filesystem can have free disk space but still fail to create files if all its inodes are exhausted.

## 10. Commands worth memorising

These are especially useful for Linux support work:

```bash
lsblk -f
df -h
df -i
du -h --max-depth=1 /var
blkid
findmnt
mount -a
ls -l
ls -li
id
```

---

**Next topic:** Process Administration — processes, PID, PPID, process states, `ps`, and `top`.
