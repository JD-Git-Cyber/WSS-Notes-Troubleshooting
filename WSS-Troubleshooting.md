# WSS - Troubleshooting

All problems from the labs in one place. Lab number in brackets = where it happened.

## Startup routine

Start order: pfSense > DC1 + DC2 > GUI server > clients. Shut down in reverse. Shut down the DCs rather than suspending them during risky moments.

After starting:

```powershell
Invoke-Command -ComputerName DC1, DC2 { "$env:COMPUTERNAME : $(w32tm /query /source)  UTC: $([DateTime]::UtcNow)" }
Invoke-Command -ComputerName DC1 { repadmin /replsummary }
Invoke-Command -ComputerName DC1, DC2 { Get-CimInstance -Namespace root\microsoftdfs -ClassName DfsrReplicatedFolderInfo | Select @{n='DC';e={$env:COMPUTERNAME}}, State }
```

- DC1 source = pfSense (or pool), DC2 source = DC1
- repadmin: 0 fails, delta in minutes
- DFSR state 4 on both
- DHCP log on DC1 shows 55 (authorized), not 56

## Time and Kerberos

### Clock not synchronised / error 1398 (Lab 7, 8, 9)

Symptoms: "this computer's clock is not synchronised with the clock of one of the domain controllers", repadmin error 1398, WinRM 0x80090324, DFSR error 1825.

- Kerberos fails when clocks differ more than 5 minutes
- Root cause: DC1 (PDC, domain time source) used the Local CMOS Clock and fell behind after every suspend

```powershell
# DC1 syncs with pfSense and an internet pool
Invoke-Command -ComputerName DC1 {
    w32tm /config /manualpeerlist:"be.pool.ntp.org,0x8 192.168.153.1,0x8" /syncfromflags:manual /reliable:yes /update
    Restart-Service w32time
    w32tm /resync /force
    w32tm /query /status      # Leap Indicator 0, recent Last Successful Sync Time
}
```

On DC2 and clients:

```
w32tm /config /syncfromflags:domhier /update
net stop w32time && net start w32time
w32tm /resync /rediscover
klist -li 0x3e7 purge
gpupdate /force
```

- Compare clocks: `w32tm /stripchart /computer:DC1 /samples:2 /dataonly`
- Compare in UTC, the DCs are on the Pacific time zone (install default). Cosmetic fix: `Set-TimeZone -Id "Romance Standard Time"`
- A session ending with 1398 right after a resync = DC1's clock jumped, the fix worked. `klist purge` and `klist -li 0x3e7 purge` on the management client
- DC2 "no time data available" right after: DC1 doesn't offer time until it's synchronized again. `Restart-Service w32time; w32tm /resync /rediscover` on DC2
- Resync refuses large jumps: DCs don't correct more than 48 hours automatically (protection against a wrong time source). Use Set-Date first
- Time hierarchy: clients sync with any DC, DCs with the PDC emulator, the PDC with an external source. Clients using DC2 is normal

### Computer policy fails, LDAP bind failed (Lab 8)

```
Computer policy could not be updated successfully. Windows could not authenticate to the Active Directory service on a domain controller. (LDAP Bind function call failed)
User Policy update has completed successfully.
```

- Only the computer account fails, the user has a separate ticket cache
- Cached tickets issued with the wrong time stay in use until they expire

```
w32tm /resync /force          # first fix the cause
klist -li 0x3e7 purge         # clear the computer's tickets (0x3e7 = SYSTEM)
gpupdate /force
```

- Restarting before fixing the time doesn't help, the client gets a bad ticket again right after boot
- Still failing: broken secure channel (often after restoring a snapshot)

```powershell
Test-ComputerSecureChannel -Verbose
Test-ComputerSecureChannel -Repair -Credential JDLOCAL\JD-Admin     # locally on the client, then restart
```

- Details: System log, event 1006 (source GroupPolicy) > Details tab

### Group membership not applied (Lab 6)

- New group membership only counts after logging off and on (new token). Check with `whoami /groups`

## Network, DNS and DHCP

