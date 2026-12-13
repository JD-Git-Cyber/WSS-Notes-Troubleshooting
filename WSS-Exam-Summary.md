# WSS - Exam summary per lab

One section per lab: what it's about, the key concepts to explain, the commands and GPMC paths you'll most likely need. Details are in the full lab notes.

Common paths:

- Domain DN: `DC=JDLocal,DC=Test`
- Frankfurt: `OU=FRANKFURT,DC=JDLocal,DC=Test`
- GPO security settings: Computer Config > Policies > Windows Settings > Security Settings
- Admin Templates: Computer/User Config > Policies > Administrative Templates

---

## Lab 1 - Exploring Windows Server

**What:** lab environment, templates, sysprep, disks, Sysinternals.

**Key concepts:**
- pfSense = router/firewall between LAB LAN (192.168.153.0/24, no DHCP) and WAN (VMnet8 NAT), LAN IP 192.168.153.1
- **Sysprep** (OOBE + Generalize + Shutdown): new machine ID, needed for clones in a domain. Never boot the template again, only full clones. Run it INSIDE the VM
- **MBR** max 4 primary partitions (more = extended + logical), **GPT** no such limit
- Procmon = file, registry, process and network activity (boot logging, filter on RegSetValue to find a culprit)
- Process Explorer = process tree, DLLs, handles, VirusTotal, signature check, access token
- msconfig boot log: `C:\Windows\ntbtlog.txt`

**Commands:**
```
diskpart > list disk > select disk 2 > clean > create partition primary size=5120 > format fs=ntfs quick > assign letter=X
winget install --id Microsoft.Sysinternals.Suite
```

---

## Lab 2 - PowerShell

**What:** configuring a Core server, basic cmdlets, pipeline, local users, modules, loops.

**Key concepts:**
- Pipeline: objects, not text. Where = rows, Select = columns, Sort before Select -First
- Discover: `Get-Command *localuser*`, `Get-Help <cmdlet> -Examples`, `| Get-Member`
- Modules: Find-Module > Install-Module > Import-Module

**Commands:**
```powershell
Rename-Computer -NewName WSS-Core
New-NetIPAddress -IPAddress 192.168.153.201 -PrefixLength 24 -InterfaceAlias Ethernet0 -DefaultGateway 192.168.153.1
Get-Service | Where Status -eq "Running" | Select -First 3
Get-ChildItem -Path C:\Windows -Filter notepad.exe -Recurse
Get-Process -Name notepad | Stop-Process
New-LocalUser -Name TestUser1 -Password (Read-Host -AsSecureString)
Get-Service | Where Status -eq Stopped | ConvertTo-Html | Out-File C:\Temp\stopped.html
Get-Content .\namelist.txt | ForEach-Object { New-Item -Name $_ }
```

---

## Lab 3 - Workgroup and domain

**What:** local users vs domain users, Local Security Policy, first DC, domain join.

