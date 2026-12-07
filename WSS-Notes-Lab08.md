# Lab 8 - Event Viewer and Auditing

> IMPORTANT: the management VM is used to remotely configure the servers. If you don't have to connect to a server directly, don't. Use PowerShell remoting or management tools (MMC, Event Viewer, GPMC) from the management VM.

## Start situation

- Only start the devices needed for each chapter, pfSense, the management client and both DCs are always needed
- Make a snapshot of the DCs while they're shut down
- After starting the DCs again, check the DHCP log for event 55 (authorized). Event 56 means DHCP stopped servicing because AD wasn't ready yet, fix with `Restart-Service DHCPServer` (see the troubleshooting case in the Lab 7 notes)

## Event Viewer

### GPO - remote viewing of event logs

Computer Config > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > Inbound Rules > right-click > New Rule

Predefined: Remote Event Log Management

- Remote Event Log Management (NP-In), named pipes over SMB, TCP 445
- Remote Event Log Management (RPC), dynamic RPC ports
- Remote Event Log Management (RPC-EPMAP), RPC endpoint mapper, TCP 135
- Check the Domain rules, not the public ones
- Allow the connection
- Link to the whole domain (covers clients, servers and DCs), or to the Domain Controllers OU and the COMPUTERS OU separately

Test from the management client:

```powershell
Get-WinEvent -ComputerName DC2 -LogName System -MaxEvents 5
```

- Before the GPO: "The RPC server is unavailable"
- After the GPO: you get the events

Check on a device:

```powershell
Get-NetFirewallRule -PolicyStore RSOP -DisplayGroup "Remote Event Log Management" | Select DisplayName, Profile, Enabled
```

### Event Viewer in the MMC console

- `mmc` > File > Add/Remove Snap-in > Event Viewer > Add > Another computer > DC1 > OK
- Repeat for the GUI server and the test client
- Save the console somewhere you'll find it (e.g. the desktop of your admin account), MMC saves to the profile of the account that made it
- In my lab this doesn't work in practice: with all VMs running the snap-ins are extremely slow and MMC tends to crash when doing something in them. Cause is the limited resources (4 GB RAM per VM), the console loads several remote event logs at once
- Alternative that does work: open Event Viewer as admin > right-click Event Viewer (Local) > Connect to Another Computer, one machine at a time. Or use Get-WinEvent -ComputerName in PowerShell

### Event 1864 on DC1

Applications and Services Logs > Directory Service > Filter Current Log > 1864

```powershell
Get-WinEvent -ComputerName DC1 -FilterHashtable @{LogName='Directory Service'; Id=1864} -MaxEvents 5 | Format-List TimeCreated, Message
```

- There were none of these in my logs
- What it means: source NTDS Replication, level Error. The DC hasn't received replication from one or more other DCs within the latency interval (default 24 hours) for a directory partition
- The event contains a table per partition: how many DCs haven't replicated for more than 24 hours, a week, a month, and the tombstone lifetime
- Logged about once a day as long as the condition exists, an old 1864 can stay in the log after replication works again

Consequences of not fixing it:

- Unsynced DCs and a stale directory: new users, password changes, group memberships and unlocks don't reach the other DC
- GPOs and SYSVOL out of sync, clients using the other DC might not get the same (security) settings
- The real danger is the tombstone lifetime (default 180 days). Deleted objects are kept as tombstones that long so the deletion can replicate. A DC that hasn't replicated for longer:
  - can bring deleted objects back as lingering objects
  - gets refused by the other DCs (strict replication consistency)
  - has to be removed and promoted again

Why it happens in my environment:

- Long suspend or shutdown sessions between labs, for AD more than 24 hours pass between replications
- Time jumps after a suspend, it looks to AD like a lot of time passed without replication
- Incorrect DC startup sequence, or only starting one DC
- Harmless in the lab as long as both DCs replicate again after starting

Check replication:

```powershell
repadmin /replsummary           # 0 fails, largest delta in minutes, not days
repadmin /showrepl DC1
repadmin /syncall DC1 /AdeP     # force replication now
```

Custom filter for 1864:

