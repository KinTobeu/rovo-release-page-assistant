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
| RELEASE_TICKET | The release ticket's key (title "Release VERSION", label RetirementReleaseTicket) | BTFM-13034 |
| PARENT_PAGE | Link to a **published** page the new page goes under (no `edit-v2` or `draftShareId` in it) | Link to your Release Demo page |

## Step-by-step guide

The example uses Release 1.11. Replace the values with your own.

**Step 1 – Create the page.** In Rovo chat, paste:

```
Execute Release Doc Orchestrator v2 with PROJECT = BTFM, VERSION = 1.11, LABEL = RetirementReleaseTicket, PARENT_PAGE = [paste the parent page link]
```

If you leave inputs out, Rovo asks for them, sometimes as a question card. It then shows "Ready to build: BTFM-13034 …". Reply **yes** and approve the copy. You should get a new page, "Release 1.11 – DRAFT (Rovo)", with the blue banner headings.

*If the copy fails* ("Requested resource was not found", or a page without the blue banners): delete that page, then open **Release Template v1.0** → **⋯** → **Copy**, name it "Release 1.11 – DRAFT" and click **Publish**.

**Step 2 – Fill the page.** Click **Edit**, open **Ask Rovo**, and paste:

```
Execute Release Doc Filler with PAGE = this page, PROJECT = BTFM, VERSION = 1.11, RELEASE_TICKET = BTFM-13034
```

When Rovo finishes, click **Update**. You should see:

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

**If something goes wrong**

- Rovo shows ✅ but nothing changed → you weren't in **Edit** mode.
- Rovo summarises instead of running → start the command with **Execute**.
- Your changes disappeared → click **Update**; "Saved" is not published.

Questions: contact Aravind Ravi.
