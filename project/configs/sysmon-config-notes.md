# Sysmon Configuration Notes

**Config used:** [Olaf Hartong's `sysmon-modular`](https://github.com/olafhartong/sysmon-modular)

## Why this config instead of Sysmon's defaults

Sysmon ships with no configuration by default (it logs almost nothing useful out of the box). The Olaf Hartong `sysmon-modular` project is a widely-used, community-maintained, modular Sysmon configuration that is built specifically to surface high-value detection telemetry, including:

- **Event ID 1 (Process Creation)** with full command lines and hashes
- **Event ID 3 (Network Connection)** filtered to reduce noise while keeping outbound connections from suspicious processes
- **Event ID 7 (Image/DLL Load)** for key system DLLs often abused in DLL side-loading/injection
- **Event ID 10 (Process Access)** — critical for detecting **LSASS credential dumping** (T1003.001), since this event fires when one process requests a handle to another, with the exact `GrantedAccess` rights requested
- **Event ID 13 (Registry Value Set)** — useful for detecting persistence via Run keys (T1547.001)

## Installation

```powershell
.\Sysmon.exe -i <path-to-merged-sysmonconfig>.xml
```

## Updating the config without reinstalling the driver

```powershell
.\Sysmon.exe -c <path-to-new-sysmonconfig>.xml
```

## Verifying it's running

```powershell
Get-Service Sysmon*
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
```

## Reference

- Sysmon itself: https://learn.microsoft.com/sysinternals/downloads/sysmon
- Config repo: https://github.com/olafhartong/sysmon-modular
