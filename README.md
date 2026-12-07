# FlowCandy Autopilot

Instructions and skills for FlowCandy Autopilot, the system where an AI engine writes campaign briefs and builds emails for FlowCandy's clients and a human operator approves them.

This repo is the source of truth. Change a skill here first, then re-save it in Claude. Do not edit a skill only in Claude. Client data stays in Google Drive and never goes in this repo.

## Layout

| Path | What it is | Status |
| --- | --- | --- |
| `context/` | Context Manager: skills and project instructions that set up and maintain a client's context folder | Built, not yet run against a client |
| `production/` | Production skills the success manager runs: lifecycle suggestions, calendar, brief and copy, Figma design and QA, Klaviyo build and QA. See `production/README.md` | First version, not yet run against a client |
| `design-system/` | Email design system setup (file 2 and the image sections of file 3) | Not started |
| `strategy/` | Strategy playbook and the bot brain files | Not started |
| `docs/` | Mirrors of the operator read mes. The live copies are Google Docs | |
| `CHANGELOG.md` | What changed, by date | |

## Context Manager

Five skills in `context/skills/`, one folder each with a `SKILL.md`. They maintain files 1 Context (core), 3 Products and assets, and 4 Snapshot in a client's folder.

| Skill | Run it when |
| --- | --- |
| `new-client-context` | A client is onboarded |
| `refresh-snapshot` | Monthly, and before planning a calendar |
| `update-products` | A product launches or is retired, or prices and offers change |
| `update-context` | A source document changes or the client gives new direction |
| `log-feedback` | Feedback arrives on an email |

`new-client-context` runs `update-products` and `refresh-snapshot` as part of setup, so each job is defined once.

### Install in a Claude account

1. Add each folder under `context/skills/` as a skill in Claude, keeping the name and description from its `SKILL.md`.
2. Create a Claude project named "Autopilot · Context Manager" and paste in the text from `context/project-instructions.md`.
3. Turn on the Google Drive and Klaviyo connectors for the project.
4. Make sure the account can open the Autopilot folder and the template folder in Google Drive (links are inside the skills).

## Releasing a change

1. Edit the file here and add a line to `CHANGELOG.md`.
2. Re-save any changed skill in each Claude account that runs it.
3. If the change affects what operators do, update the read me Google Doc and its mirror in `docs/`.
