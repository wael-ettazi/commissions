# Commissions

A commission manager for digital artists. Most artists I know take commissions through DMs and track them in notes and screenshots. This gives them one public page, a proper request form and a board that shows where every commission stands.

**Live:** https://commissions-ink.vercel.app

## What it does

- **Artists** get a public page with prices and turnaround times, a board for every request, quotes, payment tracking and a history
- **Clients** need no account: they send a brief with reference images, then follow it and approve the quote from a private link

## Worth a look

- **Artists can't see each other's data.** Every query goes through [one tenant helper](src/lib/tenant.ts), and composite foreign keys make the database reject a mixed row even if the code has a bug. [The tests](tests/tenant.test.ts) go around the helper on purpose to prove it
- **Private links** are stored only as a hash, so a leaked database opens nothing
- **Uploads** are checked by their bytes, not by the name or type the browser claims
- **Status changes can't race**: two clicks at the same time can't both win

## Stack

Next.js 16, TypeScript, PostgreSQL, Prisma 7, Better Auth, Tailwind CSS 4, Cloudinary, Resend, Vitest

## Run it

You need Node 24 and Docker.

```bash
npm install
cp .env.example .env      # then set BETTER_AUTH_SECRET to a long random string
docker compose up -d
npm run db:migrate
npm run dev
```

Run the tests with `npm test`. Environment variables, deployment and design notes are in [the development notes](docs/development.md).
