Good. Her setup is in better shape than I expected. Here is the verdict.

## Ready

| VM | What is confirmed |
|---|---|
| CLIENT01 | Windows 11, joined to spr320.test, secure channel true, ART at `C:\AtomicRedTeam`, `Invoke-AtomicRedTeam.psd1` present, atomics folder present, **354 technique folders** |
| DC01 | Windows Server 2022, domain spr320 with DNS root spr320.test, WinRM running automatic, **2494 users** from BadBlood |
| Ubuntu | 24.04 LTS, 192.168.56.20, pings both Windows VMs, resolves spr320.test through 192.168.56.10, Docker running, **all 7 VECTR containers up** |

## Three gaps to fix before we start

**1. CLIENT01 execution policy is the default.** All scopes show Undefined, which on a Windows client means `Restricted`. The module will refuse to load, exactly like it did on your PC.

**2. `powershell-yaml` is not installed on CLIENT01.** That `Get-Module -ListAvailable powershell-yaml` returned nothing. `Invoke-AtomicRedTeam` lists it as a required module, so `Import-Module` will fail until it is there. This is why Lab 6 has NOTE 1 about installing it.

**3. WinRM is stopped on CLIENT01.** It is Running on DC01, but Stopped on CLIENT01. Without it you cannot demonstrate remote execution from DC01, and that is a marked requirement.

The Ubuntu one is fine. No impacket, but we do not need it because PowerShell remoting between the two Windows machines does the job.

## Fix all three on CLIENT01

Run in an **elevated** PowerShell.

First check it has internet, because `Install-Module` needs to reach PowerShell Gallery.

```powershell
Test-NetConnection www.powershellgallery.com -Port 443
```

If `TcpTestSucceeded` is True, continue.

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
Install-Module powershell-yaml -Scope CurrentUser -Force -AllowClobber
Enable-PSRemoting -Force -SkipNetworkProfileCheck
```

Then verify.

```powershell
Get-Module -ListAvailable powershell-yaml | Select Name,Version
Get-Service WinRM | Select Name,Status,StartType
Test-NetConnection localhost -Port 5985
```

You want the module listed with a version, WinRM showing `Running` and `Automatic`, and the port test returning True.

## If CLIENT01 has no internet

Then `Install-Module` will fail and we copy the module by hand instead. Tell me and I will give you the manual route. Same applies if `Enable-PSRemoting` complains about the network profile.

## One more check while you are there

On **DC01** run this, because I do not know yet whether she installed ART there as well.

```powershell
Test-Path C:\AtomicRedTeam
```

And on **Ubuntu** this, so I know which port VECTR is on.

```bash
docker ps --format '{{.Names}}\t{{.Ports}}'
```

## What happens after that

Once those three are fixed we do Lab 6 in this order.

1. Carrie's local lab commands, by number, by name, by GUID, whole technique, `-ShowDetails`, `-ShowDetailsBrief`
2. `-PathToAtomicsFolder`, `-TimeoutSeconds`, `-ExecutionLogPath`
3. The execution log and how to read it
4. Four or five tests from her Starter Atomics sheet
5. Remote execution from DC01 to CLIENT01
6. Log everything in VECTR
7. The five explanations per technique for the report

Paste the results of those checks and we start.
