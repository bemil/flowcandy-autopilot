---
name: "plan-calendar"
description: "Plan a FlowCandy Autopilot client's monthly email campaign calendar for the success manager to approve. Use for \"plan calendar for [client] for [month]\" or when next month's campaigns need planning."
---

# Plan calendar

Draft one month of campaigns for a client: dates, campaign types, audiences, offers and the reason for each send. The operator approves it before anything is briefed.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine plans, writes, designs and builds emails, and a human operator (the success manager) approves at every gate. The engine knows only what is in the client's folder.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

Each client folder holds 1 Context (core), 2 Design system, 3 Products and assets, 4 Snapshot, a Sources folder and a Briefs folder with one subfolder per month, named YYYY-MM.

## When to use

- Each month, to plan the following month's campaigns.
- When the operator says "plan calendar for [Client] for [month]".
- When an approved calendar needs re-planning because the client changed a launch, offer or date.

Do not use it to write briefs or copy. That is `write-brief-and-copy`.

## Instructions

### Input

The client and the month. Optional, and worth asking for once if missing: how many sends, fixed dates from the client (launches, sales, events), and anything to avoid.

### Steps

1. **Check.** Find the client's folder. Open "[Client] · 4 Snapshot". If its Pulled date is more than 30 days old, run the `refresh-snapshot` skill first. If that skill isn't available, tell the operator and carry on.
2. **Read.** Read file 1 (goals, offer rules, Always and never rules), file 3 (products, launches, what is in stock) and file 4 (cadence, audiences that worked, top campaigns, same period last year, Coming up, Feedback log). Read last month's calendar in the Briefs folder and the latest Lifecycle review if there is one.
3. **Frame the month.** Settle these before choosing sends:
   - how many sends: the operator's number, or the client's usual cadence from the Snapshot
   - the goal for the month, from file 1
   - fixed dates: the client's launches and sales, and the holidays that matter to this brand
   - how many sends may carry an offer, within the client's offer rules
4. **Draft.** Fill `references/calendar-template.md`, one row per send, plus two or three alternates the operator can swap in.
5. **Check your own work.**
   - Every offer is allowed by file 1. Every product exists in file 3.
   - Every segment named is a real segment from the Snapshot.
   - No Always or never rule is broken, and nothing in the Feedback log is ignored.
   - Sends are spaced sensibly, and offer emails are not back to back unless they are one sequence.
   - Themes don't repeat last month's.
   - Every row has a reason that names a client goal, a number from the Snapshot or a fixed date.
6. **Save and stop.** Create the month's subfolder in Briefs if it isn't there. Save the calendar as a Google Doc named "[Client] · Calendar · YYYY-MM". Show the sends as a table in the chat with the link and your questions. Ask for changes or "approved".
7. **Approve.** Make the changes the operator asks for. When they reply "approved", fill "Approved by" and the date at the top of the calendar. Tell them the next step is `write-briefs-and-copy-batch`.

### Ground rules

- Plan what to send, to whom, when and why. Write no angles, subject lines, copy or design direction.
- Never invent an offer, a discount or a launch. If the month needs one that the files don't show, ask.
- A send with no reason does not go in the calendar.
- Never change anything in Klaviyo. This skill does not create campaigns.
- Write for a model that will read this calendar cold: plain language, complete rows, no references to this conversation.

## Data and access

- Google Drive: read the client folder, create the month subfolder and the calendar doc.
- Klaviyo: not needed directly. The numbers come from the Snapshot.
- Depends on the `refresh-snapshot` skill when the Snapshot is stale.

## Files

- `references/calendar-template.md`: the calendar layout and what goes in each column.

Deeper knowledge to attach later: `director/calendar-and-cadence.md`, `director/campaign-types.md`, `director/offers.md`, `director/seasonal.md` and the vertical cards in "Bot brains v2" in the Autopilot Drive folder.
