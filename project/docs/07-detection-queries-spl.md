# 07 — Detection Queries (SPL)

This page collects the Splunk Search Processing Language (SPL) queries used to investigate each attack stage, organized by use case. These are written as practical starting points for a lab — see the notes under each for how you'd harden them into a real detection/correlation search.

## General / Sanity Checks

Confirm both hosts are sending data, broken down by sourcetype:

```spl
index=endpoint
| stats count by host, sourcetype
```

List the Sysmon event types seen and their volume:

```spl
index=endpoint sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| stats count by EventID
| sort - count
```

---

## Brute-Force Detection (T1110 / T1021.001)

**Raw failed logons:**

```spl
index=endpoint EventCode=4625
| table _time, host, Account_Name, Source_Network_Address, Logon_Type
| sort - _time
```

**Brute-force pattern (high volume of failures from one source, in a short window):**

```spl
index=endpoint EventCode=4625
| bin _time span=5m
| stats count as failed_attempts by _time, Source_Network_Address, Account_Name
| where failed_attempts > 10
| sort - failed_attempts
```

**Failure(s) immediately followed by a success from the same source (classic brute-force-then-compromise pattern):**

```spl
index=endpoint (EventCode=4624 OR EventCode=4625)
| transaction Source_Network_Address maxspan=10m startswith=eq(EventCode,"4625") endswith=eq(EventCode,"4624")
| where eventcount > 5
| table _time, Source_Network_Address, Account_Name, eventcount, duration
```

> **Tuning for production:** the thresholds above (`> 10` failures in 5 minutes, `> 5` events in a transaction) are reasonable lab defaults but should be tuned against your own environment's baseline authentication volume to avoid false positives from things like a user who has genuinely forgotten their password.

---

## T1059.001 — PowerShell Execution

```spl
index=endpoint sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventID=1
  (Image="*\\powershell.exe" OR Image="*\\pwsh.exe")
| table _time, host, User, ParentImage, Image, CommandLine
| sort - _time
```

**Higher-fidelity variant — flag suspicious PowerShell flags often used to evade logging/detection (encoded commands, execution policy bypass, hidden windows):**

```spl
index=endpoint sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventID=1
  Image="*\\powershell.exe"
  (CommandLine="*-enc*" OR CommandLine="*-EncodedCommand*" OR CommandLine="*-ExecutionPolicy Bypass*" OR CommandLine="*-WindowStyle Hidden*" OR CommandLine="*-nop*")
| table _time, host, User, ParentImage, CommandLine
```

---

## T1003.001 — LSASS Credential Dumping

```spl
index=endpoint sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventID=10
  TargetImage="*\\lsass.exe"
| table _time, host, SourceImage, TargetImage, GrantedAccess, CallTrace
| sort - _time
```

> **Tuning note:** `GrantedAccess` values like `0x1010` or `0x1410` combined with a `SourceImage` that is not a known-good process (e.g., not `MsMpEng.exe`, not `wmiprvse.exe` under expected conditions) are a strong signal of credential dumping tooling and a good basis for a correlation search / alert.

---

## T1053.005 — Scheduled Task Creation

```spl
index=endpoint EventCode=4698
| table _time, host, Subject_Account_Name, Task_Name, Command
| sort - _time
```

Cross-referenced with the process that created it:

```spl
index=endpoint sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventID=1
  Image="*\\schtasks.exe"
| table _time, host, User, ParentImage, CommandLine
```

---

## Suggested Next Queries (for the roadmap items in the README)

**T1558.003 — Kerberoasting (service tickets requested with weak RC4 encryption):**

```spl
index=endpoint EventCode=4769 Ticket_Encryption_Type=0x17
| stats count by Account_Name, Service_Name, Client_Address
| where count > 3
```

**T1070.001 — Security log cleared (common anti-forensics step after an intrusion):**

```spl
index=endpoint EventCode=1102
| table _time, host, Account_Name
```

---

## A Note on Building This Into Dashboards / Alerts

None of the queries above were turned into saved **Splunk alerts or dashboards** in this iteration of the project (see the roadmap in the main README). A natural next step:

1. Save the brute-force "failures-then-success" query above as a **scheduled search** with a **real-time alert action** (e.g., trigger a notification when results > 0).
2. Build a single **dashboard panel per attack stage** (brute-force volume over time, PowerShell execution timeline, scheduled task creation events) to turn this from a set of ad-hoc searches into an actual detection content pack.

---

Continue to [`08-lessons-learned-and-next-steps.md`](08-lessons-learned-and-next-steps.md).
