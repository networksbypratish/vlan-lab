# CCNA Lab 01 – Static Routing (2 Routers)

## Objective

The objective of this lab is to configure **static routing** between two routers so that two different LANs can communicate with each other.

---

## Topology

```
PC0 ---- Switch0 ---- Router1 ===== Router2 ---- Switch1 ---- PC1
```

---

## IP Addressing

| Device | Interface | IP Address | Subnet Mask |
|----------|-----------|----------------|----------------|
| PC0 | NIC | 192.168.1.10 | 255.255.255.0 |
| Router1 | G0/0 | 192.168.1.1 | 255.255.255.0 |
| Router1 | G0/1 | 10.0.0.1 | 255.255.255.252 |
| Router2 | G0/1 | 10.0.0.2 | 255.255.255.252 |
| Router2 | G0/0 | 192.168.2.1 | 255.255.255.0 |
| PC1 | NIC | 192.168.2.10 | 255.255.255.0 |

---

## Default Gateways

### PC0

- IP Address: **192.168.1.10**
- Default Gateway: **192.168.1.1**

### PC1

- IP Address: **192.168.2.10**
- Default Gateway: **192.168.2.1**

---

## Router 1 Configuration

```bash
enable
configure terminal

interface g0/0
ip address 192.168.1.1 255.255.255.0
no shutdown

interface g0/1
ip address 10.0.0.1 255.255.255.252
no shutdown

ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

---

## Router 2 Configuration

```bash
enable
configure terminal

interface g0/0
ip address 192.168.2.1 255.255.255.0
no shutdown

interface g0/1
ip address 10.0.0.2 255.255.255.252
no shutdown

ip route 192.168.1.0 255.255.255.0 10.0.0.1
```

---

## Verification

Run the following commands:

```bash
show ip interface brief
show ip route
```

From PC0:

```bash
ping 192.168.2.10
```

From PC1:

```bash
ping 192.168.1.10
```

---

## What I Learned

- Configured router interfaces
- Assigned IP addresses to routers and PCs
- Configured static routes using the `ip route` command
- Understood the purpose of the next-hop IP address
- Verified connectivity using `ping`
- Examined routing tables using `show ip route`
- Learned that routers make forwarding decisions based on **destination networks**, not individual host IP addresses

---

## Files Included

- `Static-Routing-Lab.pkt`
- `README.md`
- `topology.png`

---

## Author

**Pratish Kalika**

Learning Cisco CCNA through hands-on Cisco Packet Tracer labs.