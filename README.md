# Rezumii Backend

FastAPI service that powers the Rezumii job-search helper website.

## Features (current)

- Resume analysis (ATS score, skill match, placement score, feedback)
- Compare two roles
- Job Description matcher
- LinkedIn profile analyzer
- Job roles & profiles explorer
- Online certifications catalog (filter by role / free)

## Planned expansions

- Education detection + recommendations
- Project ↔ role fit scoring
- Major learnings summary
- Stronger synonym handling so equivalent skills never hurt ATS score
- More roles (Product Manager variants, QA, Analyst, Design, Marketing…)
- Live editable resume templates (frontend)

## Run locally

```bash
cd rezumii-backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Open http://localhost:8000/docs for interactive API docs.

## Project layout

```
app/
  main.py
  routers/          # API endpoints
  services/         # analysis + synonym engine
  data/             # jobs, companies, certifications
  models/           # Pydantic schemas
```

## Deploy (free)

- Railway / Render / Fly.io free tier
- Point frontend (Next.js on Vercel) to the public API URL
