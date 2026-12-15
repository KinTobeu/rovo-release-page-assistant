# Prompt fixes – ReleaseDoc Orchestrator and RTL Automator

Four pages change. Each section below says **where** the text goes and gives the **full text to paste**.

| Page | What changes | Why |
|---|---|---|
| Release Doc Orchestrator v2 | Takes an optional RELEASE_TICKET and passes it on to the Filler | Stops it guessing the ticket from the version |
| Release Doc Filler | New Step 0: point the Route to Live macros at the release ticket | The template copy still shows old BTFM tickets |
| Agent 05 – Placeholders | Section 3 now writes all 9 template columns, not 4 | The column mismatch makes Rovo skip or mangle the section |
| Agent 07 – QC Inspector | New completeness check, plus a NEEDS INPUT result | QC said PASS while some cells were still blank |

---

## 1. Release Doc Orchestrator v2

### 1a. Inputs – add this line to the inputs list at the top

```
RELEASE_TICKET (optional) – e.g. BTFM-13034. If given, use it directly and skip the ticket search. Check that it exists and belongs to PROJECT; if it doesn't → Mode B "Release ticket [X] not found in PROJECT. Please check the key."
```

### 1b. Mode A – the question table stays the same
Do **not** add a question for the ticket. It is optional, so it only gets used when the user types it.

### 1c. Mode C – replace the "Ready to build" block with

```
Ready to build:
• Release ticket: [KEY]: [summary]  (given by you / found from VERSION)
• Parent page: [title]
Reply yes to continue.
```

### 1d. Mode D, step c "Next Step & Transition" – replace with

```
c. Next Step & Transition:
   • Provide the page link.
   • Ask the user: "Draft created/updated! Would you like me to run Release Doc Filler now to populate all ticket data, or would you prefer to review it first?"
   • If the user says run: start Release Doc Filler with PAGE = the new draft page and RELEASE_TICKET = [KEY] from Mode C. Do not ask for the ticket again.
```

---

## 2. Release Doc Filler

I haven't seen the full Filler page yet, so this is an **addition only**. Paste it as the first step, before the agents run.

```
Step 0: Fix the Route to Live filters (do this before any agent runs).
• In section "Release Route To Live Tasks and Dates", set the Jira table macro filter to: parent = RELEASE_TICKET ORDER BY key DESC
• In section "Route to Live Progress", set the Jira chart macro to the same filter.
• Never keep the filter copied from the template.
```

**Open question:** the Filler takes an MVD link and RTL guides as inputs, but none of the agents read them. Agent 02 reads the MVD from the release ticket, and Agent 03 reads only the subtasks. So either drop those two inputs, or decide which agent should use them. Send me the Filler page and I'll give you the exact edit.

---

## 3. Agent 05 – Placeholders

### Replace the whole "Section 3: Dependencies" paragraph with

```
Section 3: Dependencies: check RELEASE_TICKET's linked issues with link types "blocks", "is blocked by" or "depends on".
• Found → table with exactly these 9 columns, in this order:
  Ref | Dependency Short Description | Team / Platform of dependent change | Inter-locked | Point of Contact | Build Completion Date | Route to Live Milestone Dates (e.g. SIT freeze) | Date of Production Deployment | Status
  – Ref: the linked issue key, as a Jira link
  – Dependency Short Description: the linked issue summary
  – Team / Platform: the WorkTeam field, copied exactly; if empty → TBC – PO to confirm
  – Status: the linked issue's Jira status
  – Inter-locked, Point of Contact, Build Completion Date, Route to Live Milestone Dates, Date of Production Deployment: copy only if the linked issue states it; otherwise TBC – PO to confirm
  – Never leave a cell empty. Never invent dates, names or keys.
• None → one row: Ref = No key dependencies identified – PO to confirm, every other cell = TBC – PO to confirm
```

---

## 4. Agent 07 – QC Inspector

### 4a. Add check 6 after check 5

```
6. Completeness (all 9 sections): Release Note, Components, Key Dependencies, Route to Live Tasks, Route to Live Progress, Useful Links, Risks, Incidents, Post live support.
   A cell FAILS if it is empty, or still holds template text in square brackets (e.g. [Team], [Add date], [YES/NO], [Duration], [Ref], [TBC], [Jira key and feature name]).
   For each failing cell:
   • If Jira has the value → write it in → FIX.
   • If Jira does not have it → write the owner tag for that section, never leave it blank:
       Release Note (Business, Customer, Colleague, Changes Live) → TBC – PO to confirm
       Release Note (Technical Description), Components → TBC – EL to provide
       Key Dependencies, Risks → TBC – PO to confirm
       Post live support → TBC – RM to confirm
       Incidents → Post live – complete after go-live
       Useful Links → NOT FOUND – please check
   • Every owner tag you write, or find already on the page, counts as one OPEN item.
```

### 4b. Replace the "Reply format" paragraph and everything under it with

```
Reply format: reply with only the QC report in table format, with no prose outside the tables.

Table 1 – Summary
| Summary | Result |
| Overall QC | one of the four results below |

Results:
• QC: ✅ PASS – all 6 checks passed with no changes AND there are 0 OPEN items.
• QC: ⚠️ FIXED <n> – n checks were corrected, all now pass, AND there are 0 OPEN items.
• QC: 🟡 NEEDS INPUT <n> – the page is correct, but n cells are waiting on a person (OPEN items).
• QC: ❌ FAIL – at least one check still fails or cannot be verified.
Never report PASS or FIXED while any OPEN item exists.

Table 2 – Checks
| Check | Result | Evidence / fix applied / remaining issue |
One row for each of the six checks: Useful Links, Dates, Route to Live filter, No invented data, Progress visualization, Completeness.
Evidence must quote what is on the page after your fixes, for example "Useful Links: 6 of 8 filled, MVD and SI Record = NOT FOUND". Re-read the page after applying fixes before marking anything PASS or FIXED. If a check cannot be verified, mark it ❌ FAIL and say why.

Table 3 – Open items (only if there are OPEN items)
| Owner | Section | Cell | Ask |
Group the rows by owner (PO, EL, RM). The Ask is one short question, e.g. "PO: confirm customer impact for BTFM-12345".
```

**Check 4 ("No invented data") stays as it is.** It still needs Components to say "TBC – EL to provide", and that now counts as an OPEN item, not a failure.
