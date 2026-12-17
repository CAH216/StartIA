# StratIA

A platform that helps small businesses in Québec adopt AI. A business fills in a diagnostic, gets a scored report and a three-month plan, then follows courses, talks to an AI coach, or books an expert.

**Live:** [start-ia-seven.vercel.app](https://start-ia-seven.vercel.app)

![StratIA home page](docs/screenshot.png)

## What it does

- **AI diagnostic.** The business describes its tools, team and tasks. The model returns structured JSON: a maturity score, priorities, recommended tools (flagging Canadian ones), risks, a month-by-month plan, and estimated hours saved.
- **AI coach.** A chat that answers with a named tool, its link, numbered steps, and an example for the user's sector. It recommends courses only from the platform's own catalogue, and flags a conversation for a human expert when the user is stuck.
- **Courses.** Video courses and live sessions, with progress tracking and certificates.
- **Expert bookings.** Users book a slot with a staff expert, based on that expert's availability.
- **Trainer portal.** Trainers create courses and run live sessions.
- **Employer portal.** A company follows its employees' sessions and certificates.
- **Community.** A forum with posts and replies.
- **Integration requests.** A business asks the team to set up AI in its own workflow. Admins review them.
- **Guide.** An onboarding widget, with an optional spoken welcome (ElevenLabs).

## Stack

- Next.js 16 (App Router), React 19, TypeScript
- PostgreSQL on Supabase, with Prisma 7
- Llama 3.3 70B on Groq
- Auth: JWT sessions (jose), Google and Facebook sign-in, magic links
- ElevenLabs for voice
- Deployed on Vercel

## Run locally

Create a `.env` file with the variables below, then:

```bash
npm install
npx prisma db push
npm run dev
```

| Variable | Used for |
|---|---|
| `DATABASE_URL`, `DIRECT_URL` | PostgreSQL |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Supabase |
| `JWT_SECRET` | Sessions |
| `GROQ_API_KEY` | Diagnostic and coach |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in |
| `FACEBOOK_APP_ID`, `FACEBOOK_APP_SECRET` | Facebook sign-in |
| `ELEVEN_LABS` | Spoken welcome |
| `NEXT_PUBLIC_BASE_URL` | OAuth redirects |

## Code map

- `src/app/api/diagnostic/route.ts`: diagnostic prompt and JSON schema
- `src/app/api/chat/route.ts`: coach prompt
- `src/lib/formations-catalogue.ts`: course catalogue the coach can cite
- `prisma/schema.prisma`: data model
