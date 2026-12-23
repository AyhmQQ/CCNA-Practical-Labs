# Lab 03: OSI model traffic analysis

[← All labs](../../README.md) · [Download the lab](./03-osi-model-traffic-analysis.pkt)

| Topic | Course lesson | Packet Tracer | Status |
| :--- | :--- | :--- | :--- |
| Network fundamentals | [Day 3: TCP/IP model](https://www.youtube.com/watch?v=yM-XNq9ADlI) | 9.0.0.0810 | Documented |

## Objective

Use Simulation Mode to open simulated protocol messages (STP, OSPF, and DHCP) and identify the OSI layers each one uses.

## Background

Real networks use the TCP/IP model. The OSI model is a reference that gives the layers their usual numbers, which is why the application layer is called Layer 7.

| TCP/IP layer | OSI layers | Job | Message name |
| :--- | :--- | :--- | :--- |
| Application | 5, 6, 7 | Creates and reads the application data | Data |
| Transport | 4 | Delivers to the right process, using port numbers | Segment (TCP) or datagram (UDP) |
| Internet | 3 | Delivers from host to host, using IP addresses | Packet |
| Local network | 2 | Delivers to the next hop, using MAC addresses | Frame |
| Physical | 1 | Sends bits as signals | Bits |

- **Encapsulation:** the sender adds a header at each layer on the way down, plus a trailer at Layer 2.
- **Decapsulation:** the receiver removes them on the way up.

## Topology

![PC1 and SRV1 on two switches, connected to R1, which connects to R2](./topology.png)

| Device | Model | Role |
| :--- | :--- | :--- |
| PC1 | PC-PT | DHCP client |
| SRV1 | Server-PT | DHCP server |
| SW1, SW2 | 2960-24TT | LAN switches running STP |
| R1, R2 | 2911 | Routers running OSPF |

## Addressing

| Device | Interface | IPv4 address | Default gateway |
| :--- | :--- | :--- | :--- |
| PC1 | Fa0 | DHCP | From DHCP |
| SRV1 | Fa0 | 192.168.1.100/24 | 192.168.1.1 |
| R1 | G0/0 | 192.168.1.1/24 | Not applicable |
| R1 | G0/1 | 10.0.0.1/24 | Not applicable |
| R2 | G0/0 | 10.0.0.2/24 | Not applicable |

The DHCP pool on SRV1 is 192.168.1.10 to 192.168.1.98, with 192.168.1.1 as the default gateway.

## Connections

| From | To | Cable |
| :--- | :--- | :--- |
| PC1 Fa0 | SW2 Fa0/1 | Straight-through |
| SRV1 Fa0 | SW1 Fa0/1 | Straight-through |
| SW1 G0/1 | SW2 G0/1 | Crossover |
| SW1 G0/2 | R1 G0/0 | Straight-through |
| R1 G0/1 | R2 G0/0 | Crossover |

## Configuration

The file opens with this OSPF configuration already in place.

```text
! R1
router ospf 1
 network 10.0.0.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.255 area 0

! R2
router ospf 1
 network 10.0.0.0 0.0.0.255 area 0
```

## Steps

1. Switch to Simulation Mode and let the background traffic run.
2. Open an STP message, then an OSPF message, and note the highest layer each one uses.
3. On PC1, open the command prompt and run:

```text
ipconfig
ipconfig /release
ipconfig /renew
```

4. Open the DHCP messages this creates. In Layers shows decapsulation, and Out Layers shows encapsulation.
5. Notice that Packet Tracer shows nothing at Layers 5 and 6, because TCP/IP combines them with Layer 7.

## Verification

| Check | Expected result | Recorded result |
| :--- | :--- | :--- |
| STP message | Layers 1 and 2 only | Layer 2 |
| OSPF message | Layers 1 to 3, with IP addresses at Layer 3 | Layer 3 |
| DHCP message | Layer 7 data inside UDP (4), IP (3), and Ethernet (2) | Matches |
| `ipconfig` after `/renew` | An address from 192.168.1.10 to 192.168.1.98 | Not recorded |

## Key takeaways

- STP works at Layer 2, between switches. OSPF messages travel directly inside IP packets.
- DHCP is an application-layer protocol, so its message is wrapped by every layer below it.
- Switches forward using Layer 2, and routers forward using Layer 3. Only the client and server read the application data.
- `/renew` can return the same address as before.
