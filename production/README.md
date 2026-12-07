# Production skills

Nine skills a success manager runs to take a client from a plan to an email that is ready to schedule. First version, kept light on purpose. None has been run against a client yet.

## The line

| # | Skill | What it produces | Operator gate |
|---|---|---|---|
| 1 | `lifecycle-strategy-suggestions` | A ranked list of flow, form and list-health improvements | Decides which to act on |
| 2 | `plan-calendar` | The month's calendar | Approves the calendar |
| 3 | `write-brief-and-copy` | One campaign doc: brief, block plan, copy | Approves the copy |
| 4 | `write-briefs-and-copy-batch` | The same, for a month or a list | Approves the copy |
| 5 | `design-email-figma` | Desktop and mobile design in Figma | |
| 6 | `design-emails-figma-batch` | The same, for a month or a list | |
| 7 | `qa-email-figma` | Design QA report | Approves the design |
| 8 | `deploy-to-klaviyo` | Klaviyo template and draft campaign | |
| 9 | `qa-email-klaviyo` | Build QA report | Approves to schedule; a person schedules |

Skill 1 runs quarterly and stands apart. Skills 2 to 9 run in order for each month.

## How they fit together

- **One campaign doc per email.** It lives in the client's `Briefs/YYYY-MM/` folder and has seven sections. Each skill writes only its own section and moves the Status line on. The template is in `write-brief-and-copy/references/`.
- **Status line:** Brief and copy ready → Copy approved → Design ready → Design QA passed → Design approved → Built → Build QA passed → Approved to schedule. A skill refuses to start if the doc isn't at the status it needs.
- **The engine drafts, a person approves.** No skill sends, schedules or sends a preview. No skill approves its own work.
- **Batch skills are thin.** They run the single-email skill for each email and add one check across the set and one review at the end.

## What each skill depends on

| Skill | Other skills | Connectors | Client files |
|---|---|---|---|
| `lifecycle-strategy-suggestions` | `refresh-snapshot` | Drive, Klaviyo (read) | 1, 3, 4 |
| `plan-calendar` | `refresh-snapshot` | Drive | 1, 3, 4 |
| `write-brief-and-copy` | | Drive, web | 1, 2, 3, 4, approved calendar |
| `write-briefs-and-copy-batch` | `write-brief-and-copy` | Drive, web | same |
| `design-email-figma` | | Figma (edit), Drive | 2 with block catalog, 3 |
| `design-emails-figma-batch` | `design-email-figma` | Figma (edit), Drive | same |
| `qa-email-figma` | | Figma (view), Drive, web | 1, 2, 4 |
| `deploy-to-klaviyo` | | Klaviyo (image, template and campaign write), Figma (view), Drive | 1 or 2 for the master template |
| `qa-email-klaviyo` | | Klaviyo (read), Figma (view), Drive, web | 1 |

## Known gaps

- **Design system setup isn't built.** The two design skills need each client's "2 Design system" file to hold a Figma link and a block catalog. Only Bachan's has a catalog today.
- **Master template and sender details.** `deploy-to-klaviyo` looks for the client's Klaviyo master template in file 1 or 2. The templates for those files don't have a line for it yet.
- **Figma export links into Klaviyo** have not been proven on a live build.
- **Lighter than the bot brains.** These skills use a seven-section campaign doc and short checklists. "Bot brains v2" in Drive uses eight sections and much longer rule files. Each skill names the brain files to attach when it needs more depth.

## Install in a Claude account

Each folder under `skills/` is one skill. Seven of them carry a `references/` folder, so add them as whole folders (or zipped), not as a pasted `SKILL.md`. Turn on Google Drive, Klaviyo and Figma for the project they run in. The context skills in `context/` must be installed too.
