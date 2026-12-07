# Lab 7 - Group Policies

> IMPORTANT: the management VM is used to remotely configure the servers. If you don't have to connect to a server directly, don't. Use PowerShell remoting or management tools (MMC, Server Manager, GPMC, DHCP console) from the management VM.

## Setting up the test client

```
IP:   192.168.153.103
SNM:  255.255.255.0
DG:   192.168.153.1
DNS:  192.168.153.201, 192.168.153.203
```

- Make sure you don't use duplicate IPs (ipconfig /all mentions it when an IP is duplicated)
- DC1 (.201) and DC2 (.203) both resolve by name, so DNS is doing its job
- Join the domain: `sysdm.cpl` or Settings > System > About > Domain or Workgroup > jdlocal.test

## DHCP

### Install (on both DCs, remotely from the management VM)

```powershell
Enter-PSSession -ComputerName DC1    # repeat everything for DC2
Install-WindowsFeature DHCP -IncludeManagementTools
```

### Post-install and authorization (both DCs)

A DHCP server in a domain only hands out addresses once it's authorized in AD.

```powershell
netsh dhcp add securitygroups
Add-DhcpServerInDC -DnsName DC1.JDLocal.Test -IPAddress 192.168.153.201   # DC2 = .203
Restart-Service DHCPServer

# Optional: removes the "complete DHCP configuration" warning in Server Manager (cosmetic)
Set-ItemProperty "HKLM:\SOFTWARE\Microsoft\ServerManager\Roles\12" -Name ConfigurationState -Value 2

# Check
Get-DhcpServerInDC
```

### Scope, options and reservation (on DC1)

```powershell
# Scope: 20 addresses, 8 hour lease
Add-DhcpServerv4Scope -Name "WSS-DHCPRange" -StartRange 192.168.153.150 -EndRange 192.168.153.169 -SubnetMask 255.255.255.0 -LeaseDuration 08:00:00 -State Active

# In case of a bad setup
Remove-DhcpServerv4Scope -ScopeId 192.168.153.0 -Force

# Info
Get-DhcpServerv4Scope | Select ScopeId, Name, StartRange, EndRange, LeaseDuration, State

# DNS servers (by name, resolved to IP), domain name and gateway
$dns = (Resolve-DnsName DC1.JDLocal.Test -Type A).IPAddress, (Resolve-DnsName DC2.JDLocal.Test -Type A).IPAddress
Set-DhcpServerv4OptionValue -ScopeId 192.168.153.0 -DnsServer $dns -DnsDomain "JDLocal.Test" -Router 192.168.153.1
Get-DhcpServerv4OptionValue -ScopeId 192.168.153.0

# Reservation for the management VM (must be inside the range)
Add-DhcpServerv4Reservation -ScopeId 192.168.153.0 -IPAddress 192.168.153.150 -ClientId "00-0C-29-B0-80-14" -Name "Management-Client"
```

- The DHCP option itself always stores IPs, "use DNS names" means entering the name and letting it resolve (GUI: type the name, click Resolve)
- Router (option 003) is pfSense, no DNS record so the IP is used
- Names of scope, reservation and failover are only labels, what matters is scope ID, range, MAC and partner server

### Turn off DHCP on pfSense

Browser > `https://192.168.153.1` > Services > DHCP Server > LAN > uncheck Enable > Save

### Failover (DC2 as hot standby, run on DC1)

```powershell
Add-DhcpServerv4Failover -Name "DC1-2_Failover" -ScopeId 192.168.153.0 -PartnerServer DC2.JDLocal.Test -ServerRole Active -ReservePercent 5 -MaxClientLeadTime 01:00:00 -SharedSecret "<secret>"

# Check
Get-DhcpServerv4Failover -ComputerName DC1 | Select Name, Mode, ServerRole, State, PartnerServer
Get-DhcpServerv4Scope -ComputerName DC2    # scope should be copied to DC2

# After later changes to the scope (e.g. new reservation)
Invoke-DhcpServerv4FailoverReplication -ComputerName DC1
```

