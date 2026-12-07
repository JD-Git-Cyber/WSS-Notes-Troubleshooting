# Lab 9 - Security

## Start checks

```powershell
Invoke-Command -ComputerName DC1 { repadmin /replsummary }
Invoke-Command -ComputerName DC1, DC2 { Get-CimInstance -Namespace root\microsoftdfs -ClassName DfsrReplicatedFolderInfo | Select @{n='DC';e={$env:COMPUTERNAME}}, State }
```

- repadmin = AD replication, DFSR state = SYSVOL (4 = normal). Both must be healthy
- Snapshot the shut down DCs before risky steps, restore both together

## 3.1 Limit type of logon

OUs:

```powershell
$fr = "OU=FRANKFURT,DC=JDLocal,DC=Test"
New-ADOrganizationalUnit -Name ADMIN       -Path $fr -ErrorAction SilentlyContinue
New-ADOrganizationalUnit -Name LOGON_RESTR -Path "OU=ADMIN,$fr"
New-ADOrganizationalUnit -Name END_USER    -Path "OU=CLIENTS,OU=COMPUTERS,$fr"
New-ADOrganizationalUnit -Name MNGMT       -Path "OU=CLIENTS,OU=COMPUTERS,$fr"
New-ADOrganizationalUnit -Name SERVERS     -Path "OU=COMPUTERS,$fr" -ErrorAction SilentlyContinue
```

Accounts (a domain admin and a normal user in ADMIN and in LOGON_RESTR, never JD-Admin):

```powershell
$pw = Read-Host "Password" -AsSecureString
New-ADUser -Name JD-DA_Restr -SamAccountName JD-DA_Restr -UserPrincipalName JD-DA_Restr@JDLocal.Test -Path "OU=LOGON_RESTR,OU=ADMIN,$fr" -AccountPassword $pw -Enabled $true
# Repeat for the other three accounts
Add-ADGroupMember "Domain Admins" -Members JD-DA_Restr, <other domain admin>
```

Move the clients:

```powershell
$cl = "OU=CLIENTS,OU=COMPUTERS,$fr"
Get-ADComputer <testclient> | Move-ADObject -TargetPath "OU=END_USER,$cl"
Get-ADComputer CLIENT1      | Move-ADObject -TargetPath "OU=MNGMT,$cl"
```

GPOs: GPMC > right-click the OU > Create a GPO in this domain, and Link it here > Edit >
Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment

| GPO | Setting | Account | Linked to |
|---|---|---|---|
| GPO-DenyLocalLogon_Restr | Deny log on locally | JD-DA_Restr | END_USER |
| GPO-DenyRDP_Restr | Deny log on through Remote Desktop Services | JD-DA_Restr | SERVERS |
| GPO-DenyNetworkAccess | Deny access to this computer from the network | JD-DA_Restr | SERVERS |

Enable RDP on the GUI server and apply:

```powershell
Invoke-Command -ComputerName ws2025gui-1 {
    Set-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
    Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
    gpupdate /force
}
```

Tests:

| Test | Command / action | Expected |
|---|---|---|
| Local logon | Test client logon as JD-DA_Restr | Refused |
| Normal user | Test client logon as normal ADMIN user | Works |
| Elevation | cmd > Run as administrator with JD-DA_Restr | Refused |
| RDP | `mstsc /v:ws2025gui-1` as JD-DA_Restr, without / with GPO-DenyRDP | Works / refused |
| Network | `net use \\ws2025gui-1\ADMIN$ /user:JDLOCAL\JD-DA_Restr` | Refused |
| Network | `net use \\ws2025gui-1\ADMIN$ /delete` then with the other domain admin | Works |

- The 3.1 GPOs are unlinked for 3.3, re-link them and move the devices back to test

## 3.2 Limit Enterprise Admins

```powershell
Get-ADGroupMember "Enterprise Admins" | Select Name     # JD-Admin must not be in it
```

GPMC > right-click SERVERS > Create a GPO > GPO-DenyEnterpriseAdmins > Edit >
Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment > add JDLOCAL\Enterprise Admins to:

- Deny access to this computer from the network
- Deny log on as a batch job
- Deny log on as a service
- Deny log on locally
- Deny log on through Remote Desktop Services

```powershell
Invoke-Command -ComputerName ws2025gui-1 { gpupdate /force }

# Check the effective user rights on the server (EA SID ends in -519)
Invoke-Command -ComputerName ws2025gui-1 {
    New-Item C:\Temp -ItemType Directory -Force | Out-Null
    secedit /export /cfg C:\Temp\ur.inf /areas USER_RIGHTS | Out-Null
    Select-String -Path C:\Temp\ur.inf -Pattern "SeDeny"
}
```

