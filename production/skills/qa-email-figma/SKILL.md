---
name: "qa-email-figma"
description: "QA a FlowCandy Autopilot email design in Figma against its brief, approved copy and the client's design system before it is built in Klaviyo. Use for \"QA [client] [date or email] in Figma\" once the design is ready."
---

# QA an email in Figma

Check a finished Figma design against its campaign doc and the client's rules, write up what passes and what fails, and record the operator's design approval.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine plans, writes, designs and builds emails, and a human operator (the success manager) approves at every gate.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

Each email has one campaign doc in the client's `Briefs/YYYY-MM/` folder. Its first line is a Status line. Every production skill reads the whole doc, writes only its own section and updates the status.

Nothing is built in Klaviyo until the design is approved here. A mistake caught in Figma costs minutes; the same mistake caught in Klaviyo costs a rebuild.

## When to use

- An email's campaign doc is at "Design ready".
- A design was fixed after a failed QA and needs re-checking.
- A designer built or changed the email by hand and it needs checking against the brief. Give the Figma frame link.

## Instructions

### Input

The client and which email. For several emails, run the checks for each one in turn and give one report per email.

### Steps

1. **Check.** Open the campaign doc and confirm the status is "Design ready" and section 4 has the frame links. If not, say what is missing and stop.
2. **Read.** Read the whole campaign doc, the Always and never rules in file 1, the design rules and block catalog in file 2, and the Snapshot's Feedback log.
3. **Look.** Take fresh screenshots of the desktop and mobile frames. Read the text out of the frames' layers so you compare the actual words, not what you expect to see.
4. **Run the checklist.** Work through `references/figma-qa-checklist.md`. Give every item a result: pass, fail, or needs a human. Add each item from the brief's must say and must not say lists as its own check.
5. **Write it up.** Fill section 5 of the campaign doc. For each fail, say exactly what is wrong, where, and who fixes it: copy (`write-brief-and-copy`), design (`design-email-figma`) or the operator.
6. **Set the status.** "Design QA passed" if nothing failed. Otherwise "Held: design QA, [n] to fix".
7. **Report.** Send the result, the fails and the needs-a-human items, with the screenshots and Figma link.
8. **Record approval.** When the operator replies "design approved", fill the approval line in section 5 and set the status to "Design approved". Tell them the next step is `deploy-to-klaviyo`.

On a re-check, check every fixed item and anything near it that the fix could have changed.

### Ground rules

- QA reports. It does not fix copy or design.
- Never pass something you could not see. Mark it "needs a human" and say why.
- Count and compare for yourself. Do not trust the design skill's own notes.
- Never set "Design approved" without the operator saying so.

## Data and access

- Figma: view access to the client's email design file (screenshots and layer text).
- Google Drive: read the client folder, edit the campaign doc.
- Web: open each link in the link map to confirm it works.

## Files

- `references/figma-qa-checklist.md`: the checks to run.

Deeper knowledge to attach later: the `qa/` folder and `designer/email-design-rules.md` in "Bot brains v2" in the Autopilot Drive folder.
