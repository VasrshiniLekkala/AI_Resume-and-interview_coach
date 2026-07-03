<div align="center">

<img src="https://img.shields.io/badge/AI-Powered-6c52f7?style=for-the-badge&logo=sparkles&logoColor=white" />
<img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/Flask-3.0-000000?style=for-the-badge&logo=flask&logoColor=white" />
<img src="https://img.shields.io/badge/Google_Gemini-AI-4285F4?style=for-the-badge&logo=google&logoColor=white" />
<img src="https://img.shields.io/badge/TailwindCSS-3.0-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />

<br /><br />

<h1>🤖 AI Resume & Interview Coach</h1>

<p align="center">
  <strong>A full-stack AI-powered SaaS platform that helps job seekers optimize their resumes,<br/>
  practice mock interviews, analyze skill gaps, and accelerate their career growth.</strong>
</p>

<p align="center">
  <a href="#-demo">View Demo</a> •
  <a href="#-features">Features</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-api-reference">API Reference</a> •
  <a href="#-deployment">Deployment</a>
</p>

<br />

![Dashboard Preview](https://placehold.co/900x500/0c0d16/6c52f7?text=AI+Resume+%26+Interview+Coach+Dashboard)

</div>

---

## 📋 Table of Contents

- [About The Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [API Reference](#-api-reference)
- [Deployment](#-deployment)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 About The Project

**AI Resume & Interview Coach** is a comprehensive career acceleration platform built for students, fresh graduates, and professionals who want to land their dream job faster.

The platform uses **Google Gemini AI** to provide intelligent, personalized feedback across every stage of the job search process — from resume optimization and ATS scoring to live mock interviews and career roadmaps.

### Why This Project?

- 📄 Most resumes are rejected by ATS (Applicant Tracking Systems) before a human ever reads them
- 🎤 75% of candidates fail interviews due to lack of structured practice
- 🗺️ Many job seekers don't know which skills to learn next for their target role
- ✉️ Cover letters and emails are often generic and ineffective

**This platform solves all of the above in one place.**

---

## ✨ Features

### 📄 Resume Module
- Upload **PDF or DOCX** resumes
- Instant **ATS Score** (0–100) with detailed breakdown
- **Skills extraction** and contact info parsing
- **AI Resume Analyzer** — strengths, weaknesses, improvement suggestions
- **AI Resume Optimizer** — rewrite bullets, add keywords, improve summary
- **Version History** — track all uploaded resume versions

### 🎯 Job Description Match
- Paste any job description
- Get **match percentage** against your resume
- See **missing skills** and **missing keywords**
- Receive **AI-generated suggestions** to tailor your resume

### 📈 Skill Gap Analysis
- Compare your resume skills vs a target role
- Identify **missing skills** with priority ranking
- Get a **personalized learning roadmap** with estimated timelines and resources

### 🧭 AI Career Coach
- Personalized **career roadmap** with milestones
- **Weekly learning plan** (4-week structured plan)
- **Suggested projects** to build for your portfolio
- **Certification recommendations**
- **Interview preparation tips**

### 🗺️ 30-Day Career Roadmap
- Week-by-week structured learning plan
- Recommended skills, projects, and certifications
- **Downloadable PDF report**

### 🏆 Placement Readiness
- Overall **readiness score** (0–100)
- **Company-specific** readiness assessment
- Missing skills identification
- Recommended learning path to close gaps

### 🎤 Interview Question Bank
- Generate questions by category: **HR, Technical, Behavioral, Project-Based**
- Customizable by target role and count
- Instant generation with Google Gemini AI

### 🤖 Mock Interview (Interactive Loop)
- AI asks adaptive questions based on your role
- Submit your answer → **AI evaluates and scores it**
- Move to the next question in a live loop
- Up to **8 questions per session**
- Full **interview report** at the end with Technical, Communication & Confidence scores

### ❌ Interview Failure Analyzer
- Enter: company, round, questions asked, weak areas
- Get: **failure analysis**, **14-day improvement roadmap**, practice schedule, daily practice questions

### 🐙 GitHub Profile Analyzer
- Enter any GitHub username or URL
- Analyzes: repos, languages, stars, followers, description quality
- **AI-generated suggestions** to improve your GitHub presence

### 💼 LinkedIn Optimizer
- Generate a compelling **LinkedIn headline**
- Write an optimized **About section**
- Get **skill tag recommendations**
- Profile engagement tips

### 📝 Cover Letter Generator
- **ATS-friendly** personalized cover letters
- Based on company name, job title, and job description
- Uses your resume as context for personalization

### 📧 Email Generator
- **Referral request** email
- **HR follow-up** email
- **Thank you** email after interview
- Professional, concise, and ready to send

### 📊 Reports (PDF Downloads)
- **ATS Resume Report** — score, skills, sections breakdown
- **Interview Report** — scores, strengths, weak areas, suggestions
- **Career Report** — downloadable career plan

### 👤 Profile Management
- Edit name, target role, and skills
- Upload profile photo
- Skills tag management (add/remove)

### 🔐 Authentication
- Secure **JWT-based** signup and login
- Protected routes
- Persistent session with localStorage

### 🌙 UI/UX
- **Dark mode / Light mode** toggle
- **Glassmorphism** card design
- **Framer Motion** animations
- Fully **responsive** layout
- Modern sidebar navigation

---

## 🛠️ Tech Stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| React.js | 18 | UI Framework |
| Vite | 6 | Build Tool |
| Tailwind CSS | 3 | Styling |
| Framer Motion | 11 | Animations |
| Chart.js + react-chartjs-2 | 4 | Dashboard Charts |
| React Router DOM | 6 | Client-side Routing |
| Axios | 1 | HTTP Client |
| Lucide React | 0.383 | Icons |

### Backend
| Technology | Version | Purpose |
|---|---|---|
| Python Flask | 3.0 | Web Framework |
| Flask-SQLAlchemy | 3.1 | ORM / Database |
| Flask-JWT-Extended | 4.6 | Authentication |
| Flask-CORS | 4.0 | Cross-Origin Requests |
| pdfplumber | 0.11 | PDF Text Extraction |
| python-docx | 1.1 | DOCX Text Extraction |
| ReportLab | 4.2 | PDF Report Generation |
| Werkzeug | 3.0 | Password Hashing |
| Gunicorn | 22.0 | Production WSGI Server |

### AI & Data
| Technology | Purpose |
|---|---|
| Google Gemini 1.5 Flash | AI text & JSON generation |
| SQLite | Database (dev) / PostgreSQL (prod) |
| Pandas + NumPy | Data processing |

### Deployment
| Service | Purpose |
|---|---|
| Vercel | Frontend hosting |
| Render | Backend hosting |

---

## 📁 Project Structure

```
ai-resume-coach/
│
├── 📁 frontend/                    # React + Vite application
│   ├── 📁 src/
│   │   ├── 📁 api/
│   │   │   ├── client.js           # Axios instance with interceptors
│   │   │   └── endpoints.js        # All API endpoint functions
│   │   │
│   │   ├── 📁 components/
│   │   │   ├── 📁 common/
│   │   │   │   ├── PageLoader.jsx   # Full-page loading spinner
│   │   │   │   ├── ProtectedRoute.jsx
│   │   │   │   ├── ResultBlock.jsx  # Generic AI JSON renderer
│   │   │   │   ├── Spinner.jsx
│   │   │   │   └── Toast.jsx        # Toast notification system
│   │   │   ├── 📁 layout/
│   │   │   │   ├── DashboardLayout.jsx
│   │   │   │   ├── Sidebar.jsx      # Navigation sidebar
│   │   │   │   └── Topbar.jsx       # Top navigation bar
│   │   │   └── 📁 resume/
│   │   │       └── ResumeSelect.jsx # Reusable resume dropdown
│   │   │
│   │   ├── 📁 context/
│   │   │   ├── AuthContext.jsx      # JWT auth state
│   │   │   └── ThemeContext.jsx     # Dark/light mode
│   │   │
│   │   ├── 📁 pages/
│   │   │   ├── Landing.jsx          # Public homepage
│   │   │   ├── Login.jsx
│   │   │   ├── Signup.jsx
│   │   │   ├── Dashboard.jsx        # Overview with charts
│   │   │   ├── ResumeStudio.jsx     # Upload + ATS + Analysis
│   │   │   ├── JobMatch.jsx
│   │   │   ├── SkillGap.jsx
│   │   │   ├── CareerCoach.jsx
│   │   │   ├── CareerRoadmap.jsx
│   │   │   ├── PlacementReadiness.jsx
│   │   │   ├── InterviewQuestions.jsx
│   │   │   ├── MockInterview.jsx    # Interactive interview loop
│   │   │   ├── FailureAnalyzer.jsx
│   │   │   ├── GithubAnalyzer.jsx
│   │   │   ├── LinkedinOptimizer.jsx
│   │   │   ├── CoverLetterGenerator.jsx
│   │   │   ├── EmailGenerator.jsx
│   │   │   ├── Profile.jsx
│   │   │   └── Reports.jsx
│   │   │
│   │   ├── App.jsx                  # Router + route definitions
│   │   ├── main.jsx                 # React entry point
│   │   └── index.css                # Tailwind + global styles
│   │
│   ├── tailwind.config.js
│   ├── vite.config.js
│   ├── vercel.json                  # Vercel deployment config
│   └── package.json
│
├── 📁 backend/                     # Python Flask API
│   ├── 📁 app/
│   │   ├── __init__.py             # App factory
│   │   ├── config.py               # Configuration
│   │   ├── extensions.py           # db, jwt, cors
│   │   │
│   │   ├── 📁 models/
│   │   │   ├── user.py             # User + Activity models
│   │   │   ├── resume.py           # Resume + JobMatch models
│   │   │   ├── interview.py        # InterviewSession + Question
│   │   │   └── report.py           # Report + AIGeneration models
│   │   │
│   │   ├── 📁 routes/
│   │   │   ├── auth_routes.py      # POST /api/auth/*
│   │   │   ├── profile_routes.py
│   │   │   ├── dashboard_routes.py
│   │   │   ├── resume_routes.py
│   │   │   ├── job_routes.py
│   │   │   ├── career_routes.py
│   │   │   ├── interview_routes.py
│   │   │   ├── github_routes.py
│   │   │   ├── linkedin_routes.py
│   │   │   ├── coverletter_routes.py
│   │   │   ├── email_routes.py
│   │   │   └── report_routes.py
│   │   │
│   │   ├── 📁 services/
│   │   │   ├── gemini_service.py   # Google Gemini AI wrapper
│   │   │   ├── resume_parser_service.py  # PDF/DOCX parser
│   │   │   ├── ats_service.py      # ATS scoring algorithm
│   │   │   ├── github_service.py   # GitHub API integration
│   │   │   └── pdf_report_service.py     # ReportLab PDF generator
│   │   │
│   │   └── 📁 utils/
│   │       ├── validators.py
│   │       └── helpers.py
│   │
│   ├── 📁 database/                # SQLite DB (auto-created)
│   ├── 📁 uploads/                 # Uploaded resumes & photos
│   ├── 📁 reports/                 # Generated PDF reports
│   ├── requirements.txt
│   ├── run.py                      # Entry point
│   ├── render.yaml                 # Render deployment config
│   └── .env
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- **Python** 3.10 or higher → [Download](https://www.python.org/downloads/)
- **Node.js** 18 or higher → [Download](https://nodejs.org/)
- **Git** → [Download](https://git-scm.com/)
- **Google Gemini API Key** (free) → [Get Key](https://aistudio.google.com/app/apikey)

---

### Installation

#### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/ai-resume-coach.git
cd ai-resume-coach
```

#### 2. Backend Setup

```bash
# Navigate to backend
cd backend

# Create virtual environment (choose one)
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Open .env and add your GEMINI_API_KEY
```

#### 3. Configure Environment

Open `backend/.env` and fill in your values:

```env
FLASK_ENV=development
SECRET_KEY=your_random_secret_key_here
JWT_SECRET_KEY=your_random_jwt_secret_here
GEMINI_API_KEY=your_gemini_api_key_here
DATABASE_URL=sqlite:///database/app.db
CORS_ORIGIN=http://localhost:5173
```

#### 4. Run the Backend

```bash
python run.py
```

You should see:
```
* Running on http://127.0.0.1:5000
```

#### 5. Frontend Setup (New Terminal)

```bash
# Navigate to frontend
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

You should see:
```
Local:   http://localhost:5173/
```

#### 6. Open the App

Navigate to **http://localhost:5173** in your browser.

> **Note:** Both the backend (port 5000) and frontend (port 5173) must be running simultaneously.

---

### Using Anaconda? (Skip venv)

```bash
conda create -n resumecoach python=3.11 -y
conda activate resumecoach
pip install -r requirements.txt
python run.py
```

---

## 🔐 Environment Variables

### Backend (`backend/.env`)

| Variable | Required | Description | Example |
|---|---|---|---|
| `SECRET_KEY` | ✅ | Flask secret key | `my_super_secret_key_123` |
| `JWT_SECRET_KEY` | ✅ | JWT signing key | `my_jwt_secret_456` |
| `GEMINI_API_KEY` | ✅ | Google Gemini API key | `AIzaSy...` |
| `DATABASE_URL` | ✅ | SQLite or PostgreSQL URL | `sqlite:///database/app.db` |
| `FLASK_ENV` | ⚪ | Environment | `development` |
| `CORS_ORIGIN` | ⚪ | Frontend URL | `http://localhost:5173` |
| `UPLOAD_FOLDER` | ⚪ | Upload directory | `uploads` |
| `REPORTS_FOLDER` | ⚪ | Reports directory | `reports` |

### Frontend (`frontend/.env`)

| Variable | Required | Description |
|---|---|---|
| `VITE_API_BASE_URL` | ✅ | Backend API URL | `http://localhost:5000/api` |

---

## 📡 API Reference

### Authentication
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/signup` | Register new user |
| `POST` | `/api/auth/login` | Login and get JWT token |
| `GET` | `/api/auth/me` | Get current user info |

### Profile
| Method | Endpoint | Description |
|---|---|---|
| `PUT` | `/api/profile` | Update profile |
| `POST` | `/api/profile/photo` | Upload profile photo |

### Dashboard
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/dashboard/overview` | Get dashboard stats |

### Resume
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/resume/upload` | Upload PDF/DOCX resume |
| `GET` | `/api/resume/history` | Get all resume versions |
| `GET` | `/api/resume/:id` | Get specific resume |
| `POST` | `/api/resume/:id/analyze` | AI analysis |
| `POST` | `/api/resume/:id/optimize` | AI optimization |

### Job Matching
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/job/match` | Match resume to job description |
| `GET` | `/api/job/history` | Match history |

### Career
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/career/skill-gap` | Analyze skill gaps |
| `POST` | `/api/career/coach` | Generate career plan |
| `POST` | `/api/career/roadmap` | Generate 30-day roadmap |
| `POST` | `/api/career/placement-readiness` | Check placement readiness |
| `POST` | `/api/career/failure-analyzer` | Analyze interview failure |

### Interview
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/interview/questions` | Generate question bank |
| `POST` | `/api/interview/mock/start` | Start mock interview |
| `POST` | `/api/interview/mock/:id/answer` | Submit answer |
| `POST` | `/api/interview/mock/:id/finish` | Finish and get report |
| `GET` | `/api/interview/sessions` | List all sessions |
| `GET` | `/api/interview/sessions/:id` | Get session details |

### Personal Brand
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/github/analyze` | Analyze GitHub profile |
| `POST` | `/api/linkedin/optimize` | Generate LinkedIn content |
| `POST` | `/api/cover-letter/generate` | Generate cover letter |
| `POST` | `/api/email/generate` | Generate professional email |

### Reports
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/reports/ats/:id` | Generate ATS PDF report |
| `POST` | `/api/reports/interview/:id` | Generate interview PDF report |
| `POST` | `/api/reports/career` | Generate career PDF report |
| `GET` | `/api/reports/download/:filename` | Download report |
| `GET` | `/api/reports/list` | List all reports |

---

## 🌐 Deployment

### Frontend → Vercel

1. Push your project to GitHub
2. Go to [vercel.com](https://vercel.com) and import the repository
3. Set **Root Directory** to `frontend`
4. Add environment variable:
   ```
   VITE_API_BASE_URL=https://your-backend.onrender.com/api
   ```
5. Click **Deploy** — `vercel.json` handles SPA routing automatically

### Backend → Render

1. Go to [render.com](https://render.com) and create a **Web Service**
2. Connect your GitHub repository
3. Set **Root Directory** to `backend`
4. Configure:
   ```
   Build Command:  pip install -r requirements.txt
   Start Command:  gunicorn run:app --bind 0.0.0.0:$PORT
   ```
5. Add environment variables (SECRET_KEY, JWT_SECRET_KEY, GEMINI_API_KEY, CORS_ORIGIN)
6. Deploy

---

## 🔧 Troubleshooting

| Problem | Solution |
|---|---|
| `venv` creation fails | Use Anaconda: `conda create -n resumecoach python=3.11 -y` |
| `pip install` missing `-r` | Always use `pip install -r requirements.txt` |
| Port 5000 in use | Change port in `run.py` and update `frontend/.env` |
| CORS error in browser | Check `CORS_ORIGIN` in `backend/.env` matches frontend URL |
| AI returns demo data | Add a valid `GEMINI_API_KEY` to `backend/.env` |
| Resume upload fails | Ensure file is PDF or DOCX and under 10MB |
| Database errors | Delete `backend/database/app.db` and restart — it auto-recreates |

---

## 🤝 Contributing

Contributions are welcome!

```bash
# Fork the repository
# Create your feature branch
git checkout -b feature/AmazingFeature

# Commit your changes
git commit -m "Add some AmazingFeature"

# Push to the branch
git push origin feature/AmazingFeature

# Open a Pull Request
```

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

## 🙏 Acknowledgements

- [Google Gemini AI](https://aistudio.google.com/) — AI generation engine
- [Lucide Icons](https://lucide.dev/) — Beautiful icon library
- [Framer Motion](https://www.framer.com/motion/) — Smooth animations
- [Tailwind CSS](https://tailwindcss.com/) — Utility-first CSS
- [pdfplumber](https://github.com/jsvine/pdfplumber) — PDF text extraction
- [ReportLab](https://www.reportlab.com/) — PDF generation

---

<div align="center">

**⭐ Star this repo if you found it helpful!**

Made with ❤️ by Naga Varshini(https://github.com/VasrshiniLekkala)

</div>