- Custom Views > Create Custom View > By log: Directory Service > Event IDs: 1864 > name it e.g. "AD replication latency (1864)"
- To create it for DC1: connect Event Viewer to DC1 first, or use the snap-in from the MMC console

### Custom views in general

- Create Custom View > choose the log(s) > enter the event IDs (comma separated) > name it
- Export through right-click > Export Custom View, import on another machine

### Chrome install event (main W11 client)

Windows Logs > Application > Filter Current Log > Event sources: MsiInstaller > find Chrome

```powershell
Get-WinEvent -FilterHashtable @{LogName='Application'; ProviderName='MsiInstaller'} | Where-Object Message -match 'Chrome' | Format-Table TimeCreated, Id, Message -Wrap
```

| ID | Meaning |
|---|---|
| 1040 | Beginning a Windows Installer transaction, with the path of the MSI |
| 11707 | Installation completed successfully, readable result message |
| 11708 | Installation failed |
| 1033 | Windows Installer installed the product: product name, version, language, manufacturer and status code (0 = success) |
| 1042 | Ending a Windows Installer transaction |

- 1040 and 1042 frame the action (start and end)
- 11707 tells you that it worked, 1033 tells you what exactly was installed and with which status code, most useful for troubleshooting
- The User field shows SYSTEM, the install ran at computer startup through the GPO, which is why the share needed rights for computer accounts
- Related: 1035 reconfigured, 1034 removed, 11724 removal completed. Source Application Management Group Policy shows the GPO side

### Server restart reason (GUI server)

Windows Logs > System > Filter Current Log > Event ID 1074 (source User32)

```powershell
Get-WinEvent -ComputerName ws2025gui-1 -FilterHashtable @{LogName='System'; Id=1074} -MaxEvents 5 | Format-List TimeCreated, Message
```

Yes, the selected reason is in the event itself:

- Process: which program started it, e.g. `C:\Windows\explorer.exe` (Start menu) or `shutdown.exe`
- On behalf of user: which account did it, e.g. `JDLOCAL\JD-Admin`
- Reason: the reason chosen in the Shutdown Event Tracker, e.g. Operating System: Reconfiguration (Planned)
- Reason Code: the same reason as a number, e.g. `0x80020004`
- Shutdown Type: restart or power off
- Comment: the text the admin typed

Related events:

| ID | Meaning |
|---|---|
| 6006 | Event Log service stopped (clean shutdown) |
| 6005 | Event Log service started (boot) |
| 6008 | The previous shutdown was unexpected |
| 41 | Kernel-Power: rebooted without a clean shutdown (crash, power loss) |
| 1076 | Reason given afterwards for an unexpected shutdown, after a 6008 the tracker asks for it at the next logon |

## Auditing

### GPO - advanced audit policies

Link to OU=COMPUTERS (covers CLIENTS and SERVERS). Kerberos TGT events are only logged on the DCs (the DC hands out the tickets), so also link it to the Domain Controllers OU to see that part.

Computer Config > Policies > Windows Settings > Security Settings:

1. Force advanced audit policies: Local Policies > Security Options > Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings > Enabled
   - Without this the old basic audit policies (9 categories) can overrule the advanced subcategories
2. Advanced Audit Policy Configuration > Audit Policies (near the bottom of Security Settings, not Local Policies > Audit Policy, those are the basic ones)

| Category | Subcategory | Setting |
|---|---|---|
| Account Logon | Audit Kerberos Authentication Service | Success and Failure |
| Logon/Logoff | Audit Logon | Failure (optionally Success) |

Difference (Explain tab):

- Account Logon > Kerberos Authentication Service = checking the credentials, logged on the DC (the KDC) when a TGT is requested, no matter where the user logs on from
- Logon/Logoff > Logon = creating a session on a specific machine, logged on the machine where the logon happens
- One logon of a user on the test client gives an Account Logon event on the DC and a Logon event on the test client

Apply: `Invoke-Command -ComputerName DC1, DC2, ws2025gui-1, <testclient> { gpupdate /force }`

### Testing and event IDs

Log on to the test client with a wrong password, then with the correct one.

