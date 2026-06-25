# job-tracker

A **local-first job-search command center**. Track every application through its pipeline, keep your profile/experience/contacts in one place, and lean on AI to parse job posts, score your fit, and draft the tedious writing — cover letters, answers, thank-you notes. Your data lives in a local SQLite database on your own machine, and the AI runs against your own Anthropic API key.

> Built to run my own job search end-to-end — and as a full-stack demonstration of Next.js, Prisma, and practical LLM integration.

---

## Features

**Pipeline & tracking**
- Drag-and-drop application board across stages (dnd-kit)
- Applications, jobs, interviews, contacts, and follow-ups — all linked
- A structured profile: experience, education, skills, target roles & salary

**AI-assisted (powered by Claude via the Anthropic API)**
- 📄 **Parse a job posting** into structured fields
- 🎯 **Score your fit** against a role from your profile
- ✍️ **Generate a tailored cover letter** for a specific application
- 🧾 **Generate a resume** targeted to a role
- 💬 **Suggest answers** to application/interview questions
- 📊 **Insights** across your pipeline
- 🤝 **Interview prep, salary-negotiation, and thank-you** helpers

**Local-first**
- SQLite (via Prisma) — no external database, no account, no cloud sync
- Runs entirely on `localhost`; your applications and notes never leave your machine
- AI calls go directly to Anthropic with *your* key

---

## Tech Stack

`Next.js (App Router)` · `TypeScript` · `Prisma` + `SQLite` · `Tailwind` + `shadcn/ui` · `react-hook-form` + `zod` · `dnd-kit` · `@anthropic-ai/sdk`

---

## Getting Started

### Prerequisites
- Node.js 18+
- An [Anthropic API key](https://console.anthropic.com/) (for the AI features)

### Setup

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env
$EDITOR .env          # add your ANTHROPIC_API_KEY

# 3. Create the local database
npx prisma migrate dev

# 4. Run it
npm run dev           # http://localhost:3000
```

The AI features are optional — the tracker works without an API key; the
AI-powered actions simply require one to run.

---

## Project Structure

```
src/
  app/                # App Router pages + API routes
    api/              # AI endpoints (insights, answers, interview-prep, …)
    applications/ jobs/ interviews/ contacts/ profile/ …
  components/         # Feature UIs + shadcn/ui primitives
  lib/
    ai/               # One module per AI capability
    anthropic.ts      # Anthropic client + model config
prisma/
  schema.prisma       # Profile, Experience, Education, Application, …
```

The AI layer is deliberately small and isolated — each capability
(`parse-job`, `score-fit`, `generate-cover-letter`, `generate-resume`,
`suggest-answer`, `generate-insights`) is its own module in `src/lib/ai/`,
with the model configured once in `src/lib/anthropic.ts`.

---

## Privacy

This is a single-user, local-first app. Your data stays in `dev.db` on your
machine. The only outbound calls are to the Anthropic API, and only when you
invoke an AI feature.
