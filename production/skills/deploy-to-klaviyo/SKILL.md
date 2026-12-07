---
name: "deploy-to-klaviyo"
description: "Build an approved FlowCandy Autopilot email design in Klaviyo: export the Figma slices, upload them, build the drag-and-drop template with alt text and links, and set up a draft campaign. Never sends. Use for \"deploy [client] [date or email] to Klaviyo\"."
---

# Deploy to Klaviyo

Turn an approved Figma design into a Klaviyo draft: image sections for the design, live text for the footer, and a draft campaign with the audience and subject line set. A human schedules it later.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine plans, writes, designs and builds emails, and a human operator (the success manager) approves at every gate.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

Each email has one campaign doc in the client's `Briefs/YYYY-MM/` folder. Its first line is a Status line. Every production skill reads the whole doc, writes only its own section and updates the status.

## When to use

- An email's campaign doc is at "Design approved".
- A build failed `qa-email-klaviyo` and needs fixing.
- A designer finished an email by hand in Figma and it needs building. Give the Figma frame link, the links and the alt text.

## Instructions

### Input

The client and which email. Optional: "template only" if the operator doesn't want a draft campaign.

### Steps

1. **Check.** Confirm the campaign doc is at "Design approved". Confirm the connected Klaviyo account is this client's by name. Confirm you have the Klaviyo tools to upload an image, create a drag-and-drop template and create a campaign. If one is missing, say which and stop: the operator can reconnect Klaviyo with those permissions, or upload the slices by hand and give you the image links to continue from step 5.
2. **Read.** Read section 1 (audience, send date), section 3 (chosen subject and preview pair, alt text) and section 4 (frame IDs, link map). Find the client's master template and sender details in file 1 or file 2. If no master template is named, ask.
3. **Plan the slices.** One slice per link target, cut at block edges and never through text. Order slices by the number in each block's name, not by its position on the canvas.
4. **Export and upload.** Export each slice at twice its size and upload it to Klaviyo straight away, because export links expire. Follow `references/klaviyo-build-notes.md` for names, formats and size limits.
5. **Build the template.** One section per slice with no padding, each image with its alt text exactly as in section 3 and its link from the link map. Copy the footer and legal lines from the master template as live text. Name it "[DRAFT] [Client] — [Email name] — YYYY-MM-DD".
6. **Read it back.** Fetch the template and confirm every section is there in order, every image has alt text and a link, and the rendered email is under 85 KB.
7. **Draft campaign.** Unless the operator asked for template only, create a draft campaign: the client's naming style, the audience and exclusions from section 1 (look up each segment by name; never guess an ID), the approved subject line and preview text, and this template. Leave it as a draft with no send time.
8. **Record.** Fill section 6: template and campaign links, the slice table, and every difference from the design with its reason. Set the status to "Built".
9. **Report.** Send the Klaviyo links and your flags. Tell the operator the next step is `qa-email-klaviyo`.

For a fix, change only what failed, read the template back again and add a line to the doc's Log.

### Ground rules

- Never send, never schedule, and never send a preview or test email. A preview send is a send. Scheduling is a human's job after final approval.
- Never edit the master template, a live template, a flow or a shared (universal) block. Build on a new template.
- Never use an HTML block and never hotlink an image. Every image is uploaded to Klaviyo.
- If a segment in section 1 can't be found by name, stop and ask.
- Never change the approved design to make the build easier. Flag it.
- Flow emails need extra care: changing a transactional flow email can turn it into a marketing email. Ask the operator before touching a flow.

## Data and access

- Klaviyo, with write access for images, templates and campaigns. Send permission is not needed and should stay off if the account allows.
- Figma: view access to export the approved frames.
- Google Drive: read the client folder, edit the campaign doc.

## Files

- `references/klaviyo-build-notes.md`: slice, upload and template rules, and what past builds taught us.

Deeper knowledge to attach later: `designer/klaviyo-build.md` in "Bot brains v2" in the Autopilot Drive folder.
