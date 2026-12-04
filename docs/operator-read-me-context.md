# Autopilot · Operator Read Me · Setting up a client

Version 4, 2026-12-04. Replaces version 3.

This is a mirror. The live copy operators use is the Google Doc:
https://docs.google.com/document/d/1Dz1kBsxa7-H0b-ksJQA5AaLH2HF2TeeBdba7QuzS-uI/edit

You do three things: get ready, paste one message, and review. Claude does the rest. This sets up the client's brand, voice, goals, products and numbers. The email design system is set up separately.

## Step 1. Get ready

These are the only manual steps.

- [ ] Point the Klaviyo connector at this client's account.
- [ ] Know who will review: one person who knows the account.

## Step 2. Paste one message

Open a new chat in the "Autopilot · Context Manager" project. Type "new client context" to start the new-client-context skill, then paste the lines below with what you have. Leave a line empty if you don't have it.

```text
Client:
Storefront:
CSR:
Brand guidelines:
Onboarding form:
Anything else (calls, reports, strategy docs):
Account reviewer:
```

## Step 3. Review

Claude runs straight through and stops once, when the files are ready.

1. Claude gives you links to the client's files and one list of what it guessed, what conflicted and what is still empty.
2. The account reviewer reads files 1 and 3 and skims file 4.
3. Tell Claude what to fix, then reply "approved" with the reviewer's name.

After you approve, Claude gives you a list of questions for the client. Send it.

## You're done when

Claude says "Setup complete". It runs the checklist itself and tells you if anything is still open.

## If something goes wrong

- Claude says a tool isn't connected or a link won't open: fix it and reply "continue".
- The chat is lost or gets stuck: start a new chat and send the same message. Claude picks up from what is already in the client's folder.

## Keeping it current

Four skills keep a client's folder up to date. Open a new chat in the project, then type the skill's name and the client, or say it in plain words as shown.

- refresh-snapshot: refills the Snapshot from the last 90 days in Klaviyo. Run it monthly, and before planning a calendar. Say "Refresh snapshot for [Client]".
- update-products: updates Products and assets from the storefront. Run it when a product launches or is retired, or when prices and offers change. Say "Update products for [Client]".
- update-context: updates the Context (core) doc. Run it when a source document changes or the client gives new direction. Say "Update context for [Client]" and add the document or the new direction.
- log-feedback: adds feedback to the Snapshot's feedback log and proposes a rule when the same feedback repeats. Run it whenever feedback comes in on an email. Say "Log feedback for [Client]" and paste the feedback.

## What's in a client folder

- 1 Context (core): who the brand is, rules, voice, goals.
- 2 Design system: filled by the separate design system setup.
- 3 Products and assets: what they sell. Its image sections are filled during design system setup.
- 4 Snapshot: Klaviyo data, findings, open questions, feedback.
- Sources: copies of the CSR, brand guidelines, onboarding form and other documents.
- Briefs: one subfolder per month.

## First time only

- You need the five Autopilot context skills in your Claude account: new-client-context, refresh-snapshot, update-products, update-context and log-feedback.
- You need access to the "Autopilot · Context Manager" project with the Google Drive and Klaviyo connectors turned on.
