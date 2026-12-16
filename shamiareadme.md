She already has VECTR with an assignment 3 assessment, so for Lab 6 we make a separate one and keep them apart.

## Step 1 — create the Lab 6 assessment

In that Testing menu, click **`+ Add an Assessment`** at the bottom left.

The template dialog will appear. Click **customize** rather than any industry template, then fill in:

```
Name        : SPR320 Lab 6 - Attack Emulation
Description : Atomic Red Team local and remote testing on CLIENT01 in the
              spr320.test domain. Techniques executed with Invoke-AtomicRedTeam
              and recorded for Lab 6.
```

Leave the template empty and leave every campaign checkbox unticked. Then Create.

> **SCREENSHOT — figure 18 — `fig18_vectr_assessment`**

## Step 2 — create the campaign

Open the Testing menu, select the new assessment, then click **`+ Add a Campaign`**.

```
Name        : Atomic Red Team Testing
Description : Six Atomic Red Team techniques run on CLIENT01, covering defence
              evasion, persistence, discovery and command and control. One test
              was blocked by Windows Defender.
```

Leave the pre-built variant list unticked. Save.

> **SCREENSHOT — figure 19 — `fig19_vectr_campaign`**

## Step 3 — add the six test cases

Inside the campaign, use `CAMPAIGN ACTIONS` then `New Test Case`, the same way as before. Add these six:

| Name | Technique | Phase | Outcome |
|---|---|---|---|
| T1218.010 Regsvr32 | T1218.010 | Defense Evasion | Logged |
| T1036.003 Masquerading | T1036.003 | Defense Evasion | Logged |
| T1053.005 Scheduled Task | T1053.005 | Persistence | Logged |
| T1547.001 Registry Run Key | T1547.001 | Persistence | Logged |
| T1201 Password Policy Discovery | T1201 | Discovery | Logged |
| T1105 Certutil Download | T1105 | Command and Control | Blocked |

Untick TBD and tick the outcome shown, then Save each time.

For T1105 pick **Blocked**, because Defender stopped it. That is worth recording, it is not a failure.

> **SCREENSHOT — figure 20 — `fig20_vectr_test_cases`**

Tell me when the six are in and we write the report.
