# Lab 5 - Deep dive AD

## Exercises PowerShell - iterations with AD-related cmdlets

```powershell
New-ADOrganizationalUnit -Name jdtest.test -Path (Get-ADDomain).DistinguishedName
```

- Makes an OU at the path of the domain

```powershell
$OUName   = "Students"
$DomainDN = (Get-ADDomain).DistinguishedName
$OUPath   = "OU=$OUName,$DomainDN"
$Password = ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force
$Users = @(
    @{ First = "Anna";  Last = "Peeters" },
    @{ First = "Bram";  Last = "Janssens" },
    @{ First = "Clara"; Last = "Maes" },
    @{ First = "Dries"; Last = "Jacobs" },
    @{ First = "Eva";   Last = "Willems" }
)

foreach ($u in $Users) {
    $sam = ($u.First + "." + $u.Last).ToLower()
    New-ADUser -Name "$($u.First) $($u.Last)" `
               -Path $OUPath `
               -AccountPassword $Password `
               -Enabled $true
    Write-Host "User '$sam' created in $OUName."
}

$OUUsers = Get-ADUser -Filter * -SearchBase $OUPath -Properties Enabled
foreach ($user in $OUUsers) {
    Set-ADUser -Identity $user -Enabled $false
    Write-Host "User $($user.Name) has been disabled."
}
```

VMware Tools is very finicky with domain users, make it work with:

```powershell
& 'C:\Program Files\VMware\VMware Tools\vmtoolsd.exe' -n vmusr
```

## Create OU structure

```powershell
$OUCsv    = "..\..\Users\PP-User\Downloads\2526_JHx_WSS_LABO5_OU.csv"
$DomainDN = (Get-ADDomain).DistinguishedName
$OUs      = Import-Csv -Path $OUCsv -Delimiter ";"

foreach ($row in $OUs) {
    $name   = $row.OU
    $parent = $row.DN
    $newDN  = "OU=$name,$parent"
    New-ADOrganizationalUnit -Name $name -Path $parent
    Write-Host "Created $newDN"
}
```

```powershell
$UsersCsv = "..\..\Users\PP-User\Downloads\2526_JHx_WSS_LABO5_USER.csv"
$DomainDN = (Get-ADDomain).DistinguishedName
$DNSRoot  = (Get-ADDomain).DNSRoot
$Users    = Import-Csv -Path $UsersCsv -Delimiter ";"
$Password = ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force

