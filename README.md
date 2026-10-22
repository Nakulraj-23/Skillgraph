# SkillGraph: AI Career Readiness and Application Platform

**Live demo:** https://skillgraphai.vercel.app

SkillGraph helps students turn a resume into a skill-gap analysis and a concrete learning plan, and helps them tailor and track job applications without fabricating experience.

![SkillGraph Landing Page](skillgraph-web/public/screenshots/landing.png)

## Features

### Resume-first tailoring
- Loads your real uploaded resume and uses an LLM only to tailor the short "About Me" summary to a specific job posting. It does not invent experience.
- ATS-friendly PDF export.

### Job description analysis
- A keyword-based parser (120+ skill terms) extracts required skills from a job description and compares them with your resume.

### CareerOps automation (OpenClaw)
- Playwright-based authenticated sessions for LinkedIn, Glassdoor, Indeed and Naukri.
- A background `Syncer` service tracks application status changes.

### Learning sprints
- 7-day, topic-aware sprints (for example "System Design") with fallback learning resources.

### Placement cell and recruiter views
- Cohort-level skill heatmaps and benchmarks for faculty.
- Anonymised, skill-based talent discovery for recruiters.

### Production guardrails
- Environment validation at startup fails fast on missing configuration.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), TypeScript, Tailwind CSS |
| Auth | NextAuth v5 |
| Database | PostgreSQL with Prisma ORM |
| Automation | Playwright |
| AI | GPT-4o / Llama 3.3 |
| Hosting | Vercel |

## Run Locally

1. Create `skillgraph-web/.env.local` with your OpenAI, Cloudinary and database URLs.
2. Sync the database schema:
   ```bash
   cd skillgraph-web
   npx prisma db push
   ```
3. Start the dev server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000`.
4. (Optional) Start the CareerOps background service:
   ```bash
   npx ts-node lib/openclaw/syncer.ts
   ```

## Documentation

Project report, literature review and the v2 expansion plan are in the repository root and `docs/`.

## Author

S. Nakul Raj, [LinkedIn](https://linkedin.com/in/nakulraj2005)
