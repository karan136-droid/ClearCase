# ClearCase — Medical Intake Navigator

> AI-powered intake tool that transforms a patient's fragmented medical journey into a structured clinical summary, helping employers route complex cases to the right care before costs spiral.

---

## The problem

A small share of employees drives a disproportionate share of employer healthcare costs. These are patients whose complex conditions go undiagnosed as they cycle through a fragmented care system — seeing specialist after specialist, accumulating costs, getting conflicting opinions, with no one connecting the dots. The average diagnostic odyssey lasts 14 months and costs tens of thousands of dollars in unnecessary procedures before an accurate diagnosis is reached.

The fix — routing patients to a coordinated Center of Excellence — works. But employers have no way to identify who needs it, and patients have no way to advocate for themselves effectively.

---

## What ClearCase does

ClearCase conducts a warm, conversational 5-question intake interview with the employee. In about 8 minutes it collects:

- Their chief health concern in their own words
- When symptoms started and how they've progressed
- Which providers they've seen and what each concluded
- What treatments have been tried and their outcomes
- How the condition is affecting their daily life and work

It then generates a structured clinical summary — the kind of document that normally takes a care coordinator weeks to assemble from scattered records — that any specialist or Center of Excellence can act on immediately.

---

## Files

| File | Description |
|---|---|
| `clearcase_v4.html` | Standalone app — the full intake + summary UI |
| `README.md` | This file |

---

## How to deploy

### As a standalone web app
Host `clearcase_v4.html` on any static server (Vercel, Netlify, S3). No build step required.

### Connecting the AI summary generation
The summary is generated via the Anthropic API. Because browsers cannot call the API directly without exposing a key, you need a lightweight proxy:

```
Browser → Your proxy server → api.anthropic.com
```

1. Stand up a simple Express / FastAPI / Lambda endpoint
2. Store your `ANTHROPIC_API_KEY` as a server-side environment variable
3. In `clearcase_v4.html`, change the fetch URL from:
   ```
   https://api.anthropic.com/v1/messages
   ```
   to your proxy URL:
   ```
   https://your-api.yourcompany.com/v1/chat
   ```
4. Your proxy forwards the request to Anthropic and returns the response

### Embedding in a benefits portal
The app is a single self-contained HTML file with no external dependencies. Drop it into an iframe in your existing benefits portal:

```html
<iframe src="/clearcase/index.html" width="100%" height="700px" frameborder="0"></iframe>
```

---

## How the intake works

The conversation is split into 5 phases. Each phase has a pre-scripted question and a set of empathetic acknowledgment lines (randomly selected) so responses feel natural rather than templated. Quick-reply chips are offered at each step to lower the barrier for patients who struggle to articulate their situation.

| Phase | Focus |
|---|---|
| 1 — Chief concern | What is the main symptom or issue? |
| 2 — Timeline | When did it start? How has it progressed? |
| 3 — Providers | Who have they seen? What did each one find? |
| 4 — Treatments | What has been tried? Did anything help? |
| 5 — Impact | How is it affecting work and daily life? |

After step 5, the full transcript is sent to Claude to generate the clinical summary.

---

## Clinical summary output

The generated summary includes:

- **Chief complaint** — clinical restatement of the patient's concern
- **Timeline & progression** — structured onset and evolution
- **Providers & findings** — who said what
- **Treatments tried & outcomes** — what's been ruled out
- **Functional impact** — occupational and daily life effects
- **Clinical red flags** — diagnostic odyssey indicators
- **Diagnostic gaps** — what hasn't been adequately explored
- **Recommended next step** — specific and actionable
- **Odyssey risk rating** — High / Medium / Low with rationale

---

## Integrations (next steps)

- **Benefits portal SSO** — pre-fill employee ID so HR can match summaries to claims data
- **COE referral trigger** — High-risk summaries auto-generate a referral to a configured Center of Excellence (e.g. Mayo Clinic Complex Care Program)
- **Care coordinator dashboard** — aggregate flagged summaries for clinical review
- **Claims data enrichment** — cross-reference summary with existing claims to validate odyssey risk score

---

## Stack

- Vanilla HTML/CSS/JS — no framework, no build toolchain
- Anthropic API (`claude-sonnet-4-20250514`) for clinical summary generation
- Single file, zero external dependencies

---

## License

Internal prototype. Not for clinical use without appropriate medical review and regulatory assessment.
