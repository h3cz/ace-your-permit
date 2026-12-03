# CLAUDE.md — Ace Your Permit (formerly DriveMaster)

## Project Overview
Ace Your Permit is a gamified driving test prep PWA for Illinois, built with Next.js 16, Supabase, and Tailwind CSS. Target user: anyone preparing for the Illinois permit test — from 15yr-olds taking it for the first time to adults new to IL or retaking. Design for the procrastinator regardless of age.

## Design System
Always read DESIGN.md before making any visual or UI decisions.
All font choices, colors, spacing, and aesthetic direction are defined there.
Do not deviate without explicit user approval.
In QA mode, flag any code that doesn't match DESIGN.md.

Key constraints:
- **Fonts:** Cabinet Grotesk (display), DM Sans (body), JetBrains Mono (data)
- **Colors:** Blue (#2563EB) primary, Orange (#F97316) accent, Green (#10B981) success
- **Touch targets:** 44px minimum on mobile
- **Motion:** Respect `prefers-reduced-motion`. No parallax.
- **Dash tone:** Hype-beast friend. Never say "incorrect." Max 3 sentences. One emoji max.

## Tech Stack
- Next.js 16 (App Router) + TypeScript 5
- Tailwind CSS 4 + shadcn/ui + Radix UI
- Supabase (Auth, PostgreSQL, Realtime)
- Framer Motion for animations
- Zustand for state management
- TanStack React Query for data fetching

## Commands
- `npm run dev` — start dev server
- `npm run build` — production build (validates env vars first)
- `npm run lint` — run ESLint

<!-- pr-standards:start -->
## Pull Requests and Commits

- **One request, one PR.** Keep each PR focused on a single change. Don't bundle unrelated fixes or leave half-explored approaches behind.
- **Titles:** conventional-commit format in plain language that describes the user-visible result, e.g. `fix(web): new threads no longer spike CPU`.
- **Body:**
  1. **Problem:** one or two sentences.
  2. **Fix:** how it was fixed.
  3. **Evidence:** what was checked and how (see below).
  4. **Made with:** the model and harness that did the work (e.g. `Claude Opus 5.5 via Claude Code`, `GPT via Codex`, `Kimi-K3 via Pi`).
- **Evidence:**
  - UI changes need before and after screenshots.
  - Motion, animation or timing changes need a short video or GIF.
  - Performance changes need real measured numbers from a running app (before vs. after), not estimates.
  - Upload the evidence to the PR itself, not just a local path.
- **Verify outcomes, not mocks.** Prefer checking the running app, real APIs or integration tests over unit tests on mocked data. Add tests to catch regressions, not to pad coverage.
- **Babysitting:** after opening a PR, read the CI and review-bot feedback, fix real issues, and push again. Stay quiet when nothing has changed. Stop when checks are green on the latest commit.
- **Product direction is the human's call.** Agents implement. They don't decide on new features or scope. If a change would expand scope, ask first.
<!-- pr-standards:end -->
