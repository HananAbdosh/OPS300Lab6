Both show Logged now. Yes, let us do the third.

## Test case 3

`CAMPAIGN ACTIONS` → **New Test Case**

```
Name          : T1053.005 Scheduled Task
Description   : Scheduled Task Startup Script, creates two scheduled tasks that run
                cmd.exe at logon and at startup to establish persistence.
Organizations : SRA
Technique     : T1053.005
Phase         : Persistence
```

Save, then open it and set:

1. Red Team → Attack Success **✓**
2. Blue Team → + Tools → **Sysmon** → Apply → Defense Outcome **Logged**
3. **TEST CASE COMPLETE** on
4. Save

Then the fourth is T1547.001 Registry Run Key.
