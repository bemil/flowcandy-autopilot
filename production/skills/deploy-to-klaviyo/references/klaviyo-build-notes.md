# Klaviyo build notes

Tool names below are the Klaviyo and Figma connector tools as of December 2026. If a name has changed, find the tool that does the same job.

## Slices

- One slice per link target. Each row of a row block is its own slice.
- If the two halves of a row link to different pages, build them as a two-column row with one slice per half.
- Each slice must be a node in the approved frame. If a link boundary has no node to export, ask the operator. Don't change the design.
- Where a block's mobile version differs from desktop (rows that stack or reorder), export mobile slices too. Otherwise the desktop slice serves both.
- Sort slices by the order number in the block name. Canvas positions read from Figma have been wrong before.

## Export and upload

- Export with Figma's `download_assets` at scale 2. PNG for flat color and type; JPG for photo-heavy slices if the PNG is over 5 MB.
- Upload with Klaviyo's `upload_image_from_url`, passing the export link. Klaviyo accepts JPEG, PNG and GIF up to 5 MB each.
- Export and upload one slice at a time. Export links are temporary.
- Name each image `[Client] — [Email name] — [block #]-[slice] — desktop` (or `mobile`).
- Keep the image ID and image URL Klaviyo returns for each slice.
- Whether Klaviyo accepts Figma's export links directly has not been proven on a live build. If an upload fails, tell the operator. The fallback is for them to export and upload the slices by hand.

## Template

- Create it with `create_or_update_dnd_email_template`, as a drag-and-drop template.
- Take the background color, width and styles from the client's master template (read it with `get_email_template`).
- One section per slice, in order: no padding on the section or the image, one full-width column, and the image set to full width on mobile.
- Each image block needs the Klaviyo image ID, the image URL, the alt text and the link.
- Add the client's usual UTM tracking to links if file 1 names it.
- Where a block has mobile slices, add two sections: one shown on desktop only, one on mobile only, with the same alt text and link. This doubles the code for that block, so watch the size.
- Footer: copy the master template's footer content (text, links, social icons, legal name and address, unsubscribe) into ordinary text blocks. If the master's footer is a universal block, it can't be written through the connector; copy its content as plain blocks and flag that this footer won't update with the universal one.
- Legal footnotes go in a text block just above the footer.
- An update replaces the whole template. To change one thing, read the definition, edit it and send all of it back.

## Read it back

- Fetch the template and check every section, alt text and link.
- Render it with `render_email_template` and check the size. At 85 KB or more of HTML, Gmail clips the email. Merge or cut sections and flag it.

## Draft campaign

- Look up list and segment IDs with `get_lists` and `get_segments` by the names in section 1.
- Create the campaign as a draft, then attach the template to its message with `assign_template_to_campaign_variation`.
- To attach to a draft the operator already made, get its message first, then assign the template to that message.
- Leave Smart Sending and tracking at the account's defaults unless section 1 says otherwise.
- Never call `send_campaign`, `schedule_campaign_message` or `create_template_preview_send_job`.
