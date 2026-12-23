# Lab 02: Cabling and distances

[← All labs](../../README.md) · [Download the lab](./02-cabling-and-distances.pkt)

| Topic | Course lesson | Packet Tracer | Status |
| :--- | :--- | :--- | :--- |
| Network fundamentals | [Day 2: Interfaces and cables](https://www.youtube.com/watch?v=ieTH5lVhNaY) | 9.0.0.0810 | Documented |

## Objective

Choose the right cable for every link by device type and distance. The lab assumes Auto MDI-X is off, so straight-through and crossover cables must be selected by hand.

## Background

A copper link works only when the transmit pins on one side reach the receive pins on the other. For 10 and 100 Mbps Ethernet:

| Device | Transmits on pins | Receives on pins |
| :--- | :--- | :--- |
| PC, server, router, firewall | 1 and 2 | 3 and 6 |
| Switch | 3 and 6 | 1 and 2 |

- **Different pins on each side:** use a straight-through cable, such as PC to switch or router to switch.
- **Same pins on each side:** use a crossover cable, such as switch to switch, router to router, or PC to router.

Auto MDI-X lets modern devices detect and correct this themselves, so either cable works on them.

Distance decides between copper and fiber:

| Cable | Typical maximum | Cost |
| :--- | :--- | :--- |
| Copper UTP | 100 m | Lowest |
| Multimode fiber | About 550 m at 1 Gbps (1000BASE-LX) | Higher |
| Single-mode fiber | 5 km (1000BASE-LX), up to 30 km (10GBASE-ER) | Highest |

## Topology

![Four routers, eight switches, three PCs, and one server joined by copper and fiber links](./topology.png)

| Devices | Model |
| :--- | :--- |
| R1, R2, R3, R4 | Router-PT-Empty |
| SW1 to SW8 | Switch-PT-Empty |
| PC1, PC2, PC3 | PC-PT |
| SRV1 | Server-PT |

## Addressing

Not used in this lab. It is about physical cabling only.

## Connections

| From | To | Cable | Why |
| :--- | :--- | :--- | :--- |
| PC1 Fa0 | SW3 Fa0/1 | Straight-through | Host to switch |
| PC2 Fa0 | SW4 Fa0/1 | Straight-through | Host to switch |
| PC3 Fa0 | SW7 Fa1/1 | Straight-through | Host to switch |
| SRV1 Fa0 | SW8 Fa1/1 | Straight-through | Host to switch |
| SW1 Fa0/1 | SW3 Fa1/1 | Crossover | Switch to switch |
| SW2 Fa0/1 | SW4 Fa1/1 | Crossover | Switch to switch |
| SW1 Fa2/1 | SW2 Fa2/1 | Crossover | Switch to switch |
| SW5 Fa1/1 | SW6 Fa1/1 | Crossover | Switch to switch |
| SW5 Fa2/1 | SW7 Fa0/1 | Crossover | Switch to switch |
| SW6 Fa2/1 | SW8 Fa0/1 | Crossover | Switch to switch |
| R2 Fa0/0 | SW1 Fa1/1 | Straight-through | Router to switch |
| R2 Fa1/0 | SW2 Fa1/1 | Straight-through | Router to switch |
| R4 Fa0/0 | SW5 Fa0/1 | Straight-through | Router to switch |
| R4 Fa1/0 | SW6 Fa0/1 | Straight-through | Router to switch |
| R1 Fa0/0 | R2 Fa2/0 | Crossover | Router to router, 50 m |
| R1 G3/0 | R3 G2/0 | Single-mode fiber | Router to router, 3 km |
| R3 G3/0 | R4 G3/0 | Multimode fiber | Router to router, 250 m |

The distances are part of the scenario and are written as labels in the file.

## Steps

1. Check the modules on each router and switch. The devices in the file already have the copper and fiber ports they need. If you build the lab from scratch, add those modules first, with the device powered off.
2. Connect hosts to switches, and routers to switches, with straight-through cables.
3. Connect switches to each other with crossover cables.
4. Connect R1 to R2 with a crossover cable, because 50 m is within copper's 100 m limit.
5. Connect R1 to R3 with single-mode fiber, because 3 km is too far for multimode.
6. Connect R3 to R4 with multimode fiber. 250 m is too far for copper, and multimode costs less than single-mode.

## Verification

| Check | Expected result | Recorded result |
| :--- | :--- | :--- |
| Every cable matches the connections table | Same cable type on every link | Matches the saved file |
| Link lights on router links | Red, because every router interface is shut down | Red in `topology.png` |

## Key takeaways

- Without Auto MDI-X, compare the pins and not the device names. A PC and a router are different devices, but they use the same pins, so they need a crossover cable.
- Choose the cheapest cable that covers the distance: UTP, then multimode, then single-mode.
- The real fiber limit depends on the Ethernet standard, the transceiver, and the fiber.
