# Packet Tracer - Single-Area OSPFv2 Configuration

## 📌 Project Overview

This repository contains the complete configuration documentation, addressing table, and Cisco IOS CLI commands for the **Packet Tracer - Single-Area OSPFv2 Configuration** lab.

The objective of this activity is to implement **Single-Area OSPFv2 (Area 0, Process ID 10)** across both point-to-point (Headquarters) and broadcast multiaccess (Data Service) networks. Key configurations include:

* Network statements with wildcard masks on Headquarters routers (`P2P-1`, `P2P-2`, `P2P-3`)
* Interface-level OSPF activation on Data Service routers (`BC-1`, `BC-2`, `BC-3`)
* Explicit Router IDs and DR priority tuning on the multiaccess segment
* Passive interfaces to suppress unnecessary OSPF updates on LANs
* Default static route configuration and automatic OSPF distribution (`default-information originate`)
* Reference bandwidth adjustment (`auto-cost reference-bandwidth 10000`) so GigabitEthernet cost = `10` and FastEthernet cost = `100`
* Manual OSPF interface cost and Hello/Dead timer customization

---

## 📋 Addressing Table

| Device | Interface | IP Address / Prefix | Subnet / Role |
| :--- | :--- | :--- | :--- |
| **P2P-1** | `S0/1/0` | `10.0.0.1/30` | Point-to-Point to `P2P-2` |
| **P2P-1** | `S0/1/1` | `10.0.0.9/30` | Point-to-Point to `P2P-3` |
| **P2P-1** | `S0/2/0` | `10.0.0.13/30` | Point-to-Point to `BC-1` |
| **P2P-2** | `S0/1/0` | `10.0.0.2/30` | Point-to-Point to `P2P-1` |
| **P2P-2** | `S0/1/1` | `10.0.0.5/30` | Point-to-Point to `P2P-3` |
| **P2P-2** | `G0/0/0` | `192.168.1.1/24` | LAN (PC 1) |
| **P2P-2** | `G0/0/1` | `192.168.2.1/24` | LAN (Laptop 1) |
| **P2P-3** | `S0/1/0` | `10.0.0.6/30` | Point-to-Point to `P2P-2` |
| **P2P-3** | `S0/1/1` | `10.0.0.10/30` | Point-to-Point to `P2P-1` |
| **P2P-3** | `G0/0/0` | `192.168.3.1/28` | LAN (Workgroup Server) |
| **BC-1** | `S0/1/0` | `10.0.0.14/30` | Point-to-Point to `P2P-1` |
| **BC-1** | `S0/1/1` | `64.0.100.2/30` | Link to ISP Cloud |
| **BC-1** | `G0/0/0` | `10.0.1.1/29` | Multiaccess Broadcast LAN |
| **BC-2** | `G0/0/0` | `192.168.4.1/30` | LAN (PC 2) |
| **BC-2** | `G0/0/1` | `10.0.1.2/29` | Multiaccess Broadcast LAN |
| **BC-3** | `G0/0/0` | `192.168.5.1/24` | LAN (PC 3) |
| **BC-3** | `G0/0/1` | `10.0.1.3/29` | Multiaccess Broadcast LAN |
| **Internet Server** | `NIC` | `203.0.113.100/24` | External Web Server |
| **PC 1** | `NIC` | `192.168.1.10/24` | `P2P-2` LAN |
| **Laptop 1** | `NIC` | `192.168.2.20/24` | `P2P-2` LAN |
| **Workgroup Server** | `NIC` | `192.168.3.14/28` | `P2P-3` LAN |
| **PC 2** | `NIC` | `192.168.4.40/24` | `BC-2` LAN |
| **PC 3** | `NIC` | `192.168.5.50/24` | `BC-3` LAN |

---

## ⚙️ Key OSPF Requirements Summary

