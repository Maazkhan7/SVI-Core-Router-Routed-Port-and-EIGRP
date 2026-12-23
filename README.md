<div align="center">

# 🏗️ SVI + Core Router: Routed Port and EIGRP

### Multilayer Switch (VLANs) + Core Router · Switching Series · Lab 5 · Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-049fd9?style=for-the-badge)
![SVI](https://img.shields.io/badge/SVI-Inter--VLAN-red?style=for-the-badge)
![Routed Port](https://img.shields.io/badge/Routed%20Port-no%20switchport-orange?style=for-the-badge)
![EIGRP](https://img.shields.io/badge/EIGRP-AS%201-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Verified-success?style=for-the-badge)

*VLANs inside the switch. The rest of the network above it.*

</div>

---

## 📑 Table of Contents
1. [Overview](#-overview)
2. [Topology](#-topology)
3. [Addressing Table](#-addressing-table)
4. [Design Roles](#-design-roles)
5. [Theory](#-theory)
6. [Configuration](#-configuration)
7. [Verification: Stage by Stage](#-verification-stage-by-stage)
8. [Reading the Routing Tables](#-reading-the-routing-tables)
9. [Packet Path Walkthrough](#-packet-path-walkthrough)
10. [Test Matrix](#-test-matrix)
11. [Observations](#-observations)
12. [Key Takeaways](#-key-takeaways)
13. [Troubleshooting Notes](#-troubleshooting-notes)
14. [Next Labs](#-next-labs-in-the-switching-series)
15. [Author](#-author)

---

## 🎯 Overview

In **Lab 4**, a multilayer switch routed between VLANs using **SVIs**, but only inside itself. This lab connects that switch to a **core router**, so the VLANs can reach networks beyond the switch.

The link between them is a **routed port** (`no switchport`), and both devices share their networks automatically using **EIGRP**.

| Item | Detail |
|---|---|
| Switch | Cisco 3560-24PS **Multilayer Switch0** (hostname `SW-1`) |
| Core router | Cisco 2911 **Router0** (hostname `R1`) |
| VLAN 10 | `HR`: 192.168.1.0/24, SVI **Vlan10 = 192.168.1.1** |
| VLAN 20 | `Sale`: 200.100.100.0/24, SVI **Vlan20 = 200.100.100.1** |
| Uplink | **Routed port** SW-1 Gi0/2 (1.1.1.2) ↔ R1 Gi0/0 (1.1.1.1), network 1.0.0.0/8 |
| Remote network | Router's **Loopback1: 50.50.50.50/32** |
| Routing protocol | **EIGRP, AS 1** |

---

## 🗺 Topology

![Network topology](images/topology.png)

```
                         ┌─────────────────────────┐
                         │    Router0 (R1) 2911    │   ← core layer
                         │  Loopback1 50.50.50.50  │
                         │  Gi0/0     1.1.1.1/8    │
                         └────────────┬────────────┘
                                      │  routed link (1.0.0.0/8)
                                      │  EIGRP AS 1
                       Gi0/2  1.1.1.2/8 (no switchport)
                         ┌────────────┴────────────┐
                         │ Multilayer Switch0      │   ← access / distribution
                         │ SW-1  3560-24PS         │
                         │ SVI Vlan10 192.168.1.1  │
                         │ SVI Vlan20 200.100.100.1│
                         └─┬──────┬───────┬──────┬─┘
                     Fa0/1 │ Fa0/2│ Fa0/11│ Fa0/12│
                         ┌─┴┐   ┌─┴┐    ┌─┴┐    ┌─┴┐
                         │PC0│  │PC1│   │PC2│   │PC3│
                         └───┘  └───┘   └───┘   └───┘
                    ┌ VLAN 10 (HR) ┐  ┌ VLAN 20 (Sale) ┐
                    192.168.1.2  .1.3   200.100.100.2  .100.3
```

---

## 📋 Addressing Table

| Device | Interface | IP Address | Role |
|---|---|---|---|
| SW-1 | Vlan10 (SVI) | 192.168.1.1/24 | Gateway for VLAN 10 |
| SW-1 | Vlan20 (SVI) | 200.100.100.1/24 | Gateway for VLAN 20 |
| SW-1 | **GigabitEthernet0/2** (routed port) | **1.1.1.2/8** | Uplink to the core router |
| R1 | **GigabitEthernet0/0** | **1.1.1.1/8** | Link to the switch |
| R1 | **Loopback1** | **50.50.50.50/32** | A network "beyond the core" |
| PC0 | NIC | 192.168.1.2/24 | VLAN 10 |
| PC1 | NIC | 192.168.1.3/24 | VLAN 10 |
| PC2 | NIC | 200.100.100.2/24 | VLAN 20 |
| PC3 | NIC | 200.100.100.3/24 | VLAN 20 |

---

## 🏢 Design Roles

| Layer | Device | What it does here |
|---|---|---|
| **Access** | SW-1 access ports | Connects the PCs into VLAN 10 and VLAN 20 |
| **Distribution** | SW-1 SVIs + `ip routing` | Routes between the VLANs and acts as each VLAN's gateway |
| **Core** | R1 | Sits above the switch and provides the path to other networks (here, the loopback) |

---

## 📚 Theory

### Three kinds of switch port on a multilayer switch

| Port type | Command | Carries | IP address on the port? |
|---|---|---|---|
| **Access port** | `switchport mode access` | One VLAN | ❌ No |
| **Trunk port** | `switchport mode trunk` | Many VLANs | ❌ No |
| **Routed port (this lab)** | **`no switchport`** | One Layer 3 link | ✅ **Yes** |

| Term | Meaning |
|---|---|
| **SVI** | Virtual Layer 3 interface for a **VLAN**: the VLAN's gateway |
| **Routed port** | A **physical** port turned into a Layer 3 interface (`no switchport`) |
| Why a routed port for the uplink? | It is a **point-to-point router link**, so no VLAN is involved |

### EIGRP basics used here

| Concept | Meaning |
|---|---|
| `router eigrp 1` | EIGRP process, **AS 1** (must match on both sides) |
| `network 1.0.0.0` | Run EIGRP on the interface(s) in 1.0.0.0 and advertise that network |
| `network 192.168.1.0 0.0.0.255` | Advertise the 192.168.1.0/24 network (**wildcard** mask) |
| `network 50.50.50.50 0.0.0.0` | Advertise **one exact address** (the loopback) |
| **D** in the routing table | Route learned from EIGRP (**administrative distance 90**) |

---

## ⚙️ Configuration

### 1. VLANs and access ports (SW-1)

```
SW-1(config)# vlan 10
SW-1(config-vlan)# name HR

SW-1# vlan database
SW-1(vlan)# vlan 20 name Sale

SW-1(config)# interface range fastEthernet 0/1-10
SW-1(config-if-range)# switchport mode access
SW-1(config-if-range)# switchport access vlan 10

SW-1(config)# interface range fastEthernet 0/11-20
SW-1(config-if-range)# switchport mode access
SW-1(config-if-range)# switchport access vlan 20
```

### 2. SVIs and routing (SW-1)

```
SW-1(config)# interface vlan 10
SW-1(config-if)# ip address 192.168.1.1 255.255.255.0

SW-1(config)# interface vlan 20
SW-1(config-if)# ip address 200.100.100.1 255.255.255.0

SW-1(config)# ip routing
```

### 3. The routed uplink to the core router (SW-1)

```
SW-1(config)# interface gigabitEthernet 0/2
SW-1(config-if)# no switchport
SW-1(config-if)# ip address 1.1.1.2 255.0.0.0
SW-1(config-if)# no shutdown
```

### 4. The core router (R1)

```
R1(config)# interface loopback 1
R1(config-if)# ip address 50.50.50.50 255.255.255.255

R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 1.1.1.1 255.0.0.0
R1(config-if)# no shutdown
```

### 5. EIGRP on both devices

```
SW-1(config)# router eigrp 1
SW-1(config-router)# network 1.0.0.0
SW-1(config-router)# network 200.100.100.0 0.0.0.255
SW-1(config-router)# network 192.168.1.0 0.0.0.255

R1(config)# router eigrp 1
R1(config-router)# network 1.0.0.0
R1(config-router)# network 50.50.50.50 0.0.0.0
R1(config-router)# do wr
```

### Config breakdown

| Command | Purpose |
|---|---|
| `ip routing` | Turns the switch into a Layer 3 device |
| `no switchport` | Converts Gi0/2 into a **routed port** that can hold an IP address |
| `ip address 1.1.1.2 255.0.0.0` | The switch's side of the point-to-point link |
| `interface loopback 1` + `50.50.50.50/32` | A stable test network that never goes down |
| `router eigrp 1` | Same AS number on both devices |
| `network 192.168.1.0 0.0.0.255` | Advertise VLAN 10's subnet |
| `network 50.50.50.50 0.0.0.0` | Advertise only the loopback address |

---

## ✅ Verification: Stage by Stage

### 🗺 Stage 1: Routing table on the switch (SW-1)

```
SW-1# show ip route
Gateway of last resort is not set

C    1.0.0.0/8 is directly connected, GigabitEthernet0/2
     50.0.0.0/32 is subnetted, 1 subnets
D       50.50.50.50 [90/130816] via 1.1.1.1, 00:00:37, GigabitEthernet0/2
C    192.168.1.0/24 is directly connected, Vlan10
C    200.100.100.0/24 is directly connected, Vlan20
```

**Annotations**

| Route | Meaning |
|---|---|
| `C 1.0.0.0/8 … Gi0/2` | The **routed port's** link network: directly connected |
| `D 50.50.50.50 [90/130816] via 1.1.1.1` | **Learned from the core router by EIGRP.** `90` is the administrative distance, `130816` the metric, `1.1.1.1` the next hop |
| `C 192.168.1.0/24 … Vlan10` | VLAN 10 via its **SVI** |
| `C 200.100.100.0/24 … Vlan20` | VLAN 20 via its **SVI** |

---

### 🗺 Stage 2: Routing table on the core router (R1)

```
R1# show ip route
Gateway of last resort is not set

     1.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       1.0.0.0/8 is directly connected, GigabitEthernet0/0
L       1.1.1.1/32 is directly connected, GigabitEthernet0/0
     50.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
D       50.0.0.0/8 [90/131072] via 1.1.1.2, 00:00:50, GigabitEthernet0/0
C       50.50.50.50/32 is directly connected, Loopback1
D    192.168.1.0/24 [90/25625856] via 1.1.1.2, 00:00:38, GigabitEthernet0/0
D    200.100.100.0/24 [90/25625856] via 1.1.1.2, 00:00:50, GigabitEthernet0/0
```

**Annotations**

| Route | Meaning |
|---|---|
| `C 1.0.0.0/8` and `L 1.1.1.1/32` | The link network and the router's own address |
| `C 50.50.50.50/32 … Loopback1` | The router's own loopback |
| **`D 192.168.1.0/24 … via 1.1.1.2`** | **VLAN 10, learned from the switch by EIGRP** |
| **`D 200.100.100.0/24 … via 1.1.1.2`** | **VLAN 20, learned from the switch by EIGRP** |
| `D 50.0.0.0/8 … via 1.1.1.2` | A summary route. See [Observations](#-observations) |

The two VLAN networks were **never typed in on the router**. EIGRP delivered them.

---

### 🟢 Stage 3: PC0 (VLAN 10) tests

```
PC0> ping 50.50.50.50
Reply from 50.50.50.50: bytes=32 time<1ms TTL=254  (x4)
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

PC0> ping 200.100.100.2
Request timed out.
Reply from 200.100.100.2: bytes=32 time<1ms TTL=127  (x3)
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)

PC0> ping 1.1.1.1
Reply from 1.1.1.1: bytes=32 time<1ms TTL=254  (x4)
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Annotations**
- **50.50.50.50 and 1.1.1.1, TTL 254:** the router replies with 255 and the reply crosses **one hop** (the multilayer switch) on the way back to the PC, giving 254.
- **200.100.100.2, TTL 127:** inter-VLAN routing **inside the switch**: 128 minus one hop.
- The **first packet to VLAN 20 is lost** while ARP resolves, as in the earlier labs. Then it works.

---

## 🔎 Reading the Routing Tables

```
D   50.50.50.50  [90 / 130816]  via 1.1.1.1,  00:00:37,  GigabitEthernet0/2
│        │         │     │            │           │               │
│        │         │     │            │           │               └─ exit interface (routed port)
│        │         │     │            │           └─ how long the route has existed
│        │         │     │            └─ next hop (the core router)
│        │         │     └─ EIGRP metric
│        │         └─ administrative distance (EIGRP internal = 90)
│        └─ destination network
└─ code D = EIGRP
```

| Code | Source | Administrative distance |
|---|---|---|
| **C** | Directly connected | 0 |
| **L** | Local interface address | 0 |
| **D** | EIGRP (internal) | **90** |

---

## 🛣 Packet Path Walkthrough

### PC0 → 50.50.50.50 (the loopback beyond the core)

```
 PC0 ──► SW-1 Fa0/1 [VLAN 10] ──► SVI Vlan10 ──② route lookup──►
         │ D 50.50.50.50 via 1.1.1.1 (EIGRP)
         ▼ ③
   Gi0/2 (routed port) ═════════════► R1 Gi0/0 ──► Loopback1 (50.50.50.50)
                                          │
        reply: R1 uses  D 192.168.1.0/24 via 1.1.1.2  (also EIGRP)
```

| Step | What happens |
|---|---|
| ① | PC0 sends the packet to its gateway, the **Vlan10 SVI** |
| ② | SW-1 looks up 50.50.50.50 and finds the EIGRP route via 1.1.1.1 |
| ③ | It leaves through the **routed port Gi0/2** toward R1 |
| ④ | R1 owns 50.50.50.50 and replies. For the return trip it uses its EIGRP route to **192.168.1.0/24** via 1.1.1.2 |

> Both directions work **only because both devices learned each other's networks**.

---

## 🧪 Test Matrix

| # | Source | Destination | Result | Path |
|---|---|---|---|---|
| 1 | PC0 (VLAN 10) | 50.50.50.50 (core loopback) | ✅ 4/4, TTL 254 | SVI → routed port → R1 |
| 2 | PC0 (VLAN 10) | PC2 (VLAN 20) | ✅ 3/4, TTL 127 | Inside the switch (SVI to SVI) |
| 3 | PC0 (VLAN 10) | 1.1.1.1 (R1 link address) | ✅ 4/4, TTL 254 | SVI → routed port → R1 |

---

## 🔍 Observations

| Observation | What it means | Suggestion |
|---|---|---|
| R1 has **`D 50.0.0.0/8`** besides its own `C 50.50.50.50/32` | EIGRP **auto-summary** (on by default) is turning the /32 into a classful 50.0.0.0/8 route that comes back to R1 | Add `no auto-summary` under `router eigrp 1` on both devices for clean, exact routes |
| Metric to the VLANs is large (`25625856`) | SVIs report low default bandwidth and high delay values | Normal for virtual interfaces in this lab |
| EIGRP neighbour table not captured | The routes prove the neighbourship, but not the details | Add `show ip eigrp neighbors` |

```
SW-1(config)# router eigrp 1
SW-1(config-router)# no auto-summary
R1(config)# router eigrp 1
R1(config-router)# no auto-summary
```

---

## 💡 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | An **SVI** routes for a VLAN, and a **routed port** (`no switchport`) links to another Layer 3 device |
| 2 | A routed port is a **physical Layer 3 interface** and has no VLAN |
| 3 | **EIGRP** lets the switch and router learn each other's networks automatically |
| 4 | `network x.x.x.x wildcard` advertises a subnet. `0.0.0.0` advertises one **exact** address |
| 5 | **D** in `show ip route` = EIGRP, with **administrative distance 90** |
| 6 | A **loopback** is a perfect test network: it never goes down |
| 7 | **TTL 254** = router reply crossing one hop, and **TTL 127** = routed between VLANs inside the switch |
| 8 | Access VLANs on the switch with a core router above it is the **hierarchical** design idea |

---

## 🛠 Troubleshooting Notes

| Symptom | Check |
|---|---|
| EIGRP routes missing | Same **AS number** on both? Network statements cover the link? |
| Routed port down | Is `no switchport` set? Is `no shutdown` applied? Cable on the right port? |
| Link addresses unreachable | Subnet mask and IP address match on both ends of the link? |
| PCs reach VLAN 20 but not the core | Does the switch have a route to the core network? Is the core advertising it? |
| Core can't reach the VLANs | Are `192.168.1.0` and `200.100.100.0` in the **switch's** EIGRP network statements? |
| Inter-VLAN routing fails | Is `ip routing` enabled on the switch? |
| Odd `/8` summary routes | EIGRP auto-summary: use `no auto-summary` |
| First ping lost | Normal: ARP |

---

## 🚀 Next Labs in the Switching Series

- [x] Lab 1: 802.1Q trunk and native VLAN mismatch ✅
- [x] Lab 2: Inter-VLAN routing, one router interface per VLAN ✅
- [x] Lab 3: Router-on-a-stick with subinterfaces and an ACL ✅
- [x] Lab 4: SVI inter-VLAN routing on a multilayer switch ✅
- [x] Lab 5: SVI + core router with a routed port and EIGRP ✅
- [ ] EtherChannel
- [ ] DTP modes, VTP and spanning tree basics

---

## 📸 Screenshots

**SW1 IP route**

![SW1 IP route](images/01-sw1-ip-route.png)

**R1 IP route**

![R1 IP route](images/02-r1-ip-route.png)

**Ping**

![Ping](images/03-ping.png)

---

## 👨‍💻 Author

**Maaz Khan**
CCNA-certified Network & NOC Engineer · Lower Dir, KPK, Pakistan

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!
