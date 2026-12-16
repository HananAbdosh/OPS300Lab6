Not yet. Four of the five worked; T1105 certutil was blocked by Defender with the same "Access is denied" error. That is a good result to write up.

> **SCREENSHOT — figures 11 to 16** ✅ all six

| Test | Result |
|---|---|
| T1036.003-7 Masquerading | exit 0 ✅ |
| T1053.005-1 Scheduled Task | exit 0, both tasks created ✅ |
| T1547.001-1 Reg Key Run | exit 0 ✅ |
| T1201-6 Password policy | exit 0, pulled the policy ✅ |
| T1105-7 certutil download | Access denied, Defender blocked ❌ |

## Two things left

### Remote execution — required for the mark

Do this on **DC01**, elevated PowerShell, as `spr320\Administrator`.

```powershell
Enter-PSSession -ComputerName 192.168.56.11
```

If it asks for credentials, use the domain Administrator. The prompt should change to `[CLIENT01]: PS ...`, which proves you are now driving CLIENT01 from DC01.

Then inside that session:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force
Invoke-AtomicTest T1033 -TestNumbers 1
```

> **SCREENSHOT — figure 17 — `fig17_remote_execution`** — the `[CLIENT01]:` prompt, the module import, and the test running. That one screenshot proves remote execution.

Then type `Exit-PSSession` to come back to DC01.

### VECTR — required for the mark

On **Ubuntu**, first show me the port:

```bash
docker ps --format '{{.Names}}\t{{.Ports}}'
```

Then in the Ubuntu browser open VECTR and log in. If you do not know the password, tell me and I will give you the reset like before.

Once you are in, we create the campaign and log these eight atomics.

Tell me when the remote session works and send the Ubuntu port output.
