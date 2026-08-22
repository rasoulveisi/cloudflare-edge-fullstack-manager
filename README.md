# ⚡ Cloudflare Edge Fullstack Manager (AI Agent Skill)

> Universal AI Agent Skill to scaffold, audit, and refactor full-stack applications on the Cloudflare Edge (React + Express on Workers via `cloudflare:node`, Neon PostgreSQL, and Drizzle ORM).

---

## 📦 1-Command Install (via `npx skills`)

Install automatically for any AI agent (Claude Code, Cursor, Antigravity, Hermes, Copilot):

### Project Workspace Install:
```bash
npx skills add rasoulveisi/cloudflare-edge-fullstack-manager
```

### Global Install:
```bash
npx skills add rasoulveisi/cloudflare-edge-fullstack-manager -g
```

---

## 💻 Manual Install (cURL)

```bash
# Add to current workspace:
mkdir -p .agents/skills/cloudflare-edge-fullstack-manager
curl -fsSL https://raw.githubusercontent.com/rasoulveisi/cloudflare-edge-fullstack-manager/main/SKILL.md -o .agents/skills/cloudflare-edge-fullstack-manager/SKILL.md
```

---

## 🤖 Supported Agents
- **Google Antigravity** (`.agents/skills/` / `~/.gemini/config/skills/`)
- **Claude Code** (`.claude/skills/` / `~/.claude/skills/`)
- **Cursor & Windsurf** (`.cursor/rules/`, `.agents/skills/`)
- **Hermes Agent** (`.hermes/skills/`)
- **OpenAI Codex / Open Agents**

---

## 🎯 What This Skill Does

1. **Scaffolding ($0/mo Edge Monorepo)**:
   - React + Vite on Cloudflare Pages.
   - Express.js running on Cloudflare Workers via native `cloudflare:node` `httpServerHandler`.
   - Neon PostgreSQL connection pooling via Cloudflare Hyperdrive and Drizzle ORM.
   - Same-origin `_redirects` proxying (zero CORS issues).

2. **Frontend-Driven Relevance Audit & Rewrite**:
   - Traces active frontend endpoints and eliminates dead routes & orphan tables.
   - Interactive developer confirmation step before deleting code.
   - Guarantees schema invariants and secret safety (`.dev.vars` / `.gitignore`).

---

## 📄 License
MIT License
