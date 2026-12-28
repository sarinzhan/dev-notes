---
title: Linux networking guide: interfaces, routing and namespaces in practice
tags: [linux, networking, iproute2, namespaces, troubleshooting]
learned: 2026-12-28
---
## TL;DR
Most Linux network problems come down to five questions: is the interface up, does it have an IP, is there a route, does the neighbour answer, and does DNS work. This guide takes them in that order, with the command for each step. Network namespaces and `veth` cables then let you build small networks on one machine and watch the same steps happen. For the kernel side and the protocols, see [[linux-networking]].

## Key points
### The path of a packet
When you run `curl https://example.com`, Linux works through these steps. If one fails, the later ones never happen.
1. **DNS:** turn `example.com` into an IP address.
2. **Route:** find the route for that IP, which gives the outgoing interface, source IP and next hop.
3. **Neighbour:** find the MAC address of the next hop, usually the gateway.
4. **Send:** pass the packet through the firewall and out of the interface.
5. **Reply:** the other side needs a working route back.

| Question | Command |
|---|---|
| Is the interface up? | `ip -br link` |
| What is my IP? | `ip -br a` |
| Where do packets go? | `ip r` |
| Who is on my LAN? | `ip neigh` |
| Does the name resolve? | `getent hosts example.com` |
| What is listening? | `ss -tulpn` |
| What is on the wire? | `tcpdump -ni eth0` |

Commands that change settings, and `tcpdump`, need root.

### TCP/IP layers
TCP/IP has four layers; the L numbers come from the older seven-layer OSI model ([[osi-and-tcp-ip-models]]).

| TCP/IP layer | OSI number | What it does | Uses | Protocols | See it with |
|---|---|---|---|---|---|
| Application | L5–L7 | Gives the data meaning | Names, URLs | HTTP, DNS, SSH | `curl`, `dig` |
| Transport | L4 | Finds the right program | Ports | TCP, UDP | `ss` |
| Internet | L3 | Finds the right machine, across networks | IP addresses | IP, ICMP | `ip a`, `ip r`, `ping` |
| Link | L1–L2 | Delivers to the next device on the same network | MAC addresses | Ethernet, Wi-Fi, ARP | `ip link`, `ip neigh` |

Each layer adds its own header in front of the data; the receiver removes them in the opposite order:

```text
Application                                                   [ HTTP data ]
Transport (L4)                                   [ TCP: ports | HTTP data ]
Internet (L3)                    [ IP: addresses | TCP: ports | HTTP data ]
Link (L2)       [ Ethernet: MACs | IP: addresses | TCP: ports | HTTP data ]
```

- `ping` uses ICMP, which has no ports. A successful ping proves that the link and internet layers work, but says nothing about whether a program is listening.

### Interfaces and addresses
An interface is a network card, real or virtual. An address is an IP assigned to it, and one interface can have several.

```bash
ip -br link                               # interfaces and their state
ip -br a                                  # interfaces with IPs
ip link set eth0 up                       # turn on
ip addr add 192.168.1.10/24 dev eth0      # add an IP
ip addr del 192.168.1.10/24 dev eth0      # remove it
```

The number after the slash says how many bits identify the network; the rest identify hosts.

| CIDR | Netmask | Usable hosts | Typical use |
|---|---|---|---|
| `/32` | 255.255.255.255 | 1 | A single address |
| `/30` | 255.255.255.252 | 2 | Link between two routers |
| `/24` | 255.255.255.0 | 254 | Home or office LAN |
| `/16` | 255.255.0.0 | 65,534 | Large private network, Docker default |

