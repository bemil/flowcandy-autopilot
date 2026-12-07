---
name: "write-brief-and-copy"
description: "Write the brief and all copy for one email on a FlowCandy Autopilot client's approved calendar, in that email's campaign doc. Use for \"write brief and copy for [client] [date or email]\". For several emails use write-briefs-and-copy-batch."
---

# Write brief and copy for one email

Turn one approved calendar row into a campaign doc holding the brief and every word the reader will see: subject lines, preview text, block copy, button labels, alt text and any SMS.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine plans, writes, designs and builds emails, and a human operator (the success manager) approves at every gate. The engine knows only what is in the client's folder.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

Each client folder holds 1 Context (core), 2 Design system, 3 Products and assets, 4 Snapshot, a Sources folder and a Briefs folder with one subfolder per month.

Each email has one **campaign doc** in `Briefs/YYYY-MM/`, named "[Client] · YYYY-MM-DD · [Email name]". Its first line is a Status line. Every production skill reads the whole doc, writes only its own sections and updates the status.

FlowCandy designs headlines, offers and body copy into the email's image sections. So the offer and deadline must also appear in the subject line or preview text, and every image section needs alt text that carries its words.

## When to use

- One email on an approved calendar needs its brief and copy.
- The operator wants a rewrite with a different angle, or changes after client feedback.
- An email that is not on the calendar needs a brief. The operator gives the date, theme, audience and offer.

For more than one email, use `write-briefs-and-copy-batch`.

## Instructions

### Input

The client and which email (its date or row number). For an email that is not on the calendar: date, theme, audience and offer.

### Steps

1. **Check.** Find the month's calendar in the client's Briefs folder and confirm it is approved. Find the row. If a campaign doc for this email already exists, read it and continue from its status. Never start a second doc for the same email.
2. **Read.** Read files 1, 2 and 3. Read the Snapshot's Feedback log and Open questions. Skim this month's other campaign docs so this email doesn't repeat their angle, subject line or headline.
3. **Create the doc.** Copy `references/campaign-doc-template.md` into a new Google Doc in the month's folder. Fill section 1 from the calendar row, word for word. For an email that is not on the calendar, fill it from what the operator gave you and write "Not on the calendar" in the row field.
4. **Brief (section 2).** Fill every field. Give one recommended angle with its reason, and two alternates in a line each. Take every fact, price, claim and offer term from the client's files and name the file. Open each link on the live storefront to confirm it works and the price matches.
5. **Block plan (section 2).** Choose the blocks from the block catalog in file 2, in order, and list every copy slot with its limit. If file 2 is not filled yet, use the plain outline and default limits in the template and say so under Questions and flags.
6. **Copy (section 3).** Write three subject and preview pairs, the copy for every slot, alt text for every image section, and the SMS if the row has one. Follow `references/copy-rules.md` and the voice in file 1.
7. **Check your own work.**
   - Offer terms, prices, dates and product names match the client's files exactly.
   - Every slot is inside its limit. Count it.
   - No Always or never rule is broken, and nothing in the Feedback log is repeated.
   - Every claim has a source in the claims table.
8. **Stop for review.** Set the status to "Brief and copy ready". Send the link, the key message, the recommended angle, subject pair 1, the hero headline and your questions.
9. **Approve.** Make the changes the operator asks for. If they pick another angle, rewrite section 3 for it. When they reply "approved", set the status to "Copy approved" with their name and the date. Tell them the next step is `design-email-figma`.

### Ground rules

- Facts come only from the client folder and the live storefront. A claim, price or offer with no source goes under Questions and flags, not into the copy.
- Never invent urgency. State a deadline only if the offer has one, with its end time and time zone.
- Keep the client's voice from file 1. Where the files quote the client, use their words.
- Write only sections 1 to 3. Leave the later sections empty.
- Never change anything in Klaviyo or Figma.
- Write for a model that will read this doc cold: plain language, complete entries, no references to this conversation.

## Data and access

- Google Drive: read the client folder, create and edit the campaign doc.
- Web: open the client's storefront pages to confirm links and prices.
- Needs an approved calendar from `plan-calendar`, unless the operator gives the email's details directly.
- Works best once file 2 (Design system) holds the client's block catalog. It still runs without it.

## Files

- `references/campaign-doc-template.md`: the campaign doc, all seven sections. This skill fills 1 to 3.
- `references/copy-rules.md`: FlowCandy's rules for subject lines, preview text, body copy, buttons, alt text and SMS.

Deeper knowledge to attach later: the `briefing/` and `copywriter/` folders and the vertical cards in "Bot brains v2" in the Autopilot Drive folder.
