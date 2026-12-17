# The Demo-First Playbook

The full method, start to finish. One target at a time until the pipeline is boring, then batch.

## 1. Pick a target worth building for

You're spending hours before anyone pays you. Spend them where a yes is plausible.

**Strong signals (want at least three):**

- **Timing hook** — opened in the last ~60 days, opening soon, running a promotion, new location, seasonal push. New owners are proud, reachable, and still setting things up.
- **Visible web gap** — no website, or only a booking/menu link in the bio. Hours and prices living in Instagram posts and story highlights.
- **Active socials** — posting regularly, replying to comments. An owner who posts is an owner who reads DMs.
- **Reachable owner** — the account is clearly the business itself (not a fan page), and ideally the owner's name is public. A pitch addressed to a person beats one addressed to a logo.
- **Real-world traction** — reviews exist, people tag the place, opening posts got engagement. You're selling a megaphone; make sure there's a voice.

**Weak signals (skip):**

- A working, current website already exists. You're not an upgrade pitch, you're a first-website pitch.
- Dormant account (no posts in months) — nobody home.
- Franchise/chain locations — the local manager can't say yes.
- Businesses whose customers never search online. A website has to plausibly bring bookings, orders, or calls.

Keep a short backup list while hunting (name, handle, one line on why), so a dead end doesn't restart the search from zero. Respect a batch size you set for yourself — quality of personalization drops fast past a handful per day.

## 2. Verify the facts before you build

The demo will show the owner's own business back to them. Every wrong detail reads as carelessness; every right detail reads as "this person did their homework."

