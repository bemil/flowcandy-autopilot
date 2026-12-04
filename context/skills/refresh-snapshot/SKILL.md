---
name: "refresh-snapshot"
description: "Refresh a FlowCandy Autopilot client's Snapshot doc from the last 90 days of Klaviyo data. Use monthly, before calendar planning, or for \"refresh snapshot for [client]\"."
---

# Refresh snapshot

Refill a client's "4 Snapshot" doc with current Klaviyo data and flag anything the data shows that the client's standing context gets wrong.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine writes campaign briefs and builds emails, and a human operator approves them. The engine knows only what is in the client's folder.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

Each client folder holds three standing files (1 Context core, 2 Design system, 3 Products and assets) and one dynamic file (4 Snapshot). The Snapshot holds numbers, current state and open questions. Nothing in it is a standing rule.

## Input

The client name. If the operator didn't give one, ask.

## Steps

1. **Check.** Find the client's folder in the Autopilot folder and open "[Client] · 4 Snapshot". Confirm the connected Klaviyo account is this client's by name. If it isn't, or Klaviyo isn't connected, say so and stop.
2. **Pull.** From the last 90 days in Klaviyo, fill these sections of the Snapshot in its existing format:
   - Account: sender name and addresses, list size, main campaign segments, standard exclusions, usual send time
   - Revenue and orders: by month, and average order value
   - Campaigns: count and cadence, open, click and revenue range, top three by revenue, which audience choices worked
   - Flows: live flows, performance by flow, flows that are missing or not sending
   - Same period last year: what was sent, to whom, and how it did

   Update the Pulled date, account name and period in the header.
3. **Keep.** Leave the Open questions and Feedback log as they are. Leave Coming up as it is unless the operator gives you new dates. Replace everything else.
4. **Findings.** Read "[Client] · 1 Context (core)". Under Findings, list what the data shows that file 1 doesn't mention or gets wrong. Mark each as confirmed or not yet confirmed.
5. **Corrections.** Where a confirmed finding contradicts a standing file, show the operator the proposed correction and make it once they agree. If this skill is running as part of `new-client-context`, don't stop: list the corrections so they can be raised at that skill's review.
6. **Report.** Give a link to the Snapshot, the three or four changes since the last pull that matter most, and anything you could not pull.

## Ground rules

- Use only what Klaviyo shows. Leave a field empty and add it to Open questions rather than estimate.
- Never change anything in Klaviyo.
- Numbers belong in the Snapshot. Do not copy month-to-month figures into the standing files.
- Write for a model that will read this file cold: plain language, complete entries, no references to this conversation.