- `-ServerRole Active` = hot standby mode (without it = load balance)
- ReservePercent: part of the pool DC2 may hand out to new clients while DC1 is unreachable
- MaxClientLeadTime (MCLT): max time a server may extend a lease beyond what its partner knows, and the wait time before the standby takes over the whole pool in Partner Down state
- SharedSecret: authenticates the failover messages between the two servers (TCP 647), not encryption

GUI check: `dhcpmgmt.msc` (install with `Add-WindowsCapability -Online -Name Rsat.DHCP.Tools~~~~0.0.1.0`) > add both DCs > right-click IPv4 > Properties > Failover tab. DC1 = Active, DC2 = Standby, state Normal.

- Both DCs need to be authorized, otherwise DC2 shows as not authorized and failover can't take over

### Testing (done, everything worked)

- Management VM from static to DHCP: ncpa.cpl > adapter > IPv4 > obtain IP and DNS automatically (do this locally, not over a remote session)
- `ipconfig /release` only works on an adapter that uses DHCP
- Wireshark on the management VM, filter `dhcp`, then:

```
ipconfig /release
ipconfig /renew
```

- Trace shows Release, then DORA: Discover > Offer > Request > ACK
- ACK contains the reserved IP, option 51 lease time 28800 s (8 h), option 3 router, option 6 DNS, option 15 domain, option 54 DHCP server
- Save the trace as .pcapng
- Test client gets a random address from the range
- Leases: `Get-DhcpServerv4Lease -ComputerName DC1 -ScopeId 192.168.153.0` or DHCP console > Scope > Address Leases

## Firewall

### Second disk (5 GB, both W11 VMs)

Add the disk in VMware, then:

```powershell
Get-Disk | Where-Object PartitionStyle -eq 'RAW' | Initialize-Disk -PartitionStyle GPT -PassThru | New-Partition -DriveLetter F -UseMaximumSize | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Logs" -Confirm:$false
```

- Originally used L:, but L: is needed later for the Legal drive mapping. Changing the letter afterwards:

```powershell
Get-Partition -DriveLetter L | Set-Partition -NewDriveLetter F
```

### Logging on all three profiles

```powershell
New-Item -Path "F:\FirewallLogs" -ItemType Directory

# The firewall service writes the log and needs rights on the folder, otherwise the log stays empty
icacls "F:\FirewallLogs" /grant "NT SERVICE\mpssvc:(OI)(CI)M"

Set-NetFirewallProfile -Profile Domain,Private,Public -LogAllowed True -LogBlocked True -LogFileName "F:\FirewallLogs\pfirewall.log" -LogMaxSizeKilobytes 16384

# Check
Get-NetFirewallProfile | Select Name, Enabled, LogAllowed, LogBlocked, LogFileName
```

GUI: `wf.msc` > Properties > per tab (Domain/Private/Public) > Logging > Customize > set path, log dropped packets Yes, log successful connections Yes

### Network profile

```powershell
Get-NetConnectionProfile
```

- NetworkCategory should be DomainAuthenticated
- If it's Public: `Restart-Computer` (or `Restart-Service NlaSvc -Force`)

### Continuous ping

From the test client to the management VM:

```
ping -t 192.168.153.150
```

- Times out, Windows blocks incoming ICMP echo by default
- The drops are logged on the management VM (the receiving side)

### Firewall log function (script from Leho)

```powershell
function Get-WindowsFirewallLog {
param(
[parameter(Position=0,Mandatory=$false)]
[ValidateScript({Test-Path $_})]
#Change path to correct file location!!! Don't put logs on your c:\ => disk can fill up!!!
[string]$LogFilePath = "F:\FirewallLogs\pfirewall.log"
)
$headerFields = @("date","time", "action","protocol","src-ip","dst-ip","src-port","dst-port","size", "tcpflags","tcpsyn", "tcpack","tcpwin","icmptype","icmpcode", "info","path")
$firewallLogs = Get-Content $LogFilePath | ConvertFrom-Csv -Header $headerFields -Delimiter ' '
$firewallLogs | Out-GridView
}
Get-WindowsFirewallLog
```

- Run elevated, a regular user can't read the log

### Blocked pings in the log

- Yes, lines with action DROP, protocol ICMP, src-ip = test client, dst-ip = management VM, icmptype 8, icmpcode 0
- In the grid: Add criteria > action = DROP and protocol = ICMP

