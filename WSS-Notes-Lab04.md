# Lab 4 - Forest and management

## Start situation

Add features: Search > Features > View available features

In case of being in a domain but needing to be in a workgroup:

- `sysdm.cpl` > join a workgroup (e.g. WORKGROUP) > reboot the VM

## Domain with server Core

### Configure network access

```powershell
New-NetIPAddress -IPAddress 192.168.153.201 -PrefixLength 24 -InterfaceAlias Ethernet0 -DefaultGateway 192.168.153.1
```

### Download and install AD DS

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

### Rename the server

```powershell
Rename-Computer -NewName DC1
```

### Change DNS server settings

```powershell
# Setting server IP
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.153.201
# Checking server
Get-DnsClientServerAddress -InterfaceAlias "Ethernet0"
```

### Install a new forest

```powershell
Install-ADDSForest -DomainName "JDLocal.Test" -DomainNetbiosName "JDLOCAL" -ForestMode 10 -DomainMode 10 -InstallDns -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM Password:")
```

## Domain join

```
IP:   192.168.153.101
SNM:  255.255.255.0
DG:   192.168.153.1
DNS:  192.168.153.201
```

- Make sure you don't use duplicate IPs (ipconfig /all mentions it when an IP is duplicated)
- Pinging 192.168.153.201 or DC1.JDLOCAL.TEST both point to the same place, so DNS is doing its job
- `sysdm.cpl` or Control > System > About > Domain or Workgroup > join jdlocal.test

## Ensuring internet access

- Server Manager > Launch DNS (manager)
- Action > DNS is on another PC > DC1.JDLocal.Test
- Double-click Forwarders > Edit > add 192.168.153.1 as forwarder

![[Pasted image 20261112174752.png]]

## Management tools

MMC:

- `mmc.exe` > File > Add/Remove Snap-in, can connect things there

Accessing the domain controller remotely:

```powershell
Enter-PSSession -ComputerName dc1.jdlocal.test
```

WAC:

- External port: 10420
- Settings:
  - Remote access
  - Windows auth
  - Port choice
  - Generate self-signed certificate
  - Choose FQDN
  - Allow access to only trusted domain computers
  - Choose HTTP (no certificates and the setup is too complex for our feeble brain)

## User actions

ADUC (Active Directory Users and Computers):

- New OU: click JDLocal.Test > New > Organizational Unit
- New user: click JDLocal.Test > New > User
- Adding to groups: right-click user > Properties > Member Of > Add

Users:

- PP-User
- JD-Admin
- JRoothans
- Both share Defevere123

```powershell
Get-ADUser -Filter * | Select Name, SID, SamAccountName
Get-ADGroupMember -Identity "Domain Admins"

$Password = Read-Host -Prompt "Enter password poopie" -AsSecureString
New-ADUser -Name "Jestro Roothans" -GivenName "Jestro" -Surname "Roothans" -SamAccountName "JRoothans" -UserPrincipalName "jroothans@jdlocal.test" -AccountPassword $Password -Enabled $true
```

- User is visible

## Updates and remote management

- Enabled the FPS-ICMP4-ERQ-In firewall rule on GUI and Client, for some reason they could not reach each other
  - This fixed being able to add the GUI server to WAC, ask for confirmation next week?

Turning on RDP:

- Settings > System > Remote Desktop > turn it on
- Below it you can see the PC name
- Account used: JD-Admin@jdlocal.test
- Accounts can be added to the RDP permissions in the same settings

In case of time sync issues: `w32tm /resync`

Make sure you're on an admin account of the domain:

```powershell
Invoke-Command -ComputerName WS2025GUI-1 -ScriptBlock {
    Get-Service | Where-Object { $_.Name -like '*Admin*' -or $_.DisplayName -like '*Admin*' }
} | Select-Object Name, DisplayName, Status, StartType | Format-Table -AutoSize
```

## Shutdown

Always shut down the member clients and servers first, then the DC, and finally pfSense. This simulates a normal flow where the DC is running 24/7.
