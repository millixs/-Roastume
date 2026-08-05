# Roastumé — AI Resume Analyzer & ATS Optimizer

> Upload your resume, get an instant ATS score, actionable feedback, and AI-rewritten bullet points. Then track every iteration until you're interview-ready.

**Score it. Fix it. Track it. Export it.**

Turn a static PDF into a measurable, improvable document with version history and analytics built in.

[![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Gemini](https://img.shields.io/badge/AI-Google_Gemini-4285F4?logo=google&logoColor=white)](https://ai.google.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)

---

## What Is This?

Roastumé is a full-stack web application that helps job seekers improve their resumes against Applicant Tracking Systems (ATS). Upload a PDF, and the app extracts the text, runs a structured AI analysis via Google Gemini, and returns a 0–100 ATS score with a detailed breakdown, prioritized issues, strengths, keyword gaps, and rewritten bullet points you can apply in one click.

Most resume tools give generic advice or a single score with no way to iterate. Roastumé treats your resume as a living document: every upload creates **Version 1**, every applied rewrite creates a new version, and every analysis is stored so you can compare diffs, watch your score evolve on a chart, and export a polished PDF when you're done.

---

## Project Showcase

![Roastumé Demo](application_screenshots/demo.gif)

<p align="center">
  <a href="https://roastume-nine.vercel.app/">
    <img src="https://img.shields.io/badge/Live_Demo-roastume--nine.vercel.app-646CFF?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo"/>
  </a>
</p>

---

## Screenshots

### Dashboard

![Dashboard](application_screenshots/dashboard.png)

Your home base after signing in : ATS score KPIs, a score evolution chart, profile stats (resumes, rewrites, analyses), a version stack of recent iterations, and a live activity feed of uploads and analyses.

---

### Resumes

![Resumes](application_screenshots/resumes.png)

Upload new PDFs via drag-and-drop and browse all saved resumes in one place. Each row shows the title, latest ATS score, and last-updated time, click through to run analysis or apply AI rewrites.

---

### Insights

![Insights](application_screenshots/insights.png)

Cross-resume analytics at a glance. Average and best ATS scores, a chronological score trend chart, top recurring issues, and keyword coverage patterns aggregated across every analysis you've run.

---

### Versions

![Versions](application_screenshots/versions.png)

Every resume iteration in a single searchable list. Filter by uploads vs. AI rewrites, search by title or version label, and jump directly to any version's detail page.

---

### History

![History](application_screenshots/history.png)

A chronological activity timeline grouped by day. Uploads, analyses, and rewrites are each tagged and filterable so you can trace exactly when and how your resume improved over time.

---

## Features

### Landing Page (`/`)

- Marketing hero with animated dashboard preview
- Feature grid — ATS scoring, AI rewrites, keyword optimization, version history, diff comparison, analytics, PDF export
- Step-by-step **How It Works** section
- Benefits, testimonials, and sign-up CTA

### Dashboard (`/dashboard`)

- **ATS Score** stat card with delta vs. first analysis
- **Score evolution chart** — track improvement over time (Recharts)
- **Profile card** — resume count, rewrite count, analysis count
- **Version stack** — latest iterations across all resumes
- **Activity feed** — recent uploads, analyses, and rewrites
- Empty state with guided first-upload CTA for new users

### Resumes (`/resumes`)

- Drag-and-drop **PDF upload** (via react-dropzone)
- Automatic text extraction and structured section parsing on upload
- Resume list with title, latest score, and last-updated timestamp
- Click any resume to open the detail / analysis view

### Resume Detail (`/resumes/:id`)

- Optional **target role** input — tailors keyword analysis to a specific job
- **Run analysis** — triggers Gemini powered ATS evaluation (rate-limited)
- Tabbed results view (score, issues, strengths, keywords, rewrites) — full detail in [How It Works](#how-it-works)
- **Version switcher** — jump between V1, V2, V3…
- **Diff view** — line-by-line comparison between any two versions
- **Apply rewrites** — creates a new version and auto re-analyzes to show score change
- Navigate to **Export** for PDF download

### Export (`/resumes/:id/export`)

- Live PDF preview rendered in-browser (`@react-pdf/renderer`)
- Version selector — export any iteration
- One-click **Download PDF** with auto-generated filename

### Insights (`/insights`)

- Cross-resume analytics — average ATS score, best score, total analyses
- **Score trend chart** — every analysis chronologically
- Top recurring issues and most-improved resume highlights
- Keyword coverage summary across all documents

### Versions & History (`/versions`, `/history`)

- Unified list of every resume iteration (uploads + rewrites), plus a chronological activity timeline
- Filter by type (Uploads / Rewrites / Analyses) or search by resume title
- Every entry links back to the parent resume

---

## How It Works

1. **Upload PDF** — the user drops a PDF on the Resumes page. Multer receives the file in memory; `pdfService` extracts raw text; `structuredParser` splits it into sections (experience, education, skills, etc.). A `Resume` document and **Version 1** (`ResumeVersion`) are created in MongoDB.

2. **Set target role (optional)** — before analysis, the user can enter a job title (e.g. "Senior Frontend Engineer"). Gemini uses this to evaluate keyword alignment against that role.

3. **Run ATS analysis** — the backend sends the resume text and target role to **Google Gemini** (`gemini-2.5-flash` by default) with a strict JSON schema. The model returns:
   - `atsScore` (0–100)
   - `scoreBreakdown` — keywords, formatting, impact, clarity (each 0–25)
   - 5 prioritized `issues` with severity and fix suggestions
   - 5 `strengths` with evidence
   - 5–10 `bulletRewrites` with original, rewritten, and rationale
   - `keywordsPresent` / `keywordsMissing` arrays
   - A one-paragraph `summary`

   The response is validated with Zod and stored as an `Analysis` document linked to the resume version.

4. **Apply rewrites** — the user selects bullet rewrites to accept. The backend merges them into the resume text, creates a new `ResumeVersion` (source type: `rewrite`), and optionally triggers a fresh analysis so the user immediately sees whether the score improved.

5. **Compare & track** — `diffService` computes a line-level diff between any two versions. Dashboard and Insights aggregate scores, activity, and trends across all resumes for the authenticated user.

6. **Export** — the frontend renders the selected version through `@react-pdf/renderer` and offers a downloadable PDF.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                   React SPA (Vite + React Router)                    │
│                                                                      │
│  Public:  Landing · Login · Register                                │
│  App:     Dashboard · Resumes · Insights · Versions · History ·     │
│           Settings · Resume Detail · Export                           │
│                                                                      │
│  State:   AuthContext · ThemeContext · TanStack Query                 │
└──────────────────────────────┬──────────────────────────────────────┘
                               │  HTTPS  /api/*
                               │  (Vite proxy in dev → localhost:8000)
┌──────────────────────────────▼──────────────────────────────────────┐
│                     Express 5 API (backend/)                          │
│                                                                      │
│  /api/auth        register · login · logout · profile · password     │
│  /api/resumes     upload · list · analyze · apply-rewrites · diff    │
│  /api/dashboard   KPIs · score series · activity feed                │
│  /api/insights    cross-resume analytics & trends                    │
│  /api/versions    all versions for user                              │
│  /api/history     chronological event timeline                       │
│  /api/health      health check                                       │
│                                                                      │
│  Middleware:  JWT auth · rate limiting · Zod validation · multer     │
└──────────────┬───────────────────────────────┬───────────────────────┘
               │                               │
┌──────────────▼──────────────┐   ┌────────────▼───────────────────────┐
│      MongoDB Atlas           │   │      Google Gemini API            │
│                              │   │                                    │
│  User                        │   │  Structured JSON response:         │
│  Resume                      │   │  ATS score · issues · strengths    │
│  ResumeVersion               │   │  bullet rewrites · keywords        │
│  Analysis                    │   │                                    │
└──────────────────────────────┘   └────────────────────────────────────┘
```

**Deployment topology:**

```
Vercel (frontend)                    Render / Railway (backend)
  AIResumeChecker/                     backend/
  vercel.json SPA rewrites      →      PORT 8000
  VITE_API_URL → backend URL           MONGO_URI → MongoDB Atlas
                                       GEMINI_API_KEY → Google AI
```

---

## Project Structure

```
Roastumé/
├── README.md
├── application_screenshots/          # UI screenshots & demo assets (add your own)
│
├── backend/
│   ├── .env.example                # Environment variable template
│   ├── package.json
│   └── src/
│       ├── server.js               # Express entry point
│       ├── config/
│       │   ├── db.js               # MongoDB connection
│       │   └── env.js              # Validated env vars
│       ├── middleware/
│       │   ├── auth.js             # JWT cookie verification
│       │   ├── upload.js           # Multer PDF upload
│       │   ├── rateLimit.js        # Analysis rate limiting
│       │   ├── validate.js         # Zod request validation
│       │   └── errorHandler.js     # Centralized error responses
│       ├── models/
│       │   ├── User.js
│       │   ├── Resume.js
│       │   ├── ResumeVersion.js
│       │   └── Analysis.js
│       ├── routes/
│       │   ├── auth.js
│       │   ├── resumes.js          # Upload, analyze, rewrites, diff
│       │   ├── dashboard.js
│       │   ├── insights.js
│       │   ├── versions.js
│       │   └── history.js
│       ├── services/
│       │   ├── geminiService.js    # AI analysis pipeline
│       │   ├── pdfService.js       # PDF text extraction
│       │   ├── structuredParser.js # Section parsing
│       │   └── diffService.js      # Version diff engine
│       └── utils/
│           ├── jwt.js
│           ├── ApiError.js
│           └── asyncHandler.js
│
└── frontend/
    └── AIResumeChecker/
        ├── .env.example            # VITE_API_URL for production
        ├── package.json
        ├── vite.config.js          # Dev proxy: /api → localhost:8000
        ├── vercel.json             # SPA rewrite rules
        └── src/
            ├── main.jsx            # App bootstrap
            ├── routes.jsx          # React Router config + auth guard
            ├── api/                # Axios API clients
            ├── context/            # Auth, Theme, UI (toasts)
            ├── hooks/              # TanStack Query hooks
            ├── pages/              # Route-level page components
            ├── components/
            │   ├── landing/        # Marketing page sections
            │   ├── dashboard/      # Charts, gauges, stat cards
            │   ├── analysis/     # Score, issues, keywords, rewrites
            │   ├── resume/       # Upload, diff, version switcher
            │   ├── export/       # PDF document renderer
            │   ├── layout/       # Sidebar, topbar, app shell
            │   └── ui/           # Shared design system primitives
            └── lib/                # Utilities
```

---

## Installation

### Prerequisites

| Requirement | Notes |
|---|---|
| **Node.js 20+** | Required by backend `engines` field |
| **MongoDB Atlas** (or local MongoDB) | Free tier works for development |
| **Google Gemini API key** | Free tier available at [ai.google.dev](https://ai.google.dev/) |
| **npm** | Comes with Node.js |

### Clone the repository

```bash
git clone https://github.com/millixs/-Roastume.git
cd Roastumé
```

### Backend setup

```bash
cd backend
npm install

# Copy the environment template and fill in your values
cp .env.example .env
```

Edit `backend/.env`:

```env
NODE_ENV=development
PORT=8000

MONGO_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/roastume?appName=Roastume
JWT_SECRET=replace-with-a-long-random-secret
JWT_EXPIRES_IN=7d

COOKIE_NAME=arr_token
CLIENT_ORIGIN=http://localhost:5173,https://your-app.vercel.app

GEMINI_API_KEY=your-gemini-api-key
GEMINI_MODEL=gemini-2.5-flash
```

Start the API server:

```bash
npm run dev
# → Server listening on http://localhost:8000
```

### Frontend setup

Open a second terminal:

```bash
cd frontend/AIResumeChecker
npm install

# For local dev, leave VITE_API_URL empty — Vite proxies /api to localhost:8000
cp .env.example .env
```

Start the dev server:

```bash
npm run dev
# → http://localhost:5173
```

> **Dev proxy:** `vite.config.js` forwards all `/api/*` requests to `http://localhost:8000`, so you do not need to set `VITE_API_URL` during local development.

### Production environment variables

| Variable | Where | Purpose |
|---|---|---|
| `MONGO_URI` | Backend | MongoDB connection string |
| `JWT_SECRET` | Backend | Signs auth tokens — use a long random string |
| `GEMINI_API_KEY` | Backend | Google Gemini API access |
| `CLIENT_ORIGIN` | Backend | Comma-separated allowed frontend URLs for CORS |
| `VITE_API_URL` | Frontend | Production backend URL, e.g. `https://your-backend.onrender.com/api` |

---

## Usage

With both servers running (`backend` on `:8000`, frontend on `:5173`):

### Basic workflow

1. Open **http://localhost:5173** and click **Get Started** or **Register**.
2. Create an account with email and password.
3. Navigate to **Resumes** and drag-and-drop a PDF resume.
4. On the resume detail page, optionally enter a **target role** (e.g. "Product Manager").
5. Click **Run analysis** and wait for Gemini to return results (~5–15 seconds).
6. Review the **Score**, **Issues**, **Strengths**, **Keywords**, and **Rewrites** tabs.
7. Select bullet rewrites and click **Apply selected** — a new version is created and re-analyzed automatically.
8. Switch versions or open the **Diff** view to see exactly what changed.
9. Check **Dashboard** and **Insights** to track score trends over time.
10. Go to **Export** and download the improved resume as a PDF.

---

## Tech Stack

| Layer | Technology | Role |
|---|---|---|
| **Frontend framework** | React 19 | Component UI and client-side routing |
| **Build tool** | Vite 8 | Dev server, HMR, production bundling |
| **Styling** | Tailwind CSS 4 | Utility-first design system |
| **Routing** | React Router 7 | Public + protected route structure |
| **Server state** | TanStack Query 5 | Data fetching, caching, mutations |
| **HTTP client** | Axios | API requests with cookie credentials |
| **Charts** | Recharts | Score evolution and trend visualizations |
| **Animation** | Framer Motion | Landing page and UI micro-interactions |
| **File upload** | react-dropzone | Drag-and-drop PDF upload |
| **PDF export** | @react-pdf/renderer | Client-side PDF generation and download |
| **Icons** | Lucide React | Consistent icon set across the app |
| **Backend runtime** | Node.js 20+ | Express API server |
| **Backend framework** | Express 5 | REST API, middleware pipeline |
| **Database** | MongoDB + Mongoose 9 | Document storage for users, resumes, analyses |
| **AI / LLM** | Google Gemini (`@google/genai`) | Structured ATS analysis and bullet rewrites |
| **Auth** | JWT + bcrypt | HTTP-only cookie sessions, password hashing |
| **Validation** | Zod 4 | Request body and AI response schema validation |
| **PDF parsing** | pdf-parse | Text extraction from uploaded PDFs |
| **Diff engine** | diff (npm) | Line-level version comparison |
| **Rate limiting** | express-rate-limit | Protects analysis endpoint from abuse |
| **File upload (server)** | Multer | In-memory PDF buffer handling |
| **Deployment** | Vercel (frontend) | SPA hosting with rewrite rules |

---

<p align="center">
  Built by <a href="https://github.com/millixs"><strong>Milli Sood</strong></a> ·
  <a href="https://roastume-nine.vercel.app/">Live Demo</a>
</p>


