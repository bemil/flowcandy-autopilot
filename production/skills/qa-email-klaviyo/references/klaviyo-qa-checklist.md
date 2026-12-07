# Klaviyo QA checklist

Give every item a result: pass, fail, or needs a human. An item that doesn't apply is "n/a" with the reason.

## Build basics

1. Built as a drag-and-drop template, with no HTML blocks.
2. Named "[DRAFT] [Client] — [Email name] — YYYY-MM-DD".
3. It is a new template. No master template, live template or shared block was edited.
4. Section 6 lists every slice with its Klaviyo image ID and link.

## Matches the design

5. The rendered email matches the approved Figma frames, desktop and mobile: order, crops, colors, spacing.
6. Image sections sit flush, with no gaps, lines or stray padding between them.
7. Every word inside the images matches the approved copy in section 3.

## Images

8. Every image is hosted in Klaviyo, not linked from the client's website or Figma.
9. Every image is sharp at 600 wide and under 5 MB.
10. Any GIF has a complete first frame that works on its own.

## Alt text

11. Every image has alt text, word for word from section 3.
12. Desktop-only and mobile-only versions of the same section carry the same alt text.

## Links

13. Every image section has a link, and it matches the link map in section 4.
14. Every link opens the right page: hero, buttons, products, logo, socials and footer. The logo goes to the homepage.
15. No single image carries two calls to action that should go to different pages.
16. Tracking tags are on the links, in the client's usual format.

## Offer

17. The offer, price, code and end date in the images match section 1 and the client's offer rules.
18. The coupon code exists in Klaviyo or the store as section 2 describes. If you can't confirm it, mark it needs a human.

## Mobile and dark mode

19. Every desktop-only section has a mobile-only partner, and the reverse.
20. On mobile the email is one column, in the right order, with readable words inside the images.
21. Every image section has a solid background, so it holds up in dark mode.
22. The live-text footer and its links stay readable on a dark background. If you can't produce a dark-mode view, mark it needs a human.

## Size

23. The rendered HTML is under 85 KB. At 85 KB or more, Gmail clips the email: fail it.

## Footer and legal

24. The footer, unsubscribe link, legal name and address are live text, not inside an image.
25. The legal name and address are the client's, not an account default.
26. The unsubscribe and manage-preferences links are present.
27. Every legal footnote the offer needs is there, word for word from the client's files.

## Campaign settings

Skip if this is a template with no campaign.

28. The sender name and address are the client's usual ones.
29. The subject line and preview text match the approved pair in section 3. The preview text is not empty.
30. The audience and exclusions match section 1, segment for segment.
31. The campaign is a draft. Nothing is scheduled.
32. Smart Sending and tracking are as the account normally has them, unless section 1 says otherwise.

## From the brief

33. Every must-say item is in the email. No must-not-say item is.

## Check by eye

Always list these for the operator rather than passing them:

- How the email looks in a real inbox on a phone, in Gmail and Apple Mail.
- Dark mode on a real device.
- That the coupon code works at checkout.
- The send date and time, when they schedule it.
