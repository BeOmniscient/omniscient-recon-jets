# Omniscient Recon — Jets.com

Sample Digital Report Card produced by the **Omniscient Recon** methodology, plus the technical specification for an automated lead-magnet version of the same.

## What's in here

```
.
├── reports/
│   └── jets-com/
│       ├── digital-report-card.html    ← Rendered audit (open in browser)
│       └── recon-brief.json            ← Machine-readable findings
└── docs/
    ├── lead-magnet-readme.md           ← Plain-English overview of the lead-magnet build
    └── lead-magnet-technical-spec.md   ← Full technical spec for an automated version
```

## The report

[`reports/jets-com/digital-report-card.html`](reports/jets-com/digital-report-card.html) is a single-file interactive audit of [jets.com](https://jets.com), a 17-year founder-owned private aviation broker. It scores the company across 8 weighted categories — Reviews, Website, Tracking, Social, AI Search Visibility, Local SEO, Competitor Position, News & Press — and benchmarks them against five named competitors (NetJets, VistaJet, Sentient, Wheels Up, Paramount Business Jets).

The HTML is fully self-contained: open it in any browser. It includes Chart.js visualizations, embedded Omniscient branding, and a print-ready stylesheet for PDF export.

**Headline result:** Overall grade **D · 53/100**. Premium new infrastructure (April 2025 Next.js rebuild) sitting on the strongest domain in the category, but punching far below its weight on the trust signals AI engines and HNW buyers use to verify.

The accompanying [`recon-brief.json`](reports/jets-com/recon-brief.json) is the same findings in a machine-readable schema designed to feed downstream tooling (proposal generation, CRM enrichment, etc.).

## The methodology

The report was produced by the `omniscient-recon` skill — a structured workflow combining 9 research tracks (homepage, tracking, LinkedIn, social, reviews, AI visibility, local SEO, press, competitor benchmark), an 8-category weighted scoring rubric, and a strict quality-gate checklist.

The skill is reproducible: the same inputs produce comparable outputs. Reference example for a different industry (B2B industrial woodworking machinery) is described in the technical spec.

## The lead magnet build

[`docs/lead-magnet-readme.md`](docs/lead-magnet-readme.md) and [`docs/lead-magnet-technical-spec.md`](docs/lead-magnet-technical-spec.md) describe an automated version of the recon, deliverable as a public lead-generation tool. Key shape:

- Public form on `recon.omniscient.marketing` (or similar)
- Email-gated: prospect verifies, then report generates async
- Cloudflare Workers + Pages + R2 + KV + D1
- Anthropic Claude API for scoring + narrative
- Existing Apify-backed recon API for deterministic data
- Resend for transactional email
- HubSpot CRM integration

Realistic build: 3–5 days for an experienced Cloudflare + Node developer. ~$1–3 per generated report in API costs. See `lead-magnet-technical-spec.md` for the full architecture, contracts, and deployment checklist.

## About Omniscient Marketing

Full-stack marketing, sales, and AI/automation services. [omniscient.marketing](https://omniscient.marketing)

---

*Public repo. Reports and methodology are shared as portfolio + reference material.*
