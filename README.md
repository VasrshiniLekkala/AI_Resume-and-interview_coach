# 🤖 AI Resume & Interview Coach

A full-stack SaaS application that uses Google Gemini AI to help job-seekers optimise their resumes, practise interviews, and accelerate their careers.

---

## ✨ Feature Highlights

| Module | Features |
|---|---|
| **Resume Studio** | Upload PDF/DOCX, ATS scoring, skills parsing, AI analysis, AI optimisation, version history |
| **Job Match** | Paste a job description → get match %, missing skills, missing keywords, AI suggestions |
| **Skill Gap** | Compare resume skills vs target role → get learning roadmap |
| **Career Coach** | AI-generated career roadmap, weekly plan, projects, certs, interview tips |
| **30-Day Roadmap** | Downloadable PDF career plan |
| **Placement Readiness** | Score + company readiness + missing skills |
| **Interview Question Bank** | HR / Technical / Behavioral / Project questions |
| **Mock Interview** | Adaptive question loop → AI answer evaluation → scored report |
| **Failure Analyzer** | Enter interview details → failure analysis + 14-day roadmap |
| **GitHub Analyzer** | Profile stats + AI suggestions (via GitHub public API) |
| **LinkedIn Optimizer** | Headline, summary, skills, recommendations |
| **Cover Letter** | ATS-friendly personalised cover letter |
| **Email Generator** | Referral / follow-up / thank-you emails |
| **Reports** | Download ATS, Interview, Career PDF reports |
| **Profile** | Edit name, target role, skills, upload photo |
| **Auth** | JWT signup/login, protected routes, persistent session |

---

## 🗂 Project Structure

```
ai-resume-coach/
├── backend/          ← Python Flask API
│   ├── app/
│   │   ├── models/   ← SQLAlchemy models
│   │   ├── routes/   ← Blueprint route handlers
│   │   ├── services/ ← Gemini AI, parser, ATS, PDF, GitHub
│   │   └── utils/
│   ├── database/     ← SQLite DB (auto-created)
│   ├── uploads/      ← Uploaded resumes & photos
│   ├── reports/      ← Generated PDF reports
│   ├── requirements.txt
│   ├── run.py
│   └── .env
└── frontend/         ← React + Vite + Tailwind
    ├── src/
    │   ├── api/      ← Axios client + all endpoint functions
    │   ├── components/
    │   ├── context/  ← AuthContext, ThemeContext
    │   └── pages/    ← All 16 feature pages
    ├── package.json
    └── .env
```

---

## 🚀 Local Development Setup

### Prerequisites
- Python 3.10+
- Node.js 18+
- A [Google Gemini API key](https://aistudio.google.com/app/apikey) (free tier available)

### 1 — Backend

```bash
cd backend

# Create and activate virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env and set:
#   GEMINI_API_KEY=your_actual_gemini_api_key
#   SECRET_KEY=any_random_long_string
#   JWT_SECRET_KEY=another_random_long_string

# Run the server
python run.py
# → API running at http://localhost:5000
```

### 2 — Frontend

```bash
cd frontend

# Install dependencies
npm install

# Configure environment (already pre-filled for local dev)
# .env contains: VITE_API_BASE_URL=http://localhost:5000/api

# Start dev server
npm run dev
# → App running at http://localhost:5173
```

### 3 — Open the app

Navigate to **http://localhost:5173**, create an account, and start exploring.

> **Demo mode:** If you haven't set a Gemini API key, all AI features will return a clearly labelled placeholder response. The full app still works — ATS scoring, parsing, auth, reports, GitHub analysis, and interview sessions all function without the AI key.

---

## 🔑 Environment Variables

### backend/.env

| Variable | Description | Default |
|---|---|---|
| `FLASK_ENV` | Flask environment | `development` |
| `SECRET_KEY` | Flask secret key | `change_this` |
| `JWT_SECRET_KEY` | JWT signing key | `change_this` |
| `GEMINI_API_KEY` | Google Gemini API key | *(required for AI features)* |
| `DATABASE_URL` | SQLite path | `sqlite:///database/app.db` |
| `UPLOAD_FOLDER` | Upload directory | `uploads` |
| `REPORTS_FOLDER` | Reports directory | `reports` |
| `CORS_ORIGIN` | Allowed frontend origin | `http://localhost:5173` |

### frontend/.env

| Variable | Description |
|---|---|
| `VITE_API_BASE_URL` | Backend API base URL |

---

## 🌐 Deployment

### Frontend → Vercel

1. Push `frontend/` to a GitHub repo (or the whole monorepo)
2. Import the repo in [Vercel](https://vercel.com)
3. Set **Root Directory** to `frontend`
4. Add env var: `VITE_API_BASE_URL=https://your-backend.onrender.com/api`
5. Deploy — `vercel.json` handles client-side routing

### Backend → Render

1. Push `backend/` to GitHub
2. Create a new **Web Service** on [Render](https://render.com)
3. Set **Root Directory** to `backend`
4. Build command: `pip install -r requirements.txt`
5. Start command: `gunicorn run:app --bind 0.0.0.0:$PORT`
6. Add environment variables (SECRET_KEY, JWT_SECRET_KEY, GEMINI_API_KEY, CORS_ORIGIN)

---

## 🛠 Tech Stack

**Frontend:** React 18 · Vite · Tailwind CSS · Framer Motion · Chart.js · React Router · Axios · Lucide Icons

**Backend:** Python Flask · Flask-JWT-Extended · Flask-SQLAlchemy · Flask-CORS · pdfplumber · python-docx · ReportLab · google-generativeai

**Database:** SQLite (swappable to PostgreSQL via `DATABASE_URL`)

**AI:** Google Gemini 1.5 Flash

---

## 📄 API Endpoints Reference

| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/signup` | Create account |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Current user |
| PUT | `/api/profile` | Update profile |
| POST | `/api/profile/photo` | Upload photo |
| GET | `/api/dashboard/overview` | Dashboard stats |
| POST | `/api/resume/upload` | Upload & parse resume |
| GET | `/api/resume/history` | Resume version history |
| POST | `/api/resume/:id/analyze` | AI analysis |
| POST | `/api/resume/:id/optimize` | AI optimisation |
| POST | `/api/job/match` | Job description match |
| POST | `/api/career/skill-gap` | Skill gap analysis |
| POST | `/api/career/coach` | Career coach plan |
| POST | `/api/career/roadmap` | 30-day roadmap |
| POST | `/api/career/placement-readiness` | Placement readiness |
| POST | `/api/career/failure-analyzer` | Interview failure analysis |
| POST | `/api/interview/questions` | Generate question bank |
| POST | `/api/interview/mock/start` | Start mock interview |
| POST | `/api/interview/mock/:id/answer` | Submit answer |
| POST | `/api/interview/mock/:id/finish` | Finish & get report |
| GET | `/api/interview/sessions` | Session history |
| POST | `/api/github/analyze` | GitHub profile analysis |
| POST | `/api/linkedin/optimize` | LinkedIn optimisation |
| POST | `/api/cover-letter/generate` | Cover letter |
| POST | `/api/email/generate` | Email generation |
| POST | `/api/reports/ats/:id` | Generate ATS PDF |
| POST | `/api/reports/interview/:id` | Generate interview PDF |
| POST | `/api/reports/career` | Generate career PDF |
| GET | `/api/reports/download/:filename` | Download report |

---

## 📝 License

MIT
