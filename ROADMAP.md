# Roadmap

Also on [b2bkit.dev/roadmap](https://b2bkit.dev/roadmap). A module joins the roadmap when at least three customers ask for it, or when it was already built in a client project. Agents and MCP come after the beta, in every license.

## In the beta

- [x] Monorepo: Turborepo + pnpm, Next.js web, Hono API, Expo mobile
- [x] Sign-in, organizations, roles and invitations on web and mobile
- [x] Typed API client shared by web and mobile
- [x] Admin panel (users, bans, sign in as a user) and email templates
- [x] Docs with a 5-minute quick start, and a [live demo](https://demo.b2bkit.dev)
- [x] `b2bkit create`, `add`, `remove` and `upgrade`: presets, modules, Postgres host, one migration
- [x] Agent files for Claude Code, Cursor, Codex and Copilot, generated from one source and checked in CI
- [x] AI chat with Claude on web and mobile, billing with seats and AI credits (Stripe)
- [x] Knowledge base: RAG with citations, pgvector or Pinecone (beta)
- [x] Access right after purchase: GitHub invitation and license key

## Next

- [ ] Agents and MCP: tools with approvals, an MCP server, connectors
- [ ] Push notifications and in-app purchases
- [ ] `pnpm create b2bkit` on npm, no clone needed (at 1.0)

## Planned

- Languages (i18n on web and mobile) and file storage (S3 uploads)
- Publishing guide for the App Store and Google Play

## On request

- Desktop app: a Tauri wrapper around the web app
