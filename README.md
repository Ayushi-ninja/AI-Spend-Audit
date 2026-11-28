# AI Spend Audit
 
**Find out where your team is overpaying for AI tools, and what to switch to.**
 
AI Spend Audit is a free web app that audits your team's spend on tools like Cursor, Claude, ChatGPT and GitHub Copilot. You enter your plans and seat counts, and it returns an itemized report: what you're paying, what you could be paying, and why.
 
Built as a lead-generation tool for [Credex](https://credex.rocks), a marketplace for discounted AI credits.
 
**Live demo:** [prompt-ledger-zewt.vercel.app](https://prompt-ledger-zewt.vercel.app)
 
<!-- Add 2-3 screenshots to /docs/screenshots and uncomment:
![Audit input form](docs/screenshots/input.png)
![Audit results](docs/screenshots/results.png)
-->
 
---
 
## Features
 
- **Instant audit.** Results render in the browser the moment you submit the form (under 5 ms), with no loading screen.
- **Per-tool recommendations.** Each tool gets a clear verdict (keep, downgrade, or switch) with the reasoning shown.
- **Total savings estimate.** A monthly and annual figure you can take straight to finance.
- **AI-written summary.** The Anthropic API generates a plain-English summary in the background while you read the numbers.
- **Shareable reports.** Every audit gets a unique public URL.
- **Email delivery.** Optionally email yourself the report (via Resend) after you've seen the results.
- **Spam protection.** A honeypot field plus rate limiting, with no CAPTCHA friction.
## Tech Stack
 
| Layer | Technology |
| --- | --- |
| Framework | Next.js + TypeScript |
| Database | Supabase (PostgreSQL) |
| AI summary | Anthropic API |
| Email | Resend |
| Hosting | Vercel |
 
## How It Works
 
```
User fills form
      │
      ▼
Rules engine runs in the browser (deterministic, <5 ms)
      │
      ├──► Results page renders immediately
      │
      └──► Background request: Anthropic API writes the summary
                  │
                  ▼
            Audit saved to Supabase  ──►  Public shareable URL
                  │
                  ▼
        Optional email capture  ──►  Report sent via Resend
```
 
---
 
## Quick Start
 
### Prerequisites
 
- Node.js 20+
- A [Supabase](https://supabase.com) project
- An [Anthropic API key](https://console.anthropic.com)
- A [Resend](https://resend.com) API key
### 1. Clone and install
 
```bash
git clone https://github.com/Ayushi-ninja/AI-Spend-Audit
cd AI-Spend-Audit/promptledger
npm install
```
 
### 2. Configure environment variables
 
Create a `.env.local` file in the `promptledger` folder:
 
```bash
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
ANTHROPIC_API_KEY=your_anthropic_key
RESEND_API_KEY=your_resend_key
RESEND_FROM_EMAIL=onboarding@resend.dev
NEXT_PUBLIC_APP_URL=http://localhost:3000
```
 
> `ANTHROPIC_API_KEY` and `RESEND_API_KEY` are server-side secrets. Never prefix them with `NEXT_PUBLIC_`, and never commit `.env.local`.
 
### 3. Set up the database
 
Run this in the Supabase SQL editor:
 
```sql
create table audits (
  id              uuid primary key default gen_random_uuid(),
  created_at      timestamptz default now(),
  public_url_id   text unique not null,
  audit_input     jsonb not null,
  audit_result    jsonb not null,
  email           text,
  company_name    text,
  role            text
);
 
create index audits_public_url_id_idx on audits(public_url_id);
```
 
### 4. Run the dev server
 
```bash
npm run dev
```
 
Open [http://localhost:3000](http://localhost:3000).
 
### Deploy to Vercel
 
```bash
npm install -g vercel
vercel
```
 
Then add every variable from `.env.local` under **Settings → Environment Variables** in the Vercel dashboard. Set `NEXT_PUBLIC_APP_URL` to your production URL.
 
---
 
## Design Decisions
 
### 1. The audit engine is hardcoded rules, not AI
 
Asking an LLM whether someone should downgrade their Cursor plan would give inconsistent answers that are hard to verify. A finance person needs to agree with the reasoning. Deterministic rules backed by cited pricing data are more trustworthy, reproducible, and cheaper to run. AI is used only where it's strong: writing the narrative summary.
 
### 2. Results are shown before email capture
 
Tools that gate results behind an email form lose a large share of users before they see any value. Here, the audit appears instantly and email is requested afterward, so the people who do share their email have already seen their savings number and are genuinely interested.
 
### 3. Local computation before the API response
 
The rules engine runs in the browser on submit, so the results page appears immediately. The Anthropic call happens in the background. The full round trip takes 3–4 seconds, but the app feels instant.
 
### 4. Supabase over Firebase
 
Future analytics (filtering audits by savings threshold, tool combination, or team size) are natural in SQL and awkward in Firestore. Supabase's free tier is also more generous for storage.
 
### 5. Honeypot over hCaptcha
 
hCaptcha adds friction for real users. A hidden form field that bots fill in and humans don't catches most automated submissions at zero UX cost. Rate limiting handles the rest.
 
---
 
## Roadmap
 
- [ ] Add more tools and pricing tiers to the rules engine
- [ ] Automated tests for the audit rules
- [ ] Admin dashboard for analytics on saved audits
- [ ] PDF export of the report
## Contributing
 
Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you'd like to change.
 
## Author
 
**Ayushi Rajput** · [GitHub](https://github.com/Ayushi-ninja) · [LinkedIn](https://www.linkedin.com/in/ayushi-rajput-91aa5b28b/)
 
