# Lab 01: Packet Tracer introduction

[← All labs](../../README.md) · [Download the lab](./01-packet-tracer-introduction.pkt)

| Topic | Course lesson | Packet Tracer | Status |
| :--- | :--- | :--- | :--- |
| Network fundamentals | [Day 1: Network devices](https://www.youtube.com/watch?v=H8W9oMNSuwo) | 9.0.0.0810 | Needs fix ([known issues](#known-issues)) |

## Objective

Learn the Packet Tracer workspace by placing, naming, and cabling the devices of a two-branch network. This lab covers building the topology only. It has no routing or end-to-end connectivity.

## Background

| Device | Job |
| :--- | :--- |
| Client | Uses a service, such as requesting a file |
| Server | Provides a service to clients |
| Switch | Connects hosts inside one LAN; it does not connect LANs to each other |
| Router | Connects different LANs and sends traffic over the Internet |
| Firewall | Allows or blocks traffic based on configured rules |

Client and server are roles. The same device can be a client in one exchange and a server in another.

## Topology

![Two-branch topology: New York on the left, Tokyo on the right, joined by a router named The Internet](./topology.png)

| Location | Devices | Role |
| :--- | :--- | :--- |
| New York | PC1, PC2 | Clients |
| New York | SW1 (2960-24TT), R1 (2911), FW1 (ASA 5505) | Switching, routing, firewall |
| Middle | The Internet (2911) | One router standing in for the Internet |
| Middle | ATTACKER (laptop) | An outside host; no attack is simulated |
| Tokyo | SRV1, SRV2 | Servers |
| Tokyo | SW2 (2960-24TT), R2 (2911), FW2 (ASA 5505) | Switching, routing, firewall |

FW1 sits outside its router and FW2 sits inside its router, to show both possible positions.

Once the network is configured, a request from PC1 to SRV1 would take this path:

```text
PC1 > SW1 > R1 > FW1 > The Internet > R2 > FW2 > SW2 > SRV1
```

The reply returns along the same path in reverse.

## Addressing

Not used in this lab. The routers, PCs, and servers have no IPv4 addresses. Both firewalls still have the ASA 5505 default configuration.

## Connections

| From | To | Cable |
| :--- | :--- | :--- |
| PC1 Fa0 | SW1 Fa0/3 | Straight-through |
| PC2 Fa0 | SW1 Fa0/1 | Straight-through |
| SW1 Fa0/2 | R1 G0/0 | Straight-through |
| R1 **Console** | FW1 E0/0 | Straight-through |
| FW1 E0/2 | The Internet G0/0 | Straight-through |
| The Internet G0/1 | R2 G0/0 | Crossover |
| The Internet G0/2 | ATTACKER Fa0 | Straight-through |
| R2 **Console** | FW2 E0/0 | Straight-through |
| FW2 E0/1 | SW2 Fa0/1 | Straight-through |
| SW2 Fa0/2 | SRV1 Fa0 | Straight-through |
| SW2 Fa0/3 | SRV2 Fa0 | Straight-through |

## Steps

1. Place the devices listed above and rename each one.
2. Cable them using the connections table. Use the corrected ports from [known issues](#known-issues).
3. Add the New York Branch and Tokyo Branch labels.
4. On each router, run the commands below and look for `administratively down`.

```text
enable
show ip interface brief
```

## Verification

| Check | Expected result | Recorded result |
| :--- | :--- | :--- |
| Link lights between PCs and SW1, and servers and SW2 | Green | Green in `topology.png` |
| Link lights on router links | Red, because every router interface is shut down | Red in `topology.png` |
| `show ip interface brief` on a router | Interfaces are `administratively down` | Not recorded |

## Key takeaways

- A switch connects hosts inside one LAN. A router connects different networks.
- Router interfaces are shut down by default and need `no shutdown`. Switch ports come up on their own.
- A green link light shows a working link, not end-to-end connectivity.
- Placing a firewall in the path does not secure a network until its interfaces and rules are configured.

## Known issues

The saved file has two cabling mistakes:

1. **R1 and R2 connect to the firewalls through their Console ports.** A Console port is for managing the device and cannot carry network traffic.
2. **FW1 is reversed.** On a default ASA 5505, E0/0 is the outside port and E0/1 to E0/7 are inside. FW1 has E0/0 facing R1 and E0/2 facing the Internet.

| Replace | With |
| :--- | :--- |
| R1 Console to FW1 E0/0 | R1 G0/1 to FW1 E0/1 |
| FW1 E0/2 to The Internet G0/0 | FW1 E0/0 to The Internet G0/0 |
| R2 Console to FW2 E0/0 | R2 G0/1 to FW2 E0/0 |

Use straight-through cables for all three. Lab 02 explains that a router and a firewall normally need a crossover cable, but these models support Auto MDI-X, so either type works. Choose the ports by hand, so that no link lands on a Console port.
