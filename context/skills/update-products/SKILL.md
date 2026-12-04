---
name: "update-products"
description: "Update a FlowCandy Autopilot client's Products and assets doc from their storefront and Klaviyo catalog. Use when products, prices or offers change, or for \"update products for [client]\"."
---

# Update products

Bring a client's "3 Products and assets" doc in line with what they sell today.

## Background

FlowCandy is a Klaviyo email agency. Autopilot is its system where an AI engine writes campaign briefs and builds emails, and a human operator approves them. The engine knows only what is in the client's folder. If a product isn't listed in file 3, the engine can't feature it.

- Autopilot folder in Google Drive: https://drive.google.com/drive/folders/1JzPN5du1sI-RGdSaHMxCy_9vdSUG-hBU

This skill maintains the product half of file 3. The image sections (Approved images; Illustrations, logos and marks; Missing assets) are filled during design system setup, which is a separate job. Leave them as you find them.

## Input

The client name, and the storefront URL if file 3's header doesn't have it yet. If either is missing, ask.

## Steps

1. **Check.** Find the client's folder in the Autopilot folder and open "[Client] · 3 Products and assets". Note what is already listed so you can report changes.
2. **Pull.** From the storefront, collect every product and bundle with its category, URL, price and the client's own one-line description. Include gift sets, merch and seasonal items, which are the ones most often missed. Collect collections and other key links.
3. **Cross-check.** If Klaviyo is connected and the account is this client's, mark for each product whether it is in the Klaviyo catalog. If Klaviyo isn't available, leave that column empty and say so in the report.
4. **Write.** Update these sections in the doc's existing format:
   - Products
   - Collections and key links
   - Best sellers and priorities (from the sources and Klaviyo data; leave what the client wants pushed or never featured as it is unless a source says otherwise)
   - Offers that recur, shipping terms and discount limits (only what the storefront or sources state)

   Mark retired products as removed rather than leaving stale rows. Update the Last updated line and the Pulled from line.
5. **Report.** Give a link to the doc and list what was added, what was removed and what changed (price, name, URL) since the last version. List anything you couldn't confirm.

## Ground rules

- Use the client's own product names and descriptions. Do not rewrite them.
- When the storefront and a document disagree, follow the storefront and say so.
- Leave a field empty and list it as an open question rather than guess.
- Never change anything in Klaviyo or on the storefront. Do not open or edit the client's Figma files.
- Write for a model that will read this file cold: plain language, complete entries, no references to this conversation.