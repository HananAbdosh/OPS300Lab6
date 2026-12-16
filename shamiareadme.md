Last one.

## Test case 6

`CAMPAIGN ACTIONS` → **New Test Case**

```
Name          : T1105 Certutil Download
Description   : Certutil download using urlcache, attempts to download a file from a
                remote URL. Blocked by Windows Defender with access denied.
Organizations : SRA
Technique     : T1105
Phase         : Command and Control
```

Save, then in the test case:

1. Red Team → **Attack Success**, click the **✗** this time, not the tick
2. Blue Team → + Tools → **Sysmon** → Apply → Defense Outcome **Blocked**
3. **TEST CASE COMPLETE**
4. Save

The outcome pill should read **Blocked**, which is the honest result since Defender stopped the download.

Once it is in, the campaign table is complete with five Logged and one Blocked. Then we take the campaign screenshot again and write the report.
