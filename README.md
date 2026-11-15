<div align="center">

# SkillGraph

**An AI career platform for students, placement cells and recruiters.**
It finds a student's skill gaps, plans 7-day learning sprints, tailors a resume to each job,
and tracks applications across job platforms.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-PostgreSQL-2D3748?logo=prisma&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-NextAuth%20v5-7C3AED)
![Playwright](https://img.shields.io/badge/Automation-Playwright-2EAD33?logo=playwright&logoColor=white)

<img src="skillgraph-web/public/screenshots/landing.png" width="820" alt="SkillGraph landing page" />

</div>

**Contents:** [What it does](#what-it-does) · [Screenshots](#screenshots) · [Architecture](#architecture) ·
[Quickstart](#quickstart) · [Project layout](#project-layout) · [Limitations](#limitations) · [Docs](#docs) · [Team](#team)

## What it does

SkillGraph has three workspaces, one per role.

**Students**

- **Skill gap analysis and benchmarks.** Compares a student's skills with a target role and shows a readiness score.
- **7-day sprints.** Generates a focused learning plan for a chosen topic, such as system design, with learning resources and a YouTube fallback when a resource is missing.
- **Project ideas.** Suggests portfolio projects that close specific gaps.
- **Resume builder.** Starts from the student's real uploaded resume. The AI rewrites only the short summary for each job posting and adds no experience the student does not have. Exports an ATS-friendly PDF.
- **OpenClaw career agent.** Collects job postings, extracts required skills from each description with a keyword parser, scores the match, and tracks application status across LinkedIn, Glassdoor, Indeed and Naukri using the student's own signed-in browser sessions.

**Faculty (placement cell)**

- Cohort-level skill analytics, benchmarks across the institution and a campus-only job board.

**Recruiters**

- Skill-based talent search over anonymised student profiles.

## Screenshots

| Dashboard | OpenClaw agent |
|---|---|
| <img src="skillgraph-web/public/screenshots/dashboard.png" alt="Dashboard" /> | <img src="skillgraph-web/public/screenshots/agent.png" alt="OpenClaw agent" /> |

| 7-day sprint | Project ideas |
|---|---|
| <img src="skillgraph-web/public/screenshots/sprint.png" alt="7-day sprint" /> | <img src="docs/screens/project-ideas.png" alt="Project ideas" /> |

## Architecture

```mermaid
flowchart LR
    S[Student] --> W
    F[Faculty] --> W
    R[Recruiter] --> W
    W[Next.js 16 App Router<br/>React 19, Tailwind, shadcn/ui] --> A[API routes<br/>app/api]
    A --> AU[NextAuth v5<br/>role-based sessions]
    A --> DB[(PostgreSQL<br/>Prisma, 24 models and enums)]
    A --> LLM[LLM<br/>Llama 3.3 70B on Groq,<br/>OpenAI-compatible]
    A --> OC[OpenClaw<br/>scraper, matcher, scorer,<br/>applicator, syncer]
    OC --> PW[Playwright<br/>signed-in browser sessions]
    A --> Q[Background workers<br/>Bull + Redis]
    A --> CL[Cloudinary<br/>resume storage]
```

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui, Recharts, Framer Motion |
| Backend | Next.js API routes, NextAuth v5, Zod validation |
| Data | PostgreSQL with Prisma ORM |
| AI | Llama 3.3 70B through Groq's OpenAI-compatible API (any OpenAI-compatible endpoint works) |
| Automation | Playwright for job-platform sessions, Bull and Redis for background jobs |
| Files and mail | Cloudinary, `@react-pdf/renderer` for PDF export, SendGrid |

## Quickstart

Needs Node.js 20+ and a PostgreSQL database.

```bash
git clone https://github.com/Nakulraj-23/Skillgraph.git
cd Skillgraph/skillgraph-web
npm install
cp .env.example .env.local      # then fill in the values
npx prisma db push              # create the tables
npm run dev                     # http://localhost:3000
```

The app checks its environment at startup and stops with a clear message if a required variable is missing. See [`skillgraph-web/.env.example`](skillgraph-web/.env.example) for the full list.

To keep application statuses in sync, run the OpenClaw syncer in a second terminal:

```bash
npx ts-node lib/openclaw/syncer.ts
```

## Project layout

```text
skillgraph-web/
  app/(app)/         student workspace: dashboard, sprint, jobs, resume builder, OpenClaw
  app/(faculty)/     placement-cell workspace
  app/(recruiter)/   recruiter workspace
  app/api/           API routes
  lib/openclaw/      career agent: scraper, matcher, scorer, applicator, syncer
  lib/resume/        resume parsing and tailoring
  prisma/            database schema and seed script
  workers/           background job workers
docs/
  research/          IEEE paper drafts, literature review, project report, plans
  prototypes/        early single-file prototypes
  screens/           extra screenshots
```

## Limitations

- **No automated tests or CI yet.** Functional test cases are tracked in a spreadsheet in `docs/`.
- **Job-platform automation is fragile.** It depends on each site's page structure and on the user's own signed-in session, and each platform's terms of service apply.
- **Skill extraction is keyword-based**, so unusual phrasing in a job description can be missed.
- **Needs several external services** to run fully: PostgreSQL, an LLM API key, Cloudinary and, for background jobs, Redis.

## Docs

| File | For |
|---|---|
| [docs/research/SkillGraph_Project_Report.md](docs/research/SkillGraph_Project_Report.md) | Full project report |
| [docs/SkillGraph_Architecture_Document.docx](docs/SkillGraph_Architecture_Document.docx) | Architecture document |
| [docs/SkillGraph_Functional_Document.docx](docs/SkillGraph_Functional_Document.docx) | Functional specification |
| [docs/SkillGraph_IEEE_Paper_Final.docx](docs/SkillGraph_IEEE_Paper_Final.docx) | IEEE-format paper |
| [docs/research/LiteratureReview.html](docs/research/LiteratureReview.html) | Literature review |
| [docs/SkillGraph_Functional_Test_Cases.xlsx](docs/SkillGraph_Functional_Test_Cases.xlsx) | Functional test cases |

## Team

SkillGraph is a team project by:

- [ftaakash](https://github.com/ftaakash)
- [Nakulraj-23](https://github.com/Nakulraj-23)
