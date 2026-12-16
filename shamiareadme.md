Both fixes worked. `powershell-yaml` 0.4.12 is installed, WinRM is running and automatic, and CLIENT01 has internet through its NAT adapter so `Install-Module` could reach the gallery.

Now we start the lab. Everything from here runs on **CLIENT01** in elevated PowerShell.

## Step 1 — load the module

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
```

```powershell
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force
```

No output means it loaded. If you get an error about `powershell-yaml` say so, because that would mean the module is installed but not visible to this session.

## Step 2 — list the tests for a technique

```powershell
Invoke-AtomicTest T1218.010 -ShowDetailsBrief
```

That is the command from Carrie's slides. T1218.010 is Regsvr32 and it is the technique she uses all through the local lab, so we use the same one.

> **SCREENSHOT — figure 1 — the ShowDetailsBrief output for T1218.010**

## Step 3 — full detail for the same technique

```powershell
Invoke-AtomicTest T1218.010 -ShowDetails
```

This one prints the GUID, the command lines, and the dependencies for each test. The GUID is what we need later, because the test number can change when the technique is updated but the GUID never does.

> **SCREENSHOT — figure 2 — the ShowDetails output showing test numbers, GUIDs and commands**

Paste the brief output of step 2 and tell me how many tests T1218.010 has.

## Two other things I still need

**On DC01**, tell me whether ART is installed there as well:

```powershell
Test-Path C:\AtomicRedTeam
```

**On Ubuntu**, the VECTR port mapping so we know the address later:

```bash
docker ps --format '{{.Names}}\t{{.Ports}}'
```

Send all four and we continue with actually running the tests.
