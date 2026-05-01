# Omniscient Recon Lead Magnet — Technical Specification

**Purpose:** Build a public lead-generation tool that delivers a free, premium-quality "Digital Report Card" audit of any company's online presence. Email-gated, LLM-generated, hosted on Cloudflare. Lead is captured into HubSpot on email verification. Report is delivered async via email link.

**Status:** Specification only. No code has been written.

**Reference implementation of the report itself:** See the `omniscient-recon` skill in this repo / file system. The output of that skill (HTML report card + JSON brief) is what the production system must reproduce automatically. Two reference reports exist: `examples/coffey-machinery-reference.html` and the Jets.com pair we generated. Match or exceed that quality bar.

---

## 1. Architecture overview

```
┌─────────────────────────────────────────────────────────────────┐
│  PUBLIC                                                          │
│                                                                  │
│  Cloudflare Pages              Cloudflare Pages                  │
│  ┌─────────────────┐           ┌─────────────────┐               │
│  │  Landing page   │           │  Report viewer  │               │
│  │  /              │           │  /r/<reportId>  │               │
│  │  /verify?token= │           │  /thanks        │               │
│  └────────┬────────┘           └────────▲────────┘               │
│           │                             │                        │
│           │ POST /api/submit            │ GET /api/report/<id>   │
│           │                             │                        │
└───────────┼─────────────────────────────┼────────────────────────┘
            │                             │
┌───────────┼─────────────────────────────┼────────────────────────┐
│  EDGE     │                             │                        │
│           ▼                             │                        │
│  Cloudflare Workers                                              │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐ │
│  │  api/submit      │  │  api/verify      │  │  api/report    │ │
│  │  Rate-limit      │  │  Validate token  │  │  Read-only     │ │
│  │  Validate input  │  │  Push to HubSpot │  │  Serve HTML    │ │
│  │  Send verify ✉   │  │  Enqueue job     │  │  from R2       │ │
│  └──────────────────┘  └────────┬─────────┘  └────────────────┘ │
│                                 │                                │
│                                 ▼                                │
│                        Cloudflare Queue                          │
│                                 │                                │
│                                 ▼                                │
│                       ┌──────────────────┐                       │
│                       │  recon-worker    │  (consumer)           │
│                       │  Long-running    │                       │
│                       │  Calls recon API │                       │
│                       │  Calls Claude    │                       │
│                       │  Renders HTML    │                       │
│                       │  Writes to R2    │                       │
│                       │  Sends ready ✉   │                       │
│                       └──────────────────┘                       │
│                                 │                                │
└─────────────────────────────────┼────────────────────────────────┘
                                  │
            ┌─────────────────────┼─────────────────────┐
            ▼                     ▼                     ▼
    ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
    │  Recon API   │      │  Claude API  │      │  Resend API  │
    │  Vercel      │      │  Anthropic   │      │  Email       │
    │  (existing)  │      │              │      │              │
    └──────────────┘      └──────────────┘      └──────────────┘
            │                                            
            ▼                                            
    ┌──────────────┐                                    
    │  Apify       │      ┌──────────────┐              
    │  (LinkedIn,  │      │  HubSpot API │              
    │  GBP, IG)    │      │  CRM push    │              
    └──────────────┘      └──────────────┘              
                                                         
    State stores:                                       
      KV: rate limits, verification tokens, job status  
      D1: leads, reports metadata                       
      R2: rendered HTML reports + JSON briefs           
```

---

## 2. Component breakdown

### 2.1 Landing page (`pages/index.html`)
- Static HTML/CSS hosted on Cloudflare Pages
- Brand-aligned with Omniscient (Saira Condensed, navy/cream/gold palette — see `references/report-card-design.md` v2.3)
- Single form, single CTA: "Get your free Digital Report Card"
- Form fields (all required unless noted):
  - `firstName` (text, max 50)
  - `lastName` (text, max 50)
  - `email` (email validation, must not be free-mail blocked list — configurable)
  - `company` (text, max 100)
  - `website` (URL, must resolve via HEAD request server-side before acceptance)
  - `phone` (E.164 format, optional but recommended)
  - `industry` (select dropdown — drives platform map and follower benchmarks; see scoring-rubric.md)
  - `consent` (checkbox: "I agree to receive my report by email and follow-up communications from Omniscient")
- Honeypot field (`hp_company_url`, hidden via CSS, must be empty on submit)
- Cloudflare Turnstile widget on submit
- Client-side validation, no submission without passing
- Submit posts to `POST /api/submit`

