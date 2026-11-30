# 08 — Lessons Learned & Next Steps

## Challenges Encountered

### 1. Networking — DHCP instead of Static IPs

All four VMs were left on DHCP-assigned addresses rather than static IPs. This worked for the duration of the lab but is fragile: a lease renewal that changes a machine's IP can silently break DNS resolution to the Domain Controller, or break the Universal Forwarder's configured destination if it were ever pointed at an IP instead of a hostname. This was flagged during the project as something to fix.

**Fix for future iterations:** assign static IPs directly on each VM (or via DHCP reservations keyed to each VM's MAC address in VMnet8's DHCP settings), matching the addresses documented in `01-architecture.md`.

### 2. Time Synchronization

Accurate timestamps are critical in a SIEM lab — if the attacker, target, DC, and Splunk server clocks drift apart, correlating "the brute-force happened at X" with "Splunk shows the 4625 events at Y" becomes unreliable, and Kerberos authentication itself can fail outright if clock skew exceeds the default 5-minute tolerance.

**Fix for future iterations:** ensure all domain members sync time from the PDC emulator (the default AD behavior via `w32time`), and make sure the DC itself and the Ubuntu/Kali boxes sync from the same reliable NTP source (or from the host).

### 3. Splunk Universal Forwarder Service Permissions

The Universal Forwarder initially failed to read some Windows Event Log channels due to the service running under an account without sufficient rights. **Workaround used:** the service was switched to run as **Local System**, which resolved the issue immediately.

**Better fix for production:** rather than Local System (which is broad), grant a dedicated service account membership in the **Event Log Readers** local group (and `SeServiceLogonRight`), which is the least-privilege way to let the forwarder read event logs without full Local System rights.

### 4. Splunk Forwarder Restart Hang

On at least one occasion, the `SplunkForwarder` service did not stop cleanly when restarted, but a second restart attempt resolved it. No root cause was identified — worth monitoring if this recurs, as it can indicate a stuck file handle or an in-progress write to the forwarder's internal queue.

### 5. Windows Defender Blocking Atomic Red Team

Several ART atomic tests were flagged/blocked by Windows Defender, since they intentionally resemble real attacker behavior (e.g., LSASS access, encoded PowerShell). **Workaround used:** excluded the entire `C:\` drive from Defender real-time scanning for the duration of testing.

**Better practice:** scope the exclusion as narrowly as possible — e.g., only the folder ART is installed into (`C:\AtomicRedTeam\` by default) — and always revert the exclusion once testing is complete. A whole-drive exclusion should never be left in place, even in a lab.

---

## Key Takeaways

- **Centralizing logs is only half the job.** Getting Security + Sysmon logs into Splunk was straightforward; the real value came from learning which specific Event IDs and fields (`Logon_Type`, `GrantedAccess`, `CommandLine`, `TargetImage`) actually distinguish malicious activity from noise.
- **Sysmon's default config is not enough.** Using the Olaf Hartong `sysmon-modular` config instead of Sysmon's bare defaults made a significant difference in telemetry quality — in particular for process access (Event ID 10, needed to see LSASS access attempts) and registry/network events that aren't logged by default.
- **A policy-compliant password is not the same as a strong one.** The demo AD users had passwords that satisfied Active Directory's complexity policy, but because those same passwords appeared in a brute-forceable wordlist, the account was still compromised — a very realistic and common real-world finding.
- **Attack simulation tooling and AV are fundamentally at odds**, and safely running offensive tooling in a lab requires deliberate, temporary, and narrowly-scoped trade-offs (like the Defender exclusion above) — not permanent hardening regressions.

## Next Steps / Roadmap

These are concrete follow-ups planned for future iterations of this project:

1. **BloodHound** — map AD attack paths (e.g., identify over-permissioned users/groups, shortest path to Domain Admin) once more realistic group memberships and delegations are introduced.
2. **Kerberoasting (T1558.003)** — request service tickets for accounts with Service Principal Names (SPNs) set, then attempt offline cracking, and detect this via Event ID 4769 with RC4 encryption (see the example query in `07-detection-queries-spl.md`).
3. **Splunk Dashboards & Alerts** — convert the ad-hoc SPL queries in this project into scheduled correlation searches with real alerting, and a single-pane dashboard summarizing all attack stages.
4. **Static IP addressing** across all four VMs, removing the DHCP fragility noted above.
5. **Sigma rules** — translate the SPL detection logic in this project into vendor-agnostic [Sigma](https://github.com/SigmaHQ/sigma) rules, to demonstrate portability of the detection content beyond Splunk specifically.
6. **Screenshots and evidence** — capture and commit screenshots for each stage of the project (Splunk searches, Event Viewer, AD configuration) per the convention in `screenshots/README.md`.
