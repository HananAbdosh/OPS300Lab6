All four captured. Those outputs are exactly right.

> **SCREENSHOT — figure 3 — `fig03_test_numbers`** ✅
> **SCREENSHOT — figure 4 — `fig04_test_names`** ✅
> **SCREENSHOT — figure 5 — `fig05_all_tests`** ✅
> **SCREENSHOT — figure 6 — `fig06_test_guid`** ✅

## What the exit codes mean for the report

These matter because they go in the write up.

| Result | Exit code | Meaning |
|---|---|---|
| Test 1 local COM scriptlet | 5 | Access denied, Windows Defender blocked it |
| Test 2 remote COM scriptlet | exception | "Access is denied" from Win32, Defender blocked it |
| Test 3 local DLL execution | 0 | Success |
| Test 4 Registering Non DLL | 3 | Path not found, the DLL it expects is not on disk |
| Test 5 DllRegisterServer | 0 | Success |

So of the five tests, two ran cleanly, two were blocked by Defender and one failed because its file dependency was missing. That is a realistic result and worth writing down, because it shows the difference between an attack that works and an attack that gets blocked.

## Next — the remaining options from Carrie's doc

**Figure 7 — custom atomics folder**

```powershell
Invoke-AtomicTest T1218.010 -TestNumbers 3 -PathToAtomicsFolder C:\AtomicRedTeam\atomics
```

> **SCREENSHOT — figure 7 — `fig07_path_to_atomics`**

**Figure 8 — timeout**

```powershell
Invoke-AtomicTest T1218.010 -TestNumbers 1 -TimeoutSeconds 15
```

> **SCREENSHOT — figure 8 — `fig08_timeout`**

**Figure 9 — the execution log**

```powershell
Import-Csv $env:TEMP\Invoke-AtomicTest-ExecutionLog.csv | Out-GridView
```

Using `Import-Csv` gives you proper columns. Sort by time so today's runs are at the top.

> **SCREENSHOT — figure 9 — `fig09_execution_log`**

**Figure 10 — custom log path**

```powershell
Invoke-AtomicTest T1218.010 -TestNumbers 3 -ExecutionLogPath 'C:\AtomicRedTeam\mylog.csv'
```

> **SCREENSHOT — figure 10 — `fig10_log_path`**

Paste the outputs and tell me if any of them error. Then we pick the starter atomics.
