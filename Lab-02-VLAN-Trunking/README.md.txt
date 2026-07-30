# Lab 02 - VLAN Trunking Between Two Switches

## Objective

Learn how to configure VLAN trunking between two Cisco switches using IEEE 802.1Q encapsulation.

---

## Topology

![Topology](topology.png)

---

## Network Diagram

```
                VLAN 10

 PC1 ----------------------------- PC2
  |                                 |
Fa0/1                           Fa0/1
  |                                 |
+---------+                  +---------+
| Switch1 |==================| Switch2 |
+---------+     Trunk        +---------+
             Fa0/24 <-> Fa0/24
```

---

## Devices Used

- 2 × Cisco 2960 Switches
- 2 × PCs
- Copper Straight-Through Cables
- Copper Cross-Over Cable (or Auto)

---

## VLAN Configuration

| VLAN ID | Name |
|---------|------|
|10|IT|

---

## IP Addressing

| Device | IP Address | Subnet Mask |
|---------|------------|-------------|
|PC1|192.168.10.10|255.255.255.0|
|PC2|192.168.10.20|255.255.255.0|

---

## Port Assignment

### Switch1

| Interface | Configuration |
|-----------|---------------|
|Fa0/1|Access VLAN 10|
|Fa0/24|Trunk|

### Switch2

| Interface | Configuration |
|-----------|---------------|
|Fa0/1|Access VLAN 10|
|Fa0/24|Trunk|

---

## Switch1 Configuration

```bash
enable
configure terminal

vlan 10
name IT

interface fa0/1
switchport mode access
switchport access vlan 10

interface fa0/24
switchport mode trunk

end
```

---

## Switch2 Configuration

```bash
enable
configure terminal

vlan 10
name IT

interface fa0/1
switchport mode access
switchport access vlan 10

interface fa0/24
switchport mode trunk

end
```

---

## Verification Commands

### Verify VLANs

```bash
show vlan brief
```

### Verify Trunk

```bash
show interfaces trunk
```

---

## Test Results

✅ PC1 successfully pinged PC2

✅ Trunk status: UP

✅ VLAN 10 traffic crossed both switches successfully


---

## Concepts Learned

- VLAN Creation
- Access Ports
- Trunk Ports
- IEEE 802.1Q
- VLAN Tagging
- Inter-switch Communication

---

## Author

**Pratish Kalika**

CCNA Packet Tracer Practice