- User rights are not merged between GPOs on the same OU, the winning GPO counts (`gpresult /scope computer /h report.html`)

WinRM block (WinRM ignores the user rights, block it on the PowerShell endpoint):

```powershell
Invoke-Command -ComputerName ws2025gui-1 -ScriptBlock {
    $sid  = (New-Object System.Security.Principal.NTAccount("JDLOCAL","Enterprise Admins")).Translate([System.Security.Principal.SecurityIdentifier]).Value
    $sddl = (Get-PSSessionConfiguration -Name Microsoft.PowerShell).SecurityDescriptorSddl
    Set-PSSessionConfiguration -Name Microsoft.PowerShell -SecurityDescriptorSddl ($sddl -replace '^(.*?D:[A-Z]*)', "`$1(D;;GA;;;$sid)") -Force
}
Invoke-Command -ComputerName ws2025gui-1 { (Get-PSSessionConfiguration -Name Microsoft.PowerShell).Permission }     # shows Enterprise Admins AccessDenied
```

GUI method (locally on the GUI server, the window doesn't open over a remote session):

- Elevated PowerShell: `Set-PSSessionConfiguration -Name Microsoft.PowerShell -ShowSecurityDescriptorUI -Force`
- Add > Enterprise Admins > Check Names > Deny on Full Control (All Operations) > OK > Yes (WinRM restarts)

Tests:

| Test | Expected |
|---|---|
| GUI server console (VMware window) as `JDLOCAL\Administrator` | Refused |
| DC1 console as Administrator | Works |
| DC1 as Administrator: `Enter-PSSession ws2025gui-1` | Denied (after WinRM block) |
| Management client as JD-Admin: `Enter-PSSession ws2025gui-1` | Works |

## 3.3 Tier model

### OUs, accounts and groups (3.3.1 / 3.3.2)

```powershell
$fr = "OU=FRANKFURT,DC=JDLocal,DC=Test"
$tm = "OU=TIER-MODEL,$fr"
New-ADOrganizationalUnit -Name "TIER-MODEL" -Path $fr
foreach ($t in 'TIER0','TIER1','TIER2') {
    New-ADOrganizationalUnit -Name $t -Path $tm
    foreach ($sub in 'Devices','Groups','Users') { New-ADOrganizationalUnit -Name $sub -Path "OU=$t,$tm" }
}

$pw = Read-Host "Password" -AsSecureString
foreach ($n in 0,1,2) {
    $tier = "OU=TIER$n,$tm"
    New-ADGroup -Name "T$n-ADMINS" -SamAccountName "T$n-ADMINS" -GroupScope Global -GroupCategory Security -Path "OU=Groups,$tier"
    New-ADUser  -Name "T${n}_JD" -SamAccountName "T${n}_JD" -UserPrincipalName "T${n}_JD@JDLocal.Test" -Path "OU=Users,$tier" -AccountPassword $pw -Enabled $true
    Add-ADGroupMember "T$n-ADMINS" -Members "T${n}_JD"
}
```

Unlink the 3.1 / 3.2 GPOs and move the devices (DCs stay in Domain Controllers):

```powershell
Remove-GPLink -Name "GPO-DenyLocalLogon_Restr" -Target "OU=END_USER,OU=CLIENTS,OU=COMPUTERS,$fr"
Remove-GPLink -Name "GPO-DenyRDP_Restr"        -Target "OU=SERVERS,OU=COMPUTERS,$fr"
Remove-GPLink -Name "GPO-DenyNetworkAccess"    -Target "OU=SERVERS,OU=COMPUTERS,$fr"
Remove-GPLink -Name "GPO-DenyEnterpriseAdmins" -Target "OU=SERVERS,OU=COMPUTERS,$fr"

Get-ADComputer ws2025gui-1  | Move-ADObject -TargetPath "OU=Devices,OU=TIER1,$tm"
Get-ADComputer <testclient> | Move-ADObject -TargetPath "OU=Devices,OU=TIER2,$tm"