### 2.2 Submission API (`workers/api-submit.ts`)
- Cloudflare Worker
- Validates input server-side (re-validate everything client-side did)
- Verifies website URL resolves (HEAD with 5s timeout)
- Validates Turnstile token with CF API
- Rate limits via KV: 1 submission per IP per 24h, 1 per email per 24h, 5 per `eTLD+1` of website per 7 days
- Generates `verificationToken` (32-byte random, URL-safe base64)
- Generates `leadId` (UUID v4)
- Stores in KV: `verify:{token}` → `{leadId, email, formData, expiresAt}` with 24h TTL
- Stores in D1 `leads` table: full form data + `status='pending_verification'`
- Sends verification email via Resend with link `https://recon.omniscient.marketing/verify?token={token}`
- Returns 200 with `{message: "Check your email to verify", leadId}`
- Error responses: 400 (validation), 409 (duplicate), 429 (rate limit), 5xx (system)

### 2.3 Verification page + worker (`pages/verify.html` + `workers/api-verify.ts`)
- Static page with JS that calls `POST /api/verify` with the token
- Worker:
  - Looks up `verify:{token}` in KV
  - If valid + not expired:
    - Pushes contact + deal to HubSpot
    - Updates D1 lead status to `verified`
    - Generates `reportId` (UUID v4)
    - Enqueues report-generation job into Cloudflare Queue
    - Deletes `verify:{token}` from KV (single-use)
    - Returns 200 with `{reportId, message: "Report queued, check email in ~5 minutes"}`
  - If invalid: 410 Gone with friendly message
  - If expired: 410 Gone with "request a new link" CTA
- Page renders a clean "Generation in progress" state with optional polling on `GET /api/report/{reportId}/status`

### 2.4 Recon worker — the heart of the system (`workers/recon-worker.ts`)
- Cloudflare Queue consumer
- Configured with extended CPU time (Workers Paid plan, up to 30 min via Durable Objects if needed; or split into multiple steps)
- Pipeline steps:

#### Step 1: Hydrate input data (parallel, ~30–45 sec)
Call existing recon API at `https://omniscient-recon-api.vercel.app/api/recon-full`:
```typescript
POST /api/recon-full
Authorization: Bearer ${RECON_API_KEY}
Content-Type: application/json
{
  url: leadData.website,
  companyName: leadData.company,
  city: null,  // unknown at submission time
  linkedinUrl: null,  // optional, derive from search if needed
  instagramHandle: null
}
```
Returns `{ data: { homepage, tracking, linkedin, gbp, instagram }, errors }`.

If a sub-call fails, continue with partial data and flag in the brief.

#### Step 2: Call Claude with the skill prompt (~60–120 sec)
This is the hardest part. The LLM must produce a complete, validated JSON brief matching `recon-brief-schema.md`. Use the Anthropic API with the following structure:

```typescript
POST https://api.anthropic.com/v1/messages
Authorization: Bearer ${ANTHROPIC_API_KEY}
anthropic-version: 2023-06-01
{
  model: "claude-opus-4-7",  // current flagship; verify model string at build time
  max_tokens: 16000,
  system: SYSTEM_PROMPT,  // see Section 4
  messages: [
    {
      role: "user",
      content: USER_PROMPT  // see Section 4
    }
  ],
  tools: [
    { type: "web_search_20250305", name: "web_search" }
  ]
}
```

The model needs `web_search` because Tracks 6–9 (AI visibility, press, competitors) are not covered by the recon API. Budget for 8–15 web_search calls per report at the model's discretion.

**Output format:** strict JSON only. No prose. Validate against `recon-brief-schema.md` JSON schema before proceeding. Retry once with stricter instructions if validation fails.

#### Step 3: Render HTML from JSON brief (~1 sec)
Use a deterministic template engine (Handlebars, Nunjucks, or hand-rolled string interpolation) to produce HTML matching the gold-standard reference. Template lives in the repo, not in the LLM.

The template must reproduce:
- Sticky nav with embedded Omniscient logo (base64 from `assets/omniscient-logo-dark.b64.txt`)
- Hero with grade circle + 8 mini-grade row + company snapshot (4×2 grid)
- 8 category scorecards (3-column grid)
- Tracking & pixel stack panel (dark navy, 12+ items)
- Platform presence matrix (10–12 platforms)
- Reputation deep-dive with Chart.js
- AI search visibility (4 cards)
- Competitor benchmark (5 cards + 12+ row table)
- Top 5 opportunities (dark navy, ranked)
- CTA section with Calendly/HubSpot embed
- Footer with embedded light logo

All styling in the template — no LLM-generated CSS at runtime. CSS is fixed; only data slots are filled.

