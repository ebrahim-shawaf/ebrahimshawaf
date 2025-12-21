# rest-express (Replit export)

This repository is a cleaned export of a project originally created on Replit.

## What is this?
A full‑stack TypeScript app:
- **Client**: Vite (in `client/`)
- **Server**: Node + TypeScript (in `server/`)
- **DB**: Drizzle ORM (optional, if you use the database)

## Requirements
- Node.js **18+** (recommended)
- npm (or pnpm/yarn)

## Setup
```bash
npm install
```

Create an environment file:
```bash
cp .env.example .env
```
Then edit `.env` and set your values.

## Run (development)
```bash
npm run dev
```

## Build & run (production)
```bash
npm run build
npm start
```

## Database (optional)
If your app uses the database, set `DATABASE_URL` then:
```bash
npm run db:push
```

## License
MIT — free to use, modify, and share.