### icmptype

- 8 = echo request (the ping itself, this is what gets dropped)
- 0 = echo reply
- 3 = destination unreachable
- 11 = time exceeded
- icmpcode refines the type, for echo it's always 0

### Rule responsible for ICMP (on the management VM)

- Technically no rule blocks it, the default inbound action is Block and the allow rule is disabled
- Rule: File and Printer Sharing (Echo Request - ICMPv4-In), Domain profile
- Domain, Private and Public each have their own version of the rule, outbound variants also exist

```powershell
Get-NetFirewallRule -DisplayName "File*ICMPv4-In)" | Where-Object Profile -eq 'Domain'
$rule = Get-NetFirewallRule -DisplayName "File*ICMPv4-In)" | Where-Object Profile -eq 'Domain'

$rule | Enable-NetFirewallRule     # ping gets replies, log shows ALLOW
$rule | Disable-NetFirewallRule    # ping times out again
```

### Where the ICMP type is set

- GUI: rule > Properties > Protocols and Ports > protocol type ICMPv4 > ICMP settings Customize > Specific ICMP types > Echo Request
- PowerShell: `$rule | Get-NetFirewallPortFilter | Select Protocol, IcmpType` > ICMPv4, type 8

## GPOs

### General

- Computer Configuration applies at computer startup, User Configuration at user logon
- Create GPOs in GPMC (`gpmc.msc`, run as domain admin) under Domains > JDLocal.Test > Group Policy Objects, then link them
- Linking: drag the GPO onto an OU, or right-click the OU > Link an Existing GPO
- A User Configuration GPO must be linked to the OU with the user accounts, a Computer Configuration GPO to the OU with the computer accounts
- Link options (right-click the link): Link Enabled, Enforced, Delete (removes only the link)
- Filter Options in the editor (All Settings > Filter Options > keyword filter) helps to find settings
- RSAT GPMC on W11: `Add-WindowsCapability -Online -Name Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0`

```powershell
New-GPLink -Name "<GPO>" -Target "<OU DN>"
Get-GPInheritance -Target "<OU DN>"
```

### GPO description (Comment tab)

The lab asks for a short description in the comment tab. This didn't work through the GPMC properties for me, alternatives:

- In the GPO editor: right-click the root node (the GPO name at the top) > Properties > Comment tab
- PowerShell:

```powershell
$gpo = Get-GPO -Name "<GPO>"
$gpo.Description = "GPO SETTINGS: Block access to control panel - Keyboard"
```

### Hide Keyboard in Control Panel (all employees except IT)

User Config > Policies > Administrative Templates > Control Panel > Hide specified Control Panel items > Enabled > Show > Keyboard