**Research checklist** (from the business's own posts, profile, and listing — in that order of trust):

- [ ] Exact business name spelling, tagline if they use one
- [ ] Owner name(s), if publicly stated
- [ ] Location / neighborhood, address if published
- [ ] Opening hours — current ones, not a soft-opening schedule from three weeks ago
- [ ] Phone / WhatsApp number, character by character
- [ ] Booking or ordering link they already use (booking platform, DM, phone)
- [ ] Services or menu, with prices **only if they publish prices**
- [ ] Current offer/promotion and its end date
- [ ] The hook: opening date, anniversary, promo, signature item people post about
- [ ] Customer language: exact phrases from reviews/captions you can echo

**Rules:**

- **Unverified = omitted or flagged, never invented.** No published prices? Show services without prices. No phone? Use the DM/booking button they actually use. A missing detail is a question for the owner; a wrong detail is a reason to ignore you.
- **Note conflicts.** If two sources disagree (hours on the listing vs. hours in a post), use the business's own most recent post and flag the conflict in your brief.
- **Build in the customer's language from the start**, including RTL layout where needed. Retrofitting a translation onto a finished page looks like exactly what it is.
- Fill in [`templates/demo-brief.md`](../templates/demo-brief.md) as you research. If the brief can't name the one action the page drives, you're not ready to build.

## 3. Build the demo

One page. One action. Looks like paid work.

**Structure that works:**

1. Hero: business name, one-line value prop with place ("Walk-ins welcome — barbershop in [neighborhood]"), primary CTA, real photo or faithful concept imagery.
2. Services/menu with verified prices where published.
3. The hook: opening offer, signature item, story ("from coffee cart to our own spot").
4. Hours, location, directions.
5. One repeated primary CTA: book / call / order / WhatsApp — whatever they already use.
6. Footer: discreet **"Demo concept — not the official site"** until the owner says yes.

**Design standards** (full version in [`skills/demo-site-design`](../skills/demo-site-design/SKILL.md)):

- Start from a real design system or token set, not vibes. Match the business's actual branding so the owner recognizes their shop at first glance.
- No generic AI look: no default purple-blue gradient hero, no cards inside cards, no emoji as icons (use a real icon set, e.g. Lucide), one accent color doing real work.
- Type hierarchy obvious at a glance; spacing from one scale; body text 16px+.
- **Mobile first, checked at ~390px.** The owner will open your link on a phone, from a DM. Overflow, clipped text, or a buried CTA kills the pitch before the pitch.
- Imagery: their real photos if publicly posted and clearly theirs; otherwise labeled concept imagery. Never present a stock/generated image as their actual space or product.
- Copy: clarity over cleverness, benefits over features, their customers' words over marketing synonyms. No invented reviews, ratings, or urgency. Ever.

**Before pitching:** open the public link yourself, logged out, on a phone-sized viewport. Confirm it loads the current version, the CTA works, and every fact matches your brief.

## 4. Pitch

One short DM. Structure (templates in [`templates/`](../templates/)):

1. **Who you are, one line.** "I'm [name] — I build websites for local shops."
2. **The hook, specifically.** Congratulate the opening, name the promotion, echo their tagline. This line proves a human looked.
3. **The gap, gently.** "I noticed hours and menu are living in Instagram posts right now…" — observation, not criticism.
4. **The demo link.** "…so I went ahead and built you a demo to show what it could look like: [link]"
5. **One easy ask.** "If you like it, I can put it live on your own domain this week. Open to a quick chat?"

**Rules:**

- **No price in the first message.** The first DM sells a look, not a contract. Price enters when they ask or say they're interested.
- **3–5 short lines.** If it needs scrolling, cut it.
- **Personalization must connect to the gap.** A compliment that could go to any shop is spam with extra steps.
- **Human approves the exact text before sending** — especially if an agent drafted it. Approval for one shop never carries to the next.
- Send from an account that looks like a real person (real name, real photo, some history). Owners check.
- Time it like a human: business hours in their timezone, not 3 a.m.

## 5. Track and follow up

Log every pitch the moment it goes out: business, handle, demo link, date/time, hook used, any deadline (opening day, promo end). Use [`templates/tracker.csv`](../templates/tracker.csv) or the Markdown version. Keep your real tracker private — it contains other people's handles and your links.

**Follow-up cadence:**

- **One nudge, 3–5 days later** (sooner if an opening/promo deadline makes it genuinely time-sensitive — and only then).
- The nudge **changes the angle**, never "just checking in": a small improvement you made to their demo, the real deadline approaching, a smaller ask ("want the 2-minute walkthrough?").
- **Then stop.** One pitch + one nudge is persistence; a third message is spam. Silence is an answer.
- Any "no," "not interested," or "stop" ends contact immediately and permanently. Log it and move on.

Templates: [`templates/follow-up.md`](../templates/follow-up.md).

## 6. When they reply

Answer the actual question first. Then one next step. Make the yes small.

**Settle your price before the first reply arrives** so a yes doesn't stall while you think. Research what freelancers charge for a landing page in that market; a first-client "founding price" below custom-market rate is honest if you say why ("I'm building my first client list"). Decide your floor in advance and don't negotiate against yourself in the thread.

**A clean offer structure:**

- Total price, **half deposit to start, half when live**
- What's included, stated plainly: demo finished with their real photos/details, live on their own domain (domain cost separate, in their name), buttons linked to what they already use, a set number of revision rounds, a launch timeline you can actually hit, small fixes free for a defined window (e.g. 30 days)
- What's **not** included, also plainly: online payments, a new booking system, logo design, ongoing management. Those are later upsells, agreed and priced before work starts — never promised free in a DM to win the yes.

**Common replies:**

- *"How much?"* → State the price once, with what it includes and the deposit split. Then one question: "Want me to send exactly what I'd need from you to start?"
- *"Too expensive"* → One step down to your pre-decided floor, tied to reduced scope. If that's still a no, thank them, leave the demo link up, leave the door open. Do not keep dropping.
- *"Let me think"* → "Of course." Then ask what they'd want changed in the demo — it keeps the conversation alive better than a discount.
- *"Yes"* → Ask for exactly three things: best photos (or permission to pull from their socials), confirmed hours/services/prices, preferred domain name. Send deposit details only when your payment method actually works — test receiving money before you promise a link.

**Payment hygiene:** the domain, booking system, and any payment provider account belong to the owner, in their name. You wire things up; you never collect a client's customer payments into your own account, and you never hold the only copy of their logins.

## 7. Launch checklist (summary)

Nothing goes live until checked; final payment is requested only after it passes.

- [ ] Scope as sold is written down; nothing extra promised in DMs sneaks in
- [ ] No demo footer, placeholder text, invented prices, or concept photos remain
- [ ] Every button clicked and verified: call, WhatsApp, directions, booking/ordering
- [ ] Phone, address, hours match what the owner confirmed, character by character
- [ ] Forms/bookings tested end-to-end; double-submit creates one booking, not two
- [ ] If payments were sold: real provider, Pay button disables on first tap, idempotency key per checkout, double-click test = exactly one charge, declined-card and refund paths tested, money lands in the owner's account
- [ ] Mobile (~390px) and a second browser, logged out, like a customer
- [ ] Real domain + HTTPS, www and non-www both land correctly, share preview looks right, favicon is theirs
- [ ] Handover: owner has their logins, knows how to see bookings/orders and issue a refund

## 8. Ethics and ground rules

This pipeline only works while owners trust it. Protect that.

1. **Verified facts only.** No invented prices, hours, reviews, ratings, or urgency — on the demo, in the DM, anywhere.
2. **Disclose the demo.** "Demo concept — not the official site" footer until they buy. Never let a demo be mistaken for their real site, and never take bookings/orders through an unapproved demo.
3. **Never impersonate.** You're a freelancer who built a concept, not the business, not their agency, not a customer.
4. **No spam.** One pitch, one follow-up, then stop. Respect every no instantly. Don't mass-blast identical messages; if it could be sent to any shop unchanged, it isn't ready.
5. **Human approval before sending.** Agents draft; humans send. Read the exact message, every time.
6. **Their assets stay theirs.** Domain, accounts, and customer money in the owner's name. Hand over everything at launch.
7. **Promise only what you can deliver** on the timeline you state — including how you'll actually receive payment and how long a domain/launch really takes in that market.

## 9. After the first yes

- Deliver fast, over-communicate, get the testimonial and permission to show the site.
- Upsell one thing at a time, priced before work: local SEO basics (correct name/address/phone everywhere, LocalBusiness schema with verified facts, Google profile alignment), social post copy pack, logo/brand mini-kit, monthly updates.
- Track which hooks and verticals reply. With small numbers there's no statistical significance — change one variable per batch and stay honest about uncertainty.
- Reuse finished demos as portfolio proof carefully: they carry another business's branding. A live client site with permission beats ten demos.
