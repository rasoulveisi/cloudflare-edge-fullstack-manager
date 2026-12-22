---
name: cloudflare-edge-fullstack-manager
version: 3.8.0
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
- **Backend (`backend/` or `server/` / `api/`)**: Express.js (v5) on Cloudflare Workers via native `httpServerHandler` (`cloudflare:node`) + Drizzle ORM + `postgres.js`
- **Database**: Neon PostgreSQL via Cloudflare Hyperdrive (local connection string in the ignored `backend/.env`)
- **Configuration**: `backend/wrangler.jsonc` with `"compatibility_date": "2026-06-30"`, `"compatibility_flags": ["nodejs_compat"]`, `"workers_dev": true`, and `hyperdrive` bindings in all environments

---

## Security & Environment Rules

1. **Secret Safety**:
   - Add `.dev.vars`, `.env`, `.env.*`, and `dist/` to `.gitignore` before writing any database credentials.
   - For local development, store secrets in `backend/.dev.vars` (`DATABASE_URL=...`).
   - `wrangler.jsonc` is tracked by Git, so it holds no passwords, tokens or connection strings, in `vars` or anywhere else. Set production secrets with `wrangler secret put`.
   - Code that needs a missing secret fails with a clear error instead of using a default value.
   - A secret that reached a commit is leaked even after its removal: ask the owner to rotate it.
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

## Cloudflare Edge Runtime Rules (Critical)

1. **Database Client Lifecycle (I/O Isolation)**:
   - In Cloudflare Workers, network sockets cannot cross request boundaries (`Cannot perform I/O on behalf of a different request`).
   - **Do NOT** store database clients in a persistent global variable across requests.
   - Always instantiate the client per request in `getDb()`:
     ```typescript
     export function getDb(): DbClient {
       const env = process.env as unknown as WorkerProcessEnv;
       const client = postgres(env.HYPERDRIVE?.connectionString || env.DATABASE_URL || '', {
         max: 1,
         idle_timeout: 0,
         connect_timeout: 10,
       });
       return drizzle(client, { schema });
     }
     ```
   - Hyperdrive handles the true connection pooling on Cloudflare's edge.

2. **Express 5 / Body Parser Bundling**:
   - Use `express@^5.0.0` or a native stream JSON parser.
   - Avoid Express 4 `body-parser` legacy versions that load `iconv-lite`, which causes runtime esbuild crashes (`require_streams is not a function`).

3. **Hyperdrive Configuration in `wrangler.jsonc`**:
   - `wrangler dev` needs a local connection string to emulate Hyperdrive. Set `CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_HYPERDRIVE` in the ignored `backend/.env` (the suffix is the binding name). Leave `localConnectionString` out of `wrangler.jsonc`, because it would commit the database password.
   - Explicitly define the `hyperdrive` array in each `env.<name>` block (`dev`, `production`) because Wrangler does not inherit top-level bindings into environment blocks.

4. **Web Crypto PBKDF2 Limits**:
   - Cloudflare Workers Web Crypto API limits PBKDF2 iterations to a maximum of **100,000**. Exceeding this limit causes runtime `NotSupportedError`.

5. **Request Path Safety**:
   - When Express routes or middleware evaluate paths under `httpServerHandler`, always use safe fallbacks: `req.originalUrl || req.url || '/'`.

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
   - Create `backend/` with dependencies: `express@^5.0.0`, `cors`, `drizzle-orm`, `postgres`, `wrangler`, `drizzle-kit`, `typescript`, `@types/express@^5.0.0`, `@types/cors`.

2. **Configure Backend**:
   - Create `backend/wrangler.jsonc` setting `"compatibility_date": "2026-06-30"`, `"compatibility_flags": ["nodejs_compat"]`, `"workers_dev": true`, and the `hyperdrive` binding (local connection string in `backend/.env`, see Hyperdrive Configuration).
   - Setup `backend/src/db/index.ts` connecting via per-request `postgres(env.HYPERDRIVE?.connectionString || env.DATABASE_URL, { max: 1 })`.
   - Setup Express in `backend/src/index.ts`, bind routes with `cors()`, call `const server = app.listen(8080)`, and export `httpServerHandler(server)`.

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
- Migrate only confirmed active database tables into `backend/src/db/schema.ts` (PostgreSQL `pgTable`).
- **Rule**: Keep table names, column names, constraints, and data types identical to protect existing database data.
- Setup the Drizzle client in `backend/src/db/index.ts` using per-request `postgres.js` configured with the Hyperdrive connection string (`{ max: 1 }`).
- Sync schema definitions if modified: `cd backend && npx drizzle-kit push`.

### Step 4: Rewrite Active Backend Logic with Clean, Direct Code
- Organize backend into a clean, modular structure: `db/` (active schema and client), `routes/` (modular Express handlers for active endpoints), `middleware/` (auth and centralized error handling), and `index.ts` (Express setup with `httpServerHandler`).
- **Rewrite Business Logic**:
  - Re-implement active flows using short, flat, readable functions.
  - Simplify complicated database query chains into direct Drizzle ORM operations.
  - Standardize error handling using Express centralized error middleware.

### Step 5: Modernize Frontend (React + Vite + TypeScript)
- If the existing frontend is not React + Vite (e.g., Angular, Vue, legacy templates, PHP):
  - Replace frontend with React 19 + Vite + TypeScript + Tailwind CSS.
  - Re-implement all active pages, routes, auth flows (Login, Register, OAuthCallback), and state stores using React components, Context, and React Router.
  - Configure `vite.config.ts` with local proxying to backend (`http://localhost:8080`) and ensure build outputs cleanly to `dist/`.
  - Maintain `public/_redirects` for same-origin proxying and SPA fallback.

### Step 6: Purge Dead Code & Legacy Dependencies
- Delete all unconfirmed/dead routes, unused schemas, legacy framework adapters, and deprecated files (including old framework artifacts like `angular.json`, `.angular/`, etc.).
- Uninstall unused packages (e.g., `hono`, `fastify`, obsolete DB libraries, previous frontend frameworks).
- Ensure only necessary dependencies remain in `package.json`.

---

## Verification Criteria (Must Pass)

The agent must execute these checks before declaring completion:
1. **Backend TypeScript Check**: `cd backend && npx tsc --noEmit` (Exit code 0, no `any` hacks).
2. **Cloudflare Worker Types**: `cd backend && npx wrangler types` (Runs cleanly).
3. **Frontend Production Build**: `cd frontend && npm run build` (Exit code 0, creates `dist/` with React SPA).
4. **Database Push Check**: `cd backend && npx drizzle-kit push` (Applies without errors).
5. **Security & Route Verification**: Confirm `.env` and `.dev.vars` are ignored in Git, no tracked file contains a password, key or connection string, `frontend/public/_redirects` exists, and zero orphaned routes remain in the codebase.

