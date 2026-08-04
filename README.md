# Roastumé
AI-powered resume analyzer with ATS scoring, actionable feedback, and intelligent bullet-point rewrites

> Upload your resume, get an instant ATS score, actionable feedback, and AI-rewritten bullet points — then track every iteration until you're interview-ready.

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

| Layer | Responsibility |
|---|---|
| `frontend/AIResumeChecker/` | React SPA — landing page, dashboard, resume analysis UI, PDF export |
| `backend/src/server.js` | Express API entry point — routes, middleware, MongoDB connection |
| `backend/src/services/geminiService.js` | Structured ATS analysis via Google Gemini (score, issues, rewrites) |
| `backend/src/services/pdfService.js` | PDF text extraction on upload |
| `backend/src/services/diffService.js` | Line-by-line diff between resume versions |
| `backend/src/models/` | Mongoose schemas — `User`, `Resume`, `ResumeVersion`, `Analysis` |

---

## Project Showcase

> **demo video here**

<!-- Replace the placeholder below with your video embed or link -->
<!-- Example (YouTube): [![Roastumé Demo](https://img.youtube.com/vi/VIDEO_ID/0.jpg)](https://www.youtube.com/watch?v=VIDEO_ID) -->
<!-- Example (local file): https://github.com/user/repo/assets/... -->

**[▶ Watch the full walkthrough](#)** *(link your video here)*

A quick tour of the app:

1. **Landing page** — product overview, features, and how-it-works flow
2. **Upload & analyze** — drag-and-drop a PDF, set an optional target role, run ATS analysis
3. **Review feedback** — score breakdown, issues, strengths, keywords, and AI bullet rewrites
4. **Apply rewrites** — one-click apply creates a new version and re-analyzes automatically
5. **Track progress** — dashboard charts, cross-resume insights, version history, and activity timeline
6. **Export** — download the improved resume as a formatted PDF

---

## Screenshots

> Place screenshots in an `application_screenshots/` folder at the repo root and update the paths below.

### Landing page

![Landing page](application_screenshots/landing.png)

Hero section, feature grid, how-it-works steps, and call-to-action for new users.

---

### Dashboard

![Dashboard](application_screenshots/dashboard.png)

ATS score KPIs, score evolution chart, profile stats, recent version stack, and activity feed.

---

### Resume analysis

![Resume analysis](application_screenshots/resume-detail.png)

Score gauge, breakdown by keywords/formatting/impact/clarity, issues list, keyword chips, and AI bullet rewrites with apply controls.

---

## Feature List

### Landing Page (`/`)

- Marketing hero with animated dashboard preview
- Feature grid — ATS scoring, AI rewrites, keyword optimization, version history, diff comparison, analytics, PDF export
- Step-by-step **How It Works** section
- Benefits, testimonials, and sign-up CTA
- Responsive navbar with login / register links

### Authentication (`/login`, `/register`)

- Email + password registration and login
- JWT stored in HTTP-only cookies (`arr_token`)
- Protected app routes — unauthenticated users are redirected to login
- Profile name and password updates from Settings

### Dashboard (`/dashboard`)

- **ATS Score** stat card with delta vs. first analysis
- **Score evolution chart** — track improvement over time (Recharts)
- **Profile card** — resume count, rewrite count, analysis count
- **Version stack** — latest iterations across all resumes
- **Activity feed** — recent uploads, analyses, and rewrites
- **Keep Sharp card** — quick tips and next actions
- Empty state with guided first-upload CTA for new users

### Resumes (`/resumes`)

- Drag-and-drop **PDF upload** (via react-dropzone)
- Automatic text extraction and structured section parsing on upload
- Resume list with title, latest score, and last-updated timestamp
- Click any resume to open the detail / analysis view

### Resume Detail (`/resumes/:id`)

- Optional **target role** input — tailors keyword analysis to a specific job
- **Run analysis** — triggers Gemini-powered ATS evaluation (rate-limited)
- **Tabs:**
  - **Score** — ATS gauge (0–100) + four-dimension breakdown (keywords, formatting, impact, clarity)
  - **Issues** — 5 prioritized fixable problems with severity and suggested fixes
  - **Strengths** — 5 evidence-backed positives
  - **Keywords** — present vs. missing keyword chips
  - **Rewrites** — 5–10 weak bullets rewritten with rationale; select and apply in bulk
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

### Versions (`/versions`)

- Unified list of every resume iteration (uploads + rewrites)
- Filter by source type: All / Uploads / Rewrites
- Search by resume title or version label
- Click through to the parent resume detail page

### History (`/history`)

- Chronological activity timeline grouped by day (Today, Yesterday, etc.)
- Filter by event type: All / Uploads / Analyses / Rewrites
- Each event links back to the relevant resume

### Settings (`/settings`)

- **Profile** — update display name
- **Security** — change password
- **Appearance** — light / dark theme toggle (persisted via `ThemeContext`)

### App Shell (shared layout)

- Collapsible sidebar navigation with hover-expand labels
- Top bar with command palette, notifications, and theme controls
- Toast notifications for success / error feedback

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

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Create account |
| `POST` | `/api/auth/login` | Sign in, set JWT cookie |
| `POST` | `/api/auth/logout` | Clear session cookie |
| `GET` | `/api/auth/me` | Current user profile |
| `POST` | `/api/resumes` | Upload PDF, create V1 |
| `GET` | `/api/resumes` | List user's resumes |
| `GET` | `/api/resumes/:id` | Resume + version list |
| `POST` | `/api/resumes/:id/analyze` | Run Gemini ATS analysis |
| `POST` | `/api/resumes/:id/apply-rewrites` | Apply bullet rewrites, create new version |
| `GET` | `/api/resumes/:id/diff` | Diff between two versions |
| `GET` | `/api/dashboard` | Dashboard KPIs and charts data |
| `GET` | `/api/insights` | Cross-resume analytics |
| `GET` | `/api/versions` | All versions across resumes |
| `GET` | `/api/history` | Activity timeline |
| `GET` | `/api/health` | Health check |

All resume, dashboard, insights, versions, and history routes require authentication.


