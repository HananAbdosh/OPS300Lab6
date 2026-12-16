Four Logged. Fifth now.

## Test case 5

`CAMPAIGN ACTIONS` → **New Test Case**

```
Name          : T1201 Password Policy Discovery
Description   : Runs net accounts to list the local password policy, including lockout
                threshold, password length and history.
Organizations : SRA
Technique     : T1201
Phase         : Discovery
```

Save, then set:

1. Red Team → Attack Success **✓**
2. Blue Team → + Tools → **Sysmon** → Apply → Defense Outcome **Logged**
3. **TEST CASE COMPLETE**
4. Save

Then the last one is T1105, where the outcome is Blocked.
