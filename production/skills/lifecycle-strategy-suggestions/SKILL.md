---
name: "lifecycle-strategy-suggestions"
description: "Review a FlowCandy Autopilot client's flows, list health and sign-up forms in Klaviyo and suggest the few lifecycle improvements worth making next. Use quarterly, before planning, or for \"lifecycle suggestions for [client]\"."
---

# Lifecycle strategy improvement suggestions

Look at how a client's lifecycle program (flows, forms, list health, segments) is performing and give the success manager a short, ranked list of improvements, each backed by a number from the account.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine plans, writes, designs and builds emails, and a human operator (the success manager) approves at every gate. The engine knows only what is in the client's folder.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

Each client folder holds 1 Context (core), 2 Design system, 3 Products and assets, 4 Snapshot, a Sources folder and a Briefs folder.

## When to use

- Once a quarter for every client.
- Before quarterly or annual planning, or before a strategy call with the client.
- When the operator asks what to improve in a client's flows or lifecycle, or says "lifecycle suggestions for [Client]".

Do not use it to plan campaigns. That is `plan-calendar`.

## Instructions

### Input

The client name. Optional: an area to focus on (for example "welcome flow" or "list growth"). If the operator gave no client, ask.

### Steps

1. **Check.** Find the client's folder and confirm the connected Klaviyo account is this client's by name. If it isn't, say so and stop. Open "[Client] · 4 Snapshot". If its Pulled date is more than 30 days old, run the `refresh-snapshot` skill first. If that skill isn't available, tell the operator and carry on with what is there.
2. **Read.** Read files 1, 3 and 4, and the most recent "Lifecycle review" doc in the client folder if there is one, so you don't repeat a suggestion that was already made or rejected.
3. **Pull.** From Klaviyo, read-only, for the last 90 days:
   - every flow: status, trigger, number of messages, recipients, click rate, placed order rate, revenue per recipient, and whether weekly entries are rising, steady or falling
   - list health: unsubscribe, spam complaint and bounce rates on recent campaigns
   - sign-up forms: which are live and their submit rates
   - the split of Klaviyo revenue between flows and campaigns
4. **Diagnose.** Work through `references/lifecycle-checklist.md`. Mark each foundational flow live, missing or broken, with the evidence.
5. **Suggest.** Write at most seven suggestions, ranked by how much they should help against how much work they take. For each one give:
   - what to change, in one sentence
   - the evidence: the number from this account that points to it
   - why it should help
   - effort: small, medium or large
   - how we will know it worked: the metric and how long to wait
   - who has to act: FlowCandy or the client

   Add a short "Leave alone" list of what is working and should not be rebuilt.
6. **Save.** Create a Google Doc named "[Client] · Lifecycle review · YYYY-MM" in the client's folder with the diagnosis, the suggestions, the leave-alone list and your questions.
7. **Report.** Give the link, the top three suggestions in one line each, and anything you could not pull.

### Ground rules

- Use only what Klaviyo and the client folder show. Leave a gap and add a question rather than estimate.
- Do not quote a revenue gain unless you worked it out from this account's own numbers. Show the working.
- If a flow is built and earning, suggest a split test against it, not a rebuild.
- Fix order is flows first, then list health, then sending more.
- Never change anything in Klaviyo. A suggestion is not approved until the operator says so.
- Write for a model that will read this doc cold: plain language, complete entries, no references to this conversation.

## Data and access

- Google Drive: read the client folder, create one doc in it.
- Klaviyo, read only: flows and flow reports, campaign reports, lists and segments, forms, metrics.
- Depends on the `refresh-snapshot` skill when the Snapshot is stale.

## Files

- `references/lifecycle-checklist.md`: the foundational flows, the signs a flow is broken, the list-health bands and the fix order.

Deeper knowledge to attach later: `director/account-diagnosis.md`, `director/segmentation-and-audience.md` and `director/measurement.md` in "Bot brains v2" in the Autopilot Drive folder.
