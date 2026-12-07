# Qwack

A campus workspace for student profiles, placement announcements, recruiter searches and career tools. The app has separate views for students, faculty, training and placement officers, and recruiters.

[Open the campus demo](https://quack-rose.vercel.app/)

## Run locally

Start MongoDB or create a development database, then run:

```bash
npm install
cp .env.example .env.local
```

Set `MONGODB_URI` and a local `JWT_SECRET` in `.env.local`. Features that call Gemini also need `GEMINI_API_KEY`. Start the app with `npm run dev` and open [localhost:3000](http://localhost:3000).

## What is connected

| Area | Implementation |
| --- | --- |
| Accounts and profiles | [Authentication routes](src/app/api/auth/) and [student routes](src/app/api/students/) use the MongoDB-backed application. |
| Career tools | [AI routes](src/app/api/ai/) handle résumé scoring, roadmap generation and recruiter search. |
| Group messaging | The [messages API](src/app/api/groups/%5BgroupId%5D/messages/route.ts) stores group messages. The [communication screen](src/app/dashboard/communicate/page.tsx) currently displays sample conversations. |
| Cryptography | The [Web Crypto module](src/lib/crypto/e2eEncryption.ts) implements key agreement and encryption. The demo conversation does not call it. |

## Checks

```bash
npm test
npx tsc --noEmit
npm run lint
npm run build
```

For browser tests, install Chromium with `npx playwright install chromium`, then run `npm run test:e2e`. See the [tests](tests/) for authentication, API access, input validation and crypto behaviour. [MIT license](LICENSE)
