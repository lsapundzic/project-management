# Kiln: Technical Specification

*Kiln is Luka's personal project management and productivity tool.*

> Living overview of everything agreed so far. Status markers: ✅ decided · 🟡 proposed, awaiting confirmation · ❓ open.
> Last updated: 2026-12-20 (named Kiln)

---

## 1. Purpose and scope

| | |
|---|---|
| ✅ **Use** | Personal only. Never public, never sold. |
| ✅ **Users** | Luka (owner) plus up to 2 guests with limited access. |
| ✅ **Breadth** | Should cover as many types of work as possible (research, coaching, personal development, language learning, and more). |
| ✅ **Relation to existing tools** | Runs next to Todoist and Notion for now. They may be phased out only if this tool proves itself. |

## 2. Tech stack

| Layer | Choice | Status | Notes |
|---|---|---|---|
| Framework | Next.js (App Router, TypeScript) | 🟡 | UI and API in one codebase |
| Hosting | Vercel ("Luka's projects" team) | ✅ | Deploys from git, free tier |
| Database | Supabase Postgres | 🟡 | Free tier; projects pause after 7 days of inactivity |
| Auth | Supabase Auth (magic link and/or GitHub) | 🟡 | |
| Access control | Postgres row-level security (RLS) | 🟡 | The database itself enforces guest limits |
| File storage | Supabase Storage | 🟡 | Attachments, if needed |
| Styling | Tailwind CSS + shadcn/ui | 🟡 | Makes theming and dark mode easy |
| Alternative | Neon + Auth.js | ❓ | Only if Supabase is rejected |
| Repo | `lsapundzic/project-management` (GitHub) | ✅ | Push access still pending (Claude GitHub App install) |

## 3. Platforms and UI

- ✅ **Desktop and mobile.** Desktop-only is an acceptable fallback if mobile adds too much complexity.
- 🟡 **Approach:** a responsive web app plus a PWA (installable on the phone). One codebase, no native app.
- ✅ **Dark mode:** required.
  - Light, dark, and "follow system" options.
  - Defaults to the system setting; the choice is saved per user.
  - Implemented with CSS variables / Tailwind `dark:` classes, so every component supports both themes from day one.

## 4. Data model (proposed)

🟡 **A general item model instead of a fixed task table.**

- **Item:** id, `type`, title, body (markdown), status, dates, project, flexible `fields` (JSONB), visibility.
- **Item types** (initial candidates, ❓ to be confirmed): task, habit / recurring practice, log entry, note, milestone.
- **Links:** item ↔ item relations across projects (for example, a coaching insight that feeds research).
- **Project:** groups items and is the unit you share with guests.
- New types of work don't require schema changes.

❓ *Waiting on Luka's detailed list of work types.*

## 5. Roles and permissions

| Capability | Owner (Luka) | Guest (max 2) |
|---|---|---|
| Create / edit / delete items and projects | ✅ | ❌ |
| View progress | ✅ all | ✅ shared projects only 🟡 |
| Comment | ✅ | ✅ |
| Suggest tasks | n/a | ✅ goes to the approval inbox |
| Approve / reject suggestions | ✅ | ❌ |

- ✅ Guest suggestions are added only after Luka approves them.
- 🟡 Suggestion inbox: approve (optionally edit first) or reject.
- ❓ Do guests see everything, or only projects Luka chooses to share? (Proposed: per-project sharing.)

## 6. Integrations

| Integration | Phase 1 (proposed) | Later | Status |
|---|---|---|---|
| Todoist | Read-only mirror (Todoist REST API) | Two-way sync if the tool replaces Todoist | ✅ priority / 🟡 approach |
| Notion | Link items to Notion pages | Deeper sync | ✅ priority / 🟡 approach |
| Claude | App exposes its own MCP server, so Claude can read and update items, plan, and triage suggestions from any chat | AI-assisted weekly reviews | ✅ priority / 🟡 approach |

## 7. Non-functional

- 🟡 Budget: free tiers only (Vercel Hobby, Supabase Free).
- 🟡 Secrets in Vercel environment variables, never in the repo.
- ❓ Backups / data export (for example, periodic JSON/CSV export).

## 8. Open questions

1. ❓ Detailed list of work types and how each should be tracked (Luka to provide).
2. ❓ Guest visibility: per-project sharing or everything?
3. ❓ Notifications for guests' comments and suggestions (email? none?).
4. ❓ Confirm the stack (Next.js + Supabase).

## 9. Decision log

| Date | Decision |
|---|---|
| 2026-12-20 | Personal use only; owner plus up to 2 guests. |
| 2026-12-20 | Runs next to Todoist and Notion; possible replacement later. |
| 2026-12-20 | Guests can view, comment and suggest; suggestions need approval. |
| 2026-12-20 | Desktop and mobile preferred (desktop-only as fallback). |
| 2026-12-20 | Integrations priority: Todoist, Claude, Notion. |
| 2026-12-20 | Dark mode is a requirement. |
| 2026-12-20 | Tool name: **Kiln** (the repo name stays `project-management`). |
| 2026-12-20 | Repo: `lsapundzic/project-management`; hosting on Vercel. |
