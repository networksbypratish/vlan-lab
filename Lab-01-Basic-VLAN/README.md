# Lab 01 - Basic VLAN Configuration

## Objective

Learn how to create VLANs, assign switch ports to VLANs, and verify communication between devices in the same VLAN.

---

## Topology


(![alt text](Topology.png))

---

## Devices Used

- 1 × Cisco 2960 Switch
- 3 × PCs
- Copper Straight-Through Cables

---

## Network Diagram

```
        PC1             PC2             PC3
         |               |               |
       Fa0/1           Fa0/2          Fa0/3
         |               |               |
    +-----------------------------------------+
    |             Cisco 2960 Switch           |
    +-----------------------------------------+
```

---

## VLAN Configuration

| VLAN ID | Name |
|---------|------|
| 10 | IT |
| 20 | HR |

---

## Port Assignment

| Interface | VLAN | Device |
|-----------|------|--------|
| Fa0/1 | VLAN 10 | PC1 |
| Fa0/2 | VLAN 10 | PC2 |
| Fa0/3 | VLAN 20 | PC3 |

---

## IP Addressing

| Device | IP Address | Subnet Mask |
|---------|------------|-------------|
| PC1 | 192.168.10.10 | 255.255.255.0 |
| PC2 | 192.168.10.20 | 255.255.255.0 |
| PC3 | 192.168.20.10 | 255.255.255.0 |

---

## Cisco Configuration

### Create VLANs

```bash
enable
configure terminal

vlan 10
name IT

vlan 20
name HR
```

### Configure Access Ports

```bash
interface fa0/1
switchport mode access
switchport access vlan 10

interface fa0/2
switchport mode access
switchport access vlan 10

interface fa0/3
switchport mode access
switchport access vlan 20

end
```

---

## Verification Commands

```bash
show vlan brief
```

---

## Expected Results

✅ PC1 can ping PC2

❌ PC1 cannot ping PC3

---

## Concepts Learned

- VLAN (Virtual Local Area Network)
- Access Port
- Broadcast Domain
- VLAN Creation
- Port Assignment
- VLAN Verification

---

## Author

**Pratish Kalika**

CCNA Packet Tracer Practice Lab