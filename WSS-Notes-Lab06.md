# Lab 6 - Sharing is caring

## Share resources

### Create file structure

New disk:

- Set it online first
- Initialize as GPT
- Usual disk partition steps from here on

Folder structure:

```powershell
New-Item -Type Directory -Name "Name ding"
gci -Recurse -Directory | ForEach-Object { New-Item -Type File -Name "placeholder.txt" -Path $_.FullName -Value "Relevant text" }
```

## AGDLP

### Group user accounts in a GG

Creating a global group:

- Open Active Directory > right-click the OU that needs a group > New > Group > Group scope: Global

```powershell
New-ADGroup -Name "GlobalGroupName" -SamAccountName "GlobalGroupName" -GroupCategory Security -GroupScope Global/DomainLocal/Universal -DisplayName "Global Group Display Name" -Path "OU=Departments,DC=YourDomain,DC=com"
```

- With more than one layer of OUs, start from the deepest OU and go up
    - E.g. group in Frankfurt = `OU=GROUPS,OU=Frankfurt`, not the other way around

Adding users:

- Right-click group > Properties > Members > Add
- `Add-ADGroupMember -Identity "GlobalGroupName" -Members "Username"`
- Shift-click members to bulk-add them to a group
- With a naming convention like GG_\<Name>, type gg and Check Names to get a selection of all gg-starting objects

Naming convention: `GG-<Name>`

### Set permissions and share

Entering the GUI server via PSSession:

```powershell
New-PSSession -ComputerName ws2025gui-1     # outputs an ID
Enter-PSSession -Id <received ID>
```

Best practice when setting permissions:

- Use inheritance until it's no longer necessary
- Start from the root of the folder towards the detailed ends instead of the other way around

Make and access shared folders:

- Right-click folder > Properties > Sharing > Advanced Sharing > Share this folder > give a name > Permissions (add groups if needed)
- Access via `\\<device-name>\foldername`

Adding a bulk amount of users to a group:

```powershell
Get-ADUser -Filter * -SearchBase "OU=Frankfurt,DC=JDLocal,DC=Test" |
    Where-Object SamAccountName -notlike "*.adm" |
    Add-ADPrincipalGroupMembership -MemberOf "GG-Frankfurt-Employees"

# OR

$users = Get-ADUser -Filter * -SearchBase "OU=Frankfurt,DC=JDLocal,DC=Test" -SearchScope Subtree |
         Where-Object SamAccountName -notlike "*.adm"
Add-ADGroupMember -Identity "GG_Frankfurt_AllEmployees" -Members $users
```

- `-SearchScope Subtree` lets you list the base and scope from there out

### Part 1 - Management

|DL (permission)|GG|Members|
|---|---|---|
|DL_ManagementData_X (Modify) on Management + children|GG_BOD|Simona Morasca, Timothy Mulqueen|
|DL_Evaluations_RW (Read + Write)|GG_DepartmentManagers|Lenna Paprocki, Sage Wieser, Jose Stockham|
|DL_CompanyVision_R (Read)|GG_DepartmentManagers, GG_Marketing2||
|DL_CompanyVision_RW (Read + Write)|GG_Marketing1||

- Disable inheritance on Management (keep the inherited permissions), add the DLs, remove Users (local Users contains Domain Users)
- Share Management as `management`, share permissions Everyone Full Control (best practice, NTFS does the filtering)
- Test: log on as a BOD member, `\\ws2025gui-1\management`, create, change and read documents

### Part 2 - Department Files

|Resource|DL (permission)|GG|Members|
|---|---|---|---|
|Department Files + children|DL_DeptFiles_FC (Full Control)|GG_Frankfurt_DeptFilesAdmins|Jan-admin, Piet-admin|
|IT + children|DL_IT_M (Modify)|GG_Frankfurt_IT|Jan, Piet, Joris, Korneel|
|IT\End-User Manuals|DL_ITManuals_R (Read)|GG_Frankfurt_Employees|the IT, Legal and Finance GGs|
|Legal + children|DL_Legal_R (Read)|GG_Frankfurt_Legal|all of Legal|
|Legal\Contracts|DL_LegalContracts_RW (Read + Write)|GG_Frankfurt_Lawyers|Simona, Lavera|
|Legal\Contracts|DL_LegalContracts_M (Modify)|GG_Frankfurt_LegalManagers|Dyan|
|Accounting + children|DL_Accounting_FC (Full Control)|GG_Frankfurt_Finance|all of Finance|

- Everything seems to be in order for Simona
- Make sure you remove the old users and administrators (ONLY if you have an admin group ready with FC permissions)

## Review protocols

### Access token

```powershell
Install-Module NtObjectManager -Force
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process     # only works for the current window
Import-Module NtObjectManager
Show-NtToken
```

![[Pasted image 20261114163808.png]]

### Wireshark

Access a valid shared folder, which protocol is used, and what's the requested access?

- SMB/SMB2

|Filter|Shows|
|---|---|
|`smb2.cmd == 1`|Session setup request|
|`smb2.cmd == 2`|Session logoff|
|`smb2.cmd == 3`|Tree connect, the response's Share Access mask = what the user is **allowed** to do on the share|
|`smb2.cmd == 4`|Tree disconnect|
|`smb2.cmd == 5`|Create, the request's Desired Access mask = what the client **asks for**|
|`smb2.cmd == 6`|Close|

