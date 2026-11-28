# Vehicle Management

An archived fleet management prototype for tracking vehicles, trips, and organization members.

## Apps and packages

- [`apps/nextjs`](apps/nextjs/) — Next.js web app
- [`apps/expo`](apps/expo/) — Expo app for Android and iOS
- [`packages/api`](packages/api/) — tRPC API
- [`packages/db`](packages/db/) — Drizzle schemas and PostgreSQL access
- [`packages/auth`](packages/auth/) — Better Auth setup
- [`packages/ui`](packages/ui/) — shared UI components

## Run the archived prototype

Use Node.js 22.21 and pnpm 10.27.0.

1. Install dependencies with `pnpm install`.
2. Copy [`.env.example`](.env.example) to `.env` and set the database URL, auth secret, and Twilio credentials.
3. Apply the database schema with `pnpm db:push`.
4. Start the apps with `pnpm dev`, or run `pnpm dev:next` for the web app alone.