#### Step 4: Persist + notify (~1 sec)
- Write HTML to R2: `r2://reports/{reportId}.html`
- Write JSON to R2: `r2://briefs/{reportId}.json`
- Update D1 record: `reports.status = 'ready'`, `reports.generated_at = now()`
- Send "ready" email via Resend with link `https://recon.omniscient.marketing/r/{reportId}`
- Update HubSpot deal with link to the report

If any step fails: update D1 status to `failed`, send failure email with apology + manual support link, alert ops via configured channel.

### 2.5 Report viewer (`pages/r/[reportId].html` + `workers/api-report.ts`)
- Cloudflare Pages route with dynamic param
- On request: fetch HTML from R2 via worker, return with proper headers
- Cache: 1 hour edge cache, since reports are immutable once generated
- Optional: verify the requesting session has the right token (for stricter gating). Default open with obscure URL.
- Set headers: `Content-Type: text/html; charset=utf-8`, `X-Robots-Tag: noindex` (don't leak prospect data into search), `Cache-Control: public, max-age=3600`

### 2.6 Storage schemas

**KV namespaces:**
- `RATE_LIMITS` — keys: `rl:ip:{ip}`, `rl:email:{email}`, `rl:domain:{eTLD+1}`. TTLs vary.
- `VERIFICATION` — keys: `verify:{token}`. 24h TTL.
- `JOB_STATUS` — keys: `job:{reportId}`. Values: `queued | running | ready | failed`. 30d TTL.

**D1 tables:**

```sql
CREATE TABLE leads (
  id TEXT PRIMARY KEY,                  -- UUID
  email TEXT NOT NULL,
  first_name TEXT NOT NULL,
  last_name TEXT NOT NULL,
  company TEXT NOT NULL,
  website TEXT NOT NULL,
  phone TEXT,
  industry TEXT NOT NULL,
  consent BOOLEAN NOT NULL DEFAULT 0,
  status TEXT NOT NULL,                  -- pending_verification | verified | failed
  verified_at INTEGER,                   -- unix epoch
  hubspot_contact_id TEXT,
  hubspot_deal_id TEXT,
  ip_address TEXT,
  user_agent TEXT,
  utm_source TEXT,
  utm_medium TEXT,
  utm_campaign TEXT,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

CREATE TABLE reports (
  id TEXT PRIMARY KEY,                   -- UUID, this is the public {reportId}
  lead_id TEXT NOT NULL REFERENCES leads(id),
  status TEXT NOT NULL,                  -- queued | running | ready | failed
  html_r2_key TEXT,
  brief_r2_key TEXT,
  recon_api_response_r2_key TEXT,        -- archived for debugging
  claude_input_tokens INTEGER,
  claude_output_tokens INTEGER,
  claude_cost_usd REAL,
  generation_time_ms INTEGER,
  failed_reason TEXT,
  created_at INTEGER NOT NULL,
  generated_at INTEGER,
  viewed_at INTEGER                      -- first time the report URL was hit
);

CREATE INDEX idx_leads_email ON leads(email);
CREATE INDEX idx_leads_status ON leads(status);
CREATE INDEX idx_reports_lead_id ON reports(lead_id);
CREATE INDEX idx_reports_status ON reports(status);
```

**R2 buckets:**
- `recon-reports` — `reports/{reportId}.html`, `briefs/{reportId}.json`, `raw/{reportId}.json`

---

## 3. External integrations

### 3.1 Existing recon API (Vercel)
- Base URL: `https://omniscient-recon-api.vercel.app`
- Auth: `Authorization: Bearer ${RECON_API_KEY}` (already provisioned)
- Primary endpoint: `POST /api/recon-full` (orchestrator, ~30–45s)
- Fallback per-track endpoints documented in `SKILL.md` § "API endpoints"
- Returns JSON. Partial failures don't kill the run.

### 3.2 Anthropic API
- Base URL: `https://api.anthropic.com/v1/messages`
- Auth: `x-api-key: ${ANTHROPIC_API_KEY}`
- Required header: `anthropic-version: 2023-06-01`
- Model: confirm latest at build time (currently `claude-opus-4-7`)
- Tools: `web_search_20250305` is required
- Cost: budget $1–3 per report. Use prompt caching aggressively — the system prompt with the full skill content is large but cacheable across runs

### 3.3 Resend (or Postmark)
- Base URL: `https://api.resend.com/emails`
- Auth: `Authorization: Bearer ${RESEND_API_KEY}`
- Two transactional templates needed:
  - **Verification email** — short, single CTA button to verify link, 24h expiry warning
  - **Report ready email** — slightly longer, linked thumbnail/preview, primary CTA "View your Report Card", secondary CTA "Book a 30-min call"
- Sending domain MUST be DKIM + SPF verified on `omniscient.marketing` or a subdomain
- Implement bounce handling: if a verification email bounces, mark the lead's email as invalid in D1 and don't retry

### 3.4 HubSpot
- Use Private App token, scoped to: `crm.objects.contacts.write`, `crm.objects.deals.write`, `crm.schemas.deals.read`
- On verification:
  - Upsert contact by email (don't create dupes; `POST /crm/v3/objects/contacts/search` first, then create or update)
  - Create deal in your "Recon Lead" pipeline with stage "Report Generated"
  - Set custom properties: `recon_report_url`, `recon_industry`, `recon_grade`, `recon_top_opportunity`
- On report ready: update deal with the report URL
- On report viewed: update deal stage to "Report Viewed"
- On call booked (Calendly webhook → your worker → HubSpot): update stage to "Call Booked"

### 3.5 Cloudflare Turnstile
- Site key: client-side widget on landing page
- Secret key: server-side validation in `api-submit`
- Free tier sufficient

---

## 4. Prompt engineering

This is the highest-risk part of the build. Plan for 1–2 days of iteration.

### 4.1 System prompt structure

The system prompt should embed the full skill content (the same files I read to do the Jets.com recon manually):
1. The skill's `SKILL.md` content (the workflow + principles)
2. `references/scoring-rubric.md` (the 8 categories, weights, sub-scores)
3. `references/quality-gates.md` (the pre-delivery checklist as success criteria)
4. `references/recon-brief-schema.md` (the strict JSON schema the model must produce)
5. The Coffey example brief as a reference shape
6. Output instructions: "You output JSON only. No prose. Schema-validated."

This prompt is large (~25–40K tokens). Use Anthropic prompt caching to amortize the cost across runs — the system prompt is identical for every run.

### 4.2 User prompt structure

```
You are running a Digital Report Card recon for the following prospect.

PROSPECT INPUT:
- Company: {company}
- Website: {website}
- Industry: {industry}
- Location (if known): {city, region}

DATA FROM RECON API (Tracks 1, 2, 3, 4, 5):
{recon_api_response_json}

YOUR TASK:
1. Use web_search to fill in Tracks 6 (AI visibility), 7 (competitors), 8 (press), 9 (competitor benchmark)
2. Score all 8 categories per the rubric in your system prompt
3. Identify 6–12 weaknesses, each mapped to fixable_via service-line slugs
4. Identify 3–5 top opportunities, ranked
5. Produce the full recon brief as JSON, matching the schema in your system prompt

OUTPUT: Valid JSON only, conforming to the recon-brief-schema. No markdown, no prose, no preamble. Begin your response with `{` and end with `}`.

The output will be parsed and rendered into HTML by a downstream template. If the JSON is malformed, the report fails. Treat schema compliance as the primary success criterion.
```

### 4.3 Validation

After Claude returns:
1. Parse as JSON. If parse fails, retry once with: "Your previous output was not valid JSON. Output ONLY valid JSON, starting with `{` and ending with `}`."
2. Validate against the JSON schema. If validation fails, retry once with the specific validation errors injected into the prompt.
3. After 2 failed attempts, mark the report as failed and send the apology email.

### 4.4 Quality monitoring

For the first 50 production reports:
- Manually review every output before it's emailed (build an approval queue)
- Tune the system prompt based on patterns of failure
- After 50 successful unattended runs, switch to spot-check mode (review every 10th)

---

## 5. Security & abuse prevention

- **Rate limiting** as defined in 2.2
- **Honeypot field** in form
- **Cloudflare Turnstile** on submission
- **Email verification** before any expensive operation runs
- **Domain blocklist** for known abuse / competitor agencies (configurable in KV)
- **Disposable email blocklist** (e.g. mailinator, guerrillamail) — use a maintained list like disposable-email-domains
- **HMAC-signed verification tokens** so they can't be forged
- **Single-use tokens** (deleted from KV on use)
- **No PII in URLs** — `reportId` is opaque UUID, not derived from email
- **R2 reports have `noindex` header** so prospect data doesn't leak into search
- **No JS execution of LLM output** — the LLM produces JSON, not code. Template renders HTML. The only LLM-influenced strings that hit the DOM are text content (escaped) and known structural fields.
- **Output sanitization** — even though the LLM produces JSON, sanitize all string fields before insertion into HTML template (escape `<`, `>`, `&`, `"`, `'`)
- **Spend cap on Anthropic API** — set a daily ceiling that pages someone if exceeded (e.g. $50/day). Catches both legitimate spikes and abuse.

---

## 6. Cost model

Per report, at expected volumes:
- Recon API call: $0.10–$0.50 (Apify costs)
- Claude API call: $1.00–$3.00 (input ~30K cached tokens at $0.30/MTok, output ~10K tokens at $15/MTok, plus 8–15 web_search calls)
- Cloudflare compute: <$0.01
- Email delivery (2 emails): <$0.01
- Storage: negligible
- **Total: $1.20–$3.50 per report**

Monthly fixed:
- Cloudflare Workers Paid: $5
- Resend free tier: $0 (up to 3K emails/month)
- HubSpot: existing
- Domain: existing

Variable at 50 reports/mo: $60–$175 + $5 = ~$65–$180/mo all-in.

---

## 7. Testing

**Unit tests:**
- Form validation
- URL normalization
- Token generation + validation
- HubSpot push
- Email rendering

**Integration tests:**
- End-to-end with a known test domain (e.g. omniscient.marketing's own site)
- Verify HTML output matches reference structure (selector-based assertions)
- Verify JSON brief passes schema validation

**Load tests:**
- Submit 10 leads in 60 seconds — should rate-limit appropriately
- Submit from same IP repeatedly — should block after 1 per 24h
- Submit with junk URLs — should reject before queuing job

**Manual QA on first 50 production runs.**

---

## 8. Deployment checklist

Pre-build:
- [ ] Cloudflare account on Workers Paid plan
- [ ] Anthropic API key, Tier 2+
- [ ] Resend account, sending domain verified
- [ ] HubSpot Private App token
- [ ] Domain DNS pointed at Cloudflare
- [ ] Recon API key confirmed working
- [ ] All skill reference files accessible to dev

Build phase:
- [ ] Static landing page deployed to Cloudflare Pages
- [ ] All 4 Workers deployed and routed
- [ ] D1 database created and migrated
- [ ] R2 bucket created with appropriate access
- [ ] KV namespaces created
- [ ] Cloudflare Queue created
- [ ] Email templates designed and tested
- [ ] HTML report template tested against reference brief
- [ ] System prompt iterated on at least 5 test runs
- [ ] Schema validation tested with malformed inputs

Pre-launch:
- [ ] Manual run of 5 different industries — verify quality
- [ ] Spend cap configured on Anthropic
- [ ] Bounce handling tested on Resend
- [ ] HubSpot deal flow verified end-to-end
- [ ] noindex on report URLs confirmed
- [ ] Privacy policy + terms updated
- [ ] Consent checkbox copy reviewed by legal/founder

Launch:
- [ ] Soft launch — share URL with 5 trusted contacts
- [ ] Review all 5 outputs manually
- [ ] Adjust prompt as needed
- [ ] Open to public traffic
- [ ] Monitor first 50 runs in approval queue mode
- [ ] After 50 clean runs, switch to spot-check mode

---

## 9. Open decisions (lock these before build starts)

- [ ] Final domain — `recon.omniscient.marketing` vs `omniscient.marketing/recon` vs standalone
- [ ] Email provider — Resend vs Postmark vs HubSpot transactional
- [ ] Industry list — finalize the dropdown in the form
- [ ] Free-mail policy — accept Gmail/Outlook? Or business email only?
- [ ] CTA at end of report — Calendly vs HubSpot Meetings vs custom flow
- [ ] Retargeting pixels on landing + viewer pages?
- [ ] Slack notification on every verified lead?
- [ ] Industry blocklist — any sectors you don't want to serve?

---

## 10. Out of scope

- Multi-tenant / white-label
- Self-serve account / login / dashboard
- Synchronous in-browser report generation
- Re-running the recon for the same company
- A/B testing the report design
- Mobile apps
- API for third parties to call

These are explicitly excluded to keep scope sane. If they come up later, they're a v2.

---

## 11. Future enhancements (post-launch v1.5+)

Not part of the initial build. Captured here so they don't get lost.

- Auto-detect industry from website content (eliminates the dropdown)
- Auto-detect LinkedIn URL + Instagram handle from site footer
- Personalize the email copy based on industry / grade
- Slack notification with grade + top opportunity for hot leads
- Weekly aggregate report to founder: leads by industry, conversion rates, avg grade
- Cache + reuse partial recon data if a competitor is researched twice within 30 days
- Add `pdf` export endpoint that converts the HTML to a downloadable PDF
- A/B test the CTA copy at the bottom of the report

---

End of specification.
