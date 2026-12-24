# Lab 04: Basic device security

[← All labs](../../README.md) · [Download the lab](./04-basic-device-security.pkt)

| Topic | Course lesson | Packet Tracer | Status |
| :--- | :--- | :--- | :--- |
| Security fundamentals | [Day 4: Intro to the CLI](https://www.youtube.com/watch?v=IYbtai7Nu2g) | 9.2.0.0470 | Documented |

## Objective

Name a router, protect its privileged EXEC mode with a password, and compare the three ways Cisco IOS can store that password. This lab configures R1 only.

## Background

Cisco IOS has different modes, and the prompt shows which one you are in.

| Mode | Prompt on R1 | How to enter | What it allows |
| :--- | :--- | :--- | :--- |
| User EXEC | `R1>` | Default | Very limited viewing |
| Privileged EXEC | `R1#` | `enable` | Viewing the configuration, saving, and restarting |
| Global configuration | `R1(config)#` | `configure terminal` | Changing the configuration |

Anyone who reaches privileged EXEC mode can go on to change the device, so `enable` is the step to protect.

| Command | How the password is stored | Strength |
| :--- | :--- | :--- |
| `enable password` | Plain text | None. Anyone who sees the configuration can read it |
| `enable password` with `service password-encryption` | Type 7, a Cisco method | Weak. Online tools reverse it in seconds |
| `enable secret` | Type 5, an MD5 hash | Stronger. Always hashed, with or without `service password-encryption` |

If both are configured, the device accepts only the `enable secret`.

## Topology

![R1 connected to SW1, which connects to PC1, PC2, and PC3](./topology.png)

| Device | Model | Role |
| :--- | :--- | :--- |
| R1 | 2911 | Router to secure |
| SW1 | 2960-24TT | Switch, left with its default configuration |
| PC1, PC2, PC3 | PC-PT | Hosts, not configured in this lab |

## Addressing

Not used in this lab.

## Connections

| From | To | Cable |
| :--- | :--- | :--- |
| R1 G0/0 | SW1 G0/1 | Straight-through |
| SW1 Fa0/1 | PC2 Fa0 | Straight-through |
| SW1 Fa0/2 | PC3 Fa0 | Straight-through |
| SW1 Fa0/3 | PC1 Fa0 | Straight-through |

## Configuration

The passwords `CCNA` and `R1` are for this lab only. Never use passwords this short on a real device.

```text
! R1
hostname R1
enable password CCNA
service password-encryption
enable secret R1
```

## Steps

1. Open the CLI tab on R1, then enter global configuration mode and set the hostname. The prompt changes right away.

```text
enable
configure terminal
hostname R1
```

2. Set the first password, then leave privileged EXEC mode and come back to test it. Nothing shows on the screen while you type a password.

```text
enable password CCNA
end
disable
enable
```

3. Run `show running-config` and find the `enable password` line. The password is there in plain text.
4. Encrypt the passwords, then look at the same line again. It now starts with a `7`, and `CCNA` is no longer readable.

```text
configure terminal
service password-encryption
do show running-config
```

5. Add the stronger password, then leave and come back again. The device now accepts `R1` and refuses `CCNA`.

```text
enable secret R1
end
disable
enable
```

6. Run `show running-config` once more and compare the two lines. The number before each stored password is its type.
7. Save your work, so the device still has it after a restart.

```text
copy running-config startup-config
```

## Verification

The recorded results are read from the saved `.pkt` file.

| Check | Expected result | Recorded result |
| :--- | :--- | :--- |
| R1 hostname | `R1` | `hostname R1` |
| R1 `enable password` | Type 7 | `enable password 7 08026F6028` |
| R1 `enable secret` | Type 5 | `enable secret 5 $1$mERr$jzzeYSszI5tIEoAh2kGm0/` |
| R1 startup-config | Same as the running-config | Same |
| Password that opens privileged EXEC mode on R1 | `R1`, the `enable secret` | Not recorded |

## Key takeaways

- Use `enable secret`. It is always hashed, and it replaces `enable password` when both exist.
- `service password-encryption` hides passwords from someone looking at the screen, but type 7 is easy to reverse.
- `service password-encryption` covers current and future passwords. Turning it off with `no` leaves the current ones encrypted.
- Changes live in the running-config. Without saving them to the startup-config, a restart removes them.
