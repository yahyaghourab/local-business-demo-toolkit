# Local Business Demo Toolkit

**Build a free demo website for a local business, pitch it, get paid.**

Most local businesses don't need a sales pitch. They need to *see* the website they don't have yet. This toolkit is the complete demo-first pipeline: find a shop with a weak web presence, build it a real demo from verified facts, send one short pitch message with the link, and track replies and follow-ups until someone says yes.

No ads. No cold-calling. No portfolio required — the demo *is* the portfolio.

![The demo-first pipeline: find, verify facts, build demo, pitch DM, track, close](assets/pipeline.svg)

## What a demo looks like

![Fictional demo site mock for Juniper Lane Café, with a demo-concept footer](assets/demo-mock.svg)

*Fictional example. Every demo carries a discreet "demo concept — not the official site" footer until the owner says yes.*

![Pitch tracker with fictional rows](assets/tracker.svg)

## Why demo-first works

- **Owners ignore pitches, not pictures of their own shop.** A link showing *their* name, *their* menu, *their* photos gets opened. A generic "I build websites" message doesn't.
- **The gap is visible.** New cafés, barbershops, tattoo studios, and restaurants open every week with an Instagram page and nothing else — hours buried in posts, bookings lost in DMs, no page Google can find.
- **Your cost is time, not money.** One demo takes an afternoon (less with an AI coding agent). You only build for businesses you'd actually want as clients.
- **It works anywhere.** The playbook includes English and Arabic pitch templates and works for any market where owners live on Instagram/WhatsApp — which is most of them.

## What's inside

| Path | What it is |
|---|---|
| [`docs/playbook.md`](docs/playbook.md) | The full step-by-step: target selection, fact verification, demo standards, pitching, follow-ups, closing, ethics |
| [`templates/`](templates/) | Pitch DMs (EN + AR), follow-up nudges, a demo brief / facts sheet, and a pitch tracker (CSV + Markdown) |
| [`skills/`](skills/) | Agent skills that run the pipeline with Claude Code, Codex, or any SKILL.md-compatible agent |
| [`examples/fictional-cafe/`](examples/fictional-cafe/) | A complete worked example: facts sheet, demo brief, and pitch DM for an invented café |

## Quickstart

**By hand (no agent):**

1. Read [`docs/playbook.md`](docs/playbook.md) — it's the whole method in one sitting.
2. Pick one target using the selection criteria. One. Not ten.
3. Fill in [`templates/demo-brief.md`](templates/demo-brief.md) with verified facts only.
4. Build the demo to the standards in the playbook, publish it somewhere linkable.
5. Send the pitch from [`templates/pitch-dm-en.md`](templates/pitch-dm-en.md) (or the Arabic version), log it in the tracker, set your follow-up date.

**With an AI agent:**

Copy the folders in [`skills/`](skills/) into your agent's skills directory (e.g. `.claude/skills/` for Claude Code), then ask it to run the pipeline:

> "Use the local-business-demo-pitch skill. Find me three newly opened cafés in [city] with no website, verify their facts, and draft a demo brief for the best one. Don't send anything without showing me first."

The skills are written to be platform-agnostic: they describe the workflow and the quality bars, not any one vendor's tooling.

## Who this is for

- Freelancers and students who can build a landing page but have no clients yet
- Developers who want a first paying client without ads, marketplaces, or a portfolio site
- Anyone running (or wanting to run) an AI agent as a client-acquisition partner

You need: the ability to ship one good-looking page, a way to publish it at a public link, and the discipline to verify facts before you build.

## Honest status

This toolkit was extracted from a real run: 15 demos built and pitched to local businesses (cafés, barbershops, a tattoo studio, restaurants) across two markets in December 2026. At the time of writing, replies were still pending — **no revenue claims, no invented conversion rates.** The method, templates, and quality bars here are exactly what that run used; the results section will be updated with real numbers as they land, good or bad.

If you run this and get a yes (or an instructive no), open an issue or PR with what happened. Real field reports are the most valuable contribution this repo can get.

## The rules (non-negotiable)

1. **Verified facts only.** Never invent prices, hours, or phone numbers on a demo. A wrong detail costs more trust than a missing one.
2. **Disclose the demo.** Every demo carries a discreet "demo concept — not the official site" footer until the owner says yes.
3. **No spam.** One pitch, one follow-up, then stop. A "no" or silence after the nudge ends it.
4. **Never impersonate.** You are not the business, and the demo must never pretend to be.
5. **Approve before sending.** If an agent drafts it, a human reads the exact message before it goes out.

Full reasoning in the [playbook](docs/playbook.md#8-ethics-and-ground-rules).

## Roadmap

- [ ] Field results from the first 15-pitch run (reply rate, objections, closes)
- [ ] Demo starter template (single-file HTML with design tokens baked in)
- [ ] More pitch languages (ES, FR, UR) — contributions welcome
- [ ] Vertical-specific briefs (barbershop, café, tattoo, restaurant, detailing)
- [ ] Pricing research notes by market

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: field reports, translations, and vertical briefs are gold; keep templates short and claims honest.

## License

[MIT](LICENSE). Use it, fork it, sell websites with it. Attribution appreciated, not required beyond the license.
