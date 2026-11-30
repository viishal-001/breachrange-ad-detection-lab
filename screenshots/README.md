# Screenshots

This folder holds visual evidence for each stage of the project. None are committed yet — add them here as you capture them, following the naming convention below so they're easy to reference from the docs.

## Suggested Naming Convention

```
screenshots/
├── 01-architecture/
│   └── vmware-network-editor-vmnet8.png
├── 02-lab-setup/
│   ├── vm-inventory-vmware.png        <- similar to the original "My Computer" screenshot
│   └── shared-folder-mount.png
├── 03-splunk/
│   ├── splunk-index-endpoint-created.png
│   ├── splunk-receiving-port-9997.png
│   ├── uf-inputs-conf.png
│   └── sysmon-service-running.png
├── 04-active-directory/
│   ├── adds-promotion-wizard.png
│   ├── aduc-ou-structure.png
│   └── computer-domain-joined.png
├── 05-bruteforce/
│   ├── crowbar-command-and-output.png
│   ├── splunk-4625-failed-logons.png
│   └── splunk-4624-successful-logon.png
└── 06-atomic-red-team/
    ├── art-install-output.png
    ├── invoke-atomictest-t1059-001.png
    ├── splunk-sysmon-eventid1-powershell.png
    ├── invoke-atomictest-t1003-001.png
    ├── splunk-sysmon-eventid10-lsass.png
    ├── invoke-atomictest-t1053-005.png
    └── splunk-security-4698-scheduledtask.png
```

## What to Capture for Each Stage

- **Architecture/Setup:** VMware network editor config, VM list (like your original screenshot), resource allocation per VM.
- **Splunk:** index creation, receiving port config, a forwarder showing as connected (**Settings → Forwarder Management**), `inputs.conf` contents.
- **Active Directory:** the AD DS promotion wizard, ADUC showing the OU structure and demo users, the domain-joined computer object.
- **Brute-force:** the Crowbar command and its terminal output (crop/redact anything sensitive), the Splunk search results for Event ID 4625/4624.
- **Atomic Red Team:** the `Invoke-AtomicTest` command and output for each technique, and the corresponding Splunk search showing the Sysmon event(s) it generated — this pairing (command → resulting log) is the most valuable evidence for a portfolio, since it visually proves "I ran X and saw Y."

## Markdown Embed Example

Once a screenshot is added, reference it from the relevant doc like this:

```markdown
![Splunk showing 4625 failed logon events](../screenshots/05-bruteforce/splunk-4625-failed-logons.png)
```
