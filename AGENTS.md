# Adding a lab with an AI assistant

This file is for any AI assistant helping Ayham publish a CCNA lab in this repository. It holds everything needed: the inputs to ask for, the rules, the template, and the final checks.

Your job is to turn the author's finished Packet Tracer lab into a clear `README.md` that matches the saved file exactly.

## 1. Collect the inputs

Ask for anything missing before you write. You may talk with the author in Arabic, but write the repository files in English.

```text
Lab number and title:
Course day and link to the lecture video:
Main ideas from the lecture that this lab uses:
Did I build the .pkt from scratch, or start from the course file?
Goal, in one sentence:
Packet Tracer version (Help > About):
Devices and models:
Connections (device and port to device and port, cable type):
IP addresses, masks, gateways, VLANs (or "none"):
Commands I configured (paste show running-config from each device):
Tests I ran, with their real output (ping, show commands):
What did not work, and how I fixed it:
What I learned, in my own words:
Attached: topology screenshot and .pkt file
```

A `.pkt` file is a binary file. If you cannot open it, say so and work from the inputs. Never guess what it contains.

## 2. Follow the rules

1. **Use only what the author gave you.** Do not invent ports, addresses, commands, outputs, or test results. If something is missing, ask. If the author does not have it, write `Not recorded`.
2. **Report problems.** If a command, cable, or address looks wrong, tell the author before writing. If the saved file keeps the problem, set the status to `Needs fix` and explain it under Known issues.
3. **Match the lecture.** Background and takeaways must agree with the lecture for that day. If the lab and the lecture differ, explain the difference and do not hide it.
4. **Write simply.** Use short sentences and explain why each step matters. A reader who is new to networking should be able to follow it.
5. **Keep takeaways honest.** Base them on what the author said they learned.
6. **Remove secrets.** Replace real passwords, keys, and public IP addresses with lab-only values.
7. **Do not copy course material.** Describe the lab in original words, and do not paste text from the course.
8. **Change only what the lab needs:** its own folder and the root `README.md`.
9. **Get approval before publishing.** Show the author the result before you commit or push.

## 3. Create the files

```text
labs/NN-short-name/
├── README.md
├── topology.png
└── NN-short-name.pkt
```

- `NN` is the next free number, with two digits: `04`, `05`, `06`.
- `short-name` is lowercase English with hyphens: `04-basic-device-security`.
- The `.pkt` file has the same name as its folder.
- `topology.png` shows the whole topology with readable device names.

Choose one status:

| Status | Use it when |
| :--- | :--- |
| Documented | The notes match the saved file, but some test results are not recorded |
| Verified | Every row in the verification table has a real recorded result |
| Needs fix | The saved file has a known problem |

## 4. Fill in this template

Keep the headings and their order. If Addressing does not apply, write `Not used in this lab.` Leave out Configuration if nothing was configured, and Known issues if there are none.

````markdown
# Lab NN: Title

[← All labs](../../README.md) · [Download the lab](./NN-short-name.pkt)

| Topic | Course lesson | Packet Tracer | Status |
| :--- | :--- | :--- | :--- |
| CCNA topic | [Day N: Title](lecture link) | Version | Documented |

## Objective

What this lab practises, in one or two sentences.

## Background

The few ideas from the lecture needed to understand this lab, and why they matter here.

## Topology

![Short description of the topology](./topology.png)

| Device | Model | Role |
| :--- | :--- | :--- |
| R1 | 2911 | Default gateway |

## Addressing

| Device | Interface | IPv4 address | Default gateway |
| :--- | :--- | :--- | :--- |
| R1 | G0/0 | 192.168.1.1/24 | Not applicable |

## Connections

| From | To | Cable |
| :--- | :--- | :--- |
| R1 G0/0 | SW1 G0/1 | Straight-through |

## Configuration

Only the commands that matter for this lab, grouped by device.

```text
! R1
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

## Steps

1. What to do, and why.

## Verification

| Check | Expected result | Recorded result |
| :--- | :--- | :--- |
| `ping 192.168.1.1` from PC1 | Replies | Not recorded |

## Key takeaways

- What the author learned.

## Known issues

What is wrong in the saved file, and how to fix it.
````

The values in this template are examples. Replace all of them.

## 5. Update the progress

In the root `README.md`:

1. Add one row to the **Labs** table: number, linked title, what it practises, and status.
2. Add the lab number to its row in **Progress by CCNA topic**.

Use one of these topics: Network fundamentals, Network access, IP connectivity, IP services, Security fundamentals, Automation and programmability.

The author's profile page shows the same progress, but it is in another repository (`AyhmQQ/AyhmQQ`). Give the author this line, filled in, to paste over the old one in that `README.md`:

```markdown
**Progress:** N labs so far. Latest topic: TOPIC.
```

`N` is the number of rows in the **Labs** table, and `TOPIC` is the main idea of the newest lab.

## 6. Check before you finish

- [ ] Folder, `.pkt`, and link names match.
- [ ] Every link and image opens.
- [ ] Ports and addresses are the same in the tables, the commands, and the screenshot.
- [ ] Background agrees with the lecture.
- [ ] No example values from the template are left.
- [ ] Every recorded result came from the author.
- [ ] The status is the same in the lab and in the root `README.md`.
- [ ] The author has the new progress line for the profile page.

Finish by giving the author a short list of what you wrote, what is still `Not recorded`, and any problem you found.

Suggested commit message: `Add Lab NN: Title`
