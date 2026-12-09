<div align="center">

# TrackXpense

**Log the expense. Watch the balance move.**

A personal money manager you fill in yourself: checking and savings accounts, a monthly budget and receipt scanning, with no bank connections.

[![CI](https://github.com/jkingz/trackXpense/actions/workflows/ci.yml/badge.svg)](https://github.com/jkingz/trackXpense/actions/workflows/ci.yml)
![Next.js](https://img.shields.io/badge/Next.js-16%20App%20Router-1b1a38)
![React](https://img.shields.io/badge/React-19-3b2bbd)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Prisma%207-3b2bbd)

**[Live demo](https://trackxpense.jkingz.pro/)** (choose "Try the demo", no sign-up needed)

<img src="docs/screenshots/tour.gif" alt="A scroll through the TrackXpense landing page: the balance preview, filling an entry from a receipt, weekly spending, and separate checking and savings accounts" width="900">

</div>

## Contents

- [Features](#features)
- [Status](#status)
- [Architecture](#architecture)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Development](#development)
- [Security](#security)
- [Deploy](#deploy)
- [Contributing](#contributing)
- [License](#license)

## Features

|                                                                                                                                                                              |                                                                                                                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <img src="docs/screenshots/dashboard.png" alt="Dashboard with the total balance, this month's income and spending, and a one-line entry form" width="440">                   | **Dashboard.** Total balance, this month's income and spending, budget left, recent entries, spending over 7 days, 30 days or 6 months, and where the money went by category. |
| <img src="docs/screenshots/add.png" alt="The new entry form with expense or income, amount, category, account and date, and a button to fill it from a receipt" width="440"> | **Logging an entry.** Income or expense, category, account and date. A receipt photo can fill the form in for you.                                                            |
| <img src="docs/screenshots/phone.png" alt="The dashboard on a phone with the quick entry form" width="200">                                                                  | **From a phone.** The same ledger in a mobile layout.                                                                                                                         |

Also:

- Multiple checking and savings accounts, with a default account and inline rename.
- Account pages with search, filters, pagination and bulk delete.
- One ledger currency per user, PHP or USD. No exchange rates.
- Light and dark themes.
- Date-range export as JSON or CSV from `GET /api/transactions`.
- Email and password sign-in with email verification and password reset.

## Status

A portfolio demo project with no real users.

| Area                                                        | State                                                                                                                                 |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Accounts, transactions, budget, dashboard, auth, export API | Working                                                                                                                               |
| Receipt scanning                                            | Works with `GEMINI_API_KEY`. Images go to R2 when all five `R2_*` variables are set, otherwise to `public/uploads` (development only) |
| Recurring transactions                                      | You can mark an entry as recurring, but nothing generates the next one yet                                                            |
| Budget alert email, monthly report email                    | Written, never run                                                                                                                    |

The last two rows depend on [Inngest](https://www.inngest.com/) jobs in [`lib/inngest/`](lib/inngest/), and no Inngest account is connected.

## Architecture

<img src="docs/diagrams/architecture.svg" alt="Architecture: browser to session gate to the Next.js app, then Prisma and PostgreSQL, with Arcjet, Gemini, object storage, Resend and the not-enabled Inngest jobs" width="900">

| Concern    | Choice                                                                                                                           |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Framework  | Next.js 16 App Router with Cache Components, React 19, TypeScript 7                                                              |
| UI         | Tailwind CSS 4, Base UI, vaul, Recharts, Motion and GSAP                                                                         |
| Data       | PostgreSQL (Neon) through Prisma 7; one client in [`lib/prisma.ts`](lib/prisma.ts)                                               |
| Auth       | Better Auth; [`proxy.ts`](proxy.ts) gates ledger pages and [`checkUser`](actions/lib/checkUser.ts) guards actions and API routes |
| Validation | Zod schemas in [`lib/schema.ts`](lib/schema.ts), shared by forms and server actions                                              |
| State      | Pure reducers in `lib/`, tested without React                                                                                    |
| Email      | Resend                                                                                                                           |
| Receipts   | Gemini for reading them, S3-compatible storage (R2) for keeping them                                                             |

### Data model

<img src="docs/diagrams/data-model.svg" alt="Data model: users own accounts, transactions, one budget and sessions; each transaction belongs to one account" width="900">

The source of truth is [`prisma/schema.prisma`](prisma/schema.prisma).

### Saving a transaction

<img src="docs/diagrams/transaction-write.svg" alt="Saving a transaction: validate, check the session, rate limit, check account ownership, write the row and balance together, then revalidate" width="520">

The balance is incremented in the same database transaction as the insert, so concurrent entries don't overwrite each other.

## Quick start

You need Node.js 24, pnpm 12 and a PostgreSQL database (CI uses PostgreSQL 16).

```bash
pnpm install
cp .env.example .env.local
```

In `.env.local`, set these four. Don't leave the two URLs blank: an empty value fails environment validation.

```bash
DATABASE_URL=            # your Postgres connection string
BETTER_AUTH_SECRET=      # openssl rand -base64 32
BETTER_AUTH_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Then:

```bash
pnpm db:migrate   # apply migrations
pnpm db:seed      # create the demo account and its sample ledger
pnpm dev          # http://localhost:3000
```

Choose **Try the demo**, or sign up. Without `RESEND_API_KEY` in development, the verification and password reset links are printed to the server console.

## Configuration

Names only; [`.env.example`](.env.example) lists them all.

| Variable                                                                                | Required                    | What it is                                                                                       |
| --------------------------------------------------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------ |
| `DATABASE_URL`                                                                          | yes                         | PostgreSQL connection string                                                                     |
| `BETTER_AUTH_SECRET`                                                                    | outside local development   | Session signing secret                                                                           |
| `BETTER_AUTH_URL`                                                                       | in production               | Public origin, used by auth links                                                                |
| `NEXT_PUBLIC_APP_URL`                                                                   | in production               | Public origin for canonical and social URLs, read at build time                                  |
| `DEMO_USER_PASSWORD`                                                                    | no                          | Demo account password; the default is in [`lib/demo.ts`](lib/demo.ts)                            |
| `RESEND_API_KEY`, `EMAIL_FROM`                                                          | for real email              | Auth mail delivery and sender address                                                            |
| `GEMINI_API_KEY`                                                                        | for receipt scanning        | Reads receipt images                                                                             |
| `ARCJET_KEY`                                                                            | in production               | Rate limit on creating transactions                                                              |
| `R2_ENDPOINT`, `R2_BUCKET`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_PUBLIC_URL` | in production, for receipts | Set all five; otherwise images go to `public/uploads`, which doesn't persist on serverless hosts |
| `INNGEST_EVENT_KEY`, `INNGEST_SIGNING_KEY`                                              | no                          | Only if you enable the background jobs                                                           |

## Development

### Commands

| Command                    | Does                                   |
| -------------------------- | -------------------------------------- |
| `pnpm dev`                 | Development server                     |
| `pnpm build`, `pnpm start` | Production build and server            |
| `pnpm lint`                | Format and lint check (`vp check`)     |
| `pnpm typecheck`           | `tsc --noEmit`                         |
| `pnpm test`                | Unit tests (Vitest)                    |
| `pnpm test:integration`    | Tests against a real database          |
| `pnpm test:e2e`            | Playwright tests                       |
| `pnpm verify`              | All of the above checks plus the build |
| `pnpm email`               | Render an email template               |

Point `DATABASE_URL` at a disposable database before running the integration or end-to-end tests. CI ([ci.yml](.github/workflows/ci.yml)) runs the checks on pull requests and pushes to `main`, against PostgreSQL 16.

### Project layout

| Path          | Holds                                                      |
| ------------- | ---------------------------------------------------------- |
| `app/`        | Pages, layouts and API routes                              |
| `actions/`    | Server actions                                             |
| `components/` | Shared UI                                                  |
| `lib/`        | Auth, database client, schemas, reducers, storage, jobs    |
| `emails/`     | React Email templates                                      |
| `prisma/`     | Schema and migrations                                      |
| `data/`       | Transaction categories                                     |
| `tests/`      | Unit, integration and end-to-end tests, grouped by feature |
| `scripts/`    | Demo seed and email rendering                              |
| `specs/`      | Deliverable specs                                          |
| `docs/`       | Agent guide, diagrams and screenshots                      |

### Docs

| Doc                                       | Answers                                       |
| ----------------------------------------- | --------------------------------------------- |
| [PRODUCT.md](PRODUCT.md)                  | Who it's for and what it claims               |
| [Agent guide](docs/agent-guide/README.md) | Architecture, UI, code standards and workflow |
| [specs/](specs/README.md)                 | What each deliverable was meant to do         |
| [AGENTS.md](AGENTS.md)                    | Rules for coding agents                       |

## Security

- Ledger pages require a valid session, and ledger queries are scoped to the signed-in user.
- Passwords are 8 to 128 characters and checked against Have I Been Pwned.
- Email addresses must be verified. A password reset revokes existing sessions.
- Auth endpoints are rate limited; so is creating a transaction, in production.
- Receipt uploads require a session, must be images of at most 5 MB, and never take their file extension from the uploaded name.
- Secrets stay in the environment; `.env*` files are git-ignored.

## Deploy

The app runs on Vercel in `sin1` ([`vercel.json`](vercel.json)), next to a Neon database in Singapore.

1. Import the repository into Vercel.
2. Set the environment variables from [Configuration](#configuration).
3. Apply migrations with `pnpm db:migrate` against the production database. The build does not do this.
4. Check `/api/health`: it answers 200 when the database does and 503 otherwise.

## Contributing

Read [AGENTS.md](AGENTS.md) first. Work on a branch, run `pnpm verify`, and open a pull request ([git workflow](.claude/skills/git-workflow/SKILL.md)).

## License

No license has been chosen. All rights reserved.
