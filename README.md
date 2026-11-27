# HireFlow ATS — Multi-Tenant Recruitment Management & Applicant Tracking System

A full-stack Recruitment Management and Applicant Tracking System (ATS) built in six phased releases with strict phase gates.

> **DEMO DATA NOTICE:** All sample companies, job listings, metrics, and accounts in local/staging environments are fictional demonstration records.

## Architecture
- `apps/web` — Next.js App Router + React + TypeScript + Tailwind CSS + TanStack Query
- `apps/api` — Node.js + Express + TypeScript REST API (`/api/v1`)
- `apps/worker` — Background job worker process (Phase 3+)
- `packages/contracts` — Shared Zod schemas and TypeScript contracts
- `prisma` — PostgreSQL Prisma schema, migrations, Admin bootstrap, and dev-only seed
- `infra` — Docker Compose (`postgres` + `redis`) and local embedded PostgreSQL runner (`local-postgres.mjs`)
- `docs` — Architecture, API, and Security documentation

## Local Setup (Phase 1)

1. Copy `.env.example` to `.env` and populate strong random secrets (`JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `ADMIN_BOOTSTRAP_SECRET`).
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start PostgreSQL (either Docker via `docker compose -f infra/docker-compose.yml up -d postgres` or local embedded PostgreSQL):
   ```bash
   npm run db:local
   ```
4. Apply Prisma migrations & generate client:
   ```bash
   npm run db:generate
   npm run db:migrate:deploy
   ```
5. Provision Admin via secure bootstrap (never public registration):
   ```bash
   npm run bootstrap:admin
   ```
6. Run backend API (`:4000`) and frontend (`:3000`):
   ```bash
   npm run dev:api
   npm run dev:web
   ```
7. Run Phase 1 verification:
   ```bash
   npm run typecheck
   npm run test:api
   npm run test:e2e
   ```