# Keep remote management of the test client (TIER-MODEL is outside COMPUTERS)
New-GPLink -Name "GPO-WinRM-Enabled" -Target "OU=Devices,OU=TIER2,$tm"
New-GPLink -Name "GPO-Firewall"      -Target "OU=Devices,OU=TIER2,$tm"
```

### RestrictAccess (3.3.3)

```powershell
"T0-RestrictAccess","T1-RestrictAccess","T2-RestrictAccess" | ForEach-Object { New-GPO -Name $_ }
```

Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment

| GPO | Deny log on as a batch job / as a service / locally / through RDS | Deny access to this computer from the network |
|---|---|---|
| T0-RestrictAccess | T1-ADMINS, T2-ADMINS | - |
| T1-RestrictAccess | T0-ADMINS, T2-ADMINS | T0-ADMINS |
| T2-RestrictAccess | T0-ADMINS, T1-ADMINS | T0-ADMINS, T1-ADMINS |

- Deny network for higher tiers so their credentials never land on a lower-tier machine

### AllowAdmins (3.3.4)

```powershell
"T0-AllowAdmins","T1-AllowAdmins","T2-AllowAdmins" | ForEach-Object { New-GPO -Name $_ }
```

Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Restricted Groups > right-click > Add Group > type the local group name > Members of this group > Add

| GPO | Administrators and Remote Desktop Users |
|---|---|
| T0-AllowAdmins | T0-ADMINS, Domain Admins, Administrator |
| T1-AllowAdmins | T1-ADMINS |
| T2-AllowAdmins | T2-ADMINS |

- "Members of this group" overwrites the local group, "This group is a member of" only adds
- JD-Admin is no longer local admin on the GUI server / test client, use `-Credential JDLOCAL\T1_JD` / `T2_JD`

Link all tier GPOs together (create first, link last):

```powershell
foreach ($n in 0,1,2) {
    New-GPLink -Name "T$n-RestrictAccess" -Target "OU=Devices,OU=TIER$n,$tm"
    New-GPLink -Name "T$n-AllowAdmins"    -Target "OU=Devices,OU=TIER$n,$tm"
}
New-GPLink -Name "T0-RestrictAccess" -Target "OU=Domain Controllers,DC=JDLocal,DC=Test"
New-GPLink -Name "T0-AllowAdmins"    -Target "OU=Domain Controllers,DC=JDLocal,DC=Test"
```

Check the settings on DC1 (SeDeny = user rights, __Members = Restricted Groups):

```powershell
foreach ($n in "T0-RestrictAccess","T1-RestrictAccess","T2-RestrictAccess","T0-AllowAdmins","T1-AllowAdmins","T2-AllowAdmins") {
    $f = "\\DC1\SYSVOL\JDLocal.Test\Policies\{$((Get-GPO -Name $n).Id)}\Machine\Microsoft\Windows NT\SecEdit\GptTmpl.inf"
    "$n : $(if (Test-Path $f) { (Select-String -Path $f -Pattern 'SeDeny|__Members').Count } else { 'no file' })"
}
```

### Delegate Control (3.3.5)

ADUC > TIER-MODEL > TIERx > right-click the OU > Delegate Control > Add TX-ADMINS

| OU | Tasks |
|---|---|
| Users | Create, delete, and manage user accounts + Reset user passwords and force password change at next logon |
| Groups | Create, delete and manage groups + Modify the membership of a group |
| Devices | Create a custom task > Only the following objects: Computer objects > Create + Delete selected objects > General: Read All Properties |

```powershell
Import-Module ActiveDirectory     # needed for the AD: drive
foreach ($t in 0,1,2) { foreach ($sub in 'Users','Groups','Devices') {
    $acl = Get-Acl "AD:\OU=$sub,OU=TIER$t,$tm"
    "TIER$t\$sub : " + (($acl.Access | Where-Object IdentityReference -like "*T$t-ADMINS" | Select -Expand ActiveDirectoryRights -Unique) -join ' | ')
}}
# Expected: Users/Groups GenericAll | CreateChild, DeleteChild, Devices ReadProperty | CreateChild, DeleteChild

dsacls "<OU DN>" /R "JDLOCAL\T2-ADMINS"     # undo a delegation
```

### Default admin groups (3.3.6 / 3.3.7)

Account, Backup, Print, Server and Cryptographic Operators have broad default rights on DCs and OUs.

- 3.3.6: Edit T0-AllowAdmins > Computer Configuration > Policies > Windows Settings > Security Settings > Restricted Groups > Add Group for each of the five, leave Members of this group empty
- 3.3.7: Edit T0-RestrictAccess > Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment > add the five groups to all five deny rights (resolve to BUILTIN\...)

```powershell
Invoke-Command -ComputerName DC1, DC2 { gpupdate /force }

# Check in the GPO (empty groups show as "*S-1-5-32-548__Members =" with nothing after it)
foreach ($n in "T0-AllowAdmins","T0-RestrictAccess") {
    $f = "\\DC1\SYSVOL\JDLocal.Test\Policies\{$((Get-GPO -Name $n).Id)}\Machine\Microsoft\Windows NT\SecEdit\GptTmpl.inf"
    "== $n"; Select-String -Path $f -Pattern "__Members|SeDeny" | ForEach-Object { "  $($_.Line)" }
}