### DC DNS settings (Lab 6)

- Each DC points to the other DC first, itself (127.0.0.1) second
- Pointing only to itself: DNS island at boot (AD can't find partners). Only to the partner: no resolution when the partner is down
- Clients only use the DCs as DNS servers, not pfSense or 8.8.8.8

### RReg failure in dcdiag (Lab 7)

- The DC registered its DNS records while the partner wasn't up yet

```
ipconfig /registerdns
nltest /dsregdns
Restart-Service Netlogon
dcdiag /test:dns /v
```

### Client gets 169.254.x.x after restarting the DCs (Lab 7)

- APIPA address, DNS servers fec0:0:0:ffff::1/2/3 = no DHCP answer, so no DNS, so no domain
- Network ruled out: temporary static IP could ping the DCs
- DHCP log showed the cause:

```powershell
Get-Content "C:\Windows\System32\dhcp\DhcpSrvLog-<Mon..Sun>.log" -Tail 30
```

```
50 Unreachable Domain
56 Authorization failure, stopped servicing
```

- DHCP started before AD was ready, couldn't verify its authorization and stopped servicing. The service still showed Running
- Fix: `Restart-Service DHCPServer` on both DCs (log shows 55 Authorized), then `ipconfig /renew`
- Wireshark (`dhcp`): only Discovers = server not answering, full DORA = working
- DHCP log IDs: 10 new lease, 11 renew, 12 release, 13 conflict, 14 pool exhausted, 15 NAK, 50 unreachable domain, 55 authorized, 56 authorization failure
- `Restart-Service Dhcp -Force` on a client: "cannot open WinHttpAutoProxySvc", harmless. Use `Restart-NetAdapter` or reboot
- `ipconfig /release` "no adapter in the state permissible" = adapter is static, not DHCP

### DC2 not authorized for DHCP (Lab 7)

```powershell
netsh dhcp add securitygroups
Add-DhcpServerInDC -DnsName DC2.JDLocal.Test -IPAddress 192.168.153.203
Restart-Service DHCPServer
Get-DhcpServerInDC
```

### DHCP scope errors (Lab 7)

- Scope half-created after a bad range (error 87), then "already exists" (20052): `Remove-DhcpServerv4Scope -ScopeId 192.168.153.0 -Force` and recreate
- Reservation must be inside the scope range
- `-DnsServer` conversion error: use `(Resolve-DnsName <name> -Type A).IPAddress` for each DC

## Replication

### SYSVOL not replicating (Lab 9)

- A GPO = AD object (AD replication) + files in SYSVOL (DFSR). AD replication can be fine while SYSVOL is broken
- Cause: after an unclean shutdown/suspend both DCs reset SYSVOL to initial sync (4614/4612) and waited for each other. Reconnects failed with 1825 (Kerberos)
- Symptom: GPO settings in the editor but not applied, GPO versions differing per DC

```powershell
Get-WinEvent -ComputerName DC1 -LogName "DFS Replication" -MaxEvents 8 | Format-Table TimeCreated, Id, Message -Wrap
Get-GPOReport -Name "<GPO>" -ReportType Xml -Server DC1 | Select-String "SeDeny" -Quiet     # per DC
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
| 2213 | Stopped after unclean shutdown, manual resume (command in the event) |

Fix: authoritative restore with the most complete DC (DC1) as source. Snapshot both DCs first.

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

DFS tools on the management client (dfsrdiag isn't on Core):

```powershell
Add-WindowsCapability -Online -Name Rsat.FileServices.Tools~~~~0.0.1.0
Update-DfsrConfigurationFromAD -ComputerName DC1, DC2      # = dfsrdiag pollad
Get-DfsrBacklog -GroupName "Domain System Volume" -FolderName "SYSVOL Share" -SourceComputerName DC1 -DestinationComputerName DC2 -Verbose
```

- Close GPO editors if backlog items stay on Waiting
- DFSR state: 2 = initial sync, 4 = normal, 5 = error

### Event 1864 (Lab 8)

- DC hasn't replicated within 24 hours. Harmless in the lab (long suspends) as long as replication works again after starting
- Danger: past the tombstone lifetime (180 days) a DC must be rebuilt

## Group Policy

### GPO editor saving on DC2 (Lab 9)

- Settings only existed in DC2's SYSVOL, DC2 didn't replicate out
- GPMC > right-click the domain > Change Domain Controller > PDC emulator. Editor root node shows [DC1.JDLocal.Test]
- Copy settings already made on DC2 to DC1:

```powershell
robocopy "\\DC2\SYSVOL\JDLocal.Test\Policies\{GUID}" "\\DC1\SYSVOL\JDLocal.Test\Policies\{GUID}" /E /XO
```

### GPO doesn't apply (Lab 7, 8, 9)

- `gpresult /r` (user), `gpresult /scope computer /r` (computer, elevated), `gpresult /h report.html`
- "Group Policy was applied from" shows which DC was used
- Check the link: User Configuration on the users' OU, Computer Configuration on the computers' OU
- GPOs can't be linked to CN=Computers or CN=Users, move objects to an OU
- Security filtering: Authenticated Users needs Read. "Filtered out: Denied (Security)" = excluded
- Block Inheritance stops all GPOs from above unless the link is Enforced (wallpaper GPO only worked after Enforced, Lab 7)
- User rights from different GPOs aren't merged, the winning GPO counts (Winning GPO column in the HTML report)
- Software installation and services only apply after a restart
- Settings in the editor but not in the GPO: check the file directly

```powershell
$f = "\\DC1\SYSVOL\JDLocal.Test\Policies\{GUID}\Machine\Microsoft\Windows NT\SecEdit\GptTmpl.inf"
Select-String -Path $f -Pattern "SeDeny|__Members"
```

- Effective user rights on a machine: `secedit /export /cfg C:\Temp\ur.inf /areas USER_RIGHTS` (create C:\Temp first)
- Security settings errors: Application log, source SceCli (1704 OK, 1202 unresolved names)

### Invoke-GPUpdate "computer is not responding" (Lab 8)

- Uses scheduled tasks over RPC/WMI, those firewall rules are off by default
- Alternative: `Invoke-Command -ComputerName <pc> { gpupdate /force }`
- Or allow Remote Scheduled Tasks Management and WMI-In (Domain) in a domain-linked firewall GPO

### Restricted Groups tattooing (Lab 9)

- Restricted Groups settings stay after the GPO no longer applies. Domain Admins stayed out of the local Administrators group:

```powershell
Invoke-Command -ComputerName <pc> -Credential JDLOCAL\T1_JD { Add-LocalGroupMember Administrators "JDLOCAL\Domain Admins" }
```

### Names instead of SIDs in GptTmpl.inf (Lab 9)

- Account, Print and Server Operators only exist on DCs, the editor on the W11 client couldn't resolve them and stored names. Works on DCs (SceCli 1704). Cleaner: Browse > Locations > domain > Builtin

### Domain password policy (Lab 7)

- Only works in a GPO linked to the domain (Default Domain Policy). In an OU GPO it only affects local accounts
- The domain password policy also applies to local accounts on members: enabling the local Administrator failed until it had a compliant password (Lab 9)

### Wallpaper doesn't show (Lab 7)

- Unactivated Windows blocks personalization. Proof via gpresult and the registry value
- Log on twice, clear `%APPDATA%\Microsoft\Windows\Themes\TranscodedWallpaper`, "Always wait for the network at computer startup and logon"

### Central Store errors (Lab 7)

- "Resource file could not be found": .admx without matching .adml in the language folder
- "Resource referenced in attribute displayName could not be found": .admx and .adml from different Windows versions
- Client on en-GB: some .adml only in en-GB, copied them to the Central Store en-US
- Create the en-US folder before copying, otherwise Copy-Item creates a file called en-US
- Don't add an incomplete language folder, the editor loads it first
- Writing to SYSVOL needs a domain admin, not a local admin

```powershell
$cs = "\\JDLocal.Test\SYSVOL\JDLocal.Test\Policies\PolicyDefinitions"
Get-ChildItem "$cs\*.admx" | Where-Object { -not (Test-Path "$cs\en-US\$($_.BaseName).adml") } | Select Name
```

## Permissions and shares

### User gets Full Control on a folder (Lab 8)

- Explorer prompt "click Continue to permanently get access" adds the logged-on user to the ACL with Full Control, even when admin credentials are entered
- Never click Continue. Use the share path, PowerShell/icacls, or Run as different user

### Access denied despite correct group (Lab 6)

- Check the chain: user > GG > DL > ACE on the folder

```powershell
Get-ADPrincipalGroupMembership <user> | Select Name
Get-ADGroup <GG> -Properties MemberOf | Select -Expand MemberOf
icacls "E:\Department Files\Legal"
whoami /groups                      # on the client, after logging off and on
```

- Effective Access tab shows the end result for a user
- Deny always wins over Allow

### Checking DepartmentData against the Lab 6 table

- Check-DepartmentData.ps1 (from the management client):

```powershell
Invoke-Command -ComputerName ws2025gui-1 -FilePath .\Check-DepartmentData.ps1 | Format-Table Status, Folder, Check, Expected, Actual -AutoSize -Wrap
```

- MISSING usually means a different group name, check with `Get-ADGroup -Filter 'Name -like "DL*"'`

### Mapped drive doesn't appear (Lab 6, 7)

- New-PSDrive inside Enter-PSSession, an elevated window or a script (needs `-Scope Global`) doesn't show in Explorer
- `net use` gives clearer errors
- A mapped drive can't use a letter taken by a local disk (firewall log disk moved from L: to F:)

### Wireshark shows Encrypted SMB3 (Lab 6)

- Share encryption is on: `Set-SmbShare -Name DepartmentData -EncryptData $false` for the test

## Disks

### Data disk (E:) disappeared on the file server (Lab 8)

- After a snapshot the disk order switched, Windows set the data disk offline and it lost its letter

```powershell
Get-Disk | Select Number, FriendlyName, Size, OperationalStatus, IsOffline, IsReadOnly
Set-Disk -Number 0 -IsOffline $false
Get-Partition -DiskNumber 0 -PartitionNumber 2 | Set-Partition -NewDriveLetter E
```

- Set-Partition "Not Supported" = disk still offline
- Not listed at all = detached in VMware

### BitLocker drive locked after restart (Lab 9)

- `Unlock-BitLocker -MountPoint F: -Password (Read-Host -AsSecureString)`
- While locked, the firewall can't write its log. Auto-unlock needs an encrypted system drive

## PowerShell and tools

- Execution policy blocks modules/scripts: `Set-ExecutionPolicy Bypass -Scope Process` or `RemoteSigned -Scope CurrentUser`, `Unblock-File` for downloaded files
- AD: drive missing in Get-Acl: `Import-Module ActiveDirectory` first
- Remote Select-String shows blank lines: add `| ForEach-Object { $_.Line }` inside the script block
- "Directory object not found" on New-ADUser: -Path doesn't exist (empty variable or typo like LOGON-RESTR)
- Protected OU: `Set-ADOrganizationalUnit <DN> -ProtectedFromAccidentalDeletion $false` before deleting
- Out-GridView needs a GUI, doesn't work on Core
- Install-WindowsFeature only exists on Windows Server, use Invoke-Command from the W11 client
- RSAT-DFS-Mgmt-Con doesn't exist on Core, install the RSAT capability on the management client
- `Invoke-Command` remote file paths: C:\ is the remote machine's disk
- MMC console "vanished": saved in the profile of the account that made it, or lost with a snapshot
- MMC snap-ins very slow/crashing with all VMs running (4 GB RAM): use Event Viewer > Connect to Another Computer instead
- secedit export fails silently if the target folder doesn't exist
- `dsacls "<OU DN>" /R "JDLOCAL\<group>"` undoes a delegation
- Debloating clients can break w32time, NlaSvc, firewall, WinRM, Task Scheduler and more. Snapshot first, only remove consumer apps