- Private ranges, not routed on the internet: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` ([[ip-addressing-and-nat]]).
- A name such as `eth0@if12` means the interface is one end of a virtual cable whose other end is interface 12 in another namespace. This is typical inside a container.

### Interface types and layers
Linux interfaces work at L2 (Ethernet frames, MAC addresses) or L3 (IP packets only). Physical cards also cover L1. No interface type works at L4, where TCP and UDP ports live.

| Type | Layer | What it does | Example use |
|---|---|---|---|
| Ethernet (`eth0`, `enp3s0`) | L1 + L2 | Physical network card | Connect a server to a switch |
| Wi-Fi (`wlan0`) | L1 + L2 | Physical radio card | Connect a laptop to an access point |
| `bridge` | L2 | Virtual switch, forwards by MAC | `docker0` connects containers |
| `veth` | L2 | Virtual cable with two ends | Connect a container to a bridge |
| `vlan` | L2 | Splits one link using tags | Separate office and guest networks |
| `bond` | L2 | Joins several cards | Keep a server online if one cable fails |
| `macvlan` | L2 | Extra virtual cards, each with its own MAC | Give a container its own LAN address |
| `ipvlan` | L2 or L3 | Extra virtual cards sharing one MAC | Same, where the switch allows one MAC per port |
| `tap` | L2 | Passes frames to a program | Network card of a virtual machine |
| `tun` | L3 | Passes IP packets to a program | OpenVPN |
| `vxlan` | L2, carried over UDP | Stretches a LAN across an IP network | Kubernetes pods on different nodes |
| `wireguard` | L3, carried over UDP | Encrypted tunnel | VPN between home and office |
| `ipip`, `gre`, `sit` | L3 | Carry packets inside IP | Link two sites without encryption |
| `dummy` | L3 in practice | Interface that is always up | Hold a service IP |
| `lo` | L3 in practice | The machine talking to itself | Local database on `127.0.0.1` |

- An IP does not make an interface L3. The IP belongs to the kernel's network stack, so a bridge switches frames without one. It needs an IP only when the host itself uses that network, for example as the gateway.

Creating the common types (remove any of them with `ip link del <name>`):

```bash
ip -d link show eth0                      # details, including the type
ip -br link show type veth                # list one type only

# bridge and veth: plug one end of a cable into a switch
ip link add br0 type bridge
ip link add veth-a type veth peer name veth-b
ip link set veth-a master br0

# VLAN 10 on eth0 (the switch port must carry it as tagged)
ip link add link eth0 name eth0.10 type vlan id 10
ip addr add 192.168.10.5/24 dev eth0.10
ip link set eth0.10 up

# bond: use eth1, switch to eth2 if it fails (not the card your SSH session uses)
ip link add bond0 type bond mode active-backup miimon 100
ip link set eth1 down
ip link set eth2 down
ip link set eth1 master bond0
ip link set eth2 master bond0
ip link set bond0 up

# macvlan: a second virtual card on eth0
ip link add link eth0 name macvlan0 type macvlan mode bridge
ip link set macvlan0 up

# TUN and TAP: no link until a program opens them
ip tuntap add dev tun0 mode tun
ip tuntap add dev tap0 mode tap

# VXLAN between two hosts (on the other one swap local and remote, use 10.100.0.2/24)
ip link add vxlan100 type vxlan id 100 local 192.168.1.10 remote 192.168.1.20 dstport 4789 dev eth0
ip addr add 10.100.0.1/24 dev vxlan100
ip link set vxlan100 up

# dummy: an IP that does not depend on any cable
ip link add dummy0 type dummy
ip addr add 10.255.0.1/32 dev dummy0
ip link set dummy0 up
```

### Routing
The kernel picks the most specific matching route (the longest prefix). If two routes have the same prefix, the lower `metric` wins. Details: [[network-routing]].

```bash
$ ip r
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10

ip route get 8.8.8.8                      # which route would be used
ip route add 10.0.0.0/8 via 192.168.1.254 # add a static route
ip route add default via 192.168.1.1      # set the gateway
ip route del 10.0.0.0/8                   # remove a route