# Check on the DC (remote Select-String shows blank lines without .Line)
Invoke-Command -ComputerName DC1 {
    secedit /export /cfg C:\Temp\ur.inf /areas USER_RIGHTS GROUP_MGMT | Out-Null
    Select-String -Path C:\Temp\ur.inf -Pattern "SeDenyInteractiveLogonRight" | ForEach-Object { $_.Line }
}
Get-WinEvent -ComputerName DC1 -FilterHashtable @{LogName='Application'; ProviderName='SceCli'} -MaxEvents 3 | Format-Table TimeCreated, Id, Message -Wrap   # 1704 = applied OK
```

| SID | Group |
|---|---|
| S-1-5-32-548 | Account Operators |
| S-1-5-32-549 | Server Operators |
| S-1-5-32-550 | Print Operators |
| S-1-5-32-551 | Backup Operators |
| S-1-5-32-569 | Cryptographic Operators |

- Account, Print and Server Operators were stored as names, not SIDs: they only exist on DCs, the editor on the W11 management client couldn't resolve them. On the DCs the names resolve fine (SceCli 1704). Cleaner: Add User or Group > Browse > Locations > domain > Builtin, then the SID is stored

### Tests 3.3

Restart the GUI server and test client first.

| Test | Expected |
|---|---|
| GUI server logon as T1_JD / T0_JD / T2_JD | Works / refused / refused |
| Test client logon as T2_JD / T1_JD | Works / refused |
| `mstsc /v:ws2025gui-1` as T1_JD | Works |
| Same as T2_JD, T0_JD, JD-Admin or Administrator | Refused |
| ADUC on test client as T2_JD: New User in TIER1\Users / TIER2\Users | Greyed out / works |

```powershell
Invoke-Command -ComputerName ws2025gui-1 -Credential JDLOCAL\T1_JD { Get-LocalGroupMember Administrators; Get-LocalGroupMember "Remote Desktop Users" }
# RSAT on the test client (install as T2_JD):
Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0
```

### Cleanup (3.3.8)

```powershell
Get-ADComputer ws2025gui-1  | Move-ADObject -TargetPath "OU=SERVERS,OU=COMPUTERS,$fr"
Get-ADComputer <testclient> | Move-ADObject -TargetPath "OU=END_USER,OU=CLIENTS,OU=COMPUTERS,$fr"
```

Restricted Groups settings are tattooed: they stay after the GPO no longer applies. Put Domain Admins back in the local Administrators group:

```powershell
Invoke-Command -ComputerName ws2025gui-1  -Credential JDLOCAL\T1_JD { Add-LocalGroupMember Administrators "JDLOCAL\Domain Admins" -ErrorAction SilentlyContinue }
Invoke-Command -ComputerName <testclient> -Credential JDLOCAL\T2_JD { Add-LocalGroupMember Administrators "JDLOCAL\Domain Admins" -ErrorAction SilentlyContinue }