1. **Process ID:** `10` (Area `0`) on all routers.
2. **Headquarters Network (`P2P-1`, `P2P-2`, `P2P-3`):** Activate OSPF using `network` statements with wildcard (inverse) masks.
3. **Data Service Network (`BC-1`, `BC-2`, `BC-3`):** Activate OSPF directly on interfaces (`ip ospf 10 area 0`).
4. **Router IDs (Multiaccess Routers):**
   * `BC-1`: `6.6.6.6`
   * `BC-2`: `5.5.5.5`
   * `BC-3`: `4.4.4.4`
5. **Passive Interfaces:** Suppress OSPF updates on all LAN interfaces (`G0/0/0` and `G0/0/1` where facing hosts).
6. **DR Election:** Set `BC-1` interface `G0/0/0` OSPF priority to `255` (highest possible) so it is always the Designated Router (DR).
7. **Default Route Propagation:** Configure a directly connected default route on `BC-1` out `S0/1/1` and redistribute it via `default-information originate`.
8. **Reference Bandwidth:** Configure `auto-cost reference-bandwidth 10000` (10 Gbps) on all routers so that:
   * GigabitEthernet cost = `10`
   * FastEthernet cost = `100`
9. **Manual Link Cost:** Set `P2P-1` interface `S0/1/1` OSPF cost to `50`.
10. **Hello & Dead Timers:** On the serial link between `P2P-1` (`S0/2/0`) and `BC-1` (`S0/1/0`), double the default point-to-point timers (`Hello = 20s`, `Dead = 80s`).

---

## 🛠️ Router Configurations

### 1. Headquarters Network (Point-to-Point)

#### `P2P-1`
```cisco
enable
configure terminal
router ospf 10
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 10.0.0.12 0.0.0.3 area 0
 auto-cost reference-bandwidth 10000
exit

interface s0/1/1
 ip ospf cost 50
exit

interface s0/2/0
 ip ospf hello-interval 20
 ip ospf dead-interval 80
exit
end
copy running-config startup-config
```

#### `P2P-2`
```cisco
enable
configure terminal
router ospf 10
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 passive-interface g0/0/0
 passive-interface g0/0/1
 auto-cost reference-bandwidth 10000
exit
end
copy running-config startup-config
```

#### `P2P-3`
```cisco
enable
configure terminal
router ospf 10
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.15 area 0
 passive-interface g0/0/0
 auto-cost reference-bandwidth 10000
exit
end
copy running-config startup-config
```

---

### 2. Data Service Network (Multiaccess Broadcast)

#### `BC-1`
```cisco
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 s0/1/1

router ospf 10
 router-id 6.6.6.6
 default-information originate
 auto-cost reference-bandwidth 10000
exit

interface s0/1/0
 ip ospf 10 area 0
 ip ospf hello-interval 20
 ip ospf dead-interval 80
exit

interface g0/0/0
 ip ospf 10 area 0
 ip ospf priority 255
exit
end
copy running-config startup-config
```

#### `BC-2`
```cisco
enable
configure terminal
router ospf 10
 router-id 5.5.5.5
 passive-interface g0/0/0
 auto-cost reference-bandwidth 10000
exit

interface g0/0/0
 ip ospf 10 area 0
exit

interface g0/0/1
 ip ospf 10 area 0
exit
end
copy running-config startup-config
```

#### `BC-3`
```cisco
enable
configure terminal
router ospf 10
 router-id 4.4.4.4
 passive-interface g0/0/0
 auto-cost reference-bandwidth 10000
exit

interface g0/0/0
 ip ospf 10 area 0
exit

interface g0/0/1
 ip ospf 10 area 0
exit
end
copy running-config startup-config
```

---

## 🔍 Verification Commands

Run these commands in Privileged EXEC mode (`#`) to verify OSPFv2 adjacencies, routing tables, interface costs, DR/BDR roles, and timers:

```cisco
show ip ospf neighbor
show ip ospf interface brief
show ip ospf interface s0/2/0
show ip ospf interface s0/1/0
show ip ospf interface g0/0/0
show ip route ospf
```

### End-to-End Connectivity Test
From any internal host (`PC 1`, `Laptop 1`, `Workgroup Server`, `PC 2`, `PC 3`), ping the external **Internet Server**:

```text
ping 203.0.113.100
```