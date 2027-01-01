# Nonlinear Assessments

**Clinician-led neurodevelopmental assessment workflow with structured scoring, clinical review, and optional LLM-assisted report drafting.**

> [!IMPORTANT]
> **Clinical use with protected health information (PHI) requires a BAA-covered AI API.** Before sending real patient information to an external LLM, the clinician or deploying organization must have an executed Business Associate Agreement (BAA) with the provider that covers the specific API, account, model/service, and intended data-processing workflow. A standard API key, free developer tier, or consumer AI subscription is not sufficient by itself.
>
> If the provider or current integration is not covered, leave external LLM drafting disabled and use the structured template workflow instead. Use fictional test data for development and demonstrations. A BAA alone does not establish HIPAA compliance; the complete deployment, hosting, storage, integrations, access controls, and clinical data-handling practices require separate review.

## Purpose

Adult neurodevelopmental assessment involves synthesizing questionnaire responses, developmental context, clinical observations, and competing explanations. Nonlinear Assessments organizes that work into a structured workflow while preserving the clinician's responsibility for interpretation and final decisions.

## Clinical AI and evaluation focus

- Structured intake and theme-based scoring support clinical review rather than automatic diagnosis.
- Differential questions and clinical synthesis support exploration of evidence and uncertainty.
- Optional server-side LLM report drafting has a deterministic template fallback. For PHI, external drafting requires an approved BAA-covered API and configuration. Drafts require clinician review and editing.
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

This is a clinician-facing project, not a stand-alone diagnostic instrument or substitute for professional assessment. Use fictional test data in development and demonstrations. Do not publish clinical records, identifying information, or assessment materials without the necessary rights. External LLM use with PHI requires an executed BAA covering the actual API and workflow, plus a separate security and privacy review. This repository makes no claim of HIPAA compliance or clinical efficacy.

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

External LLM drafting is optional. **Do not configure an external provider for real patient data or PHI unless the exact API/service and its intended use are covered by an executed BAA and have been approved for your clinical deployment.**

For synthetic-data development only, the application supports Gemini or Anthropic credentials. The presence of an API key is not a compliance check.

```env
GEMINI_API_KEY=
ANTHROPIC_API_KEY=
```

The current configuration prioritizes Gemini when both credentials are set. Do not configure an unapproved provider alongside an approved one. Verify that the application's actual endpoint and service configuration are covered by your BAA; if your BAA-covered service requires a different integration, leave external drafting disabled until that integration is implemented and reviewed.

With no LLM API key configured, **Generate report** can use the structured template draft instead. This avoids external LLM transmission but does not certify the rest of the application as HIPAA compliant.

See [HHS guidance on cloud processing of electronic PHI and BAAs](https://www.hhs.gov/hipaa/for-professionals/faq/may-a-hipaa-covered-entity-or-business-associate-use-cloud-service-to-store-or-process-ephi/index.html).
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
- Generate a report with fictional test data only (template, or an appropriately configured external provider for synthetic testing).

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
- Uses **Gemini** or **Claude** when an API key is set; otherwise a template draft. The app does not automatically validate BAA coverage. Never transmit PHI to an unapproved service.
- Clinicians edit the draft in the review UI; changes auto-save via `PATCH /api/sessions/:id`
