**The remote session worked.** Look at the prompt:

```
[CLIENT01]: PS C:\Users\Administrator\Documents>
```

That is the proof for figure 17. The only problem now is the module.

## Why it failed

`powershell-yaml` was installed with `-Scope CurrentUser` while logged in as `client01\labuser`. The remote session runs as `spr320\Administrator`, so it looks in a different module folder and cannot see it.

## Fix inside the same session

```powershell
Install-Module powershell-yaml -Scope AllUsers -Force -AllowClobber
```

Then:

```powershell
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force
```

```powershell
Invoke-AtomicTest T1218.010 -TestNumbers 3
```

`-Scope AllUsers` puts it where every account on CLIENT01 can load it, including the one the remote session uses.

> **SCREENSHOT — figure 17 — `fig17_remote_execution`** — needs the `[CLIENT01]:` prompt, the successful import, and the test running all in one frame.

## If Install-Module complains

About an untrusted repository, run this first in the session then repeat:

```powershell
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
```

Tell me what happens and then we go to VECTR.
