# Linux Networking Administration — Short Notes

## 1. Network interfaces

A network interface is a connection point through which a system communicates over a network.

Useful commands:

```bash
ip link                 # Show network interfaces and link state
ip addr                 # Show interfaces and IP addresses
ip -br addr             # Short, readable interface/IP summary
ip link show enp1s0     # Inspect one interface
```

Common interfaces:

- `lo`: loopback interface; used by the system to communicate with itself.
- `enp...`: commonly an Ethernet interface.
- `wlp...`: commonly a Wi-Fi interface.
- `docker0` / `br-...`: Docker virtual bridge interfaces.
- `virbr0`: commonly a libvirt virtual bridge.
- `vnet...`: virtual interface connected to a VM.

Interface state:

- `UP`: administratively enabled.
- `DOWN`: administratively disabled.
- `LOWER_UP`: the lower layer reports an active link/carrier.
- `UP` alone does not guarantee working connectivity.

Bring an interface up or down (use the correct interface name):

```bash
sudo ip link set enp1s0 up
sudo ip link set enp1s0 down
```

Loopback commonly uses `127.0.0.1` (IPv4) and `::1` (IPv6).

## 2. IP addresses and private IPv4

An IP address identifies an interface logically at Layer 3.

Show addresses:

```bash
ip addr
ip -br addr
```

Private IPv4 ranges:

| Range | CIDR |
|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` |

Private addresses are normally not directly routable across the public internet. NAT is commonly used to provide internet access.

### CIDR and subnet example

`192.168.122.48/24` means:

- `/24`: 24 network bits and 8 host bits.
- Subnet mask: `255.255.255.0`.
- Network address: `192.168.122.0`.
- Broadcast address: `192.168.122.255`.
- A traditional `/24` has 256 total addresses, usually 254 assignable host addresses.

The `/24` is the prefix length; it does not mean the IP address is 24 bits long.

## 3. Default gateway and routing

A routing table tells Linux where to send packets.

```bash
ip route
```

Example:

```text
default via 192.168.122.1 dev enp1s0
192.168.122.0/24 dev enp1s0 proto kernel scope link src 192.168.122.48
```

Interpretation:

- `default`: route used when no more specific route matches.
- `via 192.168.122.1`: next-hop gateway.
- `dev enp1s0`: interface used.
- `src 192.168.122.48`: preferred source address.

A default gateway forwards traffic toward other networks. A host generally sends traffic for its local subnet directly to the destination; traffic for other networks goes to the gateway.

## 4. DNS

DNS resolves names such as `example.com` to IP addresses.

Useful commands:

```bash
getent hosts google.com
getent ahostsv4 google.com
getent ahostsv6 google.com
cat /etc/resolv.conf
resolvectl status             # On systems using systemd-resolved
```

`getent ahostsv4` requests IPv4 results; `getent ahostsv6` requests IPv6 results.

### DNS troubleshooting

If pinging an IP works but a domain name does not, DNS resolution is a likely issue.

Example:

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
getent hosts google.com
```

A successful IP ping does not prove DNS is working.

## 5. DHCP

DHCP automatically provides network configuration, commonly including:

- IP address
- Subnet/prefix
- Default gateway
- DNS servers

On Ubuntu systems using Netplan, inspect configuration with:

```bash
cat /etc/netplan/*.yaml
```

Example:

```yaml
network:
  version: 2
  ethernets:
    enp1s0:
      dhcp4: true
```

`dhcp4: true` requests IPv4 configuration through DHCP.

An address in `169.254.0.0/16` is IPv4 link-local. It can be self-assigned when DHCP configuration fails; investigate the DHCP server/client and network connection.

## 6. NAT and virtual networks

NAT (Network Address Translation) allows private-addressed devices to communicate with external networks through address translation, commonly sharing an external address.

Virtualization and container tools create virtual network interfaces and bridges. These are software interfaces; they do not require a separate physical network card.

Examples:

- Docker default bridge: often `docker0`, commonly `172.17.0.0/16`.
- Libvirt default network: often `virbr0`, commonly `192.168.122.0/24`.
- A bridge interface commonly acts as the gateway for its virtual subnet.

Inspect Docker networking:

```bash
docker network ls
docker network inspect bridge
docker ps
ip link show docker0
```

Inspect libvirt networking:

```bash
ip -br addr
ip route
sudo ss -tulpn
```

A virtual bridge showing `DOWN` is not, by itself, proof that Docker or virtualization is broken. Check whether the network is active and whether containers/VMs are connected.

## 7. MAC addresses

A MAC address is a Layer 2 address associated with a network interface.

- IP address: logical Layer 3 addressing.
- MAC address: Layer 2 addressing on a local network.
- Physical Ethernet/Wi-Fi interfaces normally have a factory-assigned MAC.
- Virtual interfaces (such as container `eth0` interfaces and virtual bridges) can also have MAC addresses.
- Loopback does not need a physical Ethernet MAC.