| ID | Where | Meaning |
|---|---|---|
| 4768 | DC - Security | Kerberos TGT requested. Success = valid logon, failure code 0x6 = unknown username |
| 4771 | DC - Security | Kerberos pre-authentication failed, failure code 0x18 = wrong password |
| 4625 | Test client - Security | An account failed to log on |
| 4624 | Test client - Security | Successful logon (only if Success is enabled) |

### auditpol on the DC

```powershell
Invoke-Command -ComputerName DC1 -ScriptBlock {
    auditpol /get /category:"Account Logon"
    auditpol /get /subcategory:"Logon"
}
```

- Should show Kerberos Authentication Service: Success and Failure
- auditpol shows the effective setting on that machine, best proof the GPO applied. Needs elevation
- Alternatively open a PSSession instead of Invoke-Command

From the help (`auditpol /?`, `auditpol /get /?`, `auditpol /list /?`):

```
auditpol /list /subcategory:"Account Logon"    # all subcategories of the category
auditpol /get /category:*                       # everything that's set
```

- Account Logon has four subcategories: Credential Validation, Kerberos Authentication Service, Kerberos Service Ticket Operations, Other Account Logon Events

### Custom view for the audit events

- Custom Views > Create Custom View > By log: Windows Logs > Security > Event IDs: `4624,4625,4768,4771` > name it e.g. "Kerberos and logon audit"

### PowerShell remoting on the Security log of DC1

Available sources (one-liner):

```powershell
Invoke-Command -ComputerName DC1 { (Get-WinEvent -ListLog Security).ProviderNames }
```

- Result: Microsoft-Windows-Security-Auditing and Microsoft-Windows-Eventlog

Events from "Windows Security Auditing" of the last 24 hours:

```powershell
Invoke-Command -ComputerName DC1 -ScriptBlock {
    Get-EventLog -LogName Security -Source "Microsoft-Windows-Security-Auditing" -After (Get-Date).AddDays(-1)
} | Select -First 20

# Or with Get-WinEvent
Invoke-Command -ComputerName DC1 -ScriptBlock {
    Get-WinEvent -FilterHashtable @{LogName='Security'; ProviderName='Microsoft-Windows-Security-Auditing'; StartTime=(Get-Date).AddDays(-1)}
}
```

- "Windows Security Auditing" is the display name in Event Viewer, the provider name is Microsoft-Windows-Security-Auditing
- There can be thousands of events, use `Select -First 20` or `Group-Object Id | Sort Count -Descending` for an overview
- `Get-Help Get-WinEvent -Examples`

### File access auditing

