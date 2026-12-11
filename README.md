# UnSaid

A place where people leave behind the things they wish someone had told them when they were going through something.

UnSaid is an anonymous library of lived experiences. Someone describes what they're going through, reads what others learned in the same spot, and can later leave something for the next person. It is not social media, not therapy, and not an advice forum.

**[Live site](https://unsaid-teal.vercel.app/)**

![UnSaid story reader](docs/story-reader-final.jpg)

## What it does

- Read and contribute with no account. Anonymous aliases only
- Structured prompts for contributing, in a three-step flow
- Reactions and short replies, plus reporting
- Automated safety and spam checks, rate limiting, and a human moderation queue
- Contributors can manage or remove their own entries with a recovery code
- No public profiles, follower counts, DMs, images or external links in V1

## Stack

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Supabase (PostgreSQL), deployed on Vercel. Search is PostgreSQL keyword/full-text for now; semantic retrieval is planned.

## Run it locally

```bash
npm install
cp .env.example .env
npm run dev
```

With no Supabase values set it falls back to in-memory demo data, so you can try it straight away. To use a real database, fill in `.env` and run `supabase/migrations/001_initial_schema.sql` (optionally `supabase/seed.sql`).

Before pushing: `npm run verify` runs typecheck, tests and a production build.

## Privacy and safety

Anonymous session IDs and recovery codes are stored as hashes. Server mutations only go through route handlers, and the Supabase service-role key never reaches the browser. More in `/safety` and `/guidelines` in the app.

## Status

First user-testing build, before any public launch. The full research, wireframes and testing plan live in [RESEARCH.md](RESEARCH.md).

## License

MIT. Built by Haiqa · Veyron Labs
