# 01 — Architecture & Design Decisions

## Overview

The lab is built entirely inside **VMware Workstation 17 Pro** on a single physical host (16 GB RAM, 512 GB disk). Four virtual machines were provisioned, each given roughly 2–4 GB RAM and 50–60 GB of disk space — enough to run each role without starving the host.

```mermaid
flowchart TB
    subgraph HOST["Physical Host — VMware Workstation 17 Pro"]
        subgraph NET["VMnet8 (Custom NAT) — 192.168.10.0/24"]
            KALI["Kali Linux 2025.2<br/>192.168.10.132"]
            SPLUNK["Ubuntu Server 26.04<br/>192.168.10.129<br/>Splunk Enterprise"]
            WIN10["Windows 10 x64<br/>192.168.10.130<br/>Domain Member"]
            ADDC["Windows Server 2022<br/>192.168.10.131<br/>ADDC01 (Domain Controller)"]
        end
    end
    KALI -->|attacks| WIN10
    WIN10 -->|domain join + auth| ADDC
    WIN10 -->|logs: 9997/tcp| SPLUNK
    ADDC -->|logs: 9997/tcp| SPLUNK
```

## Network Design

| Setting | Value |
|---|---|
| VMware networking mode | Custom network, **VMnet8**, configured for NAT |
| Subnet | `192.168.10.0/24` |
| Address assignment | DHCP (see limitation note below) |
| DNS | Windows 10 and ADDC01 both use **ADDC01** as their primary DNS server |
| Domain | `ADDC.local` |

### Observed IP Addresses

| Machine | IP | Notes |
|---|---|---|
| Kali Linux (attacker) | `192.168.10.132` | No persistence needed — attacker box |
| Splunk server (Ubuntu) | `192.168.10.129` | Central log collector |
| Windows 10 (target) | `192.168.10.130` | Domain-joined to `ADDC.local` |
| ADDC01 (Domain Controller) | `192.168.10.131` | AD DS + DNS |

> ⚠️ **Design note / limitation:** all four machines received their addresses via **DHCP** rather than static assignment. This works for a single-session lab, but is a known weak point: a DHCP lease change breaks DNS resolution to the DC and silently breaks the Universal Forwarder's connection to Splunk. **Static IPs are the recommended fix** for anyone rebuilding this lab — see `docs/08-lessons-learned-and-next-steps.md`.

## Why These Design Choices

- **VMnet8 (NAT) instead of Bridged:** keeps the entire lab (including the attacker VM and brute-force traffic) isolated from the home/corporate network the host is connected to. The lab can still reach the internet (for package installs, ART payload downloads, etc.) without exposing attack traffic externally.
- **A single flat `/24` subnet:** simplest possible design for a first iteration of the lab. A natural next step is VLAN-style segmentation (e.g., separate attacker segment from the "corporate" AD segment) to make the detection story more realistic.
- **Splunk on Ubuntu, not Windows:** keeps the SIEM off the Windows attack surface entirely and mirrors how Splunk is commonly deployed in the real world (Linux indexers/search heads).
- **Shared folder (`vmhgfs-fuse`) instead of network transfer:** the Splunk `.deb` installer was mounted directly from the VMware host into the Ubuntu guest via `/mnt/hgfs`, avoiding the need to spin up a temporary web server or SCP the installer in.

## Component Responsibilities

| Component | Responsibility |
|---|---|
| **ADDC01** (Windows Server 2022) | Active Directory Domain Services, DNS, identity source for the domain `ADDC.local` |
| **Windows 10** | Simulated corporate endpoint / attack target; domain-joined; generates Security + Sysmon telemetry |
| **Splunk server** (Ubuntu) | Central log aggregation and search (SIEM); receives forwarded logs on `9997/tcp` into the `endpoint` index |
| **Kali Linux** | Adversary simulation platform: password brute-forcing (Crowbar) and MITRE ATT&CK technique execution (via Atomic Red Team, run locally on the Windows target) |

Continue to [`02-lab-setup.md`](02-lab-setup.md) for VM provisioning steps.
