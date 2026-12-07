# Lab 2 - PowerShell

## Configuring a server core with PowerShell

```powershell
# Set name
Rename-Computer -NewName WSS-Core

# Set IP address and default gateway
New-NetIPAddress -IPAddress 192.168.153.201 -PrefixLength 24 -InterfaceAlias Ethernet0 -DefaultGateway 192.168.153.1
```

## PowerShell services

```powershell
Get-Service | Select Name
Get-Service | Select Name, CanStop
Get-Service | Where Status -eq "Running"
Get-Service | Where Status -eq "Running" | Select -First 3
```

## PowerShell exercises

### Get-ChildItem

```powershell
gci C:\Windows\System32\*.dll
gci C:\Windows\System32\*.dll -Recurse
gci C:\ -Recurse | Select-String "windows"
```

### Self-reliance within PS

```powershell
Get-Date
Get-Date -Format dd-MM-yyyy
Get-Disk
(Get-Help *service*).Count      # 12
Get-Help *computer*
Get-ComputerInfo -Property "Windows*"      # Windows-related computer info
systeminfo                      # info about the device
ipconfig

# IPv4 info of the Wi-Fi adapter, step by step
Get-NetAdapter
Get-NetIPAddress -InterfaceAlias "Wi-Fi" -AddressFamily IPv4
```

### New-Item

```powershell
New-Item -ItemType Directory -Path C:\ps-test
cd C:\ps-test

# 5 test files in 2 lines with an array
$files = "test1.txt","test2.txt","test3.txt","test4.txt","test5.txt"
$files | ForEach-Object { New-Item -Name $_ }

# 150 files from a name list, then overwrite them with content
1..150 | ForEach-Object {"file$_.txt"} | Set-Content .\namelist.txt
Get-Content .\namelist.txt | ForEach-Object { New-Item -Name $_ }
gci . | ForEach-Object { Set-Content $_ "potato" }
```

- `$_` is the previous pipe output

### Processes

```powershell
Get-ChildItem -Path C:\Windows -Filter notepad.exe -Recurse
Start-Process notepad
Get-Process -Name notepad
Stop-Process -Name notepad
# or
Get-Process -Name notepad | Stop-Process
```

### Local users

```powershell
Get-Command -Name *localuser*
New-LocalUser -Name "TestUser1" -Description "Test account" -NoPassword
```

```powershell
$params = @{
    Name        = "TestUser2"
    FullName    = "Test User Two"
    Description = "User created from an object"
    Password    = (ConvertTo-SecureString "Temp123!" -AsPlainText -Force)
}
# Ask for a new password and store it in the object
$params.Password = Read-Host -Prompt "Enter a new password" -AsSecureString
# Create the user from the object's properties
New-LocalUser @params

# Delete and check
Remove-LocalUser -Name "TestUser2"
Get-LocalUser
```

### Scripting

```powershell
# Search services by display name
$searchTerm = Read-Host -Prompt "Enter a search term"
Get-Service | Where-Object { $_.DisplayName -like "*$searchTerm*" }

# Stop a process by name
$proc = Read-Host -Prompt "Process name"
Stop-Process -Name $proc
Write-Host "Process $proc stopped"

# 3 files without an array
$f1 = Read-Host "File 1"; $f2 = Read-Host "File 2"; $f3 = Read-Host "File 3"
New-Item -Name $f1; New-Item -Name $f2; New-Item -Name $f3

# 3 files with an array
$names = @()
1..3 | ForEach-Object { $names += Read-Host "File $_" }
$names | ForEach-Object { New-Item -Name $_ }

# New local user
$user = Read-Host "Username"
$full = Read-Host "Full name"
$desc = Read-Host "Description"
$pw   = Read-Host "Password" -AsSecureString
New-LocalUser -Name $user -FullName $full -Description $desc -Password $pw
Get-LocalUser

# Stopped services starting with a letter, export to txt and html
$letter = Read-Host "Letter"
$svc = Get-Service | Where-Object { $_.Status -eq "Stopped" -and $_.Name -like "$letter*" }
$svc | Out-File .\stopped.txt
$svc | Select Name, DisplayName, Status | ConvertTo-Html | Out-File .\stopped.html
Start-Process .\stopped.html
```

### Modules

```powershell
Find-Module -Name VMware.PowerCLI
Install-Module -Name VMware.PowerCLI -Scope CurrentUser
Get-Module -ListAvailable -Name VMware.PowerCLI
Import-Module -Name VMware.PowerCLI
Get-Command -Module VMware.VimAutomation.Core
Get-Command -Module VMware*
```

### Iterations

```powershell
$array = @("Pot", "Pot2", "Pot3", "Pot4", "Pot6")
foreach ($entry in $array) { Write-Host $entry }
```

```powershell
foreach ($p in Get-Process) { Write-Host "The process with Id $($p.Id) is named $($p.Name)" }
```

```powershell
# Array with five values
$array = @(10, 20, 30, 40, 50)
# Ask for 5 new values and store each in an element of the array
for ($i = 0; $i -lt $array.Length; $i++) {
    $array[$i] = Read-Host -Prompt "Enter new value $($i + 1)"
}
# Display the new content
Write-Host "New content of the array:" $array
```
