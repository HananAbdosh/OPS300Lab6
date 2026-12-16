Both `-ShowDetailsBrief` and `-ShowDetails` worked.

**T1218.010 has 5 tests.** From the output:

```
Test 1  449aa403-6aba-47ce-8a37-247d21ef0306   Regsvr32 local COM scriptlet execution
Test 2  c900c4ef-8a96-4794-a75b-3d3a5e6f2a36   Regsvr32 remote COM scriptlet execution  (blocked by Defender)
Test 3  0-68b4aa3ab37b...                      Regsvr32 local DLL execution
Test 4  ...                                    Regsvr32 Registering Non DLL
Test 5  ...-af16-c6994cdf029f                  Regsvr32 /n to prevent DllRegisterServer
```

Also confirmed: **ART is installed on DC01 too**, `Test-Path` returned True. That is useful, because remote execution can go either direction.

## Small correction

The `docker ps` command was run on **DC01** (Windows), not Ubuntu. That is why it said "failed to connect to the docker API". It belongs in the Ubuntu terminal, so run it there when you get a chance.

## Now run the tests — Step 4

We follow Carrie's local lab exactly.

```powershell
Invoke-AtomicTest T1218.010 -TestNumbers 2,3
```

Test 2 is the remote COM scriptlet and **expected to fail** because Windows Defender blocks it. Test 3 is the local DLL execution and should succeed. That failure is not a mistake, it is the example from the lab, and it goes in the report as a detection point.

> **SCREENSHOT — figure 3 — `fig03_test_numbers`** — the output of running tests 2 and 3 by number, ideally showing the Defender block message if one appears.

## Step 5 — run the same two by name

```powershell
Invoke-AtomicTest T1218.010 -TestNames "Regsvr32 remote COM scriptlet execution", "Regsvr32 local DLL execution"
```

> **SCREENSHOT — figure 4 — `fig04_test_names`**

## Step 6 — run the whole technique

```powershell
Invoke-AtomicTest T1218.010
```

That runs all five tests in one command, which is the point from Carrie's doc.

> **SCREENSHOT — figure 5 — `fig05_all_tests`**

## Step 7 — run one by GUID

```powershell
Invoke-AtomicTest T1218.010 -TestGuids 449aa403-6aba-47ce-8a37-247d21ef0306
```

> **SCREENSHOT — figure 6 — `fig06_test_guid`**

Paste the outputs of steps 4 to 7, and tell me which of them printed errors. Then we do the timeout, the custom path, the execution log, the starter atomics, remote execution and VECTR.

Keep the screenshots named exactly as above so they line up when I put the PDF together.
