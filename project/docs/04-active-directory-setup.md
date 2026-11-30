# 04 — Active Directory Setup

This stage covers promoting `ADDC01` to a Domain Controller, creating the organizational structure and demo users, and joining the Windows 10 target to the domain.

## 1. Install Roles

On `ADDC01` (Windows Server 2022), via **Server Manager → Add Roles and Features**:

- **Active Directory Domain Services (AD DS)**
- **DNS Server**

These were installed using the default role options (no Server Core / minimal-footprint hardening applied in this iteration of the lab).

## 2. Promote to Domain Controller

After the roles install, use the **post-deployment configuration** notification in Server Manager to launch the **Active Directory Domain Services Configuration Wizard**:

1. Deployment operation: **Add a new forest**
2. Root domain name: **`ADDC.local`**
3. Forest/Domain functional level: left at default
4. DNS Server: installed alongside AD DS (as selected above)
5. Set the **DSRM (Directory Services Restore Mode)** password
6. Complete the wizard and allow the server to reboot

After reboot, `ADDC01` is the Domain Controller for the new forest `ADDC.local`, and is also serving DNS for the domain.

> **Note:** the exact forest/domain functional level used was left at the installer's default rather than explicitly selected — if you're rebuilding this lab and want to document the functional level precisely, check **Active Directory Domains and Trusts** → right-click the domain → **Raise domain functional level** (the current level is shown there without needing to change it).

## 3. Create Organizational Units (OUs) and Demo Users

Using **Active Directory Users and Computers (ADUC)**:

1. Created two Organizational Units under the domain root:
   - `IT`
   - `HR`
2. Created one demo user in each OU (2 users total), via the ADUC GUI (**right-click OU → New → User**).

> Microsoft's default domain password policy prevents setting trivially weak passwords directly through AD. To still be able to demonstrate a realistic brute-force scenario, the users were given passwords that satisfied the complexity policy **but were also included in the custom wordlist** used for the brute-force attack (see `05-attack-simulation-bruteforce.md`) — this mirrors a very common real-world weakness (policy-compliant but still guessable/reused passwords) rather than disabling the password policy outright.

## 4. Enable RDP on the Windows 10 Target

Since the brute-force exercise targets RDP, Remote Desktop was explicitly enabled on the Windows 10 machine:

**Settings → System → Remote Desktop → Enable Remote Desktop**

(or via `sysdm.cpl` → Remote tab → "Allow remote connections to this computer")

> This is a deliberate exposure introduced for the exercise, not a hardening recommendation — see `08-lessons-learned-and-next-steps.md` for how this maps to a real-world finding (RDP exposed + weak/guessable credentials = brute-force risk).

## 5. Domain-Join the Windows 10 Target

On the Windows 10 VM:

1. Set its DNS server to point at `ADDC01` (`192.168.10.131`) — this is required so the machine can resolve the AD domain's SRV records.
2. **Settings → System → About → Domain or workgroup** (or `sysdm.cpl`) → **Change** → Member of: **Domain** → `ADDC.local`
3. Authenticate with a domain account that has rights to join computers to the domain (e.g. the Domain Administrator).
4. Reboot when prompted.

After rejoining, log into the Windows 10 machine using a domain account to confirm the join succeeded, and confirm in ADUC that the computer object now appears under **Computers** (or wherever it landed) in the domain.

## 6. Verify End-to-End

From `ADDC01`:

```powershell
Get-ADComputer -Filter * | Select Name
Get-ADUser -Filter * -SearchBase "OU=IT,DC=ADDC,DC=local"
Get-ADUser -Filter * -SearchBase "OU=HR,DC=ADDC,DC=local"
```

This confirms the domain-joined computer and the demo users in each OU are present and correctly placed.

---

Continue to [`05-attack-simulation-bruteforce.md`](05-attack-simulation-bruteforce.md).
