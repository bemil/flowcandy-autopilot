# [Client] · YYYY-MM-DD · [Email name]

Status: [Brief and copy ready / Copy approved / Design ready / Design QA passed / Design approved / Built / Build QA passed / Approved to schedule / Held: reason]

One doc per email. Each skill writes only its own sections. Fill every field in your section. Write "none" where a field does not apply.

## 1. Calendar entry

Filled by `write-brief-and-copy`, copied from the approved calendar.

```
Calendar row: [#] of [month] · approved by [name] on [date]
Send date, day and time (time zone):
Channel: Email / Email + SMS
Type:
Theme:
Goal:
Send to:
Exclude:
Offer: [exact terms, code, start and end] / none
Products:
SMS: no / yes, [timing]
Why:
```

## 2. Brief

Filled by `write-brief-and-copy`.

```
Key message: [the one sentence the reader should take away]
What the audience already knows: [buyer status, earlier emails in this sequence]
Offer: [exact terms from the client's offer rules: what, on which products, threshold, code and how it applies, start, end date, end time and time zone · source file] / none
```

### Angle

| | Story in one line | Why |
|---|---|---|
| Recommended | | |
| Alternate 1 | | |
| Alternate 2 | | |

### Proof, must say, must not say

```
Proof points: [each fact with its source file]
Must say: [products, offer terms, deadline, legal lines]
Must not say: [words, claims and offers the client's rules forbid]
```

### Block plan

Blocks from the client's block catalog in file 2, in order. If file 2 is not filled, use: header, hero, one to three body sections, closer, footer.

| # | Block (catalog name) | What it does in this email | Image needed (source in file 3, or "needed") | Links to |
|---|---|---|---|---|
| 1 | | | | |

### Copy slots

Every piece of text the design needs, with the limit the catalog gives. Default limits when file 2 is not filled: hero headline 2–5 words, hero body 2–4 short lines, section title 2–5 words, row title 2–4 words, row copy up to 20 words, button 1–4 words.

| Slot | Block # | Job | Limit |
|---|---|---|---|
| S1 | | | |

### Links

| What | URL | Checked live on [date] |
|---|---|---|
| Main button | | |

## 3. Copy

Filled by `write-brief-and-copy`.

### Subject and preview pairs

Recommended pair first. The offer and its deadline must be in the subject line or the preview text of every pair.

| # | Subject line | Preview text | Why |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

### Slot copy

| Slot | Copy | Count |
|---|---|---|
| S1 | | |

### Alt text

One row for every image section. The section's headline, offer and deadline in words, then what the image shows.

| Block # | Alt text |
|---|---|
| | |

### SMS

Only if the calendar entry has one.

```
Text:
Characters:
Sends: [timing against the email]
```

### Claims, prices, dates and offer terms

| Item | Exact wording used | Where used | Source (file and section) |
|---|---|---|---|
| | | | |

### Questions and flags

Numbered and direct. Name the slot or field each one blocks.

### Approval

```
Copy approved by: [name] on [date] · angle: [which]
```

## 4. Design

Filled by `design-email-figma`.

```
Figma file and page:
Desktop frame: [name · node ID · link]
Mobile frame: [name · node ID · link]
Screenshots: [links]
```

### Link map

One row per image section. The Klaviyo build uses this.

| Block # | What the section covers | URL | Alt text from section 3 |
|---|---|---|---|
| | | | |

### Differences from the block plan, and flags

## 5. Design QA

Filled by `qa-email-figma`.

| Check | Result (pass / fail / needs a human) | Note | Who fixes |
|---|---|---|---|
| | | | |

```
Result: Ready for approval / [n] fails to fix
Design approved by: [name] on [date]
```

## 6. Klaviyo build

Filled by `deploy-to-klaviyo`.

```
Klaviyo account:
Template: [name · ID · editor link]
Campaign: [name · ID · link] / template only
Rendered size:
```

| Slice | Block # | Figma node | Klaviyo image ID | Link |
|---|---|---|---|---|
| | | | | |

### Differences from the design, and flags

## 7. Klaviyo QA

Filled by `qa-email-klaviyo`.

| Check | Result (pass / fail / needs a human) | Note | Who fixes |
|---|---|---|---|
| | | | |

```
Result: Ready for approval / [n] fails to fix
Still to check by eye: [list]
Approved to schedule by: [name] on [date]
```

## Log

Newest first: feedback, decisions and changes on this email, with date and who.
