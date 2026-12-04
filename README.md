# Rovo Release Page Assistant – User Guide

Rovo fills a release page from Jira in about 10 minutes. You copy the template, run two commands, and check the result.

## Worked example: Release 1.11

**Inputs:** PROJECT = BTFM · VERSION = 1.11 · RELEASE_TICKET = BTFM-13034

**Command 1** (fills most of the page):

```
Execute Release Doc Filler with PAGE = this page, PROJECT = BTFM, VERSION = 1.11, RELEASE_TICKET = BTFM-13034
```

**Command 2** (writes the Release Note):

```
Fill ONLY the "Release Note" table on this page by executing "Agent 06 – Release Note" with PROJECT = BTFM, VERSION = 1.11, RELEASE_TICKET = BTFM-13034. Use only wording found in Jira. Change nothing else.
```

**What you get:**

- Route to Live: 30 tasks, progress chart 25 Done / 1 In Progress
- Useful Links: BTFM-13034, BTFM-13054, BTFM-13040, BTFM-13044, CHG2971779
- Post-live support: YES (BTFM-13063), 2 weeks
- Release Note: 2 features, BTFM-13166 and BTFM-11952
- Components, Dependencies, Risks: marked TBC or "PO to confirm"

## How to use it

1. Open **Release Template v1.0** → **⋯** → **Copy**. Name it "Release VERSION – DRAFT" and click **Publish**.
2. Click **Edit**, open **Ask Rovo**, and paste Command 1 with your own values. Click **Update**.
3. Click **Edit** again and paste Command 2. Click **Update**.
4. Check every "TBC" and "(draft – PO to confirm)" cell, and fix what's wrong.
5. Rename the page (drop "DRAFT") and click **Update**.

## If something goes wrong

- Rovo shows ✅ but nothing changed → you weren't in **Edit** mode.
- Rovo summarises instead of running → start the command with **Execute**.
- Your changes disappeared → click **Update**; "Saved" is not published.

Questions: contact Aravind Ravi.
