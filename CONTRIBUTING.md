# Contributing to BeeFluent

Thank you for helping improve BeeFluent, a platform for teaching English with structured lessons, practice flows, and AI-assisted tutoring.

## Getting started

```bash
npm ci
npm run dev
```

Backend tracks live in `server/` (Node.js + Express + SQLite) and `backend/` (Node.js + Express + PostgreSQL). See `README.md` for their setup commands and environment examples.

## Before opening a pull request

1. Create a focused branch from `main`.
2. Keep changes small and explain the reason for them in the pull request.
3. Run the relevant quality checks:

   ```bash
   npm run lint
   npm run type-check
   npm run test:run
   npm run build
   ```

   For backend changes, also run `npm test` inside `backend/`.
4. Update documentation when behavior, setup, or deployment changes.
5. Never commit real `.env` files, tokens, passwords, or production data. Use the provided `.env.example` files and GitHub Secrets.

## Security issues

Do not report vulnerabilities in public issues. Follow `SECURITY.md` instead.