# Restart both, then check (no tier GPOs, Domain Admins back)
Invoke-Command -ComputerName ws2025gui-1, <testclient> {
    "== $env:COMPUTERNAME"
    gpresult /r /scope computer | Select-String "Deny|RestrictAccess|AllowAdmins"
    (Get-LocalGroupMember Administrators).Name
}
```

- Unlink the 3.1/3.2 GPOs again after testing them (LAPS needs no logon restrictions on its OU)
- T0-RestrictAccess and T0-AllowAdmins stay linked to Domain Controllers (DCs can't be moved, good practice to keep them)
- Keep accounts and groups for FGPP and LAPS
- JD-Admin is never moved: it lives outside the tier structure and the management client (MNGMT) is never touched by tier GPOs

## 4 FGPP

Different password and lockout rules for specific users or global groups. Stored in AD (Password Settings Container), not in a GPO. Only applies to users and global security groups, not OUs.

ADAC (`dsac.exe`) > JDLocal (local) > System > Password Settings Container > New > Password Settings

| Field | T2-Admins-PSO | T1-Admins-PSO |
|---|---|---|
| Precedence | 1 | 1 |
| Minimum password length | 14 | 18 |
| Enforce account lockout | 5 failed attempts | 3 failed attempts |
| Locked out | Defaults | Until an administrator manually unlocks the account |
| Directly Applies To | T2-ADMINS | T1-ADMINS |

- Rest on defaults. Lowest precedence number wins if a user has more than one FGPP. FGPP always beats the Default Domain Policy

PowerShell alternative:

```powershell
New-ADFineGrainedPasswordPolicy -Name "T2-Admins-PSO" -Precedence 1 -MinPasswordLength 14 -LockoutThreshold 5 -ComplexityEnabled $true
Add-ADFineGrainedPasswordPolicySubject "T2-Admins-PSO" -Subjects "T2-ADMINS"
New-ADFineGrainedPasswordPolicy -Name "T1-Admins-PSO" -Precedence 1 -MinPasswordLength 18 -LockoutThreshold 3 -LockoutDuration 0 -ComplexityEnabled $true
Add-ADFineGrainedPasswordPolicySubject "T1-Admins-PSO" -Subjects "T1-ADMINS"
```

- `-LockoutDuration 0` = until an administrator unlocks

RSoP:

```powershell
Get-ADUserResultantPasswordPolicy T1_JD     # MinPasswordLength 18, LockoutThreshold 3, Precedence 1
Get-ADUserResultantPasswordPolicy T2_JD
Get-ADFineGrainedPasswordPolicy -Filter * | Select Name, Precedence, MinPasswordLength, LockoutThreshold, LockoutDuration, AppliesTo
```

- No output for a user = no FGPP, the Default Domain Policy applies

## 5 Security baselines (OSConfig, GUI server)

Applies the Windows Server 2025 baseline (300+ settings) and keeps enforcing it (drift control). Snapshot the GUI server first, removing doesn't guarantee everything reverts.

```powershell
Invoke-Command -ComputerName ws2025gui-1 {
    Install-Module -Name Microsoft.OSConfig -Scope AllUsers -Force      # needs internet, accept NuGet
    Set-OSConfigDesiredConfiguration -Scenario SecurityBaseline/WindowsServer/2025/MemberServer -Default
}
Restart-Computer -ComputerName ws2025gui-1 -Force
```

- Older module versions use the scenario name `SecurityBaseline/WS2025/MemberServer`
- Other scenarios: DomainController, WorkgroupMember (don't apply to the DCs in the lab)
- Proof: "Notice to Users: Authorized Access Only" at logon

```powershell
# Non-compliant settings
Invoke-Command -ComputerName ws2025gui-1 {
    Get-OSConfigDesiredConfiguration -Scenario SecurityBaseline/WindowsServer/2025/MemberServer |
        Select Name, @{n='Status';e={$_.Compliance.Status}}, @{n='Reason';e={$_.Compliance.Reason}} | Where-Object Status -ne 'Compliant'
}
# Remove (then restart)
Invoke-Command -ComputerName ws2025gui-1 { Remove-OSConfigDesiredConfiguration -Scenario SecurityBaseline/WindowsServer/2025/MemberServer }
```

What it changes (among others):

- Local Administrator password at least 14 characters with complexity
- TLS 1.2+ and SMB 3.0+ required
- RDP drive and clipboard redirection disabled
- Conflicts with GPOs setting the same settings differently

## 6 AD Recycle Bin

Without it a deleted object becomes a tombstone that loses most attributes (including group memberships). With it, deleted objects stay complete for the deleted object lifetime (180 days default) and can be fully restored.

- Irreversible and forest-wide: needs Enterprise Admins, use the forest Administrator (Run as different user)
- ADAC as Administrator > right-click JDLocal (local) > Enable Recycle Bin > OK > F5

```powershell
Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target JDLocal.Test -Confirm:$false
Get-ADOptionalFeature 'Recycle Bin Feature' | Select Name, EnabledScopes      # EnabledScopes not empty

# Test user, replicate, delete
New-ADUser -Name "RB-TestUser" -SamAccountName RB-TestUser -Path "OU=FRANKFURT,DC=JDLocal,DC=Test" -AccountPassword (Read-Host -AsSecureString) -Enabled $true
Invoke-Command -ComputerName DC1 { repadmin /syncall /AdeP | Out-Null }
Remove-ADUser RB-TestUser -Confirm:$false
```

Restore: ADAC > JDLocal (local) > Deleted Objects > right-click > Restore (or Restore To...)

```powershell
Get-ADObject -Filter 'Name -like "RB-TestUser*"' -IncludeDeletedObjects | Restore-ADObject
Get-ADUser RB-TestUser -Properties MemberOf | Select Name, Enabled, DistinguishedName, MemberOf
```

## 7 LAPS

Unique, rotated local Administrator password per computer, stored encrypted in AD. Prevents lateral movement with one shared local admin password. Built into Windows Server 2025 and Windows 11. LAPS device: test client in END_USER.

Preparation:

- Shut down both DCs and snapshot them together (restore together if needed)
- Replication healthy (repadmin 0 fails, DFSR state 4), all FSMO roles on DC1
- No logon restriction GPOs on END_USER

```powershell
# 1. Schema update (Schema Admins needed, the forest Administrator)
Invoke-Command -ComputerName DC1 -Credential JDLOCAL\Administrator { Update-LapsADSchema -Verbose -Confirm:$false }
Get-ADObject -SearchBase (Get-ADRootDSE).SchemaNamingContext -Filter 'Name -like "ms-LAPS*"' | Select Name

