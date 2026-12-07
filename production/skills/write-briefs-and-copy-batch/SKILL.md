---
name: "write-briefs-and-copy-batch"
description: "Write briefs and copy for several emails on a FlowCandy Autopilot client's approved calendar in one run, with one review at the end. Use for \"write briefs and copy for [client] for [month]\" or a list of emails."
---

# Write briefs and copy for several emails

Run `write-brief-and-copy` for every email the operator names, without stopping between them, then check the set reads well as a month and ask for one review.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine plans, writes, designs and builds emails, and a human operator (the success manager) approves at every gate.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

Each email has one campaign doc in the client's `Briefs/YYYY-MM/` folder. The `write-brief-and-copy` skill defines how one is written. This skill only adds the batch handling.

## When to use

- A month's calendar has just been approved and all its emails need briefs and copy.
- The operator lists several emails, or says "write briefs and copy for [Client] for [month]".

For one email, use `write-brief-and-copy`.

## Instructions

### Input

The client, and either a month (every approved row that has no campaign doc at "Copy approved" or later) or a list of rows or dates.

### Steps

1. **List.** Find the approved calendar. List the emails you will write, one line each, and carry on without waiting. If there are more than twelve, do the first twelve by send date and tell the operator to run the skill again for the rest.
2. **Read once.** Read files 1, 2 and 3, the Snapshot's Feedback log and Open questions, and any campaign docs that already exist for the month.
3. **Write each email.** In send-date order, follow steps 3 to 7 of `write-brief-and-copy` for each email. Do not stop for review between emails. If an email is blocked (for example, missing offer terms), fill what you can, set its status to "Held: [reason]" and move on.
4. **Check the set.** Read all the docs together and fix what you find:
   - No two emails share a subject line, hero headline or angle.
   - Emails in a sequence build on each other (tease, launch, reminder, last chance) and state the offer the same way.
   - The same product is not the hero of emails back to back unless the calendar planned it.
   - The month doesn't lean on one kind of opening or one phrase.
5. **Stop for one review.** Send a table with one row per email: date, email, key message, subject pair 1, status and link. Then list the questions, grouped by email.
6. **Approve.** Make the changes the operator asks for. They can approve all, or name the ones they approve. Set each approved doc to "Copy approved" with their name and the date. Tell them the next step is `design-emails-figma-batch`.

### Ground rules

- Every rule in `write-brief-and-copy` applies to every email.
- One blocked email never stops the batch.
- Never mark an email approved that the operator did not name or cover with "all".

## Data and access

- Google Drive: read the client folder, create and edit campaign docs.
- Web: open the client's storefront pages to confirm links and prices.
- Depends on the `write-brief-and-copy` skill, including its template and copy rules. If that skill isn't available, say so and stop.

## Files

None of its own. It uses the files in `write-brief-and-copy`.