Two things are needed: a SACL on the folder (what to audit) and the audit policy Audit File System (whether it's logged at all). Without the policy the SACL does nothing.

SACL on the folder (e.g. E:\Department Files\IT on ws2025gui-1): Properties > Security > Advanced > Auditing tab > Add

- Principal: Authenticated Users
- Type: Success (or All, to include failed attempts too)
- Applies to: This folder, subfolders and files
- Basic permissions: Read, Write and Modify

Or in PowerShell on the server:

```powershell
$path = "E:\Department Files\IT"
$acl  = Get-Acl $path -Audit
$rule = New-Object System.Security.AccessControl.FileSystemAuditRule("Authenticated Users", "Read,Write,Modify", "ContainerInherit,ObjectInherit", "None", "Success")
$acl.AddAuditRule($rule)
Set-Acl $path $acl
```

GPO linked to the OU with the file server (OU=SERVERS): Computer Config > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration > Audit Policies > Object Access > Audit File System > Success (and Failure if wanted)

- The force advanced audit policies setting from the first GPO also applies, OU=SERVERS is under OU=COMPUTERS

Check on the server:

```powershell
Invoke-Command -ComputerName ws2025gui-1 {
    gpupdate /force
    gpresult /scope computer /r
    auditpol /get /subcategory:"File System"
}
```

- The GPO shows under Applied Group Policy Objects, auditpol shows File System: Success

Test: on the test client as an IT user, open `\\ws2025gui-1\DepartmentData\IT`, create a file, edit and save it. Then check the Security log of the file server (not the client or the DC):

```powershell
Get-WinEvent -ComputerName ws2025gui-1 -FilterHashtable @{LogName='Security'; Id=4663} -MaxEvents 10 | Format-List TimeCreated, Message
```

- Event ID 4663: An attempt was made to access an object
- Shows the user (Subject), the file (Object Name) and the action (Accesses, e.g. WriteData, ReadData, AppendData)
- Related: 4656 handle requested, 4658 handle closed, 4660 object deleted, 4670 permissions changed

## Troubleshooting

### Invoke-GPUpdate: computer is not responding

```
Invoke-GPUpdate : Computer "DC1" is not responding. The target computer is either turned off or Remote Scheduled Tasks Management Firewall rules are disabled.
```

- Invoke-GPUpdate doesn't use WinRM, it creates a scheduled task on the target through RPC/WMI, those firewall rules are disabled by default
- Quick alternative through WinRM (works on servers by default, on clients through the WinRM GPO):

```powershell
Invoke-Command -ComputerName DC1, DC2, ws2025gui-1, <testclient> -ScriptBlock { gpupdate /force }
```

- To make Invoke-GPUpdate work: add the predefined rules Remote Scheduled Tasks Management (Domain) and Windows Management Instrumentation (WMI-In, Domain) to the domain-linked firewall GPO. Apply it once with the Invoke-Command above first
- The WMI rule also helps the Group Policy Results wizard

### Test client: computer policy fails (LDAP bind failed)

```
Computer policy could not be updated successfully. Windows could not authenticate to the Active Directory service on a domain controller. (LDAP Bind function call failed)
User Policy update has completed successfully.
```

- Only the computer part fails, so the computer account can't authenticate to the DC. The user has a separate ticket cache that was still fine
- Details: System log, event 1006 (source GroupPolicy) > Details tab

Fix (locally on the client, elevated):

```powershell
w32tm /resync /force          # first fix the cause (time)
klist -li 0x3e7 purge         # clear the computer's tickets (0x3e7 = SYSTEM logon session)
gpupdate /force               # get new tickets, apply policies
```

Why purging works:

- The computer uses cached Kerberos tickets (TGT and an LDAP service ticket for the DC), valid for about 10 hours
- When a cached ticket becomes invalid (time jump after a suspend, DC restarted or out of sync), Windows keeps offering it instead of requesting a new one
- Purging forces a fresh TGT and service ticket with the correct time
- A plain `klist purge` only clears the logged-on user's tickets, not the computer's

Why the earlier restart didn't help:

- A restart clears the cache, but the client requests new tickets right after boot. The time was still off at that moment, so it got a bad ticket again
- The time sync was the real fix, the purge just made it take effect right away. Restarting before fixing the time doesn't help

If it still fails, the secure channel may be broken (computer account password mismatch, often after restoring a snapshot):

```powershell
Test-ComputerSecureChannel -Verbose
Test-ComputerSecureChannel -Repair -Credential JDLOCAL\JD-Admin    # if False, then restart
```

- Run this locally on the client, not through Invoke-Command (double hop)

### Data disk (E:) on the file server disappeared

Symptom

- E: (data disk with Department Files and Software) gone on ws2025gui-1, shares not working

Cause

- After a snapshot or VMware change the disk order switched (data disk became disk 0, system disk disk 1)
- Windows set the data disk offline (offline by policy) and it lost its drive letter

Check

```powershell
Get-Disk | Select Number, FriendlyName, Size, OperationalStatus, IsOffline, IsReadOnly
Get-Partition | Select DiskNumber, PartitionNumber, DriveLetter, Size, Type
```

- Data disk = the ~10 GB Basic partition without a drive letter
- Set-Partition gives "Not Supported" as long as the disk is offline

Fix

```powershell
Set-Disk -Number 0 -IsOffline $false
Get-Partition -DiskNumber 0 -PartitionNumber 2 | Set-Partition -NewDriveLetter E
```

Verify

```powershell
Test-Path "E:\Department Files"
Get-SmbShare | Select Name, Path
```

- Shares point to E:, so they work again as soon as the letter is back
- If needed also: `Set-Disk -Number 0 -IsReadOnly $false`, or use diskpart (online disk, assign letter=E)
- If the disk isn't listed at all, it's detached in VMware: Settings > Add > Hard Disk > Use an existing virtual disk