# 2. Let the devices write their own password
Set-LapsADComputerSelfPermission -Identity "OU=END_USER,OU=CLIENTS,OU=COMPUTERS,OU=FRANKFURT,DC=JDLocal,DC=Test"

# 3. Enable the local Administrator (disabled by default on W11). Needs a password that meets the domain policy (14 chars, complexity)
Invoke-Command -ComputerName <testclient> {
    Set-LocalUser -Name Administrator -Password (ConvertTo-SecureString "TempLocalAdmin!2026x" -AsPlainText -Force)
    Enable-LocalUser -Name Administrator
}
```

- "Password does not meet policy requirements" when enabling = the domain password policy also applies to local accounts on domain members
- Alternative that keeps it enabled: GPO > Security Options > Accounts: Administrator account status > Enabled
- If the schema update fails: check DC DNS settings (partner first, then itself), `repadmin /syncall`, wait 15 minutes

4. GPO-LAPS linked to END_USER: Computer Configuration > Policies > Administrative Templates > System > LAPS

| Setting | Value |
|---|---|
| Configure password backup directory | Enabled > Active Directory |
| Enable password encryption | Enabled |

- LAPS.admx must be in the Central Store (copy from C:\Windows\PolicyDefinitions on the management client if missing, .adml into en-US)
- Not the Legacy Microsoft LAPS folder

```powershell
# 5. Apply and test
Invoke-Command -ComputerName <testclient> { gpupdate /force; Invoke-LapsPolicyProcessing }
Get-WinEvent -ComputerName <testclient> -LogName "Microsoft-Windows-LAPS/Operational" -MaxEvents 10 | Format-Table TimeCreated, Id, Message -Wrap
Get-LapsADPassword -Identity <testclient> -AsPlainText      # Source EncryptedPassword, AuthorizedDecryptor Domain Admins
```

- Log on to the test client as `.\Administrator` with that password
- Force a new password: `Reset-LapsPassword` on the client, or `Set-LapsADPasswordExpirationTime -Identity <testclient>`
- In production: give e.g. T2-ADMINS read rights with `Set-LapsADReadPasswordPermission`
- Event Viewer path: Applications and Services Logs > Microsoft > Windows > LAPS > Operational

## 8 Purple Knight

AD security assessment tool from Semperis (Community Edition). Download the zip on the management client (unblock before extracting), run PurpleKnight.exe, choose Active Directory > JDLocal.Test > all indicators. Save the report (can be asked at the oral exam).

Result: score 84 (C), 18 failed indicators, 2 failed to run.

Caused by the lab itself:

- Non-privileged principal can set SPN / UPN, BadSuccessor dMSA escalation (High): the Delegate Control from 3.3.5 gives T1/T2-ADMINS GenericAll on the Users and Groups OUs. Allows targeted Kerberoasting or creating a dMSA to escalate. Lesson: every delegation can create an escalation path, delegate as narrowly as possible
- Privileged group membership changes: T0-AllowAdmins removed Enterprise Admins and JD-Server-Admin from the domain Administrators group (JD-Server-Admin now has a leftover adminCount=1)
- Schema Admins not empty (High): Administrator. Keep it empty, only add someone temporarily for a schema change
- Computer with exposed LAPS password (Low): Account Operators (default) and JD-User (joined the client to the domain) have rights on the computer object

Quick fixes:

| Finding | Fix |
|---|---|
| Password not required (JD-Server-Local, JD-Server-Admin) | `Set-ADUser <user> -PasswordNotRequired $false` |
| Schema Admins not empty | `Remove-ADGroupMember "Schema Admins" -Members Administrator` |
| MachineAccountQuota = 10 | `Set-ADDomain JDLocal.Test -Replace @{'ms-DS-MachineAccountQuota'=0}` |
| DC supports RC4 | GPO on Domain Controllers > Security Options > Network security: Configure encryption types allowed for Kerberos > AES128 + AES256 only |
| Privileged accounts can be delegated | Account is sensitive and cannot be delegated, or Protected Users (test first) |

- Defaults that also show up: Pre-Windows 2000 Compatible Access contains Authenticated Users, Authenticated Users can add DNS records, no gMSA in use
- Scanned as JD-User: the FGPP indicator failed (can't read the Password Settings Container) and LDAP channel binding failed (no LDAPS on port 636). Run as JD-Admin for a complete report

## 9 BitLocker

F: (firewall log disk) on the management client. A data disk doesn't need a TPM, a password protector is enough.

GUI: Explorer > right-click F: > Turn on BitLocker > Use a password > Save to a file (not on F: itself) > Encrypt used disk space only > New encryption mode > Start

```powershell
$pw = Read-Host "BitLocker password for F:" -AsSecureString
Enable-BitLocker -MountPoint "F:" -EncryptionMethod XtsAes256 -UsedSpaceOnly -PasswordProtector -Password $pw
Add-BitLockerKeyProtector -MountPoint "F:" -RecoveryPasswordProtector
(Get-BitLockerVolume F:).KeyProtector | Where-Object KeyProtectorType -eq RecoveryPassword |
    Select KeyProtectorId, RecoveryPassword | Format-List | Out-File "$env:USERPROFILE\Documents\BitLocker-F-RecoveryKey.txt"

