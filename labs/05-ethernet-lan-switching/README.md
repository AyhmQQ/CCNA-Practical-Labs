# Lab 05: Ethernet LAN switching

[← All labs](../../README.md) · [Download the lab](./05-ethernet-lan-switching.pkt)

| Topic | Course lessons | Packet Tracer | Status |
| :--- | :--- | :--- | :--- |
| Network fundamentals | [Day 5: Ethernet LAN switching, part 1](https://www.youtube.com/watch?v=u2n762WG0Vo) and [Day 6: Ethernet LAN switching, part 2](https://www.youtube.com/watch?v=5q1pqdmdPjo) | 9.2.0.0470 | Verified |

## Objective

Ping between PCs on two switches, and see how ARP finds the MAC address of each PC. Then watch SW1 and SW2 learn those addresses, and clear them at the end.

## Background

You type an IP address in a ping, but switches forward frames by MAC address. PC1 must find the MAC address of PC3 before it can send the ping. The PC starts ARP by itself when you run `ping`.

**ARP** finds the MAC address that belongs to a known IP address. It uses two messages:

| Message | Destination MAC address | Who receives it |
| :--- | :--- | :--- |
| ARP request | `FFFF.FFFF.FFFF`, a broadcast | Every device on the LAN |
| ARP reply | The PC that asked, a unicast | Only that PC |

**A switch learns** from the source MAC address of each frame. It saves that address in its MAC address table, with the interface the frame came in on. Then it looks at the destination:

| Destination | What the switch does |
| :--- | :--- |
| Broadcast | Floods it out of every interface except the one it came in on |
| Unknown unicast, not in the table | Floods it the same way |
| Known unicast, in the table | Forwards it out of one interface only |

An address the switch learns this way is a **dynamic** MAC address. A Cisco switch removes it after 5 minutes with no traffic from that address.

**Interface names** show the type of port and its speed:

| Short name | Full name | Speed | Used here for |
| :--- | :--- | :--- | :--- |
| `Fa0/1` or `F0/1` | FastEthernet0/1 | 100 Mbps | Switch to PC |
| `G0/1` | GigabitEthernet0/1 | 1000 Mbps (1 Gbps) | Switch to switch |

## Topology

![PC1 and PC2 on SW1, PC3 and PC4 on SW2, with a link between the two switches](./topology.png)

| Device | Model | Role |
| :--- | :--- | :--- |
| SW1, SW2 | 2960-24TT | Switches that learn MAC addresses and forward frames |
| PC1, PC2 | PC-PT | Send the pings |
| PC3, PC4 | PC-PT | Answer the pings |

There is no router, so all four PCs are in the same LAN.

## Addressing

| Device | Interface | IPv4 address | MAC address | Default gateway |
| :--- | :--- | :--- | :--- | :--- |
| PC1 | Fa0 | 192.168.1.1/24 | `00D0.D3AD.9CAB` | Not set |
| PC2 | Fa0 | 192.168.1.2/24 | `0060.5C56.14D3` | Not set |
| PC3 | Fa0 | 192.168.1.3/24 | `0004.9A6E.D870` | Not set |
| PC4 | Fa0 | 192.168.1.4/24 | `0001.647B.3119` | Not set |

The PCs do not need a default gateway, because they never leave their own network.

## Connections

| From | To | Cable |
| :--- | :--- | :--- |
| PC1 Fa0 | SW1 Fa0/1 | Straight-through |
| PC2 Fa0 | SW1 Fa0/2 | Straight-through |
| SW1 G0/1 | SW2 G0/1 | Crossover |
| PC3 Fa0 | SW2 Fa0/1 | Straight-through |
| PC4 Fa0 | SW2 Fa0/2 | Straight-through |

## Configuration

The file opens with this configuration already in place. Both switches have the same commands, apart from the hostname.

```text
! SW1 and SW2
no spanning-tree vlan 1
no cdp run
!
interface range FastEthernet0/1 - 2, GigabitEthernet0/1
 switchport mode access
 switchport nonegotiate
```

These commands stop the messages that switches send on their own (STP, CDP, and DTP), so Simulation Mode shows mostly the ping and its ARP messages. Keep STP on in a real network, because it prevents loops.

## Steps

1. Before the first ping, look at the MAC address table on SW1 and SW2. No PC addresses are there yet.

```text
enable
show mac address-table
```

2. On PC1, open the command prompt and ping PC3. PC1 does not know the MAC address of PC3 yet, so it sends an ARP request first.

```text
ping 192.168.1.3
```

3. Use Simulation Mode to follow the frames one by one, and compare them with this table.

| Order | Message | SW1 | SW2 |
| :--- | :--- | :--- | :--- |
| 1 | ARP request from PC1 | Learns PC1 on Fa0/1, floods out Fa0/2 and G0/1 | Learns PC1 on G0/1, floods out Fa0/1 and Fa0/2 |
| 2 | ARP reply from PC3 | Learns PC3 on G0/1, forwards out Fa0/1 | Learns PC3 on Fa0/1, forwards out G0/1 |
| 3 | ICMP echo request from PC1 | Forwards out G0/1 | Forwards out Fa0/1 |
| 4 | ICMP echo reply from PC3 | Forwards out Fa0/1 | Forwards out G0/1 |

PC2 and PC4 receive the ARP request too, but they ignore it because the IP address is not theirs.

4. On PC2, ping PC4. The same thing happens: ARP first, then the ping.

```text
ping 192.168.1.4
```

5. Look at the MAC address table on both switches again. Each one now has the addresses of all four PCs, with the type `DYNAMIC`. Frames between these PCs now go out of one interface only.
6. Clear the learned addresses on SW1 and SW2, then check that the PC addresses are gone.

```text
clear mac address-table dynamic
show mac address-table
```

The Day 6 lecture also shows how to clear one address or one interface on real Cisco IOS. Packet Tracer did not accept those options in this lab. It clears all the dynamic addresses at once.

## Verification

| Check | Expected result | Recorded result |
| :--- | :--- | :--- |
| MAC address tables before the first ping | No PC addresses | No PC addresses |
| First message of the ping from PC1 to PC3 | ARP request, sent to every device | ARP request, sent as a broadcast |
| Answer to the ARP request | ARP reply from PC3 | PC3 replied, and its MAC address was saved as dynamic |
| `ping 192.168.1.3` from PC1 | Replies after ARP finishes | Works after ARP |
| `ping 192.168.1.4` from PC2 | Replies after ARP finishes | Works after ARP |
| Traffic after the switches learn the addresses | Unicast, with no flooding | Unicast, with no flooding |
| `show mac address-table` on SW1 | PC1 on Fa0/1, PC2 on Fa0/2, PC3 and PC4 on G0/1 | All learned MAC addresses shown, each with its interface |
| `show mac address-table` on SW2 | PC3 on Fa0/1, PC4 on Fa0/2, PC1 and PC2 on G0/1 | All learned MAC addresses shown, each with its interface |
| `clear mac address-table dynamic` on SW1 and SW2 | All dynamic addresses removed | The table is empty |
| Clearing one interface only | Works on real Cisco IOS | Not available in Packet Tracer |

The `.pkt` file does not keep the MAC address tables, so the switches learn the addresses again each time you open the lab.

## Key takeaways

- A PC needs the MAC address of the other PC before it can ping it. ARP finds that address: the request is a broadcast, and the reply is a unicast.
- Switches save the source MAC address of each frame as a dynamic address. After that, they send traffic for that PC out of one interface and do not flood it.
- `clear mac address-table dynamic` removes every learned address. Packet Tracer cannot clear a single interface.
- `Fa` means FastEthernet and `G` means GigabitEthernet, so the interface name tells you the speed of the port.
