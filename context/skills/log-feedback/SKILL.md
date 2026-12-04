---
name: "log-feedback"
description: "Log client or internal feedback on an email to a FlowCandy Autopilot client's Snapshot, and propose a standing rule when feedback repeats. Use for \"log feedback for [client]\"."
---

# Log feedback

Record feedback on a client's emails in their Snapshot's Feedback log, and turn feedback that repeats into an Always or Never rule in their Context doc.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine writes campaign briefs and builds emails, and a human operator approves them. The engine knows only what is in the client's folder, so feedback only improves future emails if it is written there.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

The Feedback log lives at the bottom of "[Client] · 4 Snapshot", newest first. The Always and never rules live in "[Client] · 1 Context (core)" and are checked against every brief and build.

## Input

The client name and the feedback. For each piece of feedback you need:

- what was said, in the original words where possible
- who said it (client contact or FlowCandy team member)
- which email it was about
- the date, if it isn't today

If the operator pastes a thread or several comments at once, split it into separate entries. Ask only for what you can't work out from what they pasted.

## Steps

1. **Check.** Find the client's folder in the Autopilot folder and open the Snapshot.
2. **Log.** Add each piece of feedback to the top of the Feedback log as one entry: date, who, which email, and the feedback. Quote it. Don't paraphrase it into a general principle.
3. **Look for repeats.** Read the rest of the log. If the same point has been made before, about a different email, it is a repeat.
4. **Propose a rule.** For each repeat, propose one Always or Never line for file 1, in the client's or reviewer's own words, and show the log entries it comes from. Check it doesn't duplicate or contradict a rule already there. Wait for the operator's answer.
5. **Promote.** Once the operator agrees, add the rule to the Always and never table in file 1, update file 1's Last updated line, and note against the log entries that they were promoted.
6. **Report.** Say what you logged, what you promoted, and what you proposed that is still waiting on a decision.

## Ground rules

- Feedback from one email is a log entry, not a rule. Only repeats, or feedback the operator says is permanent, become rules.
- Never add or change a rule in file 1 without the operator's agreement.
- Keep the client's wording. A rule the client wouldn't recognise as theirs is the wrong rule.
- Feedback about layout, blocks or imagery still gets logged here. Flag it as design feedback so it can be picked up when the design system is set up or re-harvested.
- Write for a model that will read these files cold: plain language, complete entries, no references to this conversation.