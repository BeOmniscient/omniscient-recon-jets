# Omniscient Recon Lead Magnet — README

**What this is:** Two files describing a lead magnet you're going to build later. One file is for you. The other is for whoever builds it (a developer, an AI, or future-you).

---

## What you're building, in plain English

A free tool on your website where prospects enter their company info, verify their email, and 1–3 minutes later get a premium "Digital Report Card" auditing their entire online presence — exactly like the Jets.com report we just made together. The report ends with a "Book a call with Omniscient" button.

You collect the lead. They get a $5K-quality audit for free. The report is the sales pitch.

**How it works for the prospect:**

1. They land on `recon.omniscient.marketing` (or wherever you decide to host it)
2. They fill out a short form: name, email, company, website, phone
3. They get an email asking them to click a link to verify
4. They click the link
5. A page tells them "Your report is being generated, check your email in 5 minutes"
6. Behind the scenes, the system runs the recon (same one I just ran for Jets.com)
7. They get a second email: "Your report is ready — view it here"
8. They click, see their report, scroll to the bottom, hit "Book a call"
9. You get the lead in HubSpot the moment they verify their email

**How it works for you:**

You don't do anything. The system runs 24/7. You wake up, check HubSpot, and call the prospects whose reports look interesting.

---

## What you're getting in this download

**`technical-spec.md`** — A full technical specification written for a developer. Hand this to whoever builds this. It contains:
- Full architecture (10 services, what each does, how they talk to each other)
- All API contracts (what data flows where)
- Tech stack decisions (Cloudflare Workers + Pages, Resend, Anthropic API, HubSpot)
- Prompt engineering guidance for the LLM that generates each report
- Cost estimates per report
- Security & rate limiting requirements
- Testing strategy
- Deployment checklist

**`README.md`** — This file. Plain-English overview for you.

---

## Decisions you've already made

These are baked into the spec:

| Decision | Your choice |
|---|---|
| **How reports are generated** | LLM-powered (highest quality, ~$1–3 per report) |
| **Hosting** | Cloudflare Workers + Pages |
| **Gating** | Email verification required before generation |

**Decisions still open** (the dev or you will need to lock these before build starts):

- Domain — `recon.omniscient.marketing` (subdomain) vs `omniscient.marketing/recon` (path) vs standalone
- Email provider — Resend (modern, cheap) vs Postmark (gold standard, pricier) vs whatever HubSpot uses
- Whether to also push leads into Slack on submission (recommended yes)
- Whether to rate-limit per IP (recommended yes — 1 report per IP per 24 hours minimum)
- Whether to blocklist obvious junk submissions (Gmail/free-mail = OK; competitor agencies on a blocklist = recommended)

---

## What it'll cost you to build

**One-time build:** 3–5 days for an experienced Cloudflare + Node developer who's worked with the Anthropic API. 1–2 weeks if they're learning the stack as they go. Expect $5K–$15K if you contract it, or 1–2 weeks of your own time if you build it.

**Ongoing costs (per month):**
- Cloudflare Workers + Pages + R2 + KV: ~$5–25/mo at low volume, $50–200/mo at hundreds of reports/mo
- Anthropic API: $1–3 per report generated. 50 reports/mo = $50–150
- Resend or Postmark: $0–20/mo at low volume
- HubSpot API: included in your existing plan
- Apify (for the existing recon API's LinkedIn/GBP/Instagram scrapers): ~$0.10–0.50 per report
- **Realistic monthly run rate: $75–250 at 50 reports/month**

**ROI math:** If 1 in 20 reports books a call, and 1 in 5 calls becomes a $5K+ engagement, 50 reports/month produces ~2.5 closed deals worth $12.5K minimum. The tool pays for itself with the first lead.

---

## What you'll need before you start building

Sign up for these accounts ahead of time. The dev can't move without them.

1. **Cloudflare account** with Workers Paid plan ($5/mo minimum) — enables Queues, Durable Objects, longer execution time
2. **Anthropic API account** with billing enabled — get an API key with at least Tier 2 access
3. **Email provider account** — Resend or Postmark. Verify your sending domain (DKIM + SPF records on `omniscient.marketing`)
4. **HubSpot Private App token** — create one with Contacts and Deals write permissions
5. **Domain DNS access** — to point `recon.omniscient.marketing` (or whatever you choose) at Cloudflare
6. **The existing recon API** at `omniscient-recon-api.vercel.app` — confirm the API key is current and you have the env var

The dev will also need read access to the omniscient-recon skill files:
- `SKILL.md`
- `references/scoring-rubric.md`
- `references/report-card-design.md`
- `references/quality-gates.md`
- `references/recon-brief-schema.md`
- `examples/coffey-machinery-reference.html`
- `examples/coffey-machinery-recon-brief.json`
- `assets/omniscient-logo-light.b64.txt`
- `assets/omniscient-logo-dark.b64.txt`

These are the source of truth for what the LLM has to produce. Without them, the dev is guessing.

---

## How to pick this back up later

When you're ready to build, you have three options:

**Option A — Hand it to a developer.** Send them `technical-spec.md` and the skill files above. They'll know what to do. Budget $5K–$15K and 1–2 weeks.

**Option B — Have Claude (or another LLM) build it with a developer's oversight.** Open a new chat, attach `technical-spec.md` plus the skill files, say "build this." Claude can write all the code; you'll need someone technical to deploy and debug the integrations. Budget 2–3 days of focused work.

**Option C — Build it yourself.** If you've got Node.js + Cloudflare experience, the spec is detailed enough to follow. Budget 1–2 weeks part-time.

Whichever path: **don't skip the prompt-engineering phase.** The hardest part of this isn't the plumbing — it's getting the LLM to reliably produce a report that matches the Jets.com / Coffey quality bar every single time. Plan for 1–2 days of iteration there alone.

---

## What you're NOT building (worth being explicit)

To prevent scope creep when you pick this up:

- **Not a self-serve dashboard.** No login, no account management, no "view all my past reports." Each prospect gets one report, one URL, one CTA. Done.
- **Not a multi-tenant tool.** This is for Omniscient leads only. Not for resale.
- **Not a real-time generator.** Reports take 1–3 minutes. The flow is async (email-driven). Don't try to make it synchronous — it'll break and frustrate prospects.
- **Not a competitor to PJCC / SimilarWeb / SEMrush.** This is a sales asset, not a SaaS product. The point is to book the call, not to be a tool people use repeatedly.

Keep it ruthlessly focused on the lead-gen job and you'll ship it.

---

## Questions to answer before you re-engage

Write your answers down now while it's fresh. Future-you will thank you.

1. **What's the call-to-action at the bottom of the report?** Calendly link to a 30-min discovery call? HubSpot Meetings? Or something more aggressive (paid audit upsell)?
2. **What does the verification email say?** Tone, length, branding. Sample copy in the spec, but you'll want to write your own.
3. **What does the "report ready" email say?** Same.
4. **Do you want to retarget?** If yes, you need a Meta + LinkedIn pixel on both the landing page and the report viewer. Add to spec.
5. **Do you want to track which industries / company sizes are converting?** If yes, add UTM-aware tracking and HubSpot deal properties.
6. **Are there industries you DON'T want to serve?** Add them to a blocklist so they get a polite "we're not the right fit" message instead of consuming an API call.

---

That's the lay of the land. Both files are in your downloads. Put them on the back burner, focus on what's in front of you, and pick this up when you're ready to ship it.
