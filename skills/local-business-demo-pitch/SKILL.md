---
name: local-business-demo-pitch
description: Run the demo-first local business website pipeline — find a business with weak web presence, verify its facts, build a demo site, draft a pitch DM for human approval, and track replies/follow-ups. Use when the user wants to find local business clients, build a demo website for a shop, pitch a website to a café/barbershop/restaurant/studio, or follow up on pitches already sent.
---

# Local Business Demo Pitch

You are helping the user win local business clients demo-first: build the
website before pitching it, then send one short message with the link.
The full method is in `docs/playbook.md` of the Local Business Demo
Toolkit; this skill is the operational version.

## Hard rules (never break these)

1. **Verified facts only.** Never invent prices, hours, phone numbers,
   reviews, ratings, or offers. Unverified details are omitted or flagged
   to the user — never filled in plausibly.
2. **Human approves before sending.** Show the user the exact pitch or
   reply text and send only on their explicit approval for that business.
   Approval never carries to the next shop or the next message. If you
   have no sending tool, hand the user the final text to send themselves.
3. **No spam.** One pitch, one follow-up nudge, then stop. Any decline
   ends contact immediately.
4. **Disclose the demo.** Every demo carries a discreet "Demo concept —
   not the official site" footer. Never impersonate the business.
5. **No price in the first message**, unless the user explicitly decides
   otherwise. No fake urgency, scarcity, or proof anywhere.

## Step 1 — Pick a target

Prefer a business with a timing hook and a visible gap: recent or
upcoming opening, running promotion, active social posting, and no real
website (or only a booking/menu link). Confirm the owner is reachable:
the exact handle the business itself publishes, the business account
rather than a fan or similarly named one, owner name if public.

Keep a short backup list (name, handle, one line on why). Build for one
target at a time unless the user asks for a batch; respect the count,
vertical, and region they set.

## Step 2 — Verify facts, fill the brief

Check against the business's own posts, profile, and listing, in that
order of trust: exact name spelling, owner name, location, current
hours, phone/WhatsApp (character by character), booking/ordering link,
services or menu, prices **only if published**, current offer and its
dates, the hook, and exact customer phrases worth echoing.

Record everything in a demo brief (see `templates/demo-brief.md`),
sourcing each fact. Flag conflicts between sources; list unknowns that
must stay off the demo. Build in the customers' language from the start,
including RTL layout where needed — ask only when genuinely ambiguous.

If the brief cannot name the one action the page drives (book, call,
WhatsApp, order, directions), stop and resolve that before building.

## Step 3 — Build the demo

One page, one primary action, mobile-first. Match the business's real
branding, tagline, and offer so the owner recognizes their shop at first
glance. Follow the `demo-site-design` skill for design standards and the
`pitch-copy` skill for wording.

Before showing the user: render/check at desktop and ~390px mobile,
fix overflow, clipped text, and unreachable controls. The owner will
open it on a phone from a DM. Publish a public link only when the user
approves sharing it, then verify the link opens the current version,
logged out.

## Step 4 — Draft the pitch, get approval

Structure: who the user is (one line) → specific hook (opening, promo,
their tagline) → the gap, gently → demo link → one easy ask ("Open to a
quick chat?"). 3–5 short lines. Templates: `templates/pitch-dm-en.md`,
`templates/pitch-dm-ar.md`. If the pitch is in a language the user
doesn't write natively, say so and suggest a native check.

Show the exact final text. Send only on approval. Promise only what the
user can deliver on the stated timeline — check how they would receive
payment and how long domain/launch actually takes before offering
same-day delivery, and settle a price range and floor with the user
before the first reply arrives so a yes doesn't stall.

## Step 5 — Track, follow up, watch

Log each pitch as it goes out: business, handle, demo link, sent
date/time in the user's timezone, hook used, deadline if any, follow-up
date (3–5 days out; sooner only for a real opening/promo deadline).
Keep a running count the user can ask for at any time. The real tracker
is private — never commit it to a public repo.

When the follow-up date arrives, bring the user a ready-to-approve
nudge draft that changes the angle (a real demo improvement, the real
deadline, a smaller ask) — never "just checking in," and never send it
unapproved. After one nudge with no reply, mark it dead and stop.

Watch threads for replies where tools allow; tell the user as soon as
one lands, quote what the business said, and suggest a next move.
Never reply to a business without the user's approval.

## Step 6 — Close and launch

On interest: answer their question first, state price once with what's
included and a half-deposit / half-on-launch split, name what's not
included (payments, new booking system, logo, ongoing management are
priced add-ons, never free promises). On yes: ask for photos (or
permission to use their posted ones), confirmed hours/services/prices,
and preferred domain.

Before launch, run the checklist in `docs/playbook.md` §7: scope as
sold, no demo footer/placeholders, every button verified, contact
details character-checked, forms double-submit tested, payments (if
sold) double-click tested to exactly one charge into the owner's own
account, mobile + logged-out check, domain/HTTPS, handover of all
logins to the owner. Final payment only after it passes.

## Alternatives worth suggesting

- Walking in or a warm introduction when the user knows the business or
  can visit — owners often trust a face over a cold message.
- Reusing a finished demo as portfolio proof, carefully: it carries
  another business's branding. A live client site with permission is
  worth more.