foreach ($user in $Users) {
    $name     = $user.FirstName.Trim()
    $last     = $user.LastName.Trim()
    $sam      = "$name.$last".ToLower()
    $fullname = "$name $last"
    New-ADUser -Name $fullname -GivenName $name -Surname $last -DisplayName $fullname -SamAccountName $sam -UserPrincipalName "$sam@$DNSRoot" -AccountPassword $Password -Path $user.OU -Enabled $true
    Write-Host "Created: $sam -> $($user.OU)"
}
```

Forgot to turn on "Change password at logon", so this:

```powershell
$Users = Import-Csv -Path "C:\Users\PP-User\Downloads\2526_JHx_WSS_LABO5_USER.csv" -Delimiter ";"
foreach ($user in $Users) {
    $sam = "$($user.FirstName.Trim()).$($user.LastName.Trim())".ToLower()
    Set-ADUser -Identity $sam -ChangePasswordAtLogon $true
    Write-Host "Must change password at next logon: $sam"
}
```

## Kerberos logon and DNS

### Trace

- Make the trace, filter on `kerberos` first
- Specific message types (AS-REQ / AS-REP): `kerberos.msg_type == 10` / `11`
- It throws errors because it needs authentication: on the first request no authentication was done yet, so Kerberos first asks the device to prove it knows the password (pre-authentication)
  - KRB5KDC_ERR_PREAUTH_REQUIRED is desired: the next AS-REQ contains a timestamp encrypted with the user's key. Without pre-auth anyone could request an AS-REP for any user and crack it offline (AS-REP roasting)

### TGT and session key

- AS-REP frame (the starting ones)
  - ticket > enc-part: encrypted with the krbtgt key
  - Session key: enc-part (the outer one, not the one inside ticket)
- AS-REQ (the starting ones)
  - req-body > cname > cname-string: contains the device name, the user name in the later AS-REQ frames
  - realm: contains the domain name
  - addresses: can contain the client NetBIOS name
- AS-REQ is made for krbtgt/jdlocal: krbtgt is the service that grants my user the ticket-granting ticket

### DNS

- Filter: `dns`
- `dns.flags.response == 0` / `1`: only queries or only responses
- `dns.qry.name == "www.bing.com"`

Resolving www.bing.com:

1. Client asks its DNS server, the DC
2. The DC isn't authoritative for bing.com and doesn't have it cached, so it sends the query to its forwarder (pfSense)
3. pfSense resolves it on the internet (recursively) and returns the answer
4. The DC caches the answer and passes it to the client
- The answer is a chain: CNAME records (aliases to Microsoft's CDN) ending in A/AAAA records with the actual IPs

Resource records:

| Record | Meaning |
|---|---|
| A | IPv4 |
| AAAA | IPv6 |
| CNAME | Alias |
| HTTPS | Speaks for itself |

- The IP addresses for Bing are public because they're on the internet

### klist

- Help: `klist /?`

![[Pasted image 20261113171850.png]]

- A regular user can't see logon sessions except its own, an elevated user can see other logon sessions
- Cache doesn't seem to matter for elevation level
- `klist -li 0x3e7`: shows the tickets of the system account (0x3e7 = SYSTEM logon session)
- `klist tickets`: all tickets
- `klist tgt`: only the cached TGT
  - The TGT tends to have two copies, the primary/initial and the forwarded copy, usually #0 and #1

Encrypted TGT:

- Found in AS-REP: `kerberos.msg_type == 11` > ticket > enc-part (the inner one this time) > cipher

Other:

- `klist query_bind`: shows which DC I'm authenticated with
- `$env:LOGONSERVER`: only shows on a regular user, not the elevated one, because that's not the original logon session
- `klist purge`: removes all cached tickets
- Why cache tickets: the client doesn't have to ask the KDC (and enter the password) again for every service access. Single sign-on and less load on the DC, valid until expiry (10 hours by default)

## ADSIEdit and LDIF

- RootDSE shows the CN for the current domain
- Default naming context shows the usual stuff like in AD DS, but with CN
- Opening properties on the test user shows similar info to `Get-ADUser test.user -Properties *`
- ADUC View > Advanced Features shows more objects and tabs, closer to ADSIEdit

```powershell
Get-ADRootDSE | Select defaultNamingContext, configurationNamingContext, schemaNamingContext
```

LDIF export:

```
ldifde                         # without parameters shows help and examples
ldifde -f C:\Temp\export.ldf   # export AD to a file, search it for the last added user
```

## DNS

GUI:

![[Pasted image 20261113180606.png]]

- Add record: Host > pfsense > IP address > done

PowerShell:

```powershell
Get-DnsServerForwarder -ComputerName DC1                                                                          # forwarder of a specific device
Add-DnsServerResourceRecordA -ComputerName DC1 -ZoneName "JDLocal.Test" -Name "gateway" -IPv4Address 192.168.1.1  # add record
Get-DnsServerResourceRecord -ComputerName DC1 -ZoneName "JDLocal.Test" -RRType A                                  # check records
```

### Reverse lookup zone

1. DNS console (`dnsmgmt.msc`, connected to DC1) > right-click Reverse Lookup Zones > New Zone
2. Zone type: Primary zone, Store the zone in Active Directory
3. Replication scope: to all DNS servers running on domain controllers in this domain (JDLocal.Test)
4. IPv4 Reverse Lookup Zone
5. Network ID: `192.168.153` (only the network part, 3 octets for a /24)
6. Secure dynamic updates

PTR in the GUI: right-click the actual zone, not the folder

![[Pasted image 20261113181258.png]]

PTR in PowerShell:

```powershell
Add-DnsServerResourceRecordPtr -ComputerName DC1 `
    -ZoneName "153.168.192.in-addr.arpa" `
    -Name "1" `
    -PtrDomainName "gateway.JDLocal.Test"
```

- Name 1 is the 1 in 192.168.153.1, pointing to pfSense

### nslookup

```
nslookup
> help                          # or ? shows all commands
> set type=PTR
> 192.168.153.1                 # nslookup reverses it to 1.153.168.192.in-addr.arpa
> 1.153.168.192.in-addr.arpa    # you can also type the reverse name in full

# Forward lookup
> set type=A                    # resource record type A
> pfsense.JDLocal.Test
```

- `ls -t PTR 153.168.192.in-addr.arpa`: refused by default

```
> pfsense                       # straight up gets you the IP
> dc1                           # same as above
> www.bing.be                   # DNS queries Bing
> set type=SRV                  # shows the Kerberos server
> _kerberos._tcp.JDLocal.Test
> _ldap._tcp.dc._msdcs.JDLocal.Test     # all DCs
```

### Debug logging

1. Log packets for debugging
2. Packet direction: outgoing and incoming
3. Transport protocol: UDP, TCP
4. Packet contents: queries/transfers, updates, notifications
5. Packet type: request, response
6. Details gives extra info
7. File path and name: `C:\DNSLogs\dns.log` (create `C:\DNSLogs` on DC1 first). Maximum size: e.g. 50 MB
8. OK

> Do this again later
