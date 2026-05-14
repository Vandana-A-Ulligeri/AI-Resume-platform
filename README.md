# ResumeAI — AI Resume Analyzer & Mock Interview Platform

A production-ready full-stack platform for AI-powered resume analysis and mock interviews.

**Tech Stack:** Next.js 15 · FastAPI · PostgreSQL · Supabase · OpenAI/Gemini · Vercel · Render

---

## Project Structure

```
ai-resume-platform/
├── frontend/                  # Next.js 15 app
│   ├── app/
│   │   ├── page.tsx           # Landing page
│   │   ├── auth/login/        # Login page
│   │   ├── auth/register/     # Register page
│   │   ├── dashboard/         # Dashboard + layout (sidebar)
│   │   ├── resume/upload/     # Resume upload with dropzone
│   │   ├── resume/analysis/   # ATS analysis results
│   │   ├── resume/history/    # Resume list
│   │   ├── interview/setup/   # Interview configuration
│   │   ├── interview/session/ # Live mock interview
│   │   └── interview/feedback/# Post-interview results
│   ├── components/ui/         # ShadCN UI components
│   ├── services/api.ts        # Full API abstraction layer
│   ├── store/auth.ts          # Zustand auth store
│   └── lib/utils.ts           # Tailwind merge utility
│
├── backend/                   # FastAPI Python app
│   ├── app/
│   │   ├── main.py            # App entrypoint
│   │   ├── core/
│   │   │   ├── config.py      # Pydantic settings
│   │   │   ├── database.py    # Async SQLAlchemy
│   │   │   └── security.py    # JWT auth
│   │   ├── models/user.py     # All DB models
│   │   ├── schemas/           # Pydantic request/response schemas
│   │   ├── routes/            # auth, resumes, analysis, interviews, dashboard
│   │   ├── services/
│   │   │   ├── ai_service.py  # OpenAI/Gemini integration
│   │   │   └── pdf_service.py # PDF text extraction
│   │   └── middleware/        # Logging, rate limiting
│   ├── alembic/               # Database migrations
│   └── requirements.txt
│
└── docker-compose.yml         # Full local dev stack
```

---

## Local Development

### Prerequisites
- Node.js 20+
- Python 3.12+
- PostgreSQL 16 (or use Docker)
- OpenAI API key or Gemini API key

### 1. Clone and configure

```bash
git clone https://github.com/your-username/ai-resume-platform.git
cd ai-resume-platform
```

### 2. Backend setup

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env
# Edit .env — set DATABASE_URL, JWT_SECRET_KEY, OPENAI_API_KEY or GEMINI_API_KEY
```

Run migrations and start:

```bash
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

API docs available at http://localhost:8000/api/docs

### 3. Frontend setup

```bash
cd frontend
npm install

cp .env.example .env.local
# Set NEXT_PUBLIC_API_URL=http://localhost:8000

npm run dev
```

App runs at http://localhost:3000

### 4. Install ShadCN UI components

```bash
cd frontend
npx shadcn@latest init
npx shadcn@latest add button card input label textarea progress badge tabs select avatar dialog toast separator
```

### 5. Full stack with Docker

```bash
# From project root
cp backend/.env.example backend/.env
# Edit backend/.env with your AI API keys

docker-compose up --build
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/api/docs

---

## Deployment

### Step 1 — Set up Supabase (database)

1. Go to https://supabase.com and create a new project
2. Wait for the project to initialize (~2 minutes)
3. Go to **Settings → Database**
4. Copy the **Connection string** (URI format)
5. Replace `[YOUR-PASSWORD]` with your project password
6. The URL format: `postgresql+asyncpg://postgres:[password]@db.[project-ref].supabase.co:5432/postgres`

### Step 2 — Deploy Backend to Render

1. Push your code to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/your-username/ai-resume-platform.git
   git push -u origin main
   ```

2. Go to https://render.com → **New → Web Service**

3. Connect your GitHub repository, select the repo

4. Configure the service:
   - **Name:** `resume-ai-api`
   - **Root Directory:** `backend`
   - **Runtime:** Python 3
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`