- Link to the departments OU (OU=DEPARTMENTS,OU=FRANKFURT)
- Excluding IT, two options:
    - Block Inheritance on the IT OU (the lab's hint): right-click the IT OU in GPMC > Block Inheritance. Blocks all GPOs from above, not just this one, so domain-wide GPOs that IT also needs must be set to Enforced
    - Security filtering with Deny: GPO > Delegation tab > Advanced > add GG-Frankfurt-IT > Apply group policy = Deny. Only excludes IT from this one GPO
- Test: log on as a non-IT user on the test client, Keyboard is gone from Control Panel. IT user still sees it
- `gpresult /r` shows the applied GPOs and from which DC they were applied. For IT with the Deny method the GPO shows under filtered out, Denied (Security)

### Wallpaper for IT

User Config > Policies > Administrative Templates > Desktop > Desktop > Desktop Wallpaper > Enabled > `\\jdlocal.test\netlogon\IT_Wallpaper.jpg`, style Fill

- Use a UNC path every IT user can read, NETLOGON is readable by all domain users and replicates to both DCs
- Link to the IT OU (or use security filtering with GG-Frankfurt-IT)
- Check that the GPO arrived:

```
gpresult /r /scope user
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" /v Wallpaper
```

- Paths are not case sensitive
- Wallpaper sometimes only shows after a second logon
- The lab VMs are not activated, unactivated Windows blocks personalization so the wallpaper may not visibly change even though the GPO is applied. In production with activated Windows this isn't an issue. Proof for the report: gpresult, the registry value and Settings > Personalization > Background showing "managed by your organization"

Alternative methods

- Group Policy Preferences (registry), in the same GPO: User Config > Preferences > Windows Settings > Registry > New > Registry Item
    - Hive HKEY_CURRENT_USER, key `Control Panel\Desktop`, value `Wallpaper` (REG_SZ) = the UNC path
    - Optional second item: `WallpaperStyle` (REG_SZ) = 10 (Fill)
    - Writes the normal user wallpaper setting instead of the policy one. Usually also shows on unactivated VMs, but the user can change it afterwards (it's a preference, not a lock)
- Security filtering instead of linking to the IT OU: link the GPO higher up, Scope tab > remove Authenticated Users > add GG-Frankfurt-IT. Keep Authenticated Users (or Domain Computers) with Read on the Delegation tab, otherwise the GPO isn't processed at all
- Item-level targeting (only with the Preferences method): Common tab > Item-level targeting > Security Group GG-Frankfurt-IT

If the wallpaper doesn't show

- Log off and on twice, at the first logon user policies apply in the background after the desktop has loaded
- Clear the cached wallpaper and log off/on: `del "%APPDATA%\Microsoft\Windows\Themes\TranscodedWallpaper"`
- Computer GPO for the clients: Computer Config > Policies > Administrative Templates > System > Logon > Always wait for the network at computer startup and logon > Enabled, so the share is reachable when the wallpaper loads
- Background stays black: the image couldn't be loaded, check the exact path and use .jpg or .bmp
- Doesn't work on Windows Home editions

### Account lockout and password policy

Must be set in a GPO linked to the domain (Default Domain Policy), in an OU GPO these settings only affect local accounts.

Forest > Domains > JDLocal.Test > right-click Default Domain Policy > Edit > Computer Config > Policies > Windows Settings > Security Settings > Account Policies

|Setting|Value|
|---|---|
|Account lockout threshold|10 invalid attempts|
|Account lockout duration|15 minutes|
|Reset account lockout counter after|15 minutes|
|Minimum password length|14 characters|
|Password must meet complexity requirements|Enabled|

```powershell
# Apply on the DCs and check
Invoke-Command -ComputerName DC1, DC2 -ScriptBlock { gpupdate /force }
Get-ADDefaultDomainPasswordPolicy

# Locked accounts
Search-ADAccount -LockedOut | Select Name, SamAccountName
Get-ADUser <user> -Properties LockedOut, BadLogonCount | Select Name, LockedOut, BadLogonCount

# Unlock
Unlock-ADAccount -Identity <user>
```

- Unlock in the GUI: ADUC > user > Properties > Account > check Unlock account
- Without unlocking, the account unlocks itself after 15 minutes
- From the 6th failed attempt Windows adds a delay (protection against DoS on the account)
- Lockout is dangerous, a wrong setting can lock out all accounts
- Existing passwords stay valid, the new rules apply when a password is set or changed
- IT users: account policies are enforced by the DCs so they apply to all domain accounts anyway, but set the Default Domain Policy link to Enforced so it also passes the Block Inheritance on the IT OU
- Different rules for a specific group = Fine-Grained Password Policy, not an OU GPO

### Firewall on all W11 clients

Prep: GPOs can't be linked to the default CN=Computers container. Clients moved to `OU=CLIENTS,OU=COMPUTERS,OU=FRANKFURT,DC=JDLocal,DC=Test`, restart the clients after moving.

Computer Config > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > right-click > Properties, on each tab (Domain/Private/Public):

|Setting|Value|
|---|---|
|Firewall state|On (recommended)|
|Inbound connections|Block (default)|
|Outbound connections|Allow (default)|

Then on each tab: Settings > Customize > Rule merging:

- Apply local firewall rules: Yes
- Apply local connection security rules: Yes
- (= local rules are merged with the GPO rules)

### WinRM on all W11 clients

New GPO linked to OU=CLIENTS, all under Computer Config > Policies:

1. Service: Windows Settings > Security Settings > System Services > Windows Remote Management (WS-Management) > Define > Automatic
    - Only starts at the next reboot. To start it right away: Preferences > Control Panel Settings > Services > WinRM, action Start service
2. Firewall (Domain and Private only): Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > Inbound Rules > New Rule > Predefined: Windows Remote Management > only check the Domain, Private rule > Allow
    - Opens TCP 5985 (WinRM over HTTP)
    - Create the rule in the GPO editor, not in the local wf.msc
3. Administrative Templates > Windows Components > Windows Remote Management (WinRM) > WinRM Service > Allow remote server management through WinRM > Enabled, IPv4 filter *, IPv6 filter *

Testing from the management VM:

```powershell
# Before the GPO: error, WinRM is off by default on W11
Test-WSMan -ComputerName <testclient>

# Restart the test client, then: returns wsmid, ProtocolVersion, ProductVendor
Test-WSMan -ComputerName <testclient>
Enter-PSSession -ComputerName <testclient> -Credential JDLOCAL\JD-Admin
hostname
whoami
```

Checking on the client (elevated, as admin):

```powershell
gpresult /scope computer /r            # /v = verbose, /h file.html = report
Get-Service WinRM                      # Running, Automatic
```

- Firewall cmdlets read the local store by default, use -PolicyStore
    - ActiveStore = effective config (local + GPO)
    - RSOP = only what came from GPO

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore | Select Name, Enabled, DefaultInboundAction, DefaultOutboundAction, AllowLocalFirewallRules
Get-NetFirewallRule -PolicyStore ActiveStore -DisplayGroup "Windows Remote Management" | Select DisplayName, Profile, Enabled, PolicyStoreSourceType
Get-NetFirewallRule -PolicyStore RSOP | Select DisplayName, Profile, Enabled, Action
```

- A GPO rule shows PolicyStoreSourceType GroupPolicy, Profile Domain, Private, Enabled True

### Central Store

A PolicyDefinitions folder in SYSVOL. Once it exists every GPO editor in the domain loads the ADMX templates from there instead of the local C:\Windows\PolicyDefinitions. It replicates to both DCs.

```powershell
New-Item -ItemType Directory -Path "\\JDLocal.Test\SYSVOL\JDLocal.Test\Policies\PolicyDefinitions"
```

- Locally on the DC this is C:\Windows\SYSVOL\sysvol\JDLocal.Test\Policies
- Right after creating it, Administrative Templates shows "retrieved from the central store" and is empty
- Writing to it requires a domain admin, a local admin of a server or client has no rights in SYSVOL

### Chrome install

MSI: Chrome Enterprise bundle (Download Chrome browser for business, Windows 64-bit). Contains `Installers\GoogleChromeStandaloneEnterprise64.msi` and the policy templates in `Configuration\admx`.

Share on ws2025gui-1, AGDLP again. The install runs at startup as SYSTEM, which accesses the network as the computer account, so computers need access, not users.

```powershell
# DL with Domain Computers
New-ADGroup -Name DL_Software_R -GroupScope DomainLocal -GroupCategory Security -Path "OU=GROUPS,OU=FRANKFURT,DC=JDLocal,DC=Test"
Add-ADGroupMember DL_Software_R -Members "Domain Computers"

# On ws2025gui-1
New-Item E:\Software -ItemType Directory
icacls E:\Software /inheritance:d
icacls E:\Software /remove:g "BUILTIN\Users"
icacls E:\Software /grant "JDLOCAL\DL_Software_R:(OI)(CI)RX"
New-SmbShare -Name "Software$" -Path E:\Software -FullAccess Everyone
```

- Share permissions Everyone Full Control (best practice), NTFS does the real filtering: Read & Execute for the DL
- $ at the end hides the share from browsing
- Don't put the MSI in NETLOGON, SYSVOL replicates to every DC and isn't meant for large files

GPO linked to OU=CLIENTS: Computer Config > Policies > Software Settings > Software installation > right-click > New > Package

- Enter the UNC path `\\ws2025gui-1\Software$\GoogleChromeStandaloneEnterprise64.msi`, don't browse to E:\ or the clients get a local path they can't reach
- Deployment method: Assigned
- Restart the client, sometimes twice. If it doesn't install: Event Viewer > Application, source Application Management Group Policy

### Chrome templates and password manager

```powershell
$cs = "\\JDLocal.Test\SYSVOL\JDLocal.Test\Policies\PolicyDefinitions"
Copy-Item .\Configuration\admx\chrome.admx, .\Configuration\admx\google.admx $cs
New-Item "$cs\en-US" -ItemType Directory -Force
Copy-Item .\Configuration\admx\en-US\chrome.adml, .\Configuration\admx\en-US\google.adml "$cs\en-US"
```

- .admx goes in the root, the matching .adml in the language folder (en-US). Both chrome and google are needed (google.admx creates the parent category)
- Create the en-US folder first, otherwise Copy-Item creates a file called en-US instead of a folder

GPO: Computer Config > Policies > Administrative Templates > Google > Google Chrome > Password manager > Enable saving passwords to the password manager > Disabled

- Check in Chrome on the client: `chrome://policy` > PasswordManagerEnabled = false
- Google documentation: "Set Chrome Browser policies on managed PCs" (Chrome Enterprise help center)

### NumLock through a startup script

Script `NumLockOn.ps1`:

```powershell
Set-ItemProperty -Path "Registry::HKEY_USERS\.DEFAULT\Control Panel\Keyboard" -Name "InitialKeyboardIndicators" -Value "2"
```

- HKEY_USERS.DEFAULT is the profile used by the logon screen, which the startup script (running as SYSTEM) can reach
- In case 2 doesn't work (Fast Startup on W11), use 2147483650 instead

GPO linked to OU=CLIENTS: Computer Config > Policies > Windows Settings > Scripts (Startup/Shutdown) > Startup > PowerShell Scripts tab > Show Files > copy the script there (it ends up in the GPO folder in SYSVOL) > Add > select the script

- If the script doesn't run because of the execution policy: Administrative Templates > Windows Components > Windows PowerShell > Turn on Script Execution > Enabled > Allow local scripts and remote signed scripts
- Test: restart the client, NumLock is on at the logon screen

```
reg query "HKU\.DEFAULT\Control Panel\Keyboard" /v InitialKeyboardIndicators
```

### ADSI Edit - gpLink

`adsiedit.msc` > right-click ADSI Edit > Connect to > Default naming context > OU=FRANKFURT > OU=COMPUTERS > OU=CLIENTS > right-click > Properties > attribute gPLink

```
[LDAP://cn={GUID},cn=policies,cn=system,DC=JDLocal,DC=Test;0][LDAP://cn={GUID},...;0]
```

- Every [ ] is one linked GPO, referenced by the DN of the GPO object
- Number after ; is the link status: 0 = enabled, 1 = link disabled, 2 = enforced, 3 = disabled and enforced

```powershell
# Match the GUIDs to GPO names
Get-GPO -All | Select DisplayName, Id
Get-ADOrganizationalUnit "OU=CLIENTS,OU=COMPUTERS,OU=FRANKFURT,DC=JDLocal,DC=Test" -Properties gPLink | Select -Expand gPLink
```

### Copy the standard templates to the Central Store

```powershell
Copy-Item "C:\Windows\PolicyDefinitions\*" "\\JDLocal.Test\SYSVOL\JDLocal.Test\Policies\PolicyDefinitions\" -Recurse -Force
```

Lessons from the errors:

- Every .admx needs a matching .adml in the language folder, otherwise "an appropriate resource file could not be found"
- "Resource ... referenced in attribute displayName could not be found" (e.g. Passport.admx) = .admx and .adml from different Windows versions. Don't mix files from the server and the client
- My client runs en-GB, so some .adml files only existed in C:\Windows\PolicyDefinitions\en-GB. Fixed by copying the missing ones into the Central Store en-US folder
- Don't copy an incomplete language folder (like en-GB) to the Central Store, the editor loads that one first and then misses files (like the Chrome ones)
- Best practice: keep en-US complete and fill the Central Store from one source, ideally Microsoft's official ADMX package for Windows 11

```powershell
# Find .admx files without a matching .adml
$cs = "\\JDLocal.Test\SYSVOL\JDLocal.Test\Policies\PolicyDefinitions"
Get-ChildItem "$cs\*.admx" | Where-Object { -not (Test-Path "$cs\en-US\$($_.BaseName).adml") } | Select Name

# Start over but keep the Chrome files (preview with -WhatIf first)
Get-ChildItem $cs -Recurse -File | Where-Object { $_.BaseName -notin 'chrome','google' } | Remove-Item -WhatIf
```

- Removing templates doesn't affect existing GPOs, the settings are stored in the GPO itself, templates only control how the editor displays them
- Opening the editor takes a bit longer now (templates load over the network), normal on 4 GB VMs

### Shutdown Event Tracker (all non-DC servers)

- Move ws2025gui-1 to its own OU (e.g. OU=SERVERS,OU=COMPUTERS,OU=FRANKFURT) and link the GPO there
- The DCs stay in the Domain Controllers OU, so they're automatically excluded

Computer Config > Policies > Administrative Templates > System > Display Shutdown Event Tracker > Enabled, Always

- Test: shut down ws2025gui-1, a window asks for a reason and comment
- The reason is logged as Event ID 1074 in the System log:

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=1074} -MaxEvents 3 | Format-List TimeCreated, Message
```

### Legal drive L:

GPO linked to OU=LEGAL,OU=DEPARTMENTS,OU=FRANKFURT: User Config > Preferences > Windows Settings > Drive Maps > New > Mapped Drive

- Action: Update
    
- Location: `\\ws2025gui-1\DepartmentData\Legal`
    
- Reconnect: checked (makes it permanent)
    
- Label as: Legal
    
- Drive letter: Use L
    
- Alternative to linking to the Legal OU: Common tab > Item-level targeting > Security Group GG-Frankfurt-Legal
    
- A mapped drive can't use a letter taken by a local disk, that's why the firewall log disk moved from L: to F:
    
- Test: log on as a Legal user on the test client, L: shows in File Explorer. Non-Legal user doesn't get it
    

### Group Policy Results report (test client)

GPMC > right-click Group Policy Results > Group Policy Results Wizard

- Another computer > the test client
- Do not display policy settings for the selected user (computer settings only)
- Finish > Settings tab > right-click > Save Report

Or on the client itself (elevated):

```
gpresult /scope computer /h C:\<export folder>\GPReport_TestClient.html
```

- The wizard uses WMI/RPC, not WinRM. If it can't reach the client, allow Windows Management Instrumentation (WMI-In) and Remote Event Log Management in the firewall GPO

## Troubleshooting

### Applying and checking GPOs

```
gpupdate /force                     # refresh policies now
gpresult /r                         # applied GPOs (user + computer)
gpresult /r /scope user             # user part only
gpresult /scope computer /r         # computer part only, needs elevation
gpresult /h report.html             # full HTML report
```

- Computer settings apply at startup, user settings at logon, a restart or logoff/logon is often faster than waiting
- Some settings (software installation, services) only apply after a restart, gpupdate isn't enough
- Group membership changes only count after the user logs on again (new token), check with `whoami /groups`
- GPO not applied: check the link (right OU for users vs computers), security filtering (Authenticated Users needs Read), and replication between the DCs (`repadmin /syncall /AdeP`)
- "Filtered out: Denied (Security)" = excluded by security filtering

### Time sync

Kerberos (and so Group Policy) fails when the clock differs more than 5 minutes from the DC. Error: "this computer's clock is not synchronized with the clock of one of the domain controllers".

```
w32tm /query /source                # should be a DC
w32tm /query /status
w32tm /resync /force
klist purge                         # clear Kerberos tickets issued with the wrong time
gpupdate /force
```

- A restart also fixes it, the time service syncs right away at startup
- Hierarchy: clients sync with any DC, DCs sync with the PDC emulator (DC1), the PDC can sync with an external NTP server. Clients using DC2 as time source is normal
- Common cause in a lab: paused VMs or restored snapshots. VMware Tools time sync with the host can conflict, disable it for the DCs if the time keeps drifting
- If the source is Local CMOS Clock or Free-running System Clock:

```
w32tm /config /syncfromflags:domhier /update
net stop w32time && net start w32time
w32tm /resync /force
```

### DNS on the clients

- Domain members should only use the DCs as DNS servers (.201 and .203), not pfSense or 8.8.8.8
- Internet names still resolve through the DNS forwarders on the DCs
- Check: `Resolve-DnsName JDLocal.Test` and `nltest /dsgetdc:JDLocal.Test`

### Case: management client lost the domain after shutting down the DCs

Situation: both DCs shut down for a snapshot and started again. Afterwards GPMC on the management client couldn't find the domain.

Symptoms

- `ipconfig /all` on the management client: IP 169.254.x.x (APIPA), no gateway, DNS servers fec0:0:0:ffff::1/2/3 (Windows placeholders when there's no DNS)
- No DNS resolution, so no domain, so GPMC fails
- Test client still worked (it still had a valid lease from before)
- `dcdiag /test:dns` on the DCs: RReg (resource record registration) failed

Steps

1. RReg error on the DCs: the DCs had tried to register their DNS records while the partner DC wasn't up yet. Fixed on both DCs with:

```
ipconfig /registerdns
nltest /dsregdns
Restart-Service Netlogon
dcdiag /test:dns /v
```

2. Network ruled out: gave the management client a temporary static IP, it could ping both DCs. So VMware and the network were fine, the problem was DHCP specific

```powershell
New-NetIPAddress -InterfaceAlias Ethernet0 -IPAddress 192.168.153.199 -PrefixLength 24
Remove-NetIPAddress -InterfaceAlias Ethernet0 -IPAddress 192.168.153.199 -Confirm:$false
```

3. DHCP service, scope, failover and authorization all looked fine (`Get-Service DHCPServer`, `Get-DhcpServerv4Scope`, `Get-DhcpServerv4Failover`, `Get-DhcpServerInDC`)
4. `Restart-Service Dhcp -Force` on the client gives "cannot open WinHttpAutoProxySvc service", harmless (protected dependent service). Use `Restart-NetAdapter -Name Ethernet0` or a reboot instead
5. The DHCP server log on the DC showed the real cause:

```powershell
Get-Content "C:\Windows\System32\dhcp\DhcpSrvLog-Thu.log" -Tail 30
```

```
00,...,08:37:35,Started
50,...,08:37:35,Unreachable Domain,,JDLocal.Test
56,...,08:37:35,Authorization failure, stopped servicing,,JDLocal.Test
```

Cause: at boot the DHCP service started before AD and DNS were ready. It couldn't verify its authorization in AD, so it stopped handing out addresses (rogue DHCP protection). The service still showed as Running, so everything looked fine.

Fix: restart the DHCP service on both DCs once AD is up, then renew on the client

```powershell
Restart-Service DHCPServer     # on DC1 and DC2
```

```
01,...,09:25:44,Stopped
00,...,09:25:49,Started
55,...,09:25:49,Authorized(servicing),,JDLocal.Test
```

```
ipconfig /renew                # on the management client
```

Wireshark (filter `dhcp`) on the management client: first only Discovers without an answer (server not servicing), after the restart a full DORA from DC1 (.201)

DHCP before and after the fix

DHCP log

- Location: `C:\Windows\System32\dhcp\DhcpSrvLog-<Mon..Sun>.log`, one file per weekday
- Remotely: `\\DC1\C$\Windows\System32\dhcp\DhcpSrvLog-Thu.log`
- Filter on a client: `Select-String "000C29B08014"` (MAC without dashes)
- Important IDs: 10 new lease, 11 renew, 12 release, 13 conflict, 14 pool exhausted, 15 NAK, 50 unreachable domain, 55 authorized (servicing), 56 authorization failure (stopped servicing)

Lessons

- Shut down the clients first and start them last, after the DCs are fully up
- After starting the DCs, check the DHCP log for 55 and restart DHCPServer if it shows 56
- A client with 169.254.x.x is a DHCP problem, the DNS and domain errors are consequences
- Side note: the DC log showed 09:25 while it was 18:25 here, the DCs were on the Pacific time zone (install default). Kerberos uses UTC so no errors, but fix it to avoid confusion: `Set-TimeZone -Id "Romance Standard Time"`