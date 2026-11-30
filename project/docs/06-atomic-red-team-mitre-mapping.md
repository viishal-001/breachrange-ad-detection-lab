# 06 — Atomic Red Team & MITRE ATT&CK Technique Execution

After the brute-force exercise, **Atomic Red Team (ART)** was installed on the Windows 10 target to safely execute a range of **MITRE ATT&CK**-mapped techniques and observe the resulting Sysmon/Windows Event Log telemetry in Splunk.

## 1. What is Atomic Red Team?

[Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) is an open-source library of small, discrete tests ("atomics"), each mapped to a specific MITRE ATT&CK technique or sub-technique. Each atomic test performs the minimum action needed to trigger the technique (e.g., a single PowerShell encoded command, a single scheduled task creation) so its telemetry footprint is easy to isolate and study.

## 2. Installation (PowerShell, Administrator)

```powershell
# Install the Invoke-AtomicRedTeam execution framework
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)
Install-AtomicRedTeam -getAtomics
```

### Windows Defender Exclusion

Several atomic tests closely resemble real malicious behavior (e.g., credential dumping, LOLBin abuse) and are quarantined or blocked by Windows Defender by default. To allow the tests to actually execute (so their telemetry could be observed, rather than being blocked at the AV layer), the **`C:\` drive was excluded from Windows Defender real-time scanning** for the duration of the exercise:

```powershell
Add-MpPreference -ExclusionPath "C:\"
```

> ⚠️ **This is a deliberate, lab-only exposure.** Excluding an entire drive from AV scanning should **never** be done on a production or internet-connected machine — it was done here, in an isolated offline lab, purely to allow benign simulated-attack tooling to run and generate telemetry for analysis. This trade-off (and the right way to scope exclusions more narrowly, e.g. only the ART install folder) is called out again in `08-lessons-learned-and-next-steps.md`.

## 3. Running an Atomic Test

The general pattern for running a specific technique:

```powershell
Invoke-AtomicTest T1059.001
```

This automatically downloads/stages any prerequisites for that test, executes it, and (optionally) can clean up afterward with `-Cleanup`.

## 4. Techniques Executed

The following techniques were executed against the Windows 10 target as part of this exercise. Each is mapped to its MITRE ATT&CK tactic, with the Sysmon Event IDs expected to be the primary evidence of execution.

| Tactic | Technique ID | Technique Name | What It Does | Primary Telemetry to Check |
|---|---|---|---|---|
| Execution | **T1059.001** | Command and Scripting Interpreter: PowerShell | Executes a PowerShell command/script to carry out an action | Sysmon **Event ID 1** (Process Creation) — `ParentImage`/`Image` = `powershell.exe`, `CommandLine` field; Windows **PowerShell Operational log** (Event ID 4104, Script Block Logging, if enabled) |
| Persistence / Credential Access | **T1003.001** | OS Credential Dumping: LSASS Memory | Attempts to dump credentials from the LSASS process (e.g., via a tool simulating Mimikatz-style access) | Sysmon **Event ID 10** (ProcessAccess) — `TargetImage` = `lsass.exe`, `GrantedAccess` value; Sysmon **Event ID 1** for the dumping process itself |
| Execution / Persistence | **T1053.005** | Scheduled Task/Job: Scheduled Task | Creates a Windows Scheduled Task to execute a payload, often used for persistence | Sysmon **Event ID 1** — `Image` = `schtasks.exe`; Windows **Security Event ID 4698** (A scheduled task was created) |

> **Note on technique IDs:** the project notes referenced "`T1039.001`" among the techniques run — this does not correspond to a currently defined ATT&CK sub-technique ID, and is most likely a transcription of **T1003.001** (which was also run) or **T1039 — Data from Network Shared Drive**. If you're reproducing this project, confirm the exact technique IDs you ran directly from your `Invoke-AtomicTest` command history or Atomic Red Team logs, and correct this table accordingly.

### Suggested Additional Techniques (for extending this project)

The project description notes that "other relevant techniques" were also run. If you have the exact list, replace this section with your real results. If you're extending the project, these are good complementary techniques to add, since they're commonly paired with the above and have strong, well-documented Sysmon signal:

| Tactic | Technique ID | Technique Name | Primary Telemetry |
|---|---|---|---|
| Discovery | T1082 | System Information Discovery | Sysmon Event ID 1 (`systeminfo.exe`, `whoami.exe`) |
| Discovery | T1087.002 | Account Discovery: Domain Account | Sysmon Event ID 1 (`net.exe user /domain`, `Get-ADUser`) |
| Defense Evasion | T1070.001 | Indicator Removal: Clear Windows Event Logs | Security Event ID **1102** (The audit log was cleared) |
| Persistence | T1547.001 | Boot or Logon Autostart Execution: Registry Run Keys | Sysmon Event ID **13** (RegistryEvent - Value Set) |
| Lateral Movement | T1021.001 | Remote Services: RDP | Security Event ID 4624 (Logon Type 10), Sysmon Event ID 3 (Network Connection) |
| Credential Access | T1558.003 | Steal or Forge Kerberos Tickets: Kerberoasting | Security Event ID **4769** (A Kerberos service ticket was requested) with RC4 encryption (`0x17`) |

## 5. What Was Observed

> **To be completed with your actual Splunk screenshots and findings.** For each technique you ran, capture: the exact `Invoke-AtomicTest` command, the resulting Sysmon event(s) in Splunk (with a screenshot), and the specific field values (e.g., `CommandLine`, `ParentImage`, `GrantedAccess`) that would form the basis of a detection rule. See `docs/07-detection-queries-spl.md` for example starting-point queries for T1059.001, T1003.001, and T1053.005, and `screenshots/README.md` for the recommended screenshot naming convention.

## 6. Cleanup

Atomic Red Team supports automatic cleanup for most tests:

```powershell
Invoke-AtomicTest T1059.001 -Cleanup
```

It's good practice to run cleanup after each test (or re-snapshot the VM) so technique executions don't interfere with each other during analysis.

---

Continue to [`07-detection-queries-spl.md`](07-detection-queries-spl.md).
