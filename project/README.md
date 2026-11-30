# 🛡️ BreachRange — Active Directory Attack Simulation & SIEM Detection Lab

> A self-built, fully virtualized Active Directory environment used to simulate real-world attacks (password brute-forcing, MITRE ATT&CK techniques via Atomic Red Team) and detect them using Splunk, Sysmon, and the Splunk Universal Forwarder.

![Status](https://img.shields.io/badge/status-complete-success)
![Platform](https://img.shields.io/badge/platform-VMware%20Workstation%2017-blue)
![SIEM](https://img.shields.io/badge/SIEM-Splunk%20Enterprise-black)
![Focus](https://img.shields.io/badge/focus-Red%20Team%20%2F%20Detection%20Engineering-red)

---

## 📌 Project Summary

This project simulates a small corporate Active Directory environment, attacks it the way a real adversary would, and then investigates the resulting telemetry in a SIEM — essentially a mini Purple Team exercise built from scratch.

**What was built:**
- A Windows Server 2022 **Domain Controller** (`ADDC01`) running Active Directory Domain Services, with a new forest (`ADDC.local`) and demo users across multiple OUs.
- A **Windows 10 target machine**, domain-joined, instrumented with **Sysmon** (Olaf Hartong's modular config) and the **Splunk Universal Forwarder**.
- An **Ubuntu Server** running **Splunk Enterprise** as the central log collector/SIEM.
- A **Kali Linux** attacker machine used to perform password brute-forcing and to stage further attacks.

**What was done:**
1. Deployed and wired up the full lab on an isolated NAT network inside VMware Workstation.
2. Centralized Windows Security, System, Application, and Sysmon Operational logs into Splunk.
3. Brute-forced the domain-joined Windows 10 target over RDP using Crowbar, then analyzed the resulting authentication events (Event IDs `4624`/`4625`) in Splunk.
4. Installed **Atomic Red Team** and executed a set of **MITRE ATT&CK** techniques (e.g. `T1059.001`, `T1003.001`, `T1053.005`) against the target, then reviewed the Sysmon telemetry each technique generated.
5. Documented the full build, the attacks, and the detection logic so the project can be reproduced or extended.

This repo is a **documentation-first writeup** of that lab: architecture, setup steps, attack commands, detection queries, and lessons learned — intended to demonstrate hands-on skill in AD administration, offensive tooling, and SIEM-based detection.

---

## 🗺️ Lab Architecture

```mermaid
flowchart TB
    subgraph HOST["VMware Workstation 17 Pro Host — 16GB RAM / 512GB Disk"]
        subgraph NET["Isolated NAT Network — VMnet8 (192.168.10.0/24)"]
            KALI["🗡️ Kali Linux 2025.2<br/>192.168.10.132<br/>Attacker"]
            SPLUNK["📊 Ubuntu Server 26.04<br/>192.168.10.129<br/>Splunk Enterprise (SIEM)"]
            WIN10["💻 Windows 10 x64<br/>192.168.10.130<br/>Domain-joined Target<br/>Sysmon + UF"]
            ADDC["🏢 Windows Server 2022<br/>ADDC01 — 192.168.10.131<br/>AD DS + DNS<br/>Domain: ADDC.local<br/>Sysmon + UF"]
        end
    end

    KALI -- "Brute force (RDP)<br/>Crowbar + rockyou.txt" --> WIN10
    KALI -- "Atomic Red Team<br/>MITRE ATT&CK techniques" --> WIN10
    WIN10 -- "Domain join / auth" --> ADDC
    WIN10 -- "Forwards logs :9997" --> SPLUNK
    ADDC -- "Forwards logs :9997" --> SPLUNK
    SPLUNK -- "Index: endpoint" --> ANALYST["🔍 Analyst reviews
alerts in Splunk UI"]
```

| Machine | Role | OS | IP Address | Hostname |
|---|---|---|---|---|
| Kali Linux | Attacker | Kali Linux 2025.2 (VMware, amd64) | `192.168.10.132` | *(default Kali hostname)* |
| Splunk Server | SIEM / Log Collector | Ubuntu Server 26.04.1 | `192.168.10.129` | *(set your hostname here)* |
| Windows 10 | Attack Target (domain-joined) | Windows 10 x64 | `192.168.10.130` | *(set your hostname here)* |
| ADDC01 | Domain Controller | Windows Server 2022 | `192.168.10.131` | `ADDC01` |

> **Domain:** `ADDC.local` · **Network:** Custom NAT (VMnet8), `192.168.10.0/24` · **DNS:** Windows 10 and ADDC01 point to `ADDC01` for DNS resolution.

> ⚠️ **Known limitation:** All machines used **DHCP-assigned addresses** on this build rather than static IPs. The IPs above were observed at build time — on a rebuild of this lab, static IP assignment is strongly recommended (see [Lessons Learned](docs/08-lessons-learned-and-next-steps.md)).

---

## 📂 Repository Structure

```
.
├── README.md                              <- You are here
├── LICENSE
├── docs/
│   ├── 01-architecture.md                 <- Network & host design decisions
│   ├── 02-lab-setup.md                    <- VM provisioning (all 4 machines)
│   ├── 03-splunk-deployment.md            <- Splunk server + Universal Forwarder + Sysmon
│   ├── 04-active-directory-setup.md       <- AD DS promotion, OUs, users
│   ├── 05-attack-simulation-bruteforce.md <- Crowbar RDP brute-force walkthrough
│   ├── 06-atomic-red-team-mitre-mapping.md<- ART install + MITRE ATT&CK technique log
│   ├── 07-detection-queries-spl.md        <- All SPL queries used, by use case
│   ├── 08-lessons-learned-and-next-steps.md
│   └── 09-publishing-to-github.md         <- Exact git/GitHub commands to publish this repo
├── configs/
│   ├── inputs.conf                        <- Universal Forwarder config (sanitized)
│   └── sysmon-config-notes.md             <- Olaf Hartong Sysmon config notes
└── screenshots/
    └── README.md                          <- Naming convention + what to capture
```

---

## 🧰 Tech Stack

| Category | Tool |
|---|---|
| Virtualization | VMware Workstation 17 Pro |
| SIEM | Splunk Enterprise (Free Trial) |
| Log Forwarding | Splunk Universal Forwarder |
| Endpoint Telemetry | Sysmon (Olaf Hartong `sysmon-modular` config) |
| Directory Services | Active Directory Domain Services, DNS (Windows Server 2022) |
| Attacker OS | Kali Linux 2025.2 |
| Brute-Force Tool | Crowbar |
| Attack Simulation | Atomic Red Team (MITRE ATT&CK execution framework) |
| Target OS | Windows 10 x64 |

---

## 🚀 Quick Start (Reproducing the Lab)

1. Read [`docs/01-architecture.md`](docs/01-architecture.md) for the network design.
2. Follow [`docs/02-lab-setup.md`](docs/02-lab-setup.md) to provision all four VMs.
3. Follow [`docs/03-splunk-deployment.md`](docs/03-splunk-deployment.md) to stand up Splunk, the Universal Forwarder, and Sysmon.
4. Follow [`docs/04-active-directory-setup.md`](docs/04-active-directory-setup.md) to build the domain and domain-join the target.
5. Run the brute-force simulation in [`docs/05-attack-simulation-bruteforce.md`](docs/05-attack-simulation-bruteforce.md).
6. Run the Atomic Red Team techniques in [`docs/06-atomic-red-team-mitre-mapping.md`](docs/06-atomic-red-team-mitre-mapping.md).
7. Use the queries in [`docs/07-detection-queries-spl.md`](docs/07-detection-queries-spl.md) to hunt through the generated telemetry in Splunk.

---

## 🎯 Key Skills Demonstrated

- Standing up and hardening a Windows Active Directory domain (AD DS, DNS, OUs, GPO-ready structure)
- Deploying and tuning a Splunk Enterprise SIEM, including the Universal Forwarder and `inputs.conf`
- Instrumenting endpoints with Sysmon for high-fidelity telemetry (process creation, network connections, etc.)
- Executing offensive techniques safely in an isolated lab (password brute-forcing, MITRE ATT&CK-mapped attacks via Atomic Red Team)
- Translating raw Windows Event Log / Sysmon data into actionable SPL detection queries
- Mapping real attacker behavior to the **MITRE ATT&CK framework**

---

## 🔭 Next Steps / Roadmap

- [ ] Implement **BloodHound** for AD attack-path mapping and privilege-escalation analysis
- [ ] Perform and detect **Kerberoasting** (`T1558.003`)
- [ ] Build **Splunk dashboards and real-time alerts** (correlation searches, risk-based alerting)
- [ ] Migrate all VMs to **static IP addressing**
- [ ] Add **Sigma rules** translated from the SPL queries for tool-agnostic detection content
- [ ] Capture and add screenshots for every stage (see `screenshots/README.md`)

---

## 📄 License

This project is released under the [MIT License](LICENSE) — see the file for details.

## 🙋 Author

Built and documented as a hands-on learning project in Detection Engineering and Adversary Simulation.
Feel free to connect or reach out with questions about the setup.
