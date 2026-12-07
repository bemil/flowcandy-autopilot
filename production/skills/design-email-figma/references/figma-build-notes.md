# Figma build notes

## Before the first change

- Find the catalog page and the working page that file 2 names. If the file has no working page, create one named `Autopilot / Working`.
- For each block in the plan, confirm the desktop and mobile example frames exist. They are named `Role / Block name / Desktop` (600 wide) and `Role / Block name / Mobile` (360 wide).
- List the text layers you will change and the fonts they use. Check each font is available. Never substitute a font.

## Build

1. On the working page, create two top-level frames:
   - `Email / [Client] — [Email name] — YYYY-MM-DD / Desktop`, 600 wide
   - `Email / [Client] — [Email name] — YYYY-MM-DD / Mobile`, 360 wide

   Make each a vertical auto-layout frame with no spacing that hugs its height. Place them to the right of everything already on the page, clear of other work.
2. Clone each example block in plan order into the desktop frame, and its mobile example into the mobile frame. Rename each clone `[order] / [Role] / [Block name]`, with a two-digit order number (01, 02, …). The Klaviyo build sorts by this number.
3. If an example frame includes a neighboring block the plan doesn't use, remove that part from your clone only, and record it as a difference.
4. Replace text slot by slot with the copy from section 3, exactly as written. Load the layer's fonts first. Where a layer mixes styles (a bold first line), keep each part's style.
5. Replace images. Fill the frame for photos; fit inside it for product cutouts.
6. Apply a seasonal skin only if the plan names one. Clone the skinned example where the catalog has one.

## Check before you hand off

- One hero. Header first. Closer and footer last.
- Block order matches the plan.
- Backgrounds alternate from section to section, and every section has a solid background.
- No clipped text, overlaps, gaps between blocks or leftover example copy.
- The mobile frame is one column, image first.

## Figma rules that cause most failures

- Nothing persists between calls. Return the ID of every node you create or change and pass it into later calls.
- Load fonts before any text edit. Check the exact style name; "SemiBold" is not "Semi Bold".
- Each call starts on the first page. Switch page once per call, before anything else.
- Fills can't be edited in place. Copy the list, change it and assign it back. Colors run from 0 to 1, not 0 to 255.
- Before any write, check its target is inside your own email frames.
- After an error, read the canvas to see what changed before you retry.
