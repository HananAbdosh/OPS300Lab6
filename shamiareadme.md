Read her Starter Atomics sheet, all 73 entries. Here is the set I picked and why.

## Five starter atomics

| # | Technique | Test | Name | Tactic | Why this one |
|---|---|---|---|---|---|
| 1 | T1036.003 | 7 | Masquerading - windows exe running as different windows exe | Defense Evasion | Renames a copy of a system binary. Easy to explain, almost no dependencies |
| 2 | T1053.005 | 1 | Scheduled Task Startup Script | Privilege Escalation | Persistence through a scheduled task |
| 3 | T1547.001 | 1 | Reg Key Run | Persistence | Simplest persistence there is |
| 4 | T1201 | 6 | Examine domain password policy - Windows | Discovery | Needs the domain, so it proves her lab is joined properly |
| 5 | T1105 | 7 | certutil download urlcache | Command and Control | Uses a built-in signed binary to pull a file |

I avoided the destructive ones on purpose. Do not use T1070.001 clearing the event logs, T1490 deleting backups, T1485 overwriting files, T1562.004 turning the firewall off, or T1078.001 enabling the Guest account. They would wreck her lab and none of them are needed.

## Run them on CLIENT01

Module already loaded in the same window. If you had to open a new PowerShell, import it again first.

Check the details for each before running, because that gives you the GUID and any dependencies you have to talk about in the report.

```powershell
Invoke-AtomicTest T1036.003 -TestNumbers 7 -ShowDetails
```

```powershell
Invoke-AtomicTest T1053.005 -TestNumbers 1 -ShowDetails
```

```powershell
Invoke-AtomicTest T1547.001 -TestNumbers 1 -ShowDetails
```

```powershell
Invoke-AtomicTest T1201 -TestNumbers 6 -ShowDetails
```

```powershell
Invoke-AtomicTest T1105 -TestNumbers 7 -ShowDetails
```

Then run them.

```powershell
Invoke-AtomicTest T1036.003 -TestNumbers 7
```

```powershell
Invoke-AtomicTest T1053.005 -TestNumbers 1
```

```powershell
Invoke-AtomicTest T1547.001 -TestNumbers 1
```

```powershell
Invoke-AtomicTest T1201 -TestNumbers 6
```

```powershell
Invoke-AtomicTest T1105 -TestNumbers 7
```

> **SCREENSHOT — figures 11 to 15 — one per test** — each showing the `Executing test:` line and the exit code. Name them `fig11_t1036`, `fig12_t1053`, `fig13_t1547`, `fig14_t1201`, `fig15_t1105`.

Then the log filtered to these five, which becomes the summary figure.

```powershell
Import-Csv $env:TEMP\Invoke-AtomicTest-ExecutionLog.csv | Where-Object {$_.Technique -in "T1036.003","T1053.005","T1547.001","T1201","T1105"} | Out-GridView
```

> **SCREENSHOT — figure 16 — `fig16_starter_atomics_log`**

Paste the outputs and tell me which ones returned an exit code other than 0. Then remote execution, then VECTR.
