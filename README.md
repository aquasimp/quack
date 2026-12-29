# Qwack

A campus placement prototype for students, faculty, recruiters and placement officers. Try a sample resume review or filter candidate profiles by skills. The dashboard and conversations use demonstration records.

[Explore the demo](https://quack-rose.vercel.app/) · [Browser tests](e2e/quack.spec.ts) · [API routes](src/app/api)

Use fictional details. The prototype lets visitors choose a role at registration. It is unsuitable for private student records or real recruitment.

## Setup

Requires Node.js 20+ and a MongoDB connection string:

```bash
npm install
cp .env.example .env.local
```

Set `MONGODB_URI` and a strong `JWT_SECRET` in `.env.local` (plus `GEMINI_API_KEY` for live resume scoring and recruiter search). Run `npm run dev` and open `http://localhost:3000`.

Install the browser once with `npx playwright install chromium` before running the end-to-end tests.

## Checks

GitHub Actions (`.github/workflows/ci.yml`) runs:

```bash
npx tsc --noEmit
npm run lint
npm test
npm run build
npm run test:e2e
```

Unit tests (`tests/`) cover auth, API guards, crypto utilities, rate limiting, sanitization, and IDOR checks. Browser tests (`e2e/quack.spec.ts`) run against Playwright Chromium (`npx playwright install chromium`).

## What runs in the demo

| Screen | Data source |
| --- | --- |
| [Sign-in and registration](src/context/AuthContext.tsx) | MongoDB-backed accounts |
| [Resume review](src/app/dashboard/career-ai/page.tsx) | API analysis or a labeled sample report when the request fails |
| [Recruiter search](src/app/dashboard/recruiter/page.tsx) | Database results or labeled example profiles when the service is unavailable |
| Messaging, folders, dashboards and profiles | Sample views. The messaging screen has no live delivery or end-to-end encryption. |

The API also defines group, folder, announcement, roster and analytics routes. These screens do not yet use those routes. Rate limits are process-local and registration roles lack administrative approval.

[Automated checks](.github/workflows/ci.yml) · [MIT license](LICENSE)
