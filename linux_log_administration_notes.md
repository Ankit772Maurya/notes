# Linux Log Administration — Short Notes

## 1. What are logs?

Logs are records of events produced by the operating system, services, and applications.

They help investigate:
- Service failures
- SSH login attempts and authentication problems
- Boot and shutdown events
- Kernel and hardware messages
- Application errors
- Disk or resource problems

Traditional log files are commonly stored in `/var/log/`. Systems using systemd often collect logs with `systemd-journald`, which you inspect using `journalctl`.

## 2. Traditional log files

Common examples on Ubuntu (availability depends on logging configuration):

| File | Purpose |
|---|---|
| `/var/log/syslog` | General system messages |
| `/var/log/auth.log` | Authentication and login events |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dmesg` | Boot-time kernel messages, if stored |

NixOS commonly relies on the systemd journal, so use `journalctl` rather than assuming these files exist.

## 3. Essential `journalctl` commands

```bash
journalctl                         # Show journal entries
journalctl -n 20                   # Show last 20 entries
journalctl -f                      # Follow new entries live
journalctl -b                      # Current boot
journalctl -b -1                   # Previous boot
journalctl -u ssh                  # Logs for ssh service
journalctl -u nginx -n 50          # Last 50 nginx log entries
journalctl -u nginx -f             # Follow nginx logs live
journalctl -p err                  # Errors and more severe priorities
journalctl -p warning -b           # Warnings and more severe, current boot
journalctl -k                      # Kernel messages
journalctl -k -p err -b            # Kernel errors and more severe, current boot
journalctl --since "30 minutes ago"
journalctl --since "1 hour ago" --until "30 minutes ago"
journalctl -o short-iso            # ISO-style timestamps
journalctl --disk-usage            # Disk space used by journal files
```

On some distributions the SSH service unit is `sshd` rather than `ssh`. Find the actual unit with:

```bash
systemctl list-units --type=service | grep -i ssh
```

### Journal priority levels

| Number | Priority |
|---:|---|
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |
| 4 | Warning |
| 5 | Notice |
| 6 | Info |
| 7 | Debug |

`journalctl -p err` includes priority 3 and more severe levels (0–2).

## 4. Working with log files

```bash
tail -n 30 /var/log/syslog          # Last 30 lines
tail -f /var/log/auth.log           # Follow new lines
grep "error" /var/log/syslog        # Search for 'error'
grep -i "error" /var/log/syslog     # Case-insensitive search
grep -n "error" /var/log/syslog     # Include matching line numbers
```

Useful combinations:

```bash
journalctl -u ssh --since "1 hour ago" | grep -i "failed"
journalctl -b | grep -i dbus
```

## 5. Log rotation

`logrotate` manages log-file growth by rotating, compressing, and removing old log files according to retention rules.

Configuration locations:

- `/etc/logrotate.conf`
- `/etc/logrotate.d/`

Useful commands:

```bash
sudo logrotate -d /etc/logrotate.conf  # Debug/dry run; does not rotate
sudo logrotate -f /etc/logrotate.conf  # Force rotation
```

Do not delete a large log file blindly. First identify what is generating it, inspect recent entries, and check rotation configuration.

## 6. Journal cleanup

```bash
journalctl --disk-usage
sudo journalctl --vacuum-time=7d
sudo journalctl --vacuum-size=500M
```

- `--disk-usage` reports journal disk usage.
- `--vacuum-time=7d` removes archived journal files older than 7 days.
- `--vacuum-size=500M` removes archived journal files until journal storage is approximately 500 MB or less.

Vacuuming primarily removes archived journal files; the active journal may not shrink immediately.

## 7. Useful system and login checks

```bash
systemctl --failed                 # Failed systemd units
systemctl status ssh               # Service status
systemctl is-active ssh            # Is it running now?
systemctl is-enabled ssh           # Is it enabled at boot?
last                               # Successful login history
lastb                              # Recorded failed login attempts (if available)
who                                # Currently logged-in users
dmesg                              # Kernel ring-buffer messages
```

`dmesg` shows kernel messages from the ring buffer; `journalctl` can show kernel messages as part of the wider system journal.

## 8. SSH troubleshooting with logs

```bash
systemctl status ssh
journalctl -u ssh --since "1 hour ago"
journalctl -u ssh --since "1 hour ago" | grep -i "failed"
ss -tlnp | grep ':22'
sudo sshd -t
```

Remember:
- **Connection refused:** often no listener on that address/port, or an active reject.
- **Permission denied:** authentication or account/permission problem.
- **Connection timed out:** often a network, routing, or firewall problem.
- A running SSH service does not by itself prove that the expected port is listening or reachable remotely.

If SSH is listening but remote access fails, investigate firewall and network routing too.

## 9. Disk-space troubleshooting involving logs

```bash
df -h
du -ah /var/log | sort -rh | head
```

- `df -h` shows filesystem space usage.
- `du` helps identify large files and directories under `/var/log`.

If a log is unusually large:
1. Identify the filesystem that is full.
2. Find the largest log files.
3. Inspect recent log entries and identify the source.
4. Check log rotation.
5. Fix the underlying issue.
6. Clean up old logs safely if needed.

## 10. Practical troubleshooting workflow

For an application or service problem:

1. Check its status: `systemctl status SERVICE`
2. Read its recent logs: `journalctl -u SERVICE -n 50`
3. Narrow by time: `journalctl -u SERVICE --since "30 minutes ago"`
4. Follow live logs if reproducing the issue: `journalctl -u SERVICE -f`
5. Check failed units: `systemctl --failed`
6. Check disk space if logs or storage may be involved: `df -h`

Replace `SERVICE` with the actual unit name, such as `nginx`, `ssh`, or `sshd`.

---

**Key principle:** Logs provide evidence. Read the relevant logs, identify the underlying cause, and avoid deleting logs or restarting services without understanding the problem.