Access flow (the access mask is in the command body, not the SMB2 header):

1. Tree Connect Response: Share Access = the user's effective permissions on the share
2. Create Request: Desired Access = the access the client requests for this open (the "requested access")
3. Server compares it with the share + NTFS permissions
4. Create Response: STATUS_SUCCESS or STATUS_ACCESS_DENIED (0xc0000022)

- Explorer often requests less than allowed: opening a folder only asks for read/list, even with Full Control

Access a file/folder without access, which NT Status is returned?

- STATUS_ACCESS_DENIED (0xc0000022)

Create a file and compare the Create Options with opening a folder:

- Create Options 0x00020060 > file created
- Create Options 0x00000020 > folder opened
    - File attributes 0x00000010 = directory
    - Not 0x00000010 or 0x00000030 = file

|Basic permission|Access mask|
|---|---|
|Read (R)|`0x00120089`|
|Read & Execute|`0x001200a9`|
|Read + Write (RW)|`0x0012019f`|
|Modify (X)|`0x001301bf`|
|Full Control (FC)|`0x001f01ff`|

## Network connection

Create a fixed network connection to a shared folder for a specific user. When the user logs on again the connection should automatically be available in File Explorer.

```powershell
# Command line
net use Z: \\ws2025gui-1\DepartmentData /persistent:yes

# PowerShell
New-PSDrive -Name Z -PSProvider FileSystem -Root "\\ws2025gui-1\DepartmentData\Legal\" -Persist
```

- Read and Execute access is needed to enumerate the folders, otherwise the above won't work

## Advanced NTFS features

Ownership:

- `Get-Acl`: current owner is BUILTIN\Administrators
- Allow taking ownership: right-click folder > Properties > Security > Advanced > select DL_IT_M > Edit > advanced permissions > Take ownership
    - It'd probably be better to make a new DL group with Take Ownership permissions
- Security > Advanced > Owner > Change, as the user

ACL in ADUC:

- View > Advanced Features
- User > Properties > Security > Everyone has the change password permission, because the user needs to be able to change its password at first logon etc.

AD module:

```powershell
$dn = (Get-ADUser simona.morasca).DistinguishedName
(Get-Acl "AD:\$dn").Access | Format-Table IdentityReference, ActiveDirectoryRights, AccessControlType, IsInherited -AutoSize
```

- Shows all ACEs on the user

Effective access for specific users:

- Right-click folder > Properties > Security > Advanced > Effective Access tab > select user > View effective access
- Carma Vanheusen's effective permissions on the Manuals folder:
    - List folder / read data
    - Read attributes
    - Read extended attributes
    - Read permissions

## Replication and FSMO

Basic server setup:

```powershell
Rename-Computer -NewName DC2 -Restart
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.153.203 -PrefixLength 24 -DefaultGateway 192.168.153.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.153.201
```

Join:

```powershell
Add-Computer -DomainName JDLocal.Test -Credential JDLOCAL\Administrator -Restart
```

Promote:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSDomainController -DomainName JDLocal.Test -InstallDns -Credential (Get-Credential JDLOCAL\Administrator) -SafeModeAdministratorPassword (Read-Host "DSRM password" -AsSecureString)
```

- DSRM = Dehaene123

DNS island prevention:

- With 2 DCs, both are DNS servers and point to each other
    - If one were to break during boot, the other could still keep it up

```powershell
# DC1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.153.203,127.0.0.1
# DC2
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.153.201,127.0.0.1
```

Check replication:

```powershell
repadmin /replsummary
dcdiag /test:dns
Resolve-DnsName JDLocal.Test
```

- Replication should work

Replication test (create on DC1, find on DC2):

```powershell
Invoke-Command -ComputerName DC1 { New-ADUser -Name "Test Replication" -SamAccountName test.repl }
Invoke-Command -ComputerName DC2 { Get-ADUser test.repl }
```

FSMO roles:

```powershell
Get-ADDomain | Select PDCEmulator, RIDMaster, InfrastructureMaster
Get-ADForest | Select SchemaMaster, DomainNamingMaster
netdom query fsmo

# DNS record of the PDC emulator
Resolve-DnsName -Type SRV _ldap._tcp.pdc._msdcs.JDLocal.Test

# Move role
Move-ADDirectoryServerOperationMasterRole -Identity DC2 -OperationMasterRole PDCEmulator

# Check
netdom query fsmo
nltest /dsgetdc:JDLocal.Test /pdc
```

- If issues arise, try `Restart-Service NetLogon` (re-registers the PDC SRV record)
- netdom query fsmo is the older command for the same information
- Move the PDC emulator back to DC1 at the end (all FSMO roles on DC1), from now on always start both DCs:

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity DC1 -OperationMasterRole PDCEmulator
```

AD Replication Status Tool:

- Download from GitHub (ryanries/ADReplStatus v1.3.1), run on the client, shows the replication status per DC and partition
- Microsoft no longer supports its own version, repadmin is the official tool

Replication status in a grid:

```powershell
repadmin /showrepl * /csv | ConvertFrom-Csv | Out-GridView
```

- Out-GridView needs a GUI, doesn't work on the Core DCs. Run it from the client or the GUI server