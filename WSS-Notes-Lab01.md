# Lab 1 - Exploring Windows Server

> Notes rebuilt from the lab assignment (original notes lost). Answers marked "verify" should be checked in your own environment.

## Important notes

- Make your own notes with screenshots and explanations, you have to explain configurations orally on the exam
- Max ~3 snapshots per VM, too many slow everything down
- Keep a sysprepped template up to date, it saves time
- Back up important files on the host, at least once on another medium
- Optional chapters aren't needed for the exam
- Use your own names/acronym for accounts, not the ones in the labs

## Setting up the environment

| Network | Setting |
|---|---|
| LAB LAN (custom VMnet) | 192.168.153.0/24, no host connection, DHCP off |
| LAB WAN | VMnet8 (NAT) |

pfSense (pre-built VM) = firewall/router between LAN and WAN:

- NIC 1 > LAN VMnet, NIC 2 > VMnet8 (NAT)
- The NIC that gets a DHCP address is the WAN one (only VMnet8 has DHCP)
- Console option 2 > set the LAN IP to 192.168.153.1
- em0 / em1 = interface names inside pfSense
- LAN has no DHCP from VMware, so VMs need static IPs at first

## Template VMs

- Custom (advanced) configuration, install OS later, latest VMware compatibility
- Keep all WSS VMs in one VMware folder and one folder on disk. Never on a cloud-synced disk (OneDrive etc.)

| VM | Specs | Notes |
|---|---|---|
| W11 Template | 1 CPU 2 cores, 4 GB RAM, 60 GB single file | vTPM with encryption password (only necessary files), UEFI, NAT. Windows 11 Education, no product key, local account (other options > domain join), least telemetry. Update to latest feature update, install VMware Tools |
| WS2025 CORE Template | 1 CPU 2 cores, 2 GB RAM, 40 GB single file | Install Windows Server, no product key, default (Core) edition, update via sconfig (quality and feature) |
| WS2025 GUI Template | Same as Core but 4 GB RAM | Standard Desktop Experience edition, update |

## Sysprep

Clones share the same machine ID, which doesn't work in a domain. Sysprep resets the machine to first-boot setup and generates a new ID.

Machine ID:

- GUI: Settings > System > About (Device ID)
- Registry: `HKLM\SOFTWARE\Microsoft\SQMClient` > MachineId

Template steps:

- Fully update the VM first
- Run `C:\Windows\System32\Sysprep\sysprep.exe` as administrator INSIDE the VM. Check by dragging the window: if it leaves the VM, it's the host's sysprep (would reset the host!)
- Options: OOBE, Generalize (new machine ID), Shutdown
- Never boot the template again, only make full clones of it

Quick VM: full clone of the template > adjust VM settings (network) > boot (new ID, initial setup) > ready

Possible issues:

- Booted the sysprepped VM: start over
- Sysprep errors mentioning setupact.log: update to the latest feature update, or remove the app named in the log and rerun:

```powershell
Get-AppxPackage *<AppName>* | Remove-AppxPackage
```

## Recovery environment USB (optional)

- Only in a W11 VM, never on the host
- Make a USB recovery drive (16 GB+, takes hours)
- Rename `ntoskrnl.exe` (take ownership + full control first) so the VM can't boot, it starts WinRE from the EFI partition
- Startup Repair usually fails, recover via Use a device > boot from the USB recovery drive (removes personal files, optional full clean)

## Diskpart and Disk Management

- Disk 1 (50 GB): initialize as MBR, 5 NTFS partitions. Partitions 3 and 4 become logical drives in an extended partition (MBR max 4 primary)
- Disk 2: initialize as GPT, 5 partitions, no extended/logical needed
- Explorer shows no difference, but the partition type matters for troubleshooting

```
diskpart
help                                  # built-in help, e.g. help list disk
list disk
select disk 2
list partition
clean                                 # removes all partitions on the selected disk
create partition primary size=5120    # 5 GB
format fs=ntfs quick compress
assign letter=X
```

## Sysinternals via winget

```
winget search sysinternals
winget install --id Microsoft.Sysinternals.Suite
```

## Process Monitor (procmon)

Captures file system, registry, process/thread and network activity.

Boot logging:

- Options > Enable Boot Logging > restart > open procmon, save and open the trace
- Filter > Enable Advanced Output clears the default filters
- ntoskrnl.exe runs as NT AUTHORITY\SYSTEM (verify)
- Process right before winlogon.exe: csrss.exe of the same session, both started by smss.exe (verify)

Strange events (proxy setting appearing):

- Proxy settings: `inetcpl.cpl` > Connections > LAN settings
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings` (ProxyEnable, ProxyServer)
- Filter: Operation is RegSetValue, Path contains ProxyServer > capture > change the proxy > stop > the Process Name column shows the culprit
- Remote monitoring of a user's client: psexec

## Task Manager (on the host)

- Top 5 CPU processes: Details tab, add the Publisher column
- CPU graph per core: Performance > CPU > right-click > Change graph to Logical processors
- Fewer logical processors than 2x cores: hybrid CPU, performance cores have hyperthreading, efficiency cores don't
- Startup apps: disable unnecessary ones
- Browser location: Details > right-click > Open file location. Memory per tab: browser's own task manager (Shift+Esc)

## Process Explorer

- File > Show Details for All Processes (runs as admin)
- View > Update Speed > 5 seconds
- Options > Configure Colors > Protected Processes
- Columns: User Name, Version, Status, VirusTotal
- Notepad: parent is explorer.exe. Window > Bring to Front. Check VirusTotal
- Space = pause, F5 = refresh: new processes green, killed ones red
- Killing explorer.exe tree: taskbar and desktop disappear. File > Run > explorer.exe brings it back
- Lower pane (Ctrl+D DLLs, Ctrl+H handles): add Version, Verified Signer, Autostart Location, VirusTotal
- Firefox: check mozglue.dll (VirusTotal, company)
- Process properties:
  - Image: version, build time, Verify (signature), DEP, CFG
  - Security: access token (user SID, groups, privileges)
  - TCP/IP: open connections
- svchost: Services tab shows the services hosted in that process
- Network columns: Network Receive/Send Bytes and their Delta versions for real-time load

## MsConfig

- `msconfig` > Boot > Boot log + OS boot information > reboot
- Log: `C:\Windows\ntbtlog.txt`, lists loaded and not loaded drivers in boot order, compare with the procmon boot trace
- General tab: diagnostic / selective startup for troubleshooting

## Windows Performance Recorder / Analyzer (optional)

- Windows ADK > Windows Performance Toolkit
- WPR: record a boot, save the trace, copy to the host
- WPA: startup time of Windows Store app and MsMpEng.exe (Defender)

## Client in the LAN

Static IP on a clean W11 VM (`ncpa.cpl` > adapter > IPv4):

| Setting | Value |
|---|---|
| IP | 192.168.153.x |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.153.1 (pfSense) |
| DNS | 192.168.153.1 (pfSense) |

- Don't trust the network icon, test with a website or `nslookup www.bing.com`
