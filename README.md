# CCNA Practical Labs

<img src="./assets/header.svg" alt="CCNA Practical Labs, hands-on with Cisco Packet Tracer. Packets travel through an Ethernet cable into an RJ-45 plug." width="100%">

Hands-on Cisco Packet Tracer labs from my CCNA 200-301 studies, one folder per lab.

I am **Ayham Alderbashi**, a cybersecurity student at Zarqa University. I am studying for the CCNA, then the CCNP, and working toward using AI for network security. Each lab here shows what I built, how it is configured, and how to check it yourself.

## Labs

| # | Lab | What it practises | Status |
| :--- | :--- | :--- | :--- |
| 01 | [Packet Tracer introduction](./labs/01-packet-tracer-introduction/) | Placing, naming, and cabling devices in a two-branch network | Needs fix |
| 02 | [Cabling and distances](./labs/02-cabling-and-distances/) | Choosing straight-through, crossover, and fiber cables | Documented |
| 03 | [OSI model traffic analysis](./labs/03-osi-model-traffic-analysis/) | Reading STP, OSPF, and DHCP traffic layer by layer | Documented |
| 04 | [Basic device security](./labs/04-basic-device-security/) | Setting a router hostname and enable passwords, and how IOS stores them | Documented |
| 05 | [Ethernet LAN switching](./labs/05-ethernet-lan-switching/) | Using ping and ARP to see how switches learn, flood, and clear MAC addresses | Documented |

**Status:** *Documented* means the notes match the saved file. *Verified* means recorded test results are included too. *Needs fix* means the saved file has a known problem, described in the lab.

## Progress by CCNA topic

| Topic | Labs |
| :--- | :--- |
| Network fundamentals | 01, 02, 03, 05 |
| Network access | Not started |
| IP connectivity | Not started |
| IP services | Not started |
| Security fundamentals | 04 |
| Automation and programmability | Not started |

## Open a lab

1. Open a lab folder and read its `README.md`.
2. Download the `.pkt` file and open it in Cisco Packet Tracer 9.2.0 or later. Labs 01 to 03 were saved with 9.0.0.0810, and Labs 04 and 05 with 9.2.0.0470.
3. Follow the steps, then compare your results with the verification table.

## Repository structure

```text
CCNA-Practical-Labs/
├── README.md              Start here: lab list and progress
├── AGENTS.md              Rules and template for adding a lab with an AI assistant
├── assets/                Banner image for this page
└── labs/
    └── NN-short-name/
        ├── README.md         Objective, topology, steps, verification
        ├── topology.png      Screenshot of the topology
        └── NN-short-name.pkt Packet Tracer file
```

## Credits

The lab scenarios come from the free CCNA course by [Jeremy's IT Lab](https://youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ), which also provides starting lab files. The notes in this repository are my own study documentation and are not affiliated with the course or with Cisco.

## Feedback

Found a mistake or an unclear step? Open an issue with the lab number, what you expected, and what happened.

[GitHub profile](https://github.com/AyhmQQ) · [LinkedIn](https://www.linkedin.com/in/ayhmqq/)
