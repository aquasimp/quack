# Qwack (`quack`)

Campus placement and career workspace built with Next.js 16 (App Router), React 19, Mongoose/MongoDB, and the Google Gemini SDK. The internal app name is **Qwack**; the GitHub repository slug is `quack`.

Demo: https://quack-rose.vercel.app/

## Setup

Requires Node.js 20+ and a MongoDB connection string:

```bash
npm install
cp .env.example .env.local
```

Set `MONGODB_URI` and a strong `JWT_SECRET` in `.env.local` (plus `GEMINI_API_KEY` for live resume scoring and recruiter search). Run `npm run dev` and open `http://localhost:3000`.

Note: `NEXT_PUBLIC_APP_URL` is commented out in `.env.example` because `src/` does not read it.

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

## What is wired vs. demo data

- **Implemented backend routes (13 total):** MongoDB-backed auth (`/api/auth/login`, `/api/auth/logout`, `/api/auth/me`, `/api/auth/register`), AI endpoints (`/api/ai/resume-score`, `/api/ai/recruiter-search`, `/api/ai/career-roadmap`), announcements, folders, groups, group messages, students, and TPO analytics.
- **Wired UI endpoints (6 of 13):** `src/context/AuthContext.tsx` calls the 4 auth routes (`/api/auth/login`, `/api/auth/logout`, `/api/auth/me`, `/api/auth/register`). Among dashboard screens, only `src/app/dashboard/career-ai/page.tsx` (`/api/ai/resume-score`) and `src/app/dashboard/recruiter/page.tsx` (`/api/ai/recruiter-search`) call the API, and both silently fall back to hardcoded demo fixtures on error.
- **Unwired routes (7 of 13):** `/api/ai/career-roadmap`, `/api/announcements`, `/api/folders`, `/api/groups`, `/api/groups/[groupId]/messages`, `/api/students`, and `/api/tpo/analytics` are not called by the dashboard pages. Dashboard, TPO, profile, and communicate screens display static demo state.

## Known limitations

- **Messaging & E2E claims:** Landing page and dashboard badges describe Socket.io real-time chat and client-side E2E encryption. While `src/lib/crypto/e2eEncryption.ts` exists and `socket.io` / `socket.io-client` are installed, neither is wired into the messaging UI.
- **Role self-assignment:** `POST /api/auth/register` accepts any role in `['student', 'faculty', 'tpo', 'recruiter']` from the request body without invite or admin verification.
- **Rate limiting:** `src/lib/rateLimit.ts` uses an in-memory `Map`, which does not share state across serverless instances or restarts.
- **Unused dependencies & drift:** `socket.io`, `socket.io-client`, and `pdf-parse` are not imported in `src/`, and 12 stale Dependabot branches are open on the remote.

Licensed under the [MIT License](LICENSE).
