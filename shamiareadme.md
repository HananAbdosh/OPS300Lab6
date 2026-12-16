I read both files. Here is what Lab 6 requires, what her three VMs need, and the checks to confirm each VM is ready.

## What Lab 6 actually requires

| Requirement | Where it comes from |
|---|---|
| `Invoke-AtomicRedTeam` loaded, atomics folder present | Getting Started Guide |
| Run tests locally by number, by name, by GUID | Carrie's local lab |
| Run a whole technique with all its tests | Carrie's local lab |
| `-ShowDetailsBrief` and `-ShowDetails` | Slides |
| Custom `PathToAtomicsFolder` | Carrie's local lab |
| `-TimeoutSeconds` | Carrie's local lab |
| Execution log read with `Invoke-AtomicTest-ExecutionLog.csv` | Slides and Carrie |
| Custom `ExecutionLogPath` | Carrie's local lab |
| A set of tests from the Starter Atomics spreadsheet | Lab task |
| Show ART run **remotely** | Lab task |
| Log the activity in **VECTR** | Lab task and Assignment 3 note |
| For each test explain five things | Lab task |
| Note the use of PowerShell for running and checking results | Lab task |

The five explanations per script are the biggest marking item. What each step does, what dependencies it needs, what it achieves for the attacker, what kill chain stage it is, and what the attacker needs beforehand including the permission level and what kind of user has it.

## The three VMs and what each needs

```
DC01     192.168.56.10   Windows Server 2022   domain spr320.test
CLIENT01 192.168.56.11   Windows 11
Ubuntu   192.168.56.20   Ubuntu 24.04
```

**CLIENT01** is the main one. It needs ART installed at `C:\AtomicRedTeam`, execution policy allowing scripts, PowerShell remoting enabled, and it must be joined to spr320.test with a working trust.

**DC01** needs WinRM enabled if you want to run ART from it to CLIENT01, and it is the DNS server for the domain tests.

**Ubuntu** replaces your Kali. It needs Docker for VECTR, and something for remote execution, which is either impacket from Ubuntu or PowerShell remoting from one Windows box to the other.

## Checks to run now

**On CLIENT01** in PowerShell as Administrator

```powershell
whoami
hostname
(Get-CimInstance Win32_OperatingSystem).Caption
Get-ExecutionPolicy -List
Test-ComputerSecureChannel -Verbose
Test-Path C:\AtomicRedTeam
Test-Path C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1
Test-Path C:\AtomicRedTeam\atomics
(Get-ChildItem C:\AtomicRedTeam\atomics -Directory | Measure-Object).Count
Get-Module -ListAvailable powershell-yaml | Select Name,Version
Get-Service WinRM | Select Name,Status,StartType
nltest /dsgetdc:spr320.test
```

**On DC01**

```powershell
hostname
(Get-CimInstance Win32_OperatingSystem).Caption
Get-ExecutionPolicy -List
Test-Path C:\AtomicRedTeam
Get-Service WinRM | Select Name,Status,StartType
Get-ADDomain | Select Name,DNSRoot,NetBIOSName
(Get-ADUser -Filter * | Measure-Object).Count
```

**On Ubuntu**

```bash
lsb_release -a
ip -br a
cat /etc/hosts
ping -c 2 192.168.56.10
ping -c 2 192.168.56.11
nslookup spr320.test 192.168.56.10
which python3 pip3
python3 -c "import impacket; print('impacket ok')" 2>/dev/null || echo "no impacket"
docker --version
docker ps --format '{{.Names}}\t{{.Status}}'
```

## What I am looking for in each output

**CLIENT01** is ready to start Lab 6 when it shows ART at `C:\AtomicRedTeam` with the atomics folder, `Invoke-AtomicRedTeam.psd1` present, the atomics count in the hundreds or thousands, a number of techniques in the atomics folder, `Test-ComputerSecureChannel` reporting true, and WinRM listed.

**DC01** is ready when it is the domain controller for spr320.test and WinRM is on.

**Ubuntu** is ready when it can ping both Windows machines, resolves spr320.test through 192.168.56.10, and has Docker running for VECTR.

## One important difference from yours

Your friend is on **192.168.56.0/24** with domain `spr320.test` and has Ubuntu instead of Kali. So every command I give you will use her addresses, her domain and her Ubuntu paths.

Paste me the three outputs and I will tell you exactly which steps are missing before we start the lab.
