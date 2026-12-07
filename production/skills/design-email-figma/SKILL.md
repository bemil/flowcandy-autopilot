---
name: "design-email-figma"
description: "Design one FlowCandy Autopilot email in Figma by cloning blocks from the client's block catalog and placing the approved copy and images. Use for \"design [client] [date or email] in Figma\" once copy is approved. For several emails use design-emails-figma-batch."
---

# Design one email in Figma

Build the desktop and mobile design for one email in the client's Figma file, from the approved block plan and copy in its campaign doc.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine plans, writes, designs and builds emails, and a human operator (the success manager) approves at every gate.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

Each email has one campaign doc in the client's `Briefs/YYYY-MM/` folder. Its first line is a Status line. Every production skill reads the whole doc, writes only its own section and updates the status.

The client's "2 Design system" file holds the link to their Figma file and their block catalog: every block that has shipped, with the Figma node of a real example. Emails are assembled by cloning those examples, not by drawing new blocks.

## When to use

- An email's campaign doc is at "Copy approved" and it needs designing.
- The operator or design QA asked for changes to a design this skill built.

For more than one email, use `design-emails-figma-batch`.

## Instructions

### Input

The client and which email (its date or name).

### Steps

1. **Check.** Open the campaign doc and confirm the status is "Copy approved" (or later, if this is a fix). Confirm file 2 holds a Figma link and a block catalog, and that you can edit that Figma file. If any of these is missing, say which and stop.
2. **Read.** Read sections 1 to 3 of the campaign doc, the block catalog in file 2, and the image sources in file 3.
3. **Inspect, without changing anything.** For each block in the plan, confirm its desktop and mobile example exists in the catalog. Check that the fonts on the text you need to change are available. If a font is missing, flag that block, build the rest and set the status to "Held: design, font".
4. **Build.** Follow `references/figma-build-notes.md`. On the working page, create a desktop frame (600 wide) and a mobile frame (360 wide), clone the example blocks into them in plan order, then replace the text with the approved copy exactly as written and the images with the ones the brief names.
5. **Handle overflow.** If copy doesn't fit its slot, do not shrink the type or resize the block. Flag the slot for a copy change and carry on.
6. **Link map.** Fill the link map in section 4: one row per image section with its link and its alt text from section 3.
7. **Look at it.** Screenshot both frames. Fix clipped text, overlaps, gaps and leftover example copy. Screenshot again.
8. **Record.** Fill section 4: the Figma links, frame IDs, screenshots, link map, and every difference from the block plan with its reason. Set the status to "Design ready".
9. **Report.** Send both screenshots, the Figma link and your flags. Tell the operator the next step is `qa-email-figma`.

For a fix, change only what was asked, screenshot again and add a line to the doc's Log.

### Ground rules

- Change only your own email frames. Never touch the catalog's example frames or anyone else's work in the file.
- Never draw a block from scratch when the catalog has an example. If the plan needs a block the catalog doesn't have, flag it for a designer.
- Never change approved copy. Send the slot back.
- Use only images from file 3 or the brief. If one is missing, flag it. Never generate one.
- For blocks the catalog marks as designer-made, change only what the catalog allows and flag a designer pass if the brief needs more.
- This skill does not approve its own work. Approval comes after `qa-email-figma`.

## Data and access

- Figma: edit access to the client's email design file.
- Google Drive: read the client folder, edit the campaign doc.
- Needs file 2 (Design system) filled with the client's Figma link and block catalog. That is done in design system setup, which is separate.
- If the Figma connector offers its own skills for writing to a file (`figma-use`, `figma-generate-design`), load them before the first change.

## Files

- `references/figma-build-notes.md`: the build steps in detail and the Figma rules that cause most failures.

Deeper knowledge to attach later: the `designer/` folder (`block-planning.md`, `email-design-rules.md`, `catalog-spec.md`, `figma-build.md`) in "Bot brains v2" in the Autopilot Drive folder.
