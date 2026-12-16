Test case 2. Same flow as before.

## Create it

`CAMPAIGN ACTIONS` → **New Test Case**, then fill:

```
Name          : T1036.003 Masquerading
Description   : Rename System Utilities test 7, copies a Windows executable and renames
                it as another Windows executable so the process looks legitimate.
Organizations : SRA
Technique     : T1036.003
Phase         : Defense Evasion
```

Save.

## Then set the outcome

Open the test case and do the same three things:

1. **Red Team** section, click the green **✓** under Attack Success
2. **Blue Team** section, **+ Tools**, tick **Sysmon**, Apply, then set its Defense Outcome to **Logged**
3. Toggle **TEST CASE COMPLETE**

Then save.

Tell me once it shows Logged and we do the third one.
