---
name: cloudflare-edge-fullstack-manager
version: 3.5.0
description: >-
  Scaffolds a new monorepo OR rewrites/modernizes existing projects into a clean,
  maintainable Cloudflare stack (React on Pages, Express on Workers via cloudflare:node,
  Neon PostgreSQL via Hyperdrive, Drizzle ORM). Uses frontend-driven audits, same-origin
  _redirects proxying, and strict secret protection.
tags: [cloudflare, react, vite, express, workers, pages, hyperdrive, neon, drizzle, typescript, refactor]
---

# Cloudflare Edge Fullstack Manager (Scaffold & Pragmatic Rewrite)

## Target Architecture
- **Frontend (`frontend/` or `client/` / `web/`)**: React + Vite + TypeScript (Cloudflare Pages)
- **Backend (`backend/` or `server/` / `api/`)**: Express.js on Cloudflare Workers via native `httpServerHandler` (`cloudflare:node`) + Drizzle ORM + `postgres.js`
- **Database**: Neon PostgreSQL via Cloudflare Hyperdrive (with local `.dev.vars` fallback)
- **Configuration**: `backend/wrangler.jsonc` with `"compatibility_date": "2026-08-04"`, `"workers_dev": true`, and `HYPERDRIVE` binding

---

## Security & Environment Rules

1. **Secret Safety**:
   - Add `.dev.vars`, `.env`, `.env.*`, and `dist/` to `.gitignore` before writing any database credentials.
   - For local development, store secrets in `backend/.dev.vars` (`DATABASE_URL=...`).
2. **Same-Origin Proxy & SPA Routing (`frontend/public/_redirects`)**:
   - Create `frontend/public/_redirects` to eliminate CORS and support client-side routing:
     ```text
     /api/*  https://<WORKER_NAME>.<CF_SUBDOMAIN>.workers.dev/:splat  200
     /*      /index.html                                              200
     ```
3. **Environment Matrix**:
   - Frontend API client must reference `import.meta.env.VITE_API_URL || "http://localhost:8080"`.
4. **Directory Flexibility**:
   - In Workflow B, respect and maintain existing folder conventions (`client/server`, `web/api`) without forcing renames.

---

## Coding Philosophy: Human Simplicity & Maintainability

1. **Frontend-Driven Source of Truth**:
   - The application does not serve third parties; the frontend defines actual usage.
   - Any backend route not called by the frontend is considered zombie code.
   - Any database table not queried by an active backend route is considered unused data.
2. **Simple Thinking Over Complex Patterns**:
   - Prefer direct, pure functions over complex class hierarchies and deep abstractions.
   - Keep control flow flat: use early returns and guard clauses instead of nested `if/else` logic.
3. **Pragmatic Layering**:
   - Route → Drizzle Query → Response (or Route → Service Function → Drizzle for complex domains).
   - No unnecessary repository/adapter layers for standard operations.
4. **Zero Dead Code**:
   - Every file, endpoint, and table in the final project must have an active consumer.

---

## Mode Detection
1. **Empty / New Directory**: Execute **Workflow A (Scaffold from Scratch)**.
2. **Existing Codebase**: Execute **Workflow B (Frontend-Driven Audit & Rewrite)**.

---

## Workflow A: Scaffold from Scratch

1. **Initialize Monorepo Structure & Safety**:
   - Initialize `.gitignore` covering `.dev.vars`, `.env`, and `dist/`.
   - Create `frontend/` using Vite React-TS template (`npm create vite@latest frontend -- --template react-ts`).
   - Create `frontend/public/_redirects` for proxying `/api/*` and handling SPA fallback.
   - Create `backend/` with dependencies: `express`, `cors`, `drizzle-orm`, `postgres`, `wrangler`, `drizzle-kit`, `typescript`, `@types/express`, `@types/cors`.

2. **Configure Backend**:
   - Create `backend/wrangler.jsonc` setting `"compatibility_date": "2026-08-04"`, `"workers_dev": true`, and the `HYPERDRIVE` binding.
   - Setup `backend/src/db/index.ts` connecting via `postgres(env.HYPERDRIVE?.connectionString || env.DATABASE_URL, { max: 1 })`.
   - Setup Express in `backend/src/index.ts`, bind routes with `cors()`, call `app.listen(8080)`, and export `httpServerHandler({ port: 8080 })` from `cloudflare:node`.

3. **Database Setup & Push**:
   - If `database_url` is provided:
     `cd backend && npx wrangler hyperdrive create db-pool --connection-string="<URL>"`
   - Bind the returned Hyperdrive ID into `backend/wrangler.jsonc`.
   - Push schema: `cd backend && npx drizzle-kit push`.

---

## Workflow B: Frontend-Driven Audit & Rewrite

### Step 1: Trace the End-to-End Active Chain (Search Heuristics)
Scan the frontend code to find all active API calls using these search patterns:
- Network calls: `fetch(`, `axios`, `apiClient`, `ky`, `request(`
- State & data hooks: `useQuery`, `useMutation`, `useSWR`, `createApi`
- Route definitions: Constant files, route maps, template strings (e.g., `` `/api/...` ``), and action URLs in `<form>` elements.

Map discovered frontend endpoints → backend route handlers → database tables/columns.

### Step 2: Flag Orphaned Code & Prompt Developer
Before writing code, list all orphaned items and ask the developer for confirmation:
- **Orphaned Backend Endpoints**: Routes existing in the backend with zero matches in the frontend audit.
- **Unused Database Tables / Columns**: Schemas defined in the code that are not referenced by any active endpoint.
- **Dead Utilities / Services**: Files and helpers with zero active call sites.

*Prompt the developer: "The following routes and tables have no frontend consumers. Should these be deleted or preserved?"*

### Step 3: Preserve Confirmed Schemas & Invariants
- Migrate only confirmed active database tables into `backend/src/db/schema.ts`.
- **Rule**: Keep table names, column names, constraints, and data types identical to protect existing database data.
- Setup the Drizzle client in `backend/src/db/index.ts` using `postgres.js` configured with the Hyperdrive connection string (`{ max: 1 }`).
- Sync schema definitions if modified: `cd backend && npx drizzle-kit push`.

### Step 4: Rewrite Active Logic with Clean, Direct Code
- Organize backend into a clean, modular structure: `db/` (active schema and client), `routes/` (modular Express handlers for active endpoints), `middleware/` (auth and centralized error handling), and `index.ts` (Express setup with `httpServerHandler`).
- **Rewrite Business Logic**:
  - Re-implement active flows using short, flat, readable functions.
  - Simplify complicated database query chains into direct Drizzle ORM operations.
  - Standardize error handling using Express centralized error middleware.

### Step 5: Purge Dead Code & Legacy Dependencies
- Delete all unconfirmed/dead routes, unused schemas, legacy framework adapters, and deprecated files.
- Uninstall unused packages (e.g., `hono`, `fastify`, obsolete DB libraries).
- Ensure only necessary dependencies remain in `package.json`.

---

## Verification Criteria (Must Pass)

The agent must execute these checks before declaring completion:
1. **Backend TypeScript Check**: `cd backend && npx tsc --noEmit` (Exit code 0, no `any` hacks).
2. **Cloudflare Worker Types**: `cd backend && npx wrangler types` (Runs cleanly).
3. **Frontend Production Build**: `cd frontend && npm run build` (Exit code 0, creates `dist/`).
4. **Security & Route Verification**: Confirm `.dev.vars` is ignored in Git, `frontend/public/_redirects` exists, and zero orphaned routes remain in the codebase.
