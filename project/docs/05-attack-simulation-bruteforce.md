# 05 — Attack Simulation: RDP Password Brute-Force

With the domain and logging pipeline in place, the first attack simulated was a classic **password brute-force against RDP** — one of the most common real-world initial access techniques against internet- or network-exposed Windows hosts.

**MITRE ATT&CK mapping:** [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/) (specifically **T1110.001 — Password Guessing**), targeting **T1021.001 — Remote Services: Remote Desktop Protocol** as the exposed service.

## 1. Tooling

- **Attacker host:** Kali Linux (`192.168.10.132`)
- **Tool:** [Crowbar](https://github.com/galkan/crowbar) — a brute-forcing tool that supports RDP natively (unlike some other brute-forcers that only support RDP via NLA workarounds)
- **Target:** Windows 10 (`192.168.10.130`), domain-joined, RDP enabled
- **Wordlist:** the classic `rockyou.txt` wordlist, trimmed down to the **first 20–30 lines** for a fast lab demonstration, with the real demo-user passwords deliberately present in that trimmed list

## 2. Command Used

```bash
crowbar -b rdp -s 192.168.10.130/32 -u <username> -C /path/to/rockyou_trimmed.txt
```

Flags used:
- `-b rdp` — target the RDP brute-force module
- `-s <target>/32` — target IP (single host)
- `-C <wordlist>` — use a password list (as opposed to a single password with `-c`)

> The attack targeted the Windows 10 host's IP address directly (rather than going through the domain name), simulating an attacker on the internal network who has already identified a live host with RDP exposed — e.g., via a prior network scan.

## 3. Expected / Observed Behavior

- Each failed login attempt against the domain-joined Windows 10 host generates a **Windows Security Event ID `4625`** (An account failed to log on), recorded locally and then forwarded to Splunk by the Universal Forwarder.
- The eventual successful login (once Crowbar reaches the correct password in the list) generates **Event ID `4624`** (An account was successfully logged on).
- Because the account is a **domain account**, authentication is validated against the Domain Controller (`ADDC01`), so related authentication events may also appear in `ADDC01`'s Security log (e.g., Kerberos/NTLM authentication events, Event ID `4776`).

## 4. Verifying the Attack in Splunk

A basic search to see the brute-force attempts land in Splunk:

```spl
index=endpoint EventCode=4625
| table _time, host, Account_Name, Source_Network_Address, Logon_Type
| sort - _time
```

And to see the eventual successful logon immediately following a burst of failures:

```spl
index=endpoint EventCode=4624 OR EventCode=4625
| table _time, host, EventCode, Account_Name, Source_Network_Address, Logon_Type
| sort _time
```

See [`docs/07-detection-queries-spl.md`](07-detection-queries-spl.md) for the full, generalized detection query (including a real brute-force **detection logic** version that flags a high volume of `4625`s from one source followed by a `4624`).

## 5. What This Demonstrates

- How a simple, noisy brute-force attack looks in raw Windows Security telemetry once centralized in a SIEM.
- Why **Logon Type** and **Source Network Address** fields matter for distinguishing a remote brute-force attempt (Logon Type `10` = RemoteInteractive, for RDP) from other authentication activity.
- The value of collecting both the **endpoint's own Security log** and the **Domain Controller's Security log**, since a domain account's authentication can show up in both.

---

Continue to [`06-atomic-red-team-mitre-mapping.md`](06-atomic-red-team-mitre-mapping.md).
