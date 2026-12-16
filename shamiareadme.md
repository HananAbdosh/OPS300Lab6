Only one screenshot needs a command, the optional custom log one.

## Custom log file evidence

On **CLIENT01** in elevated PowerShell:

```powershell
Test-Path C:\AtomicRedTeam\mylog.csv
```

```powershell
Get-Content C:\AtomicRedTeam\mylog.csv
```

> **SCREENSHOT — figure 10 (second image) — `fig10b_custom_log`** — the Test-Path result and the CSV contents. If the file exists this proves the ExecutionLogPath actually wrote it.

If `Test-Path` returns False the file was not saved, tell me and we leave the current wording as it is.

## VECTR status — no command

That one is not a PowerShell job, it is inside VECTR. Open each test case, go to the **Red Team** section, and where it says `Attack Status: Not Performed` click the **▶** button and then the **⏹** button. Check the first one actually changes the Status column before doing the rest.

Then:

> **SCREENSHOT — figure 26 — `fig26_vectr_v2`** — the campaign table once the statuses read Performed.

## Nothing else needs retaking

The other figures were marked suitable in the checklist, and Figure 24 is called out as particularly important, so remote execution stays as it is.
