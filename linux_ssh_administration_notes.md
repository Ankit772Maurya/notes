# Linux SSH Administration — Short Notes

## 1. What is SSH?

**SSH (Secure Shell)** is a protocol for securely accessing and managing another machine over a network.

- `ssh` is the client command.
- `sshd` is the SSH server daemon.
- SSH normally uses TCP port `22`.

Example:

```bash
ssh ankit@192.168.122.48
```

The remote machine must run an SSH server and allow the connection. Your laptop runs the SSH client.

## 2. Check and manage the SSH service

On Ubuntu Server, the service is commonly named `ssh`. On NixOS, it is commonly named `sshd`.

```bash
systemctl status ssh
sudo systemctl start ssh
sudo systemctl enable ssh
sudo systemctl enable --now ssh
systemctl is-active ssh
systemctl is-enabled ssh
```

Replace `ssh` with `sshd` if that is the unit name on your system.

- `start` starts the service now.
- `enable` configures it to start at boot.
- `enable --now` does both.
- `is-active` checks whether it is running now.
- `is-enabled` checks whether it is enabled at boot.

## 3. Check whether SSH is listening

```bash
ss -tlnp | grep ':22'
```

Options:
- `-t`: TCP
- `-l`: listening sockets
- `-n`: numeric addresses and ports
- `-p`: process information

A listener such as `0.0.0.0:22` accepts IPv4 connections on all local IPv4 interfaces, subject to firewall and network rules. A listener does not guarantee remote reachability.

## 4. Password authentication vs SSH key authentication

SSH encrypts the connection for both password and key-based authentication.

Key-based authentication uses a **key pair**:

- **Private key:** kept secret on the client machine. Never share or copy it to the server.
- **Public key:** installed on the remote account that is allowed to log in.

Common key files:

| File | Purpose |
|---|---|
| `~/.ssh/id_ed25519` | Private key |
| `~/.ssh/id_ed25519.pub` | Public key |
| `~/.ssh/authorized_keys` | Public keys allowed to log in to this account |
| `~/.ssh/known_hosts` | Host identities previously accepted by this client |

Generate an Ed25519 key pair:

```bash
ssh-keygen -t ed25519
```

Copy the public key to a remote account:

```bash
ssh-copy-id ankit@192.168.122.48
```

Then connect:

```bash
ssh ankit@192.168.122.48
```

Use a specific private key when needed:

```bash
ssh -i ~/.ssh/id_ed25519 ankit@192.168.122.48
```

**Never copy your private key to the server.** The server needs the public key; the private key stays with the client.

## 5. SSH file permissions

SSH may reject private keys or ignore authorization files if permissions are too open.

Common recommended permissions:

| Path | Typical permission |
|---|---:|
| `~/.ssh/` | `700` |
| Private key | `600` |
| Public key | `644` |
| `authorized_keys` | `600` |

Set permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/authorized_keys
```

The files should also be owned by the intended user. Do not apply permissions blindly to files you have not inspected.

## 6. Host keys and `known_hosts`

The server has its own **host key**, which identifies the server to clients. This is different from a user's login key pair.

On the first connection, SSH may ask whether you trust the server's host identity. Verify the host-key fingerprint through a trusted channel before accepting it.

The client records accepted host identities in:

```bash
~/.ssh/known_hosts
```

If SSH reports:

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

Do not blindly bypass the warning. First investigate and verify why the host key changed. Possible explanations include a server reinstall, regenerated host keys, an IP address being reassigned, or a potential man-in-the-middle attack.

After independently verifying the new fingerprint, remove the old entry if appropriate:

```bash
ssh-keygen -R 192.168.122.48
```

Then reconnect and verify the new fingerprint.

## 7. Copy files with SCP

`scp` securely copies files between machines over SSH.

```bash
# Laptop to server
scp backup.tar.gz ankit@192.168.122.48:/home/ankit/

# Server to laptop (current local directory)
scp ankit@192.168.122.48:/var/log/syslog .

# Copy a directory recursively
scp -r project/ ankit@192.168.122.48:/home/ankit/
```

General form:

```bash
scp SOURCE USER@SERVER:DESTINATION
```

For a download, the remote source comes first:

```bash
scp USER@SERVER:/remote/path/file .
```

## 8. Useful SSH options

```bash
ssh -p 2222 ankit@server_ip
ssh -i ~/.ssh/id_ed25519 ankit@server_ip
ssh -v ankit@server_ip
```

- `-p`: specify the remote SSH port.
- `-i`: specify the identity/private-key file.
- `-v`: verbose output for troubleshooting.

You can combine options:

```bash
ssh -i ~/.ssh/id_ed25519 -p 2222 ankit@server_ip
```

## 9. SSH server configuration

The server configuration is commonly stored at:

```text
/etc/ssh/sshd_config
```

Check its syntax before applying changes:

```bash
sudo sshd -t
```

No output normally means the syntax check passed.

After a valid change, reload the service (unit name may vary):

```bash
sudo systemctl reload ssh
```

A common security setting is:

```text
PasswordAuthentication no
```

Only disable password authentication after key-based login has been tested successfully in a separate session and you have a recovery route. Otherwise, you may lock yourself out. Also check for included configuration files and distribution-specific defaults.

## 10. Common SSH errors

| Error | Likely area to investigate |
|---|---|
| `Connection refused` | No listener on the expected address/port, or an active reject |
| `Connection timed out` | Network connectivity, routing, firewall, NAT, or upstream filtering |
| `Permission denied` | Authentication, account restrictions, key placement, or permissions |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Host key changed; verify the server identity before updating `known_hosts` |

A useful troubleshooting sequence:

1. Confirm the server is reachable at the network level.
2. On the server, check the service: `systemctl status ssh`.
3. Check the listening socket: `ss -tlnp | grep ':22'`.
4. Check firewall and routing rules.
5. For authentication failures, inspect the user's `authorized_keys`, ownership, permissions, and server logs.
6. Use client-side verbose output: `ssh -v user@server`.
7. Inspect server logs (unit name may be `ssh` or `sshd`):

```bash
sudo journalctl -u ssh -n 50
```

## 11. Safe practical checklist

Before changing SSH settings on a remote server:

- Keep an existing working session open.
- Confirm you have a recovery path or console access.
- Test key-based login in a second session.
- Validate configuration with `sshd -t`.
- Reload rather than restart when appropriate.
- Verify that a new connection works before closing the old session.

---

**Key principle:** SSH provides secure remote access, but secure administration also depends on protecting private keys, verifying server host keys, using appropriate permissions, and testing configuration changes carefully.