# Check: FullyEncrypted, 100%, ProtectionStatus On
Get-BitLockerVolume F: | Select MountPoint, VolumeStatus, EncryptionPercentage, ProtectionStatus
manage-bde -status F:
```

- Keep the recovery key outside the VM (host PC)
- Optional backup to AD: `Backup-BitLockerKeyProtector -MountPoint F: -KeyProtectorId <id>` (needs a GPO allowing AD DS backup)
- After a restart F: is locked: `Unlock-BitLocker -MountPoint F: -Password (Read-Host -AsSecureString)` or `-RecoveryPassword "<48 digits>"`
- While F: is locked the firewall can't write its log. Auto-unlock fixes that but needs an encrypted system drive: `Enable-BitLockerAutoUnlock -MountPoint "F:"`

## Troubleshooting

### Time (error 1398 / clock not synchronised)

- Cause: DC1 (PDC, domain time source) used the Local CMOS Clock and fell behind after every suspend
- Fix: DC1 syncs with pfSense NTP

```powershell
Invoke-Command -ComputerName DC1, DC2 { "$env:COMPUTERNAME : $(w32tm /query /source)  UTC: $([DateTime]::UtcNow)" }
Invoke-Command -ComputerName DC1 { w32tm /config /manualpeerlist:"192.168.153.1" /syncfromflags:manual /reliable:yes /update; Restart-Service w32time; w32tm /resync /force }
Invoke-Command -ComputerName DC1, DC2 { w32tm /resync /force; klist -li 0x3e7 purge }
Invoke-Command -ComputerName DC1 { repadmin /syncall /AdeP; repadmin /replsummary }
```

Second occurrence (day after): repadmin was fine but its start time showed yesterday, the DCs were ~20 hours behind. DC1's last successful sync was yesterday, it couldn't reach pfSense for time (check pfSense Status > NTP). Fix: add an internet pool as extra peer:

```powershell
Invoke-Command -ComputerName DC1 {
    w32tm /config /manualpeerlist:"be.pool.ntp.org,0x8 192.168.153.1,0x8" /syncfromflags:manual /reliable:yes /update
    Restart-Service w32time
    w32tm /resync /force
    w32tm /query /status      # Leap Indicator 0, recent Last Successful Sync Time
}
```

- When DC1's clock jumps during an Invoke-Command, the session ends with 1398 / 0x80090324 (time difference). That's the fix working. Then `klist purge` and `klist -li 0x3e7 purge` on the management client
- DC2 "no time data available" right after: DC1 doesn't offer time until it's synchronized again. On DC2: `Restart-Service w32time; w32tm /resync /rediscover`
- Compare offsets: `w32tm /stripchart /computer:DC1 /samples:2 /dataonly`
- Why resync sometimes refuses: DCs don't correct more than 48 hours automatically (MaxPos/NegPhaseCorrection), protection against a wrong or rogue time source. Beyond that, set it manually with Set-Date first

On a client:

```
w32tm /config /syncfromflags:domhier /update
net stop w32time && net start w32time
w32tm /resync /rediscover
klist -li 0x3e7 purge
gpupdate /force
```

### SYSVOL not replicating (DFSR)

- A GPO = AD object (AD replication) + files in SYSVOL (DFSR). AD worked, DFSR didn't
- Cause: on 21/11 both DCs reset their SYSVOL state after an unclean shutdown/suspend (4614/4612) and waited for each other. Reconnects failed with 1825 (Kerberos, time)
- Symptom: settings in the editor but not applied. The editor had saved to DC2, which didn't replicate out

Diagnose:

```powershell
Get-GPOReport -Name "<GPO>" -ReportType Xml -Server DC1 | Select-String "SeDeny" -Quiet     # run per DC
Get-WinEvent -ComputerName DC1 -LogName "DFS Replication" -MaxEvents 8 | Format-Table TimeCreated, Id, Message -Wrap
netdom query fsmo

