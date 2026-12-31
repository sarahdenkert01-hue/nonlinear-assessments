# Nonlinear Assessments

**Clinician-led neurodevelopmental assessment workflow with structured scoring, clinical review, and optional LLM-assisted report drafting.**

## Purpose

Adult neurodevelopmental assessment involves synthesizing questionnaire responses, developmental context, clinical observations, and competing explanations. Nonlinear Assessments organizes that work into a structured workflow while preserving the clinician's responsibility for interpretation and final decisions.

## Clinical AI and evaluation focus

- Structured intake and theme-based scoring support clinical review rather than automatic diagnosis.
- Differential questions and clinical synthesis support exploration of evidence and uncertainty.
- Optional server-side LLM report drafting has a deterministic template fallback. Drafts require clinician review and editing.
- Clinician authentication, token-based intake, consent, audit events, and review workflows are part of the design.

## Validation and quality assurance

Representative tests in the repository include:

| Area | Examples of test coverage |
| --- | --- |
| Scoring | Trigger thresholds and theme flags |
| Differential reasoning | Executive-function context, masking, and suggested clinical questions |
| Clinical synthesis | Avoiding unsupported diagnostic language |
| Review UX | Findings review, question navigation, intake progress, and response handling |

See [`src/features/assessments/lib/scoring.test.ts`](src/features/assessments/lib/scoring.test.ts), [`src/features/assessments/lib/q62-context.test.ts`](src/features/assessments/lib/q62-context.test.ts), [`src/lib/domains/suggest-questions.test.ts`](src/lib/domains/suggest-questions.test.ts), and [`src/lib/domains/synthesize-summary.test.ts`](src/lib/domains/synthesize-summary.test.ts). Run `npm test` locally to verify the current checkout. These tests are software regression coverage, not independent clinical validation.

## Scope and safeguards

This is a clinician-facing project, not a stand-alone diagnostic instrument or substitute for professional assessment. Use only fictional or explicitly authorized test data. Do not publish clinical records, identifying information, or assessment materials without the necessary rights. External LLM use requires a separate privacy and data-handling review; this repository makes no claim of HIPAA compliance or clinical efficacy.

**Role:** clinician/product owner, requirements and clinical workflow design, AI-assisted development, iterative review and testing.

---

## Technical documentation
## Stack

- **Next.js 15** + TypeScript
- **Clerk** — clinician authentication
- **Prisma** + PostgreSQL
- **Anthropic Claude** (optional) — server-side report drafting
- Assessment module: `src/features/assessments/`

## Setup

### 1. Install and database

```bash
npm install
cp .env.example .env
# Set DATABASE_URL to your Postgres connection string, then:
npx prisma migrate dev --name init
```

### 2. Clerk (required for clinician routes)

1. Create an application at [clerk.com](https://dashboard.clerk.com)
2. Copy **Publishable key** and **Secret key** into `.env`:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
```

3. In Clerk Dashboard → **Paths**, set:
   - Sign-in URL: `/sign-in`
   - Sign-up URL: `/sign-up` (app redirects this to sign-in; no public registration UI)
   - After sign-in: `/dashboard`
4. In Clerk Dashboard → **Restrictions**, set sign-up mode to **Restricted** (invite-only)
   for production. This app treats every Clerk user as a clinician — do not leave public sign-ups on.

### 3. Optional: LLM report drafting

Add a Gemini or Anthropic API key to `.env` (Gemini is tried first if both are set):

```env
GEMINI_API_KEY=AIza...
```

Get a free key at [Google AI Studio](https://aistudio.google.com/apikey).

Without a key, **Generate report** still works using a structured template draft.

### 4. Run

```bash
npm run dev
```

Open **http://localhost:3000**

## Who can access what

| Route | Auth |
|-------|------|
| `/intake/[token]` | Public — client assessment journey |
| `/api/intake/[token]` (PATCH) | Public — legacy screener autosave |
| `/api/intake/[token]/modules…` | Public — journey module load/save/submit |
| `/dashboard`, `/cases/*`, `/api/intake` (POST) | **Clerk** — clinicians only |
| `/dev/preview` | Public in **development** only — full UI preview |

## Flow

1. Clinician signs in → **Dashboard** (`/dashboard`)
2. **Create intake link** (optionally link to a **Client** record) → send `/intake/{token}`
3. Client accepts **consent** → completes questionnaire (auto-save) → submits
4. Clinician filters dashboard (awaiting client, ready to review, etc.) → **Review**
5. Adjust themes, generate report, **finalize** or **export**, **mark as reviewed**
6. **Activity log** on each case shows consent, saves, reports, and link actions

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for production Postgres and email notifications.

## Dev preview (no Clerk)

In development, open **http://localhost:3000/dev/preview** (also linked from the home page):

- Walk through the client intake form
- Switch to clinician review
- Generate a report (template or Claude if `ANTHROPIC_API_KEY` is set)

Reports in dev preview are not persisted unless you use a real dashboard session.

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Dev server |
| `npm run db:push` | Sync Prisma schema |
| `npm run db:seed` | Create a sample submitted session (see console output) |
| `npm test` | Unit tests (scoring + report template) |

## Report generation

- `POST /api/assessments/:id/report` — generates and saves a draft (Clerk auth)
- Uses **Gemini** or **Claude** when an API key is set; otherwise a template draft
- Clinicians edit the draft in the review UI; changes auto-save via `PATCH /api/sessions/:id`
