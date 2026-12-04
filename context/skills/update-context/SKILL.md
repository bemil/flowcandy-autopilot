---
name: "update-context"
description: "Update a FlowCandy Autopilot client's Context (core) doc when a source document changes or the client gives new direction. Use for \"update context for [client]\"."
---

# Update context

Apply new source material or new client direction to a client's "1 Context (core)" doc, changing only what the new material affects.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine writes campaign briefs and builds emails, and a human operator approves them. The engine knows only what is in the client's folder.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

File 1 is standing context, loaded for every job: who the brand is, the Always and never rules, customers, competitors, voice, a summary of the look, goals, and process. It stays to about one page. Numbers that change month to month go in the Snapshot, not here.

## Input

The client name, plus one of:

- a new or changed document (a link or an attachment), or
- new direction in the operator's own words, with who it came from.

If it isn't clear which client or what has changed, ask.

## Steps

1. **Check.** Find the client's folder in the Autopilot folder and open "[Client] · 1 Context (core)".
2. **File the source.** Copy a new document into the client's Sources folder and leave the original where it is. If it replaces an older version, keep the older one and add its date to the file name. For direction given in chat, there is no file: record it in file 1 as the source, with the date and who it came from.
3. **Compare.** Read the new material against file 1. List each place it adds to, changes or contradicts what is there.
4. **Rules first.** Show the operator any change to the Always and never rules before making it, with the old line, the new line and the source. Wait for their answer on those.
5. **Write.** Update only the affected sections. Keep each answer to one line where possible, quote the client's own words for voice and rules, and name the source under each section you touch. Update the Last updated line.
6. **Report.** Give a link to the doc and list what changed, section by section. If the new material raises questions it doesn't answer, add them to the Open questions in "[Client] · 4 Snapshot" and say so.

## Ground rules

- Use only what the new material says. Do not tidy or reword sections it doesn't touch.
- When the new material conflicts with live data (Klaviyo, the storefront), follow the live data and tell the operator.
- Leave a field empty and list it as an open question rather than guess. Mark anything you inferred.
- This skill does not touch file 2 (Design system). For product or price changes use `update-products`; for Klaviyo numbers use `refresh-snapshot`.
- Write for a model that will read this file cold: plain language, complete entries, no references to this conversation.