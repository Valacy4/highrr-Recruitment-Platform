# Highrr — Full-Stack Hiring Platform

Highrr is a full-stack recruitment platform that connects employers and candidates. Recruiters can post jobs, manage applicants through a hiring pipeline, schedule interviews, and verify their company identity. Candidates can build rich profiles, get ATS-scored against job listings, set job alerts, and communicate directly with recruiters — all through one unified interface.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Environment Variables](#environment-variables)
- [Database Migrations](#database-migrations)
- [AI Features (Ollama)](#ai-features-ollama)
- [API Overview](#api-overview)
- [User Roles](#user-roles)
- [Contributing](#contributing)

---

## Features

### For Recruiters / Employers
- **Job Management** — Create, edit, and delete job listings with detailed requirements and skill tags
- **Applicant Pipeline** — Drag-and-drop Kanban board moving candidates through `Applied → Shortlisted → Interview → Selected / Rejected`
- **Candidate Search** — Browse and filter candidate profiles; view ATS match scores per job
- **Interview Scheduling** — Schedule and track interviews linked to specific applications
- **Messaging** — Direct in-app messaging between recruiters and candidates
- **Analytics Dashboard** — Overview of job performance, applicant funnel, and pipeline metrics
- **Employer Verification** — Multi-level trust system: verify company via GST number, domain email match, and admin review; earn `Basic`, `Verified`, or `Trusted` badges
- **Recruiter Reputation** — Community-driven reporting system; recruiters can be flagged for scam / fake job / no response

### For Candidates
- **Rich Profile Builder** — Add skills, work experience, education, projects, and social links
- **Resume Upload & Parsing** — Upload PDF/DOCX resumes; fields auto-populated using AI extraction
- **ATS Score** — Real-time match score (0–100) against any job listing, with strengths and improvement suggestions powered by a local LLM
- **Job Alerts** — Set keyword + location filters; get notified when matching jobs are posted
- **Notifications** — In-app notification feed for alerts, application updates, and messages
- **Candidate Tests** — Take skill assessments assigned by admins; results visible to recruiters
- **Forum** — Community discussion board with categories, threaded replies, voting, and moderation

### Platform-wide
- **JWT Authentication** — Access + refresh token flow; role-based route protection
- **Admin Panel** — Manage employer verification queue; create and assign candidate skill tests; moderate forum
- **AI Chatbot** — Embedded assistant powered by a local Ollama model (`qwen2.5:7b` by default)
- **Rate Limiting** — Per-endpoint rate limits via SlowAPI (configurable for login, register, etc.)
- **File Uploads** — Secure resume and document storage with configurable upload directory
- **GZip Compression** — Automatic response compression for payloads above 1KB

---

## Tech Stack

### Backend
| Layer | Technology |
|---|---|
| Framework | FastAPI |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| Database | PostgreSQL |
| Auth | JWT (python-jose + passlib bcrypt) |
| AI / LLM | Ollama (local, `qwen2.5:7b`) |
| Resume Parsing | pypdf + python-docx |
| Scheduling | APScheduler (async) |
| Rate Limiting | SlowAPI |
| Validation | Pydantic v2 |

### Frontend
| Layer | Technology |
|---|---|
| Framework | React 18 + TypeScript |
| Build Tool | Vite |
| Routing | React Router v6 |
| State Management | Zustand |
| Server State | TanStack Query (React Query v5) |
| UI Components | shadcn/ui + Radix UI |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Forms | React Hook Form + Zod |
| Drag & Drop | @hello-pangea/dnd |
| HTTP Client | Axios |
| Animations | Framer Motion |
| Testing | Vitest + Testing Library |

---

## Project Structure

```
highrr-employer/
├── backend/
│   ├── app/
│   │   ├── api/v1/endpoints/   # Route handlers (auth, jobs, applications, trust, forum, …)
│   │   ├── core/               # ATS engine, Ollama client, security, rate limiting
│   │   ├── models/             # SQLAlchemy ORM models
│   │   ├── schemas/            # Pydantic request/response schemas
│   │   ├── services/           # Business logic (match scoring, alert engine, forum, verification)
│   │   ├── db/                 # Session management and DB deps
│   │   └── main.py             # App entrypoint, middleware, router wiring
│   ├── alembic/                # DB migration scripts
│   ├── scripts/                # Dev utilities (seed DB, check migrations, sync schemas)
│   ├── uploads/                # Uploaded resumes and documents (gitignored)
│   ├── requirements.txt
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── pages/              # Recruiter pages (Jobs, Pipeline, Interviews, Analytics, …)
    │   │   └── candidate/      # Candidate pages (Dashboard, ATS Score, Job Alerts, …)
    │   ├── components/         # Shared UI components (Navbar, ChatBot, VerificationBadge, …)
    │   │   └── ui/             # shadcn/ui primitives
    │   ├── services/api.ts     # Axios API layer (all backend calls)
    │   ├── stores/useStore.ts  # Zustand global state
    │   ├── data/               # Types and mock data
    │   └── hooks/              # Custom React hooks
    ├── package.json
    └── vite.config.ts
```

---

## Getting Started

### Prerequisites

- **Python 3.11+**
- **Node.js 18+** and npm
- **PostgreSQL** (local or cloud — Supabase works great)
- **Ollama** (for AI/ATS features) — [install here](https://ollama.com)

### Backend Setup

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/highrr-employer.git
cd highrr-employer/backend

# 2. Create and activate a virtual environment
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up environment variables
cp .env.example .env
# Edit .env with your DATABASE_URL, SECRET_KEY, etc.

# 5. Run database migrations
alembic upgrade head

# 6. (Optional) Seed the database with sample data
python scripts/reset_and_seed_db.py

# 7. Start the development server
uvicorn app.main:app --reload
```

The API will be available at `http://127.0.0.1:8000`
Interactive Swagger docs: `http://127.0.0.1:8000/docs`

### Frontend Setup

```bash
cd highrr-employer/frontend

# Install dependencies
npm install

# Start the dev server
npm run dev
```

The frontend will be available at `http://localhost:5173`

Other useful commands:
```bash
npm run build       # Production build
npm run lint        # Lint with ESLint
npm run test        # Run Vitest tests
```

---

## Environment Variables

Copy `backend/.env.example` to `backend/.env` and fill in the values:

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `SECRET_KEY` | ✅ | JWT signing secret (min 32 chars) |
| `ALGORITHM` | — | JWT algorithm (default: `HS256`) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | — | Access token TTL (default: `60`) |
| `REFRESH_TOKEN_EXPIRE_DAYS` | — | Refresh token TTL (default: `7`) |
| `CORS_ORIGINS` | ✅ in prod | Comma-separated allowed origins |
| `ENVIRONMENT` | — | `development` or `production` |
| `UPLOAD_DIR` | — | Resume upload directory (default: `uploads`) |
| `OLLAMA_BASE_URL` | — | Ollama server URL (default: `http://localhost:11434`) |
| `QWEN_MODEL` | — | Ollama model name (default: `qwen2.5:7b`) |
| `RATE_LIMIT_LOGIN` | — | Max login attempts per window (default: `5`) |
| `RATE_LIMIT_REGISTER` | — | Max register attempts per window (default: `3`) |

---

## Database Migrations

Migrations are managed with Alembic.

```bash
# Apply all pending migrations
alembic upgrade head

# Create a new migration after model changes
alembic revision --autogenerate -m "your migration description"

# Check current migration state
python scripts/check_alembic_current.py
```

---

## AI Features (Ollama)

Highrr uses [Ollama](https://ollama.com) to run a local LLM for:

- **ATS Score insights** — strengths and improvement suggestions for a candidate's match to a job
- **Resume parsing** — field extraction from uploaded PDF/DOCX resumes
- **AI Chatbot** — in-app assistant for candidates and recruiters

Setup:

```bash
# Install Ollama (see https://ollama.com)
# Pull the default model
ollama pull qwen2.5:7b

# Ollama runs on http://localhost:11434 by default
```

If Ollama is not running, the backend starts successfully but AI features are degraded (the startup log will warn you). All non-AI features continue to work normally.

---

## API Overview

All routes are prefixed under the backend root. Swagger UI at `/docs`.

| Prefix | Description |
|---|---|
| `/auth` | Register, login, refresh token |
| `/users` | User profile management |
| `/jobs` | CRUD for job listings |
| `/applications` | Apply, track, and update application status |
| `/interviews` | Schedule and manage interviews |
| `/messages` | Direct messaging between users |
| `/analytics` | Recruiter dashboard metrics |
| `/trust` | Employer verification, recruiter reputation, user reports |
| `/alerts` | Candidate job alerts management |
| `/notifications` | In-app notification feed |
| `/forum` | Community forum (categories, threads, replies, votes) |
| `/candidate-profile` | Candidate profile CRUD and resume upload |
| `/tests` | Admin test management and candidate test taking |
| `/assistant` | AI chatbot endpoint |

---

## User Roles

| Role | Capabilities |
|---|---|
| `candidate` | Build profile, apply to jobs, take tests, use forum, set alerts |
| `recruiter` | Post jobs, manage pipeline, view candidates, schedule interviews, verify company |
| `admin` | All recruiter capabilities + manage verification queue, create tests, moderate forum |

---

