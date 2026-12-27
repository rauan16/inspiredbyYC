# ULYS

**Where can I apply, and what should I do next?**

ULYS is a university admissions navigator for school students. It turns grades, test scores, interests and budget into university matches and a step-by-step roadmap.

[Live site](https://ulys-gamma.vercel.app) (in Russian)

![ULYS landing page](docs/landing.jpg)

## What it does

1. **Profile:** collects grades, IELTS or SAT scores, interests, budget and preferred countries.
2. **Match:** compares the profile with each university and explains strengths and gaps.
3. **Roadmap:** turns the gaps into tasks and picks the next best action.
4. **What-if:** shows how one change, such as IELTS 6.5 to 8.0, affects matches and tasks.
5. **ULIE:** an AI mentor that explains the results.

Matching, roadmap and what-if results come from fixed rules, so the same profile always gives the same answer. AI is used for explanation and guidance. A match score shows compatibility, and admission ranges are rough rule-based estimates. Neither is a prediction.

## How it is built

| Part | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Backend | Python, FastAPI, SQLite, JWT sign-in |
| AI | OpenRouter |
| Tests | Vitest |

## Run it locally

Backend:

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Settings go in `backend/.env`: `SECRET_KEY`, `CORS_ALLOWED_ORIGINS` and, for the AI mentor, `OPENROUTER_API_KEY`.

Frontend, from the project root:

```bash
npm install
npm run dev
```

Set `NEXT_PUBLIC_API_URL` in `.env.local` to the address of your backend.

## Tests

```bash
npx vitest run
```

## Status

Working MVP. The redesigned admissions journey was built for the LOCUS Startup Hackathon 2026 (Case 02) on top of an earlier technical base.
