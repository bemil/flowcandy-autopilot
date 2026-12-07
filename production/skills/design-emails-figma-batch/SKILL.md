---
name: "design-emails-figma-batch"
description: "Design several FlowCandy Autopilot emails in Figma in one run, with one review at the end. Use for \"design [client]'s emails for [month] in Figma\" or a list of emails whose copy is approved."
---

# Design several emails in Figma

Run `design-email-figma` for every email the operator names, without stopping between them, and report on the set once.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine plans, writes, designs and builds emails, and a human operator (the success manager) approves at every gate.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

Each email has one campaign doc in the client's `Briefs/YYYY-MM/` folder. The `design-email-figma` skill defines how one email is designed. This skill only adds the batch handling.

## When to use

- Several campaign docs are at "Copy approved" and need designing.
- The operator says "design [Client]'s emails for [month]" or lists several emails.

For one email, use `design-email-figma`.

## Instructions

### Input

The client, and either a month (every campaign doc at "Copy approved") or a list of emails.

### Steps

1. **List.** Find the campaign docs. List the emails you will design, and any you are skipping because their copy isn't approved, then carry on without waiting. If there are more than eight, do the first eight by send date and tell the operator to run the skill again for the rest.
2. **Check once.** Confirm file 2 holds the Figma link and block catalog and that you can edit the file. Collect every block used across the batch and check its examples and fonts once. If a font is missing, tell the operator now, and still build everything that doesn't need it.
3. **Design each email.** In send-date order, follow steps 2 to 8 of `design-email-figma` for each email. Place each email's frames to the right of the last one, so the month reads left to right. Do not stop between emails. If one is blocked, set its status to "Held: [reason]" and move on.
4. **Check the set.** Look at the desktop screenshots side by side. Flag any two emails in a row that use the same hero and block order, unless they are one sequence. Don't redesign them yourself; change the block plan only if the operator agrees.
5. **Report once.** Send a table with one row per email: date, email, status, Figma link and flags. Add the desktop screenshots. Tell the operator the next step is `qa-email-figma` for each one.

### Ground rules

- Every rule in `design-email-figma` applies to every email.
- One blocked email never stops the batch.
- This skill does not approve designs.

## Data and access

- Figma: edit access to the client's email design file.
- Google Drive: read the client folder, edit the campaign docs.
- Depends on the `design-email-figma` skill, including its build notes. If that skill isn't available, say so and stop.

## Files

None of its own. It uses the files in `design-email-figma`.
