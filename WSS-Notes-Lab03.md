# Lab 3 - Workgroup and domain

## Version

`Get-ComputerInfo`

| | Server | Client |
|---|---|---|
| Build number | 26100.33438.amd64fre.lt_release_svc_prod1.260904-1524 | 26100.1.amd64fre.ge_release.240331-1435 |
| WinCurrentVersion | 6.3 | 6.3 |
| WindowsProductName | Windows Server 2025 Standard | Windows 10 Education |
| OSName | | Windows 11 Education |
| OSDisplayVersion | 24H2 | 24H2 |

## Workgroup

### Local users and groups

Terminal: `New-LocalUser`

GUI: Computer Management or `lusrmgr.msc`

- Users > More Actions > New User > fill in
- Groups > Administrators > More Actions > Add to group > Add > JD-Admin > Check Names > OK

Other local accounts with admin permissions: Joachim Dehaene / Administrator / JD-Client

Creating an admin:

```powershell
New-LocalUser
Add-LocalGroupMember -Member JD-Server-Admin -Group "Administrators"
```

Looking up group members:

```powershell
Get-LocalGroupMember -Name Administrators
```

- File representing the SAM database on the server: `C:\Windows\System32\config\SAM`
- Other account that is administrator: Administrator

Current user name:

```powershell
whoami
Get-ComputerInfo -Property "*username*"
```

- Newly created local user login: asks for some basic settings, mainly telemetry
- Text file on the desktop of the default user profile (`C:\Users\Default`, hidden): shows up on the new user's desktop. A new profile is created as a copy of the Default profile at first logon
- Trying to create a new user as non-admin is not allowed. Opening lusrmgr.msc as administrator (with a local admin account) works
- Logging on to the client with a local admin account of the server fails: local accounts only exist in the SAM of their own machine

Forgot to set an IP for the GUI server: View Network Connections > Properties > IPv4 > fill in

### UNC notation

- `\\192.168.153.202\C$` tries to connect to a folder on another device. From Client to ServerGUI it doesn't work due to the firewall
- Works on port 445, SMB
- Allowing the `File and Printer Sharing (SMB-In)` rule allows the connection, needs credentials for the target device
- SMB to start the negotiation, SMB2 if successful

### Local Security Policy

Search Local Security Policy:

- Password Policy > minimum length, password complexity
- Account Lockout Policy > lockout amount

Lab settings: minimum length 8, complexity enabled, lockout after 2 attempts, lockout duration 1 minute

- Client: after 2 wrong passwords the account is locked, after 1 minute the correct password works again
- Change password: Ctrl+Alt+Del > Change a password, must follow the new LSP rules
- Server: 2 wrong passwords don't lock the account, the LSP was only changed on the client. Each machine in a workgroup has its own local policy

## Domain

- Snapshot: Pre DC Promo
- Add roles and features > AD DS and DNS Server

### DC

- Extra entries for AD DS and DNS on the left side
- Domain has changed
- Can't open lusrmgr.msc anymore, need to go to AD DS
- Builtin container: only admin user is Administrator
- Domain Controllers OU: DC-GUI-1
- The old users are gone, even though they should be ported over according to docs. Did I do something wrong?
  - Expected: on the first DC of a new forest the local SAM accounts become domain accounts in the Users container (verify)
- New users via the icon at the top in Active Directory Users and Computers
- JD-ADDS-User: "Sign-in method you're using is not allowed" when trying to log on (not an admin)

### Join client to domain

- Change the DNS IP to the GUI server IP
- Control > System > About > Domain or Workgroup, or `sysdm.cpl`
- Domain: local.test
- Log in prompt with an account that has administrator permissions on the domain: `administrator@local.test`

### Domain joined client

- When logging in, it takes over the old accounts from the client in lusrmgr. I assume they're the same because they're just local accounts?
  - Yes, the local accounts stay. New: the domain joins the local groups, Domain Admins is added to the local Administrators group and Domain Users to the local Users group
- The account I'm on has no admin permissions, a domain user is a normal user on the client (member of Users through Domain Users)
- `\\local.test\Netlogon` is visible: a domain user is authenticated by the DC (Kerberos) and has read access to NETLOGON
- `.\<accountname>` when logging in = non-domain (local) account
- From a local account NETLOGON asks for credentials: the DC doesn't know local accounts, so a domain account is needed to be authorized