5. Add Environment Variables (click "Add Environment Variable" for each):

   | Key | Value |
   |-----|-------|
   | `DATABASE_URL` | Your Supabase connection string |
   | `JWT_SECRET_KEY` | Run `python -c "import secrets; print(secrets.token_hex(32))"` |
   | `OPENAI_API_KEY` | Your OpenAI key (or use Gemini) |
   | `GEMINI_API_KEY` | Your Gemini key (optional) |
   | `ENVIRONMENT` | `production` |
   | `ALLOWED_ORIGINS` | `["https://your-app.vercel.app"]` |
   | `UPLOAD_DIR` | `/tmp/uploads` |

6. Click **Create Web Service**. Render will build and deploy (~3–5 minutes).

7. Note your API URL: `https://resume-ai-api.onrender.com`

8. Run database migrations via Render Shell:
   ```bash
   alembic upgrade head
   ```
   Or add it to the Build Command: `pip install -r requirements.txt && alembic upgrade head`

### Step 3 — Deploy Frontend to Vercel

1. Go to https://vercel.com → **Add New → Project**

2. Import your GitHub repository

3. Configure:
   - **Root Directory:** `frontend`
   - **Framework Preset:** Next.js (auto-detected)

4. Add Environment Variables:
   | Key | Value |
   |-----|-------|
   | `NEXT_PUBLIC_API_URL` | `https://resume-ai-api.onrender.com` |

5. Click **Deploy**. Vercel will build and deploy (~2 minutes).

6. Note your frontend URL: `https://ai-resume-platform.vercel.app`

### Step 4 — Update CORS

Go back to Render → your service → Environment:
- Update `ALLOWED_ORIGINS` to include your actual Vercel URL:
  ```
  ["https://ai-resume-platform.vercel.app"]
  ```
- Click **Save Changes** — Render will redeploy automatically

### Step 5 — Verify deployment

1. Visit your Vercel URL
2. Register a new account
3. Upload a PDF resume
4. Check that analysis triggers and results appear
5. Create a mock interview session

---

## Environment Variables Reference

### Backend (.env)

```env
# Required
DATABASE_URL=postgresql+asyncpg://...
JWT_SECRET_KEY=<32+ char random string>

# AI (at least one required)
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=AIza...

# CORS (add your Vercel URL)
ALLOWED_ORIGINS=["https://your-app.vercel.app","http://localhost:3000"]

# Optional
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
ENVIRONMENT=production
DEBUG=false
UPLOAD_DIR=./uploads
MAX_FILE_SIZE=10485760
```

### Frontend (.env.local)

```env
NEXT_PUBLIC_API_URL=https://your-api.onrender.com
```

---

## Database Schema

All tables are created automatically by SQLAlchemy on startup, or via Alembic migrations.

| Table | Description |
|-------|-------------|
| `users` | Auth, profile, OAuth |
| `resumes` | Uploaded files + extracted text |
| `resume_analyses` | ATS scores, skills, feedback |
| `interview_sessions` | Mock interview sessions |
| `interview_feedback` | Per-question AI feedback |
| `user_activity` | Audit log |

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/register` | Register |
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/refresh` | Refresh token |
| GET | `/api/auth/me` | Current user |
| POST | `/api/resumes/upload` | Upload resume |
| GET | `/api/resumes/` | List resumes |
| POST | `/api/analysis/` | Trigger analysis |
| GET | `/api/analysis/{id}` | Get analyses |
| POST | `/api/interviews/` | Create session |
| POST | `/api/interviews/answer` | Submit answer |
| POST | `/api/interviews/complete` | Complete session |
| GET | `/api/dashboard/stats` | Dashboard data |
| POST | `/api/feedback/chat` | Career AI chat |

Full docs at `/api/docs` (Swagger UI)

---

## Troubleshooting

**"CORS error" in browser:**
Make sure `ALLOWED_ORIGINS` on Render includes your exact Vercel URL with no trailing slash.

**"Connection refused" on backend:**
Supabase free tier pauses after inactivity. Visit your Supabase dashboard to wake the project.

**"Analysis stuck in processing":**
Check Render logs for AI API errors. Ensure `OPENAI_API_KEY` or `GEMINI_API_KEY` is set and has quota.

**PDF text extraction fails:**
The `libpoppler` system dependency must be available. The Dockerfile installs it. On Render (non-Docker), add it as a system package or use the Docker deploy option.

**Render cold starts:**
Render free tier sleeps after 15 minutes of inactivity. The first request after sleep takes ~30 seconds. Upgrade to a paid plan to avoid this.

---

## License

MIT License — free to use, modify, and deploy.