sysctl net.ipv4.ip_forward                # 0 = off, 1 = on
sysctl -w net.ipv4.ip_forward=1           # act as a router, until reboot
```

- With this table, `192.168.1.20` is reached directly and `8.8.8.8` goes through the gateway `192.168.1.1`.
- The gateway must be reachable through an existing route, so add the LAN route before the default one.
- By default Linux drops packets that are not addressed to it; `ip_forward=1` turns it into a router.
- With an empty `ip r`, only the machine's own addresses still work. Everything else, even the same LAN, fails with `Network is unreachable`.

### Neighbours (ARP)
On a LAN, packets are delivered by MAC address. ARP asks the network "who has 192.168.1.1?" and Linux stores the answer in the neighbour table ([[arp]]).

```bash
ip neigh                                  # show the table
ip neigh flush dev eth0                   # clear it
tcpdump -ni eth0 arp                      # watch requests and replies
```

| State | Meaning |
|---|---|
| `REACHABLE` | Confirmed recently |
| `STALE` | Known, but will be rechecked when used; this is normal |
| `INCOMPLETE` | Request sent, no answer yet |
| `FAILED` | No answer: the host is off, on another network, or the IP is wrong |

- For a remote IP such as `8.8.8.8`, Linux looks up the MAC of the gateway, not of the remote host.

### DNS
If `ping 8.8.8.8` works but `ping google.com` does not, the problem is DNS. Most programs check `/etc/hosts` first, then the servers in `/etc/resolv.conf`; the order is set in `/etc/nsswitch.conf` ([[dns-resolution]]).

```bash
getent hosts example.com                  # resolve the way programs do
dig +short example.com                    # ask DNS only, ignoring /etc/hosts
dig @1.1.1.1 example.com                  # ask a specific server
cat /etc/resolv.conf                      # configured servers
resolvectl status                         # real servers under systemd-resolved
```

- `127.0.0.53` in `resolv.conf` means systemd-resolved is running locally; `resolvectl` shows the servers it uses.
- If `dig @1.1.1.1` works but plain `dig` fails, the configured DNS server is the problem.

### Ports and sockets
An IP finds the machine and a port finds the program. A service accepts connections only on the address it listens on.

```bash
ss -tulpn                                 # listening TCP and UDP ports, with programs
ss -tn state established                  # open TCP connections
nc -vz 192.168.1.20 22                    # test a TCP port
curl -v http://192.168.1.20:8080          # test an HTTP service
```

| Listening address | Who can connect |
|---|---|
| `127.0.0.1:8080` | Only this machine |
| `192.168.1.10:8080` | Anyone who can reach that IP |
| `0.0.0.0:8080` | Anyone who can reach any IPv4 address of the machine |
| `[::]:8080` | The same for IPv6, and usually IPv4 too |

### Firewall and NAT
The kernel's firewall is netfilter. `nft` is the current tool; `iptables` is the older one, still seen in Docker and Kubernetes.

| Hook | Which packets it sees |
|---|---|
| `prerouting` | Everything arriving, before the routing decision; port forwarding happens here |
| `input` | Packets for this machine |
| `forward` | Packets passing through this machine |
| `output` | Packets this machine creates |
| `postrouting` | Everything leaving; source NAT happens here |

```bash
nft list ruleset                          # all rules
iptables -L -n -v                         # filter rules with packet counters
iptables -t nat -L -n -v                  # NAT rules

