# Rovo Release Page Assistant – User Guide

## What is this

The Release Page Assistant uses Rovo to fill a release page in Confluence from Jira data. You run three Rovo commands (create the page, fill it, write the Release Note) and check the result. It takes about 10 minutes.

## What problem it solves

Today, each release page is built by copying and pasting from Jira: task lists, ticket links, change records and feature descriptions. That takes time and goes stale as tickets change.

The assistant reads Jira directly, so the page matches the current state of the release. In the 1.11 trial it left out a feature item that had been pulled from the release, which the hand-made page still showed.

## Before you start

- Access to the Confluence folder **Rovo Agent Test – Release Document assist**
- Rovo available in your Confluence
- These values for your release:

| Input | What it is | Example |
| --- | --- | --- |
| PROJECT | Jira project key | BTFM |
| VERSION | Release version, as in the release ticket title | 1.11 |
| LABEL | Optional label on the release ticket | RetirementReleaseTicket |
| RELEASE_TICKET | The release ticket's key; Rovo finds it in Step 1 | BTFM-13034 |
| PARENT_PAGE | Link to a **published** page the new page goes under (no `edit-v2` or `draftShareId` in it) | Link to your Release Demo page |

## Step-by-step guide

The example uses Release 1.11. Replace the values with your own.

**Step 1 – Create the page.** In Rovo chat, paste:

```
Execute Release Doc Orchestrator v2 with PROJECT = BTFM, VERSION = 1.11, LABEL = RetirementReleaseTicket, PARENT_PAGE = [paste the parent page link]
```

If you leave inputs out, Rovo asks for them one by one (project, version, label, parent page), sometimes as a question card you can click. It then shows **"Ready to build: BTFM-13034: … · Parent page: …"** and waits. Reply **yes** and approve the copy. If a draft with that name already exists, Rovo offers "DRAFT 2" instead.

You should get a link to a new page, "Release 1.11 – DRAFT (Rovo)", with the blue banner headings, plus a "Next" line telling you to run the Filler.

*If the copy fails* ("Requested resource was not found", or a page without the blue banners): delete that page, then open **Release Template v1.0** → **⋯** → **Copy**, name it "Release 1.11 – DRAFT" and click **Publish**.

**Step 2 – Fill the page.** Open the new page from Rovo's link, click **Edit**, then open **Ask Rovo** from inside the editor and paste:

```
Execute Release Doc Filler with PAGE = this page, PROJECT = BTFM, VERSION = 1.11, RELEASE_TICKET = BTFM-13034
```

Rovo replies with a run log such as `macros ✅ · links ✅ · post-live ✅ · placeholders ✅` and "Remaining placeholders: none". Check the page in the editor, then click **Update**. You should see:

- Route to Live: 30 tasks, progress chart 25 Done / 1 In Progress
- Useful Links: BTFM-13034, BTFM-13054, BTFM-13040, BTFM-13044, CHG2971779
- Post-live support: YES (BTFM-13063), 2 weeks
- Components, Dependencies, Risks: TBC or "PO to confirm"

**Step 3 – Write the Release Note.** Click **Edit** again, open **Ask Rovo**, and paste:

```
Fill ONLY the "Release Note" table on this page by executing "Agent 06 – Release Note" with PROJECT = BTFM, VERSION = 1.11, RELEASE_TICKET = BTFM-13034. Use only wording found in Jira. Change nothing else.
```

Click **Update**. You should see 2 features: BTFM-13166 and BTFM-11952.

**Step 4 – Review.** Check every "TBC" and "(draft – PO to confirm)" cell. Fix anything wrong, then rename the page without "DRAFT" and click **Update**.

**Optional – Quality check.** Ask Rovo: `Execute "Agent 07 – QC Inspector" with PAGE = this page, RELEASE_TICKET = BTFM-13034`. It reports problems such as missing tasks or empty links but doesn't fix them.

**If something goes wrong**

- Rovo shows ✅ but nothing changed → you weren't in **Edit** mode.
- Rovo summarises instead of running → start the command with **Execute**.
- Your changes disappeared → click **Update**; "Saved" is not published.

Questions: contact Aravind Ravi.
