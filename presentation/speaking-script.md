# Speaking script – ReleaseDoc Orchestrator and RTL Automator

Lines in *italics* are notes for you only. Don't read them aloud.
Speak slowly. The empty space is your pause: more space means a longer pause.

---

&nbsp;

## 1. Title
*Look at the room before you start talking.*

"Hands up if you've ever copy-pasted a release page from Jira."

&nbsp;

&nbsp;

*⏸ 2 sec, let the hands go up*

&nbsp;

&nbsp;

"I'm Aravind, and I got tired of doing that. So I built something."

&nbsp;

## 2. The problem
*The page fills with pasted text, then goes grey.*

"Every release, someone copies data from Jira into Confluence. It takes ages, and by the next morning it's already out of date."

&nbsp;

&nbsp;

*⏸ 2 sec, let the stamp land*

&nbsp;

&nbsp;

"And we do the same work again, every single release."

&nbsp;

## 3. The idea
"So what if the page could fill itself?

&nbsp;

*⏸ 1 sec*

&nbsp;

Each Confluence page holds one set of instructions, and Rovo just follows them. No Rovo Studio, no code."

&nbsp;

*⏸ 1 sec*

&nbsp;

"Just pages."

&nbsp;

## 4. It asks before it acts
*Let the question cards play while you talk.*

"I type one line. It doesn't guess. It asks me which project, which version, and where to put the draft.

If it can't find something, it tells me exactly what failed and asks again.

And nothing gets built until I say yes. It always copies one locked template, every time."

&nbsp;

## 5. How it works – the factory
*This is your star slide. Slow down, and point at each station as you name it.*

"Think of it like a factory.

&nbsp;

*⏸ 1 sec*

&nbsp;

The template is the mould. It keeps the layout.
Each agent is a station. One finds the release ticket, one adds the useful links, one does the route to live tasks, one does post-live support, and one fills the placeholders.
The orchestrator is the manager. It runs the stations in order.

At the end, the QC inspector checks everything against Jira, and I give the final tick."

&nbsp;

## 6. The 3 laps
"It runs in three laps.

First, build: the orchestrator copies the template.
Then fill: the filler completes the page, in Edit mode.
Last, the release note: Agent 06 writes one row per feature."

&nbsp;

## 7. Live demo
"Let's run it for real, on B-T-F-M 13034. Watch the sections fill."

*Type:* `Run Release Doc Orchestrator v2 with RELEASE_TICKET BTFM-13034`
*Answer the question cards, say yes, then run the Filler.*

*If it's slow:* "It's checking Jira, give it a second."
*If it stops after an approval:* "It pauses after each approval, so I just tell it to carry on."
*Keep a screenshot of a finished page open in another tab, in case of trouble.*

&nbsp;

## 8. Results
*Let the 9 count up, then speak.*

"All nine sections filled. The layout is kept.

And it was more up to date than the manual page, because it left out the items that had been pulled from the release."

&nbsp;

&nbsp;

*⏸ 2 sec, let the number sit*

&nbsp;

&nbsp;


&nbsp;

## 9. Gotchas
"A few things I learned.

Use Edit mode for the fill lap.
Rovo stops after approvals, so you continue after each pause.
'Updated just now' tells you the page changed. It doesn't prove every detail is right.
So always check every TBC and draft cell."

&nbsp;

## 10. Limits and next steps
"It still needs a human. Someone has to review it.

&nbsp;

*⏸ 1 sec*

&nbsp;

Naming differs between releases, and that confuses it sometimes.

So my proposal is a standard Feature description template. If the input is cleaner, Agent 06 writes better notes."

&nbsp;

## 11. Next version
*The release page appears, then the plus, then the Scope page, then the three children.*

"Here's what's coming next.

&nbsp;

*⏸ 1 sec*

&nbsp;

The release page stays exactly as it is. Next to it, we add a Scope page, and under the Scope page: Production Deployment, Go/No-Go and Service Intro.

Same factory, same stations, just a bigger order."

&nbsp;

*⏸ 1 sec*

&nbsp;

"Stay tuned."

&nbsp;

## 12. Key takeaways
"Three things to remember.

Work: it saves repetitive work.
Data: the data comes live from Jira.
Control: humans stay in control."

&nbsp;

## 13. Not just for engineers
*Say this from the heart. It's your why.*

"Engineers have loads of ways to fix their own problems. We can build a tool in an afternoon.

But POs, line managers, release managers, technical managers and the business side, the people running the day-to-day, don't get that help as often.

That's what I want to change.

&nbsp;

*⏸ 1 sec*

&nbsp;

 Along with the engineering side, I want to use AI to make your daily work easier."

&nbsp;

## 14. Your turn to drive
"This whole thing started as one idea from our PO.

So now it's your turn. What's slowing your team down?

Tell me three things: what the task is, how often you do it, and how long it takes."

&nbsp;

&nbsp;

&nbsp;

&nbsp;

*⏸ wait 5 to 10 sec, silence is fine*

&nbsp;

&nbsp;

&nbsp;

&nbsp;


*Type each idea into the board as people talk.*

"Thank you. Happy to take questions."