# masquerading: many private hosts share the router's own IP
iptables -t nat -A POSTROUTING -s 10.200.0.0/24 -o eth0 -j MASQUERADE
```

An nftables ruleset that allows SSH, ping and replies to your own connections, and drops all other incoming packets:

```text
table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iif "lo" accept
    meta l4proto { icmp, ipv6-icmp } accept
    tcp dport 22 accept
  }
}
```

### Making changes permanent
Everything set with `ip`, `sysctl -w`, `nft` or `iptables` is lost at reboot. Use the one configuration system your distribution already runs.

| System | Common on | Where the settings live |
|---|---|---|
| Netplan | Ubuntu | `/etc/netplan/*.yaml` |
| NetworkManager | Fedora, RHEL, most desktops | `nmcli` or `/etc/NetworkManager/system-connections/` |
| systemd-networkd | Minimal servers | `/etc/systemd/network/*.network` |
| ifupdown | Debian servers | `/etc/network/interfaces` |

A static address in Netplan; `netplan try` rolls back automatically if you do not confirm, which protects you over SSH:

```yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses: [192.168.1.10/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
```

The same with NetworkManager, where `"eth0"` is the connection name shown by `nmcli con show`:

```bash
nmcli con mod "eth0" ipv4.method manual ipv4.addresses 192.168.1.10/24 \
  ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1
nmcli con up "eth0"
```

- Forwarding: put `net.ipv4.ip_forward = 1` in `/etc/sysctl.d/99-forward.conf` and run `sysctl --system`.
- nftables: save the rules in `/etc/nftables.conf` and enable the `nftables` service.

### Troubleshooting
Work from the bottom up and stop at the first check that fails ([[network-debugging-toolkit]]).
1. `ip -br link`: is the interface UP?
2. `ip -br a`: does it have the right IP?
3. `ip r`: is there a LAN route and a default route?
4. `ping 192.168.1.1`: does the gateway answer?
5. `ping 8.8.8.8`: does the internet answer?
6. `getent hosts example.com`: does DNS work?
7. `nc -vz example.com 443`: is the port open?
8. `tcpdump -ni eth0 host 8.8.8.8`: do packets leave, and do replies return?

| Error | Likely cause |
|---|---|
| `Network is unreachable` | No matching route |
| `Destination Host Unreachable` | Route exists, but the next hop does not answer ARP |
| `No route to host` | Same as above, or a firewall rejected the packet |
| `Connection refused` | Host reached, but nothing listens on that port, or a firewall rejects it |
| `Connection timed out` | Packets dropped by a firewall, or replies cannot return |
| `Temporary failure in name resolution` | DNS server not reachable or not configured |
| `Name or service not known` | DNS works, but the name does not exist |

- To see where a path stops, use `tracepath 8.8.8.8` or `mtr 8.8.8.8`.

## Example
A network namespace is a private copy of the network with its own interfaces, IPs and routes, so one machine can act as several computers ([[virtualization-and-containers]]). `ip -n pc1 ...` runs an `ip` command inside `pc1`; `ip netns exec pc1 ...` runs any program there. A throwaway sandbox for the labs:

```bash
docker run -it --rm --privileged --name netlab ubuntu:24.04 bash
apt update && apt install -y iproute2 iputils-ping tcpdump iptables
```

### Lab 1: two computers joined by a cable

```text
pc1                         pc2
10.0.0.1/24                 10.0.0.2/24
    |                           |
   eth0                        eth0
    |                           |
    +-------- veth pair --------+
```

```bash
# two computers
ip netns add pc1
ip netns add pc2

# one cable, with an end in each
ip link add eth0 netns pc1 type veth peer name eth0 netns pc2

# an IP on each end
ip -n pc1 addr add 10.0.0.1/24 dev eth0
ip -n pc2 addr add 10.0.0.2/24 dev eth0

# switch both ends on
ip -n pc1 link set eth0 up
ip -n pc2 link set eth0 up

# test, then look at the route and the learned MAC
ip netns exec pc1 ping -c1 10.0.0.2
ip -n pc1 r
ip -n pc1 neigh

# clean up
ip netns del pc1
ip netns del pc2
```

1. **L3:** `pc1` finds that `10.0.0.2` is in its own network, `10.0.0.0/24`, so no router is needed.
2. **L2:** `pc1` asks by ARP who has `10.0.0.2`, and `pc2` answers with its MAC address.
3. **L2:** the packet travels through the veth pair in a frame addressed to that MAC.
4. **L3:** `pc2` sees its own IP and replies the same way.

### Lab 2: two networks joined by a router

```text
    pc1                       router                       pc2
10.0.1.10/24        10.0.1.1/24   10.0.2.1/24        10.0.2.10/24
gw 10.0.1.1              |             |              gw 10.0.2.1
     |                   |             |                   |
    eth0 ---- veth ---- eth1          eth2 ---- veth ---- eth0
```

```bash
# three machines
ip netns add pc1
ip netns add router
ip netns add pc2

# two cables, both ending at the router
ip link add eth0 netns pc1 type veth peer name eth1 netns router
ip link add eth0 netns pc2 type veth peer name eth2 netns router

# addresses
ip -n pc1 addr add 10.0.1.10/24 dev eth0
ip -n router addr add 10.0.1.1/24 dev eth1
ip -n router addr add 10.0.2.1/24 dev eth2
ip -n pc2 addr add 10.0.2.10/24 dev eth0

# switch everything on
ip -n pc1 link set eth0 up
ip -n router link set eth1 up
ip -n router link set eth2 up
ip -n pc2 link set eth0 up

# each computer sends other traffic to the router
ip -n pc1 route add default via 10.0.1.1
ip -n pc2 route add default via 10.0.2.1

# let the router pass packets on
ip netns exec router sysctl -w net.ipv4.ip_forward=1

# test: the reply shows ttl=63, because the router lowers the TTL by one
ip netns exec pc1 ping -c1 10.0.2.10

# second terminal: watch the MAC addresses, then repeat with eth2
ip netns exec router tcpdump -eni eth1 "arp or icmp"

# clean up
ip netns del pc1
ip netns del router
ip netns del pc2
```

The router replaces the link-layer header but keeps the IP addresses:

| Cable | Source MAC | Destination MAC | Source IP | Destination IP |
|---|---|---|---|---|
| `pc1` to `router` | `pc1` eth0 | `router` eth1 | 10.0.1.10 | 10.0.2.10 |
| `router` to `pc2` | `router` eth2 | `pc2` eth0 | 10.0.1.10 | 10.0.2.10 |

The same trip step by step, with host A as `pc1` and host B as `pc2` (B's address and the router's interface names differ slightly):

```anim
router-header-rewrite
```

### Lab 3: a container network with a bridge
A container's network is built from three kernel features: a namespace, a veth pair, and a bridge that connects several cables ([[docker-networking]]).

```text
+------------------------ Linux host ------------------------+
|  namespace red                      namespace blue         |
|  eth0 10.200.0.2/24                 eth0 10.200.0.3/24     |
|       |                                  |                 |
|    veth-red                          veth-blue             |
|       |                                  |                 |
|  +----+------ bridge br0 10.200.0.1/24 --+----+            |
|                       |                                    |
|               forwarding and NAT                           |
|                       |                                    |
|             host eth0 192.168.1.10/24                      |
+-----------------------|------------------------------------+
              router 192.168.1.1, internet
```

```bash
# the switch
ip link add br0 type bridge
ip addr add 10.200.0.1/24 dev br0
ip link set br0 up

# first "container"
ip netns add red
ip link add veth-red type veth peer name eth0 netns red
ip link set veth-red master br0 up
ip -n red link set lo up
ip -n red addr add 10.200.0.2/24 dev eth0
ip -n red link set eth0 up
ip -n red route add default via 10.200.0.1

# second "container"
ip netns add blue
ip link add veth-blue type veth peer name eth0 netns blue
ip link set veth-blue master br0 up
ip -n blue link set lo up
ip -n blue addr add 10.200.0.3/24 dev eth0
ip -n blue link set eth0 up
ip -n blue route add default via 10.200.0.1

# test
ip netns exec red ping -c1 10.200.0.3
ip netns exec red ip -br a                # eth0@if..., as inside a real container

# internet access from red: the host forwards and masquerades
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -A POSTROUTING -s 10.200.0.0/24 -o eth0 -j MASQUERADE
ip netns exec red ping -c1 8.8.8.8

# clean up
ip netns del red
ip netns del blue
ip link del br0
iptables -t nat -D POSTROUTING -s 10.200.0.0/24 -o eth0 -j MASQUERADE
```

## Pitfalls
- A service that works locally but not from another host is often listening on `127.0.0.1`. Inside a container that address means the container itself.
- Loading a `policy drop` ruleset over SSH without a rule for your real SSH port locks you out.
- Some hosts and networks block ping, so a failed ping alone does not prove that a host is down.
- With macvlan, the host itself cannot reach the container's address through the parent interface.
- If Docker is installed on the host, its firewall rules may block forwarded lab traffic, even between `red` and `blue`.
- `ip -all netns del` deletes every named namespace; run it only in a sandbox.
- Related: [[linux-networking]] for the kernel stack and protocols, [[tcpdump]] for reading captures, [[linux-commands]] for the rest of the shell toolbox.