**Key concepts:**
- Local accounts live in the **SAM** (`C:\Windows\System32\config\SAM`), only on that machine. A server's local account can't log on to the client
- Workgroup = every machine has its **own** Local Security Policy (lockout on the client doesn't affect the server)
- New profile = copy of `C:\Users\Default`
- After domain join: **Domain Admins** → local Administrators, **Domain Users** → local Users
- `.\user` = local account. NETLOGON readable by every authenticated domain user
- UNC `\\host\C$` over **SMB, TCP 445**, needs the File and Printer Sharing (SMB-In) rule

**Commands:**
```powershell
Add-LocalGroupMember -Group Administrators -Member JD-Server-Admin
Get-LocalGroupMember Administrators
whoami
```
GUI: `lusrmgr.msc`, `secpol.msc` (Password / Account Lockout Policy), `sysdm.cpl` (join)

---

## Lab 4 - Forest and management

**What:** DC1 on Server Core, new forest JDLocal.Test, DNS forwarder, management tools.

**Key concepts:**
- Install order: IP + DNS → AD DS feature → rename → new forest (DNS included)
- DNS forwarder 192.168.153.1 (pfSense) = internet name resolution for the domain
- Management: MMC snap-ins, Enter-PSSession, WAC (port 10420), RDP
- Shutdown order: members → DCs → pfSense (start in reverse)

**Commands:**
```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Set-DnsClientServerAddress -InterfaceAlias Ethernet0 -ServerAddresses 192.168.153.201
Install-ADDSForest -DomainName JDLocal.Test -DomainNetbiosName JDLOCAL -InstallDns -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM")
Get-ADUser -Filter * | Select Name, SID, SamAccountName
New-ADUser -Name "Jestro Roothans" -SamAccountName JRoothans -UserPrincipalName jroothans@jdlocal.test -AccountPassword $pw -Enabled $true
Invoke-Command -ComputerName WS2025GUI-1 -ScriptBlock { Get-Service *Admin* }
```

---

## Lab 5 - Deep dive AD

**What:** bulk OUs/users from CSV, Kerberos and DNS in Wireshark, klist, ADSIEdit/LDIF, DNS records.

**Key concepts:**
- **Kerberos:** AS-REQ (10) / AS-REP (11). First AS-REQ gets **PREAUTH_REQUIRED** = good: protects against AS-REP roasting. TGT encrypted with the **krbtgt** key
- Tickets cached for SSO, 10 h default. Clock tolerance **5 minutes**
- DNS resolution: client → DC → forwarder (pfSense) → internet, DC caches the answer
- Records: A, AAAA, CNAME, PTR (reverse), SRV (`_ldap._tcp.dc._msdcs.JDLocal.Test` = all DCs)
- Reverse zone: `153.168.192.in-addr.arpa`, AD-integrated, secure dynamic updates

**Commands:**
```powershell
Import-Csv .\users.csv -Delimiter ";" | ForEach-Object { New-ADUser -Name ... -Path $_.OU -AccountPassword $pw -Enabled $true }
New-ADOrganizationalUnit -Name Students -Path (Get-ADDomain).DistinguishedName
klist / klist tgt / klist purge / klist -li 0x3e7 / klist query_bind
Get-ADRootDSE | Select defaultNamingContext, schemaNamingContext
ldifde -f C:\Temp\export.ldf
Add-DnsServerResourceRecordA -ComputerName DC1 -ZoneName JDLocal.Test -Name gateway -IPv4Address 192.168.153.1
Add-DnsServerResourceRecordPtr -ComputerName DC1 -ZoneName 153.168.192.in-addr.arpa -Name 1 -PtrDomainName gateway.JDLocal.Test
nslookup > set type=SRV > _kerberos._tcp.JDLocal.Test
```
Wireshark: `kerberos.msg_type == 10`, `dns.qry.name == "www.bing.com"`

---

## Lab 6 - Sharing is caring

**What:** file server, AGDLP, shares + NTFS, SMB in Wireshark, DC2, replication, FSMO.

**Key concepts:**
- **AGDLP:** Accounts → Global group (who) → Domain Local group (what, on which resource) → Permission
- Share permissions Everyone Full Control, **NTFS does the filtering**. Most restrictive of share + NTFS wins
- Disable inheritance → keep inherited → add DLs → remove Users
- Effective Access tab: what a user really can do
- SMB2: tree connect (cmd 3) / create (cmd 5) show the access mask. Access denied = `0xc0000022`
- 2 DCs point to **each other first** for DNS (prevents DNS island)
- **FSMO:** forest: Schema Master, Domain Naming Master. Domain: PDC Emulator, RID Master, Infrastructure Master. All on DC1

**Commands:**
```powershell
New-ADGroup -Name GG_Frankfurt_Legal -GroupScope Global -Path "OU=GROUPS,OU=FRANKFURT,DC=JDLocal,DC=Test"
Add-ADGroupMember -Identity GG_Frankfurt_Legal -Members simona.morasca
New-SmbShare -Name DepartmentData -Path "E:\Department Files" -FullAccess Everyone
net use Z: \\ws2025gui-1\DepartmentData /persistent:yes
Install-ADDSDomainController -DomainName JDLocal.Test -InstallDns -Credential (Get-Credential JDLOCAL\Administrator) -SafeModeAdministratorPassword (Read-Host -AsSecureString)
repadmin /replsummary
netdom query fsmo
Move-ADDirectoryServerOperationMasterRole -Identity DC1 -OperationMasterRole PDCEmulator
```

---

## Lab 7 - Group Policies

**What:** DHCP + failover, firewall logging, many GPOs, Central Store, software install.

**Key concepts:**
- **DHCP:** authorize in AD, DORA (Discover, Offer, Request, ACK). Failover hot standby: DC1 Active, DC2 Standby
- **GPO order LSDOU** (Local, Site, Domain, OU), last applied wins. **Block Inheritance** on the OU, **Enforced** on the link, Enforced wins
- Computer Config at startup, User Config at logon. Link to the OU with the right **object type**
- GPOs can't link to the CN=Computers container
- **Password/lockout policy** only works in a GPO on the **domain** (Default Domain Policy)
- **Central Store** = `\\JDLocal.Test\SYSVOL\JDLocal.Test\Policies\PolicyDefinitions`, .admx in root, .adml in en-US
- Software install runs as SYSTEM = computer account needs share access (DL with Domain Computers)
- gpLink in ADSIEdit: `;0` enabled, `;1` disabled, `;2` enforced

**GPO paths:**
| GPO | Path |
|---|---|
| Hide Keyboard | User > Admin Templates > Control Panel > Hide specified Control Panel items |
| Wallpaper | User > Admin Templates > Desktop > Desktop > Desktop Wallpaper |
| Lockout/password | Computer > Security Settings > Account Policies |
| Firewall | Computer > Security Settings > Windows Defender Firewall with Advanced Security |
| WinRM | Security Settings > System Services + firewall rule + Admin Templates > Windows Components > WinRM > WinRM Service |
| Chrome install | Computer > Software Settings > Software installation (UNC path, Assigned) |
| Startup script | Computer > Windows Settings > Scripts > Startup |
| Shutdown Event Tracker | Computer > Admin Templates > System > Display Shutdown Event Tracker |
| Drive map L: | User > Preferences > Windows Settings > Drive Maps |

**Commands:**
```powershell
Add-DhcpServerInDC -DnsName DC1.JDLocal.Test -IPAddress 192.168.153.201
Add-DhcpServerv4Scope -Name WSS-DHCPRange -StartRange 192.168.153.150 -EndRange 192.168.153.169 -SubnetMask 255.255.255.0
Set-NetFirewallProfile -Profile Domain,Private,Public -LogBlocked True -LogFileName F:\FirewallLogs\pfirewall.log
Get-NetFirewallRule -DisplayName "File*ICMPv4-In)" | Where Profile -eq Domain | Enable-NetFirewallRule
Test-WSMan -ComputerName <testclient>
gpupdate /force ; gpresult /r ; gpresult /h report.html
Get-ADDefaultDomainPasswordPolicy ; Search-ADAccount -LockedOut ; Unlock-ADAccount -Identity <user>
```

---

## Lab 8 - Event Viewer and Auditing

**What:** remote event logs, important event IDs, advanced audit policies, file auditing.

**Key concepts:**
- Remote event logs need the **Remote Event Log Management** firewall rules (GPO)
- **Account Logon** (on the DC, credential check) vs **Logon/Logoff** (on the machine where you log on)
- Enable "**Force audit policy subcategory settings**" so the advanced policies win over the basic ones
- File auditing needs **both**: SACL on the folder (Auditing tab) + Audit File System policy. Events on the **file server**
- 1864 = DC hasn't replicated for 24 h+. Danger: tombstone lifetime **180 days** (lingering objects)

**Event IDs:**
| ID | Meaning |
|---|---|
| 4624 / 4625 | Logon success / failure (on the machine) |
| 4768 | Kerberos TGT requested (DC) |
| 4771 | Pre-auth failed, 0x18 = wrong password (DC) |
| 4663 | Object (file) access |
| 1074 | Shutdown/restart with reason (System) |
| 6005 / 6006 / 6008 / 41 | Boot / clean shutdown / unexpected shutdown / Kernel-Power |
| 1033 / 11707 | MSI installed / install successful |
| 1864 | Replication latency (Directory Service) |

**Commands:**
```powershell
Get-WinEvent -ComputerName DC1 -FilterHashtable @{LogName='Security'; Id=4771} -MaxEvents 5
Get-WinEvent -ComputerName ws2025gui-1 -FilterHashtable @{LogName='System'; Id=1074} -MaxEvents 5 | Format-List TimeCreated, Message
auditpol /get /category:"Account Logon"
auditpol /get /subcategory:"File System"
```
Audit GPO: Security Settings > **Advanced Audit Policy Configuration** > Audit Policies > Account Logon / Logon/Logoff / Object Access

---

## Lab 9 - Security

**What:** logon restrictions, tier model, FGPP, baselines, Recycle Bin, LAPS, Purple Knight, BitLocker.

**Key concepts:**
- **User Rights Assignment** (Deny log on locally / RDP / network / batch / service): Security Settings > Local Policies > User Rights Assignment. Not merged between GPOs, the winning GPO counts
- WinRM ignores user rights → block on the PSSessionConfiguration
- **Tier model:** T0 = DCs/AD, T1 = servers, T2 = clients. Higher tiers never log on to lower tiers (credential theft). RestrictAccess (deny) + AllowAdmins (Restricted Groups)
- **Restricted Groups:** "Members of this group" **overwrites**, "This group is a member of" adds. Settings are **tattooed**
- **Delegate Control:** give TX-ADMINS rights on their own OUs only. Every delegation = possible escalation path
- **FGPP:** on users/global groups (not OUs), lowest precedence wins, beats Default Domain Policy
- **Recycle Bin:** irreversible, forest-wide, needs Enterprise Admins. Restore keeps groups, SID, password
- **LAPS:** unique rotated **local Administrator** password per computer in AD → prevents lateral movement
- **BitLocker** data disk: password protector, no TPM needed, keep recovery key outside the VM

**Commands:**
```powershell
New-ADFineGrainedPasswordPolicy -Name T1-Admins-PSO -Precedence 1 -MinPasswordLength 18 -LockoutThreshold 3 -LockoutDuration 0 -ComplexityEnabled $true
Add-ADFineGrainedPasswordPolicySubject T1-Admins-PSO -Subjects T1-ADMINS
Get-ADUserResultantPasswordPolicy T1_JD
Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target JDLocal.Test
Get-ADObject -Filter 'Name -like "RB-TestUser*"' -IncludeDeletedObjects | Restore-ADObject
Update-LapsADSchema ; Set-LapsADComputerSelfPermission -Identity "<OU DN>"
Get-LapsADPassword -Identity <testclient> -AsPlainText
Set-OSConfigDesiredConfiguration -Scenario SecurityBaseline/WindowsServer/2025/MemberServer -Default
Enable-BitLocker -MountPoint F: -EncryptionMethod XtsAes256 -UsedSpaceOnly -PasswordProtector -Password $pw
Get-BitLockerVolume F: | Select VolumeStatus, EncryptionPercentage, ProtectionStatus
```
Paths: FGPP = ADAC > System > Password Settings Container. LAPS GPO = Computer > Admin Templates > System > LAPS. LAPS log = Applications and Services Logs > Microsoft > Windows > LAPS > Operational.

---

## Startup check (first 5 minutes of the exam)

```powershell
Invoke-Command DC1,DC2 { w32tm /resync /force; w32tm /query /status | Select-String Source }
repadmin /replsummary
klist purge ; klist -li 0x3e7 purge
```