Inspect a MAC address:

```bash
ip link show
ip link show wlp0s20f3
```

Where supported, inspect the permanent hardware address:

```bash
sudo ethtool -P wlp0s20f3
```

The factory/permanent address and the currently used address are not necessarily the same. Linux, NetworkManager, Wi-Fi privacy features, and virtual networking can use an overridden or randomized MAC. Software changes the address presented by the interface; it does not physically rewrite the factory-assigned address.

A MAC address should be unique within the relevant Layer 2 network to avoid address conflicts.

## 8. Ports and listening services

An IP identifies a host/interface; a port identifies an application endpoint on that host.

Common ports:

| Port | Common service |
|---:|---|
| 22/TCP | SSH |
| 53/TCP and UDP | DNS |
| 67/UDP | DHCP server |
| 68/UDP | DHCP client |
| 80/TCP | HTTP |
| 443/TCP | HTTPS |
| 3306/TCP | MySQL |
| 5432/TCP | PostgreSQL |
| 6379/TCP | Redis |

Inspect sockets:

```bash
sudo ss -tulpn
ss -tuln
ss -tan
```

Options in `ss -tulpn`:

- `-t`: TCP
- `-u`: UDP
- `-l`: listening sockets
- `-p`: process using the socket (may require privileges)
- `-n`: numeric addresses and ports

Useful distinctions:

- `ss -tulpn`: listening TCP/UDP sockets.
- `ss -tan`: TCP sockets, including established connections.
- `systemctl status ssh`: checks the SSH service state.
- `ss -tulpn`: checks which sockets are listening.

Examples of listening addresses:

| Address | Meaning |
|---|---|
| `127.0.0.1:5900` | Listening only on IPv4 localhost |
| `0.0.0.0:22` | Listening on all IPv4 interfaces |
| `[::]:22` | Listening on all IPv6 interfaces (subject to system/socket configuration) |
| `10.0.0.5:22` | Listening on that specific IPv4 address |

Listening on all interfaces does not automatically mean a service is reachable from the internet. Firewalls, routing, NAT, and upstream network policy also matter.

## 9. Network troubleshooting workflow

Use a step-by-step approach rather than changing settings randomly.

### Step 1: Check interface and IP

```bash
ip -br addr
ip link
```

Check that the expected interface is enabled and has an appropriate IP address.

### Step 2: Check routes and gateway

```bash
ip route
ping -c 4 <gateway-ip>
```

### Step 3: Test external IP connectivity

```bash
ping -c 4 8.8.8.8
```

Some networks block ICMP, so a failed ping alone does not prove all connectivity is down.

### Step 4: Test DNS

```bash
getent hosts google.com
ping -c 4 google.com
```

### Step 5: Check listening ports and services

```bash
sudo ss -tulpn
systemctl status <service>
```

### Common diagnostic patterns

| Observation | Likely area to investigate |
|---|---|
| Interface is down | Interface state, cable/Wi-Fi association, driver, virtual link |
| No expected IP / `169.254.x.x` | DHCP or network configuration |
| Gateway unreachable | Local link, subnet, Wi-Fi/Ethernet, VLAN, gateway |
| Gateway works, external IP fails | Routing, NAT, firewall, upstream connectivity |
| External IP works, domain fails | DNS |
| Service is active but port is not listening | Service configuration, bind address, startup errors |
| Port listens but remote connection fails | Firewall, routing, NAT, access rules, remote path |

Useful additional tools:

```bash
tracepath 8.8.8.8
traceroute 8.8.8.8        # May need installation
```

Some routers do not respond to traceroute probes, so `*` entries do not necessarily prove the path is broken.

## 10. Practical examples from a NixOS host

Example values observed during practice (these are machine-specific, not universal):

| Interface | Address | Role |
|---|---|---|
| `wlp0s20f3` | `10.51.87.125/24` | Wi-Fi |
| `virbr0` | `192.168.122.1/24` | Libvirt bridge |
| `docker0` | `172.17.0.1/16` | Docker default bridge |

The default route was:

```text
default via 10.51.87.234 dev wlp0s20f3
```

Therefore, ordinary external traffic used the Wi-Fi interface and its gateway.

The libvirt host showed `dnsmasq` listening on port 53 (DNS) and UDP port 67 (DHCP) for the virtual network. SSH (`sshd`) was listening on port 22.

---

## Quick revision

- `ip -br addr`: interfaces and IP addresses.
- `ip route`: routing table and default gateway.
- `getent hosts name`: test name resolution.
- `ss -tulpn`: listening TCP/UDP sockets and processes.
- `169.254.x.x`: IPv4 link-local; often indicates DHCP trouble.
- `0.0.0.0:PORT`: listen on all IPv4 interfaces.
- `127.0.0.1:PORT`: listen only on IPv4 localhost.
- Docker/libvirt bridges and container/VM interfaces are virtual, but can have MAC and IP addresses.
- A service being active does not guarantee that its port is listening or remotely reachable.
