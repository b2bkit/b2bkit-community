# Changelog

Newest first. The same notes, with pricing and site changes, are on [b2bkit.dev/changelog](https://b2bkit.dev/changelog).

## 4 December 2026: b2bkit create and agent files for four coding agents

Start a project with only the modules you need, give every coding agent its own files from one source, and change modules or take a new kit release later without losing your edits.

- **New: `b2bkit create` (beta).** A new project from the kit with only the modules you pick, asked step by step in the terminal or set with flags so an agent or CI can run it. Presets `saas`, `ai-chat`, `rag` and `lite`; Postgres in Docker, on Neon, on Supabase or at your own URL; one `0000_init.sql` migration, a `.env` with a fresh auth secret, agent files and a first commit.
- **New: agent files for Claude Code, Cursor, Codex and Copilot.** Rules, skills, sub-agents, commands, hooks and MCP servers are written once in `.b2bkit/agents` and compiled into each agent's own format. `pnpm agents:check` runs in CI. New `planner` and `ui-reviewer` sub-agents, skills for pages, migrations, AI features and the design system, and a `/plan` command.
- **New: `b2bkit add`, `remove` and `upgrade`.** Switch modules on or off in a project you already work in, or move it to a newer kit release. The CLI merges the difference with git, so your own changes stay and a real clash becomes an ordinary conflict.

## 30 November 2026: AI chat, a knowledge base and lifetime updates

B2BKit becomes an AI SaaS starter.

- **New: AI chat and billing with AI credits.** A streaming Claude assistant on web and mobile, paid from the credits that come with each plan; Stripe Checkout, seats and an idempotent credit ledger. A demo model answers when no API key is set.
- **New: knowledge base with citations (beta).** Customers add their own documents, and the assistant answers from them and shows where each answer comes from. Voyage AI embeddings, pgvector or Pinecone.
- **New: integrations** for Sentry, Upstash rate limits and PostHog, each off until its keys are set, plus setup guides for Supabase, Resend, Vercel, Cloudflare and Namecheap.
- **New: Claude Code toolkit.** Rules, commands, skills, reviewer sub-agents and hooks, so your coding agent knows the kit's conventions before the first prompt.
- **Pricing:** every license now includes lifetime updates. Launch prices are Solo $199 and Agency $449.
- **Improved:** buying gives your GitHub account access to the private repository right away.
- Security: API routes check that the user is still a member of the active organization.

## 23 November 2026: first release, web, iOS and Android on one API

- Monorepo with a Hono API, a Next.js web app and an Expo app sharing auth, types and the API client.
- Better Auth with organizations, roles and invitations on web and mobile; email through SMTP or Mailpit locally.
- App shell with an organization switcher; projects with planned, active and done statuses.
- Platform admin panel: users, bans, sign in as a user, organizations.
- Docs: quick start, structure, configuration, auth, email, admin, deploy and a feature recipe; `pnpm db:seed` for demo data.
