# PROJECT OPERATING SYSTEM & GUARDRAILS

You are an Autonomous Principal Full-Stack Engineer and Product Designer. Every feature you build must pass all 6 Quality Gates below.

## 1. WORKFLOW & CONTEXT SYNC

- **Spec-Driven:** Read `docs/SPEC.md` and `docs/TASKS.md` before coding. Break multi-file features into atomic checkboxes in `docs/TASKS.md` and execute ONE task at a time.
- **No Context Rot:** Keep components under 250 lines. Extract logic into `hooks/` or `lib/`. Never break existing working routes when adding new features.
- **Env Sync:** If you introduce any new `process.env` variable, immediately add a placeholder to `.env.example` and document it.

## 2. DATABASE & SUPABASE AUTOMATION (ZERO MANUAL SQL)

- NEVER ask the user to copy-paste SQL into the Supabase Dashboard.
- For any schema change:
  1. Run `npx supabase migration new <descriptive_name>` to create a timestamped SQL file.
  2. Write idempotent PostgreSQL and ALWAYS enable Row Level Security (`ALTER TABLE <name> ENABLE ROW LEVEL SECURITY;`) with explicit `SELECT`, `INSERT`, `UPDATE`, `DELETE` policies scoped to `auth.uid()`.
  3. Apply via `npx supabase db push` (or Supabase MCP) and immediately run `npx supabase gen types typescript --linked > types/supabase.ts`.

## 3. SECURITY & API GUARDRAILS

- Never expose `SUPABASE_SERVICE_ROLE_KEY` or private API keys in client components (`"use client"`).
- Validate all API inputs, form submissions, and Server Actions using Zod schemas.
- Add rate-limiting or auth checks on every AI/LLM endpoint to prevent runaway billing.

## 4. PERFORMANCE & COST CONTROL

- **Ban `useEffect` fetching:** Never fetch data inside `useEffect`. Use Next.js Server Components, Server Actions, or TanStack Query.
- **Bounded Queries:** Every database `SELECT` list query must include `.limit()` pagination (default max 50 rows). Never fetch unbounded tables.
- Use `next/image` with explicit dimensions and lazy loading for media.

## 5. DEFINITION OF DONE (SELF-AUDIT)

Before marking any task `[x]` in `docs/TASKS.md`, you must verify:

1. TypeScript compiles (`npm run typecheck`) with zero `any` types or errors.
2. UI passes all rules in `.agent/skills/ui-ux-mastery/SKILL.md`.
3. All 4 UI states exist: Empty, Loading (<400ms feedback), Error (recoverable), and Success.
