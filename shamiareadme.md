**Yes. That is figure 17.**

> **SCREENSHOT — figure 17 — `fig17_remote_execution`** ✅

It shows `[CLIENT01]:` at the prompt, the module import succeeding, and T1218.010 test 3 running with exit code 0. That is the whole remote execution requirement.

Type `Exit-PSSession` to come back to DC01, then we do the last part.

## VECTR on Ubuntu

Open the browser on Ubuntu and try:

```
https://sravectr.internal:8081/vectr/
```

A certificate warning will appear, click through it. If it loads, log in. If the page does not load, run this on Ubuntu and send it to me:

```bash
docker ps --format '{{.Names}}\t{{.Ports}}'
```

## If you do not know the VECTR login

Then on Ubuntu:

```bash
docker exec vectr-vectr-postgres-1 psql -U vectr -d vectr -c "select username, email from auth.app_user;"
```

That shows the account. If the table is not found, run `\dt *.*` rather than guessing. Send me the username and I will give you the one line password reset.

## What happens once you are in

Create a new assessment and a campaign named something like `Discovery to Persistence`, then add the tests you ran as test cases with outcome Logged. That is the same as the Lab 6 requirement, and it is one of the two pieces left before the write up.
