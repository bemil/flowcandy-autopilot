---
name: "new-client-context"
description: "Set up a new FlowCandy Autopilot client's context folder (Context, Products, Snapshot) from one intake message. Use for \"new client context\" or onboarding a client to Autopilot."
---

# New client context

Build the context folder for a new FlowCandy Autopilot client, from one intake message through to a reviewed, signed-off set of files.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine writes campaign briefs and builds emails, and a human operator approves them. The engine knows only what is in the client's folder, so the quality of this folder decides the quality of the client's emails.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU
- Template folder (never edit): https://drive.google.com/drive/folders/1KPrEXdnSobI1bLaSdf_W4SYw0NUCoCkZ

Each client folder holds three standing files that are loaded for every job (1 Context core, 2 Design system, 3 Products and assets) and one dynamic file refreshed monthly (4 Snapshot). Standing files hold what stays true. Numbers and current state go in the Snapshot.

This skill builds files 1, 3 and 4. File 2 and the image sections of file 3 belong to design system setup, which is a separate job: create file 2 from the template and leave it unfilled.

## Input

The operator sends an intake message in this shape:

```
Client:
Storefront:
CSR:
Brand guidelines:
Onboarding form:
Anything else (calls, reports, strategy docs):
Account reviewer:
```

Only the client name is required. If the operator invoked the skill without the intake, show them these lines and ask them to fill in what they have. Any other empty line becomes an open question, and you carry on.

## How to run

Run the steps in order without waiting between them. Give one short line per finished step. Stop only at the review, when a tool fails twice, or when something would be hard to undo.

1. **Check.** Confirm Google Drive and Klaviyo are connected, and that the connected Klaviyo account is this client's. If a tool is missing or the account is wrong, say which and stop. If a folder for this client already exists in the Autopilot folder, read it, tell the operator which step you are resuming from, and continue from there. Never start over on top of existing work.
2. **Folder.** In the Autopilot folder, create a folder named for the client. Copy the four template docs into it with the client name replacing the bracketed placeholder in each title. Create a Sources folder and a Briefs folder. Copy the source documents from the intake into Sources and leave the originals where they are. Fill the header links in files 1, 3 and 4. If a link won't open, carry on and list it at the end.
3. **Context (core).** Fill file 1 from the Sources folder only. Keep each answer to one line where possible. Quote the client's own words for voice and for the Always and never rules. Name the source under each section. Do not include numbers that change month to month. Fill the Look summary from the brand guidelines. Delete a line rather than leave it vague.
4. **Products.** Run the `update-products` skill for this client. If that skill is not available, tell the operator to run it once this skill finishes, and continue.
5. **Snapshot.** Run the `refresh-snapshot` skill for this client, holding any corrections to standing files for the review in step 6. If that skill is not available, tell the operator to run it afterwards. Then write every open question from all steps into the Snapshot's Open questions, noting who to ask and marking any that would block a brief.
6. **Review (stop here).** Send one message containing:
   - links to files 1, 3 and 4
   - what you inferred rather than found
   - where sources disagreed, and which you followed
   - what is still empty
   - any corrections to file 1 that the Klaviyo data suggests

   Ask the account reviewer to read files 1 and 3 in full and skim file 4. Make the fixes they ask for. Wait for "approved" with the reviewer's name.
7. **Close.** Fill the "Reviewed by" lines in files 1 and 3 with the reviewer's name and today's date. Ask the operator roughly how long setup took them and record it in file 1's header. Give the operator the open questions as one list ready to send to the client.

Say "Setup complete" only when all of these are true. Otherwise say what is still open.

- Files 1 and 4 are filled, with no [brackets] left.
- File 3 is filled apart from its image sections.
- Files 1 and 3 have a reviewer name and date.
- The open questions are in the Snapshot and have been handed to the operator.
- Setup time is recorded.

## Ground rules

- Use only what the sources and tools show. Leave a field empty and list it as an open question rather than guess. Mark anything you inferred.
- When sources disagree, trust live data (Klaviyo, the storefront) over documents (CSR, brand guidelines, onboarding form). Say which source you followed.
- Never change anything in Klaviyo. Never edit the template folder. Do not open or edit the client's Figma files.
- File 1 stays to about one page. File 3 should be complete.
- Write for a model that will read these files cold: plain language, complete entries, no references to this conversation.