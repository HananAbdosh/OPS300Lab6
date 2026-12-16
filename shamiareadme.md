No, retake it. That is not the remote execution screenshot.

Look at the prompt: `PS C:\Users\Administrator>`. That is still **DC01**. And the `whoami` output says `spr320\administrator`. Also `Import-Module C:\AtomicRedTeam\...` failed, which confirms you are on DC01 because the module path does not exist there. The commands ran locally on the domain controller, not on CLIENT01.

## Correct procedure on DC01

```powershell
Enter-PSSession -ComputerName 192.168.56.11 -Credential spr320\Administrator
```

After that the prompt must change to:

```
[CLIENT01]: PS C:\Users\Administrator\Documents>
```

If it does not show `[CLIENT01]:`, the session did not start. Tell me the error instead of continuing.

Then inside the session:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
```

```powershell
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force
```

```powershell
Invoke-AtomicTest T1218.010 -TestNumbers 3
```

I picked T1218.010 test 3 because we already know it works on CLIENT01. Use it rather than T1033, which failed on a missing `computers.txt` file.

> **SCREENSHOT — figure 17 — `fig17_remote_execution`** — the `[CLIENT01]:` prompt, the successful import, and the test running.

Then `Exit-PSSession`.

The important thing is the prompt prefix. Without `[CLIENT01]:` it is not remote.
