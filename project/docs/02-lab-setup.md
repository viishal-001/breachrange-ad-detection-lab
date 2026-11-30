# 02 — Lab Setup (VM Provisioning)

This stage covers creating the four virtual machines in VMware Workstation and getting the network in place before any software is configured.

## Prerequisites

- **VMware Workstation 17 Pro** (17.5.2, build 23775571) installed on the host
- Host resources: 16 GB RAM / 512 GB disk available
- ISOs / installer images:
  - [Kali Linux 2025.2 (VMware pre-built image, amd64)](https://www.kali.org/get-kali/#kali-virtual-machines)
  - [Ubuntu Server 26.04.1 LTS (Live Server, amd64)](https://releases.ubuntu.com/26.04.1/ubuntu-26.04.1-live-server-amd64.iso)
  - Windows 10 x64 ISO (any supported edition)
  - Windows Server 2022 ISO
  - Splunk Enterprise `.deb` package (free trial, downloaded from splunk.com)

## 1. Create the Virtual Network

1. Open **VMware Workstation → Edit → Virtual Network Editor**.
2. Select **VMnet8** and confirm it is set to **NAT**.
3. Set the subnet to `192.168.10.0/24` (Subnet IP `192.168.10.0`, mask `255.255.255.0`).
4. Apply changes.

> All four VMs in this lab were attached to this VMnet8 network, isolating lab traffic from the host's regular network while still allowing outbound internet access for package installs.

## 2. Provision the Virtual Machines

Repeat **New Virtual Machine Wizard → Custom (advanced)** for each of the four machines below, attaching each to **VMnet8**.

| VM | OS | RAM | Disk | Role |
|---|---|---|---|---|
| `ADDC01` | Windows Server 2022 | 4 GB | 60 GB | Domain Controller |
| `WIN10-TARGET` | Windows 10 x64 | 4 GB | 60 GB | Attack target / domain member |
| `splunk-server` | Ubuntu Server 26.04.1 | 2–4 GB | 50–60 GB | SIEM |
| `kali` | Kali Linux 2025.2 | 2–4 GB | 50–60 GB | Attacker |

### Notes per machine

- **ADDC01** — install Windows Server 2022 with the **Desktop Experience** option (GUI), not Server Core, so the AD DS / DNS management consoles are available. Set a strong local administrator password.
- **Windows 10** — standard install; no domain join yet (that happens after AD is stood up — see `04-active-directory-setup.md`). RDP was later enabled on this machine deliberately to support the brute-force exercise (see `05-attack-simulation-bruteforce.md`).
- **Ubuntu Server** — installed via the Live Server ISO using the guided installer defaults; OpenSSH server was enabled during install for convenient remote administration.
- **Kali Linux** — the official pre-built VMware image was used directly rather than installing from an ISO, so no OS install steps were required for this VM.

## 3. Enable Shared Folders (used to transfer the Splunk installer)

On the **Ubuntu Server (Splunk)** VM settings in VMware Workstation:

1. VM → Settings → Options → **Shared Folders**.
2. Enable "Always enabled" and add a host folder containing the downloaded Splunk `.deb` package.
3. Inside the Ubuntu guest, mount it:

```bash
sudo mkdir -p /mnt/hgfs
sudo vmhgfs-fuse .host -o allow_other,uid=$(id -u),gid=$(id -g)
cd /mnt/hgfs
```

This exposes the host's shared folder(s) under `/mnt/hgfs`, making the Splunk installer available inside the guest without needing a web server or USB transfer.

## 4. Confirm Connectivity

Before moving on, verify all four VMs can reach each other and the internet over VMnet8:

```bash
ping 192.168.10.129   # Splunk
ping 192.168.10.130   # Windows 10
ping 192.168.10.131   # ADDC01
ping 192.168.10.132   # Kali
```

> **Observed IPs at build time** (DHCP-assigned — see the limitation noted in `01-architecture.md`): Kali `.132`, Splunk `.129`, Windows 10 `.130`, ADDC01 `.131`.

Continue to [`03-splunk-deployment.md`](03-splunk-deployment.md).
