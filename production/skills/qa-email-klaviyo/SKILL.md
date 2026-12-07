---
name: "qa-email-klaviyo"
description: "QA a FlowCandy Autopilot email built in Klaviyo against the approved Figma design, copy and calendar entry before a human schedules it. Use for \"QA [client] [date or email] in Klaviyo\" once the email is built."
---

# QA an email in Klaviyo

The last check before send. Compare the Klaviyo build with the approved design and the campaign doc, check every link and setting, and tell the operator plainly what is ready, what failed and what they still need to look at themselves.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine plans, writes, designs and builds emails, and a human operator (the success manager) approves at every gate.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

Each email has one campaign doc in the client's `Briefs/YYYY-MM/` folder. Its first line is a Status line. Every production skill reads the whole doc, writes only its own section and updates the status.

## When to use

- An email's campaign doc is at "Built".
- A build was fixed after a failed QA and needs re-checking.
- Someone built or edited the email by hand in Klaviyo and it needs checking. Give the template or campaign link.

## Instructions

### Input

The client and which email. For several emails, run the checks for each one in turn and give one report per email.

### Steps

1. **Check.** Confirm the campaign doc is at "Built" and section 6 has the template ID. Confirm the connected Klaviyo account is this client's by name. If not, say what is missing and stop.
2. **Read.** Read the whole campaign doc and the Always and never rules in file 1.
3. **Fetch.** Get the template's definition and a rendered version from Klaviyo. Get the draft campaign's settings if there is one. Take a screenshot of the approved desktop and mobile frames in Figma.
4. **Run the checklist.** Work through `references/klaviyo-qa-checklist.md`. Give every item a result: pass, fail, or needs a human. Open every link yourself.
5. **Write it up.** Fill section 7 of the campaign doc. For each fail, say exactly what is wrong, where, and who fixes it: the build (`deploy-to-klaviyo`), the design, the copy or the operator.
6. **Set the status.** "Build QA passed" if nothing failed. Otherwise "Held: build QA, [n] to fix".
7. **Report.** Send the result, the fails, and a short "check by eye" list of what you could not verify: usually how it looks on a real phone, dark mode, and whether the coupon code works at checkout.
8. **Record approval.** When the operator replies "approved to schedule", fill the approval line in section 7 and set the status to "Approved to schedule". Remind them that a person schedules the send in Klaviyo.

On a re-check, check every fixed item and anything near it that the fix could have changed.

### Ground rules

- Never send a preview or test email to check the build. A preview send is a send. Use the rendered template.
- Never schedule, send or change anything in Klaviyo. QA reads.
- Never pass something you could not see. Mark it "needs a human" and say why.
- QA reports. It does not fix the build.
- Never set "Approved to schedule" without the operator saying so.

## Data and access

- Klaviyo, read only: templates, campaigns, lists and segments, coupons.
- Figma: view access, for screenshots of the approved frames.
- Google Drive: read the client folder, edit the campaign doc.
- Web: open every link in the email.

## Files

- `references/klaviyo-qa-checklist.md`: the checks to run.

Deeper knowledge to attach later: `qa/qa-checklist.md` and `qa/qa-report-template.md` in "Bot brains v2" in the Autopilot Drive folder.
