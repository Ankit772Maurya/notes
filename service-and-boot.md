# Linux Services & Boot Administration — Short Notes

## 1. Services and systemd

- A **service** is a background program that provides a function, such as SSH, Docker, cron, or Nginx.
- **systemd** is the init system and service manager used by Ubuntu.
- On a typical Ubuntu system, systemd runs as **PID 1**.
- It starts services, manages dependencies, tracks service states, and works with the system journal.

## 2. Useful `systemctl` commands

| Command | Purpose |
|---|---|
| `systemctl status ssh` | Show service status and recent information |
| `systemctl start ssh` | Start a service now |
| `systemctl stop ssh` | Stop a service now |
| `systemctl restart ssh` | Restart a service |
| `systemctl reload nginx` | Ask a service to reload its configuration, if supported |
| `systemctl enable ssh` | Configure a service to start automatically at boot |
| `systemctl disable ssh` | Disable automatic startup at boot |
| `systemctl enable --now nginx` | Enable at boot and start now |
| `systemctl is-active ssh` | Check whether the service is currently active |
| `systemctl is-enabled ssh` | Check whether it is enabled for boot |
| `systemctl list-units --type=service` | List service units currently loaded by systemd |
| `systemctl list-unit-files --type=service` | List installed service unit files and their enablement state |
| `systemctl --failed` | List failed systemd units |
| `systemctl --failed --type=service` | List failed service units |

### Active vs enabled

These describe two different things:

- **Active** means the service is running now.
- **Enabled** means it is configured to start automatically during boot.

A service can be enabled but inactive, or active but disabled.

Example:

```text
Loaded: loaded (...; enabled)
Active: inactive (dead)
```

This means the unit file is loaded and enabled for boot, but the service is not currently running.

## 3. Logs with `journalctl`

`journalctl` reads logs collected by the systemd journal.

| Command | Purpose |
|---|---|
| `journalctl -u nginx` | Show logs for Nginx |
| `journalctl -u nginx -n 50` | Show the latest 50 Nginx log lines |
| `journalctl -u nginx -f` | Follow Nginx logs live |
| `journalctl -xeu nginx` | Show recent detailed logs for Nginx |
| `journalctl -b` | Show logs from the current boot |
| `journalctl -b -1` | Show logs from the previous boot |
| `journalctl -b -1 -u nginx` | Show Nginx logs from the previous boot |

Useful service troubleshooting commands:

```bash
sudo systemctl status nginx
sudo journalctl -xeu nginx
```

Check the status first, then inspect the logs to find the cause.

## 4. systemd unit files

A unit file describes a service or another systemd unit.

Common locations:

- `/etc/systemd/system/` — administrator-created or customized unit files.
- `/usr/lib/systemd/system/` or `/lib/systemd/system/` — package-provided unit files; the exact location varies by distribution.

After creating or modifying a unit file, tell systemd to re-read unit files:

```bash
sudo systemctl daemon-reload
```

Then, if needed, restart the service:

```bash
sudo systemctl restart myapp
```

**Important difference:**

- `daemon-reload` makes systemd re-read unit files.
- `systemctl reload SERVICE` asks that service to reload its own configuration, if it supports reloading.

For Nginx, test the configuration before reloading:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 5. Linux boot process

A simplified boot sequence:

1. **BIOS/UEFI** — initializes the hardware.
2. **GRUB (bootloader)** — loads the selected Linux kernel.
3. **Kernel** — initializes the system and starts the initial userspace environment.
4. **systemd (PID 1)** — starts services and brings the system to its configured target.

## 6. systemd targets

A target groups units to bring the system into a particular state.

| Target | Purpose |
|---|---|
| `multi-user.target` | Multi-user, text-based environment; common on servers |
| `graphical.target` | Multi-user environment with graphical login |
| `rescue.target` | Minimal recovery environment |
| `emergency.target` | Very minimal emergency environment |

Useful commands:

```bash
systemctl get-default
systemctl list-units --type=target
```

Change the default target for future boots:

```bash
sudo systemctl set-default multi-user.target
sudo systemctl set-default graphical.target
```

`set-default` changes the default target; it does not immediately switch the current session to that target.

**Caution:** `systemctl isolate TARGET` switches to a target immediately and may stop services not needed by that target. Avoid experimenting with it on a remote system unless you understand the impact.

## 7. Service troubleshooting workflow

When a service fails:

1. Check its status:

   ```bash
   sudo systemctl status nginx
   ```

2. Inspect its logs:

   ```bash
   sudo journalctl -xeu nginx
   ```

3. Look for common causes:
   - Configuration errors
   - Permission problems
   - Port conflicts
   - Missing files or dependencies
   - Application crashes

4. Fix the underlying issue, then start or restart the service.
5. Verify the result:

   ```bash
   systemctl is-active nginx
   systemctl status nginx
   ```

Do not blindly kill processes or repeatedly restart a failing service. Identify the cause first.

## 8. Quick revision

- `start` = start now.
- `enable` = start automatically at boot.
- `enable --now` = enable and start now.
- `is-active` = check current running state.
- `is-enabled` = check boot enablement.
- `daemon-reload` = re-read systemd unit files.
- `journalctl -u SERVICE` = view logs for a service.
- `journalctl -b -1` = view previous boot logs.
- `systemctl --failed` = list failed systemd units.
- `systemctl get-default` = show the default boot target.
- systemd is normally PID 1 on Ubuntu.

## 9. Practical commands to remember

```bash
# Inspect a service
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh

# Manage a service
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable --now ssh

# Inspect services and failures
systemctl list-units --type=service
systemctl list-unit-files --type=service
systemctl --failed

# Inspect logs
sudo journalctl -u ssh -n 50
sudo journalctl -xeu ssh
journalctl -b -1

# Inspect boot configuration
systemctl get-default
systemctl list-units --type=target
```

*Practice these commands in a VM first. Be especially careful when changing SSH or boot-target settings on a remote server.*