# Compare GPO versions per DC
Get-GPO -All | ForEach-Object {
    $id = "{$($_.Id)}"
    $v = foreach ($dc in 'DC1','DC2') {
        $ini = "\\$dc\SYSVOL\JDLocal.Test\Policies\$id\GPT.INI"
        if (Test-Path $ini) { ((Get-Content $ini | Select-String '^Version=') -replace 'Version=','') } else { 'missing' }
    }
    [pscustomobject]@{ GPO = $_.DisplayName; AD = $_.Computer.DSVersion + 65536 * $_.User.DSVersion; DC1 = $v[0]; DC2 = $v[1] }
} | Format-Table -AutoSize
```

| Event | Meaning |
|---|---|
| 4602 | Primary (authoritative) member initialized |
| 4604 | Initial sync completed |
| 4612 / 4614 | Waiting for initial replication |
| 4114 | Replicated folder disabled |
| 4412 | Conflict, losing file to ConflictAndDeleted |
| 5002 / 5014 | Partner communication error (1825 = Kerberos) |
| 5004 | Partner connection OK |

Fix: authoritative restore with DC1 as source (DC1 matched the AD version of every GPO):

```powershell
$base = "CN=SYSVOL Subscription,CN=Domain System Volume,CN=DFSR-LocalSettings,CN={0},OU=Domain Controllers,DC=JDLocal,DC=Test"
Invoke-Command -ComputerName DC1, DC2 { Stop-Service DFSR }
Set-ADObject ($base -f 'DC1') -Replace @{'msDFSR-Enabled'=$false; 'msDFSR-Options'=1} -Server DC1
Set-ADObject ($base -f 'DC2') -Replace @{'msDFSR-Enabled'=$false} -Server DC1
Invoke-Command -ComputerName DC1 { repadmin /syncall /AdeP; Start-Service DFSR }                 # 4114 on DC1
Set-ADObject ($base -f 'DC1') -Replace @{'msDFSR-Enabled'=$true} -Server DC1
Invoke-Command -ComputerName DC1 { repadmin /syncall /AdeP; Restart-Service DFSR }               # 4602 on DC1
Invoke-Command -ComputerName DC2 { Start-Service DFSR }                                         # 4114 on DC2
Set-ADObject ($base -f 'DC2') -Replace @{'msDFSR-Enabled'=$true} -Server DC1
Invoke-Command -ComputerName DC1 { repadmin /syncall /AdeP }
Invoke-Command -ComputerName DC2 { Restart-Service DFSR }                                       # 4614, then 4604 on DC2
```

Settings that only existed on DC2, copied to DC1:

```powershell
$names = "GPO-DenyEnterpriseAdmins","T0-RestrictAccess","T1-RestrictAccess","T2-RestrictAccess","T0-AllowAdmins","T1-AllowAdmins","T2-AllowAdmins"
foreach ($n in $names) {
    $id = "{$((Get-GPO -Name $n -Server DC1).Id)}"
    robocopy "\\DC2\SYSVOL\JDLocal.Test\Policies\$id" "\\DC1\SYSVOL\JDLocal.Test\Policies\$id" /E /XO /R:1 /W:1 /NFL /NDL /NJH /NJS | Out-Null
    "$n : exit code $LASTEXITCODE"      # 0-3 OK, 8+ error
}
```

- GPMC > right-click the domain > Change Domain Controller > The domain controller with the Operations Master token for the PDC emulator. Editor root node should show [DC1.JDLocal.Test]

DFS tools on the management client (dfsrdiag isn't on Core):

```powershell
Add-WindowsCapability -Online -Name Rsat.FileServices.Tools~~~~0.0.1.0
Update-DfsrConfigurationFromAD -ComputerName DC1, DC2      # = dfsrdiag pollad
Get-DfsrBacklog -GroupName "Domain System Volume" -FolderName "SYSVOL Share" -SourceComputerName DC1 -DestinationComputerName DC2 -Verbose
Get-DfsrState -ComputerName DC2 | Select FileName, UpdateState, Inbound
```

- Close GPO editors if backlog items stay on Waiting
- `gpresult /r` > "Group Policy was applied from" shows which DC a machine used
