# 03 — Splunk Server, Universal Forwarder & Sysmon Deployment

This stage covers installing **Splunk Enterprise** as the central SIEM on Ubuntu, then installing the **Splunk Universal Forwarder** and **Sysmon** on both Windows endpoints (`ADDC01` and the Windows 10 target) so their logs flow into Splunk.

---

## Part A — Splunk Enterprise on Ubuntu Server

### 1. Mount the installer and install the package

With the Splunk `.deb` package made available via the shared folder (see `02-lab-setup.md`):

```bash
sudo mkdir -p /mnt/hgfs
sudo vmhgfs-fuse .host -o allow_other,uid=$(id -u),gid=$(id -g)
cd /mnt/hgfs
sudo dpkg -i splunk-<version>-linux-2.6-amd64.deb
```

### 2. Start Splunk and enable boot-start

```bash
cd /opt/splunk/bin
sudo -u splunk bash
./splunk start --accept-license
./splunk enable boot-start
```

Enabling boot-start ensures Splunk automatically restarts if the Ubuntu VM reboots — useful since this is a long-running "always on" collector in the lab.

### 3. Create the receiving index

In the Splunk web UI (`https://192.168.10.129:8000`):

1. **Settings → Indexes → New Index**
2. Index name: **`endpoint`**
3. Leave other settings at default for a lab environment.

### 4. Enable the receiving port

1. **Settings → Forwarding and receiving → Configure receiving → New Receiving Port**
2. Port: **`9997`** (Splunk's standard forwarder-to-indexer port)

### 5. (Recommended) Install parsing add-ons

To get correctly field-extracted Windows and Sysmon events, install:
- **Splunk Add-on for Microsoft Windows**
- **Splunk Add-on for Sysmon**

(from Splunkbase, via **Apps → Find More Apps** in the Splunk UI)

---

## Part B — Splunk Universal Forwarder (on ADDC01 and Windows 10)

The **Splunk Universal Forwarder (UF)** was installed on both Windows machines to ship their Windows Event Logs (and Sysmon logs) to the Splunk indexer.

### 1. Install the Universal Forwarder

Run the Windows UF installer (MSI) on each machine. During installation:
- Point the forwarder at the Splunk indexer: `192.168.10.129:9997`
- **Run the service as Local System**, rather than a dedicated low-privilege service account, to avoid the file/registry permission errors that otherwise prevent the forwarder from reading the Security and Sysmon Operational logs.

> **Lesson learned:** the UF was initially configured to run as a different (non-Local System) account, which caused permission errors reading some Windows Event Log channels. Switching the service to run as **Local System** resolved this. In a production environment, a dedicated, properly-permissioned service account (rather than Local System) would be the more security-conscious choice — see `08-lessons-learned-and-next-steps.md`.

### 2. Configure `inputs.conf`

The forwarder was configured (on each Windows host, under `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`) to collect the Application, Security, System, and Sysmon Operational event channels into the `endpoint` index:

```ini
[WinEventLog://Application]
index = endpoint
disabled = false

[WinEventLog://Security]
index = endpoint
disabled = false

[WinEventLog://System]
index = endpoint
disabled = false

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
index = endpoint
disabled = false
renderXml = true
source = XmlWinEventLog:Microsoft-Windows-Sysmon/Operational
```

> The full file is committed at [`configs/inputs.conf`](../configs/inputs.conf). `renderXml = true` preserves the full XML event detail (including all Sysmon EventData fields) rather than Splunk's default flattened rendering — this is important for Sysmon events, which carry a lot of their useful detail (hashes, command lines, parent/child process info) in structured EventData fields.

### 3. Restart the forwarder service

```powershell
Restart-Service SplunkForwarder
```

> **Lesson learned:** on at least one occasion the `SplunkForwarder` service failed to stop cleanly during a restart. Restarting the service a second time resolved it without further troubleshooting — worth knowing if this recurs, since it suggests a lingering handle or in-flight write rather than a configuration problem.

### 4. Verify logs are arriving

From the Splunk search bar:

```spl
index=endpoint | stats count by host, sourcetype
```

Confirm that both `ADDC01` and the Windows 10 host appear, with `WinEventLog:Security`, `WinEventLog:System`, `WinEventLog:Application`, and `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational` sourcetypes present for each.

---

## Part C — Sysmon Deployment (Olaf Hartong `sysmon-modular` config)

[Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon) was installed on both Windows machines using the community-maintained **[Olaf Hartong `sysmon-modular`](https://github.com/olafhartong/sysmon-modular)** configuration, which provides significantly richer and better-tuned detection coverage than Sysmon's defaults (process creation with command lines, image loads, DNS queries, named pipes, etc.).

### Installation steps (PowerShell, run as Administrator)

```powershell
# Download Sysmon and the Olaf Hartong sysmon-modular config (merged XML) to the host first, then:
.\Sysmon.exe -i <path-to-sysmonconfig>.xml
```

This installs the Sysmon service/driver and immediately applies the supplied configuration. Sysmon then begins writing to the `Microsoft-Windows-Sysmon/Operational` event log channel, which the Universal Forwarder (configured above) ships to Splunk.

### To update the config later

```powershell
.\Sysmon.exe -c <path-to-new-sysmonconfig>.xml
```

See [`configs/sysmon-config-notes.md`](../configs/sysmon-config-notes.md) for more detail on the config used and why it was chosen.

---

Continue to [`04-active-directory-setup.md`](04-active-directory-setup.md).
