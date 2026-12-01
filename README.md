# Acme Invoice Dashboard

A financial dashboard built with the Next.js App Router, based on the [Next.js Learn course](https://nextjs.org/learn). Users can log in, view revenue and invoice summaries, and create, edit, search and delete invoices.

**Live demo:** https://nextjs-dashboard-dun-alpha-90.vercel.app/

## Demo login

Use this account to sign in to the live site (or a local copy seeded with the sample data):

```
Email:    user@nextmail.com
Password: 123456
```

## Features

- **Authentication** with NextAuth.js (credentials login, protected `/dashboard` routes)
- **Dashboard overview** with summary cards, a revenue chart and latest invoices, streamed in with loading skeletons
- **Invoices**: search, pagination, and create / edit / delete
- **Form validation** with Zod on the server, with error messages shown under each field
- **Error handling** with custom error and 404 pages

## Tech stack

- [Next.js](https://nextjs.org/) (App Router, Server Components, Server Actions)
- React and TypeScript
- Tailwind CSS
- PostgreSQL via the [`postgres`](https://github.com/porsager/postgres) client
- NextAuth.js (Auth.js v5) and bcrypt
- Zod
- Deployed on Vercel

## Running locally

### Prerequisites

- Node.js 18 or later
- [pnpm](https://pnpm.io/)
- A PostgreSQL database (for example, Postgres from the Vercel Marketplace)

### Setup

1. **Install dependencies**

   ```bash
   pnpm install
   ```

2. **Add environment variables.** Create a `.env` file in the project root:

   ```bash
   POSTGRES_URL=your-postgres-connection-string
   AUTH_SECRET=your-random-secret   # generate with: openssl rand -base64 32
   ```

3. **Start the dev server**

   ```bash
   pnpm dev
   ```

4. **Seed the database.** Visit http://localhost:3000/seed once to create the tables and load the sample data, including the demo user above.

5. Open http://localhost:3000 and log in with the demo account.

## Scripts

| Command      | Description                      |
| ------------ | -------------------------------- |
| `pnpm dev`   | Start the development server     |
| `pnpm build` | Build for production             |
| `pnpm start` | Run the production build         |
| `pnpm lint`  | Lint the project with ESLint     |

## Project structure

```
app/
├── dashboard/       # Protected dashboard pages (overview, invoices, customers)
├── lib/             # Server actions, data fetching, types and helpers
├── login/           # Login page
├── seed/            # Route that seeds the database
└── ui/              # Shared UI components
auth.ts              # NextAuth configuration and credentials provider
auth.config.ts       # Route protection rules
proxy.ts             # Runs auth checks on requests
```
