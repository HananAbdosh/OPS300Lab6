Three in, all Logged. Fourth now.

## Test case 4

`CAMPAIGN ACTIONS` → **New Test Case**

```
Name          : T1547.001 Registry Run Key
Description   : Reg Key Run, adds an Atomic Red Team entry to the HKCU Run key so it
                executes at user logon.
Organizations : SRA
Technique     : T1547.001
Phase         : Persistence
```

Save, then set:

1. Red Team → Attack Success **✓**
2. Blue Team → + Tools → **Sysmon** → Apply → Defense Outcome **Logged**
3. **TEST CASE COMPLETE**
4. Save

Then 5 is T1201 Discovery, and 6 is T1105 with Blocked.
