# AI Resume Analyzer

A FastAPI REST API that authenticates users, extracts text from PDF resumes, compares detected skills with a job description, and optionally generates OpenAI feedback. Analysis history is stored in PostgreSQL.

## Run locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:DATABASE_URL = "sqlite:///./resume_analyzer.db"
uvicorn app.main:app --reload
```

Open `http://localhost:8000/docs` for the interactive API.

## Run with PostgreSQL and Docker

Copy `.env.example` to `.env`, set a strong `SECRET_KEY` and optionally `OPENAI_API_KEY`, then run:

```powershell
docker compose up --build
```

## API flow

1. `POST /auth/register` and `POST /auth/login` with `{ "email": "you@example.com", "password": "at-least-8-chars" }`.
2. Authorize in Swagger with the returned bearer token.
3. `POST /analyses` as multipart form data with `file` (PDF) and `job_description`.
4. `GET /analyses` to retrieve the authenticated user's analysis history.
