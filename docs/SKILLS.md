---
name: dll-lmstc-portal-builder
description: Build and edit pages, screens, components, and the landing page for the DLL LMSTC Portal (Vue 3.5 + Vite + TypeScript SPA with a Laravel 13 API, pnpm monorepo). Use this skill whenever the user mentions the landing page, home page, public pages, login or register screens, applicant, trainer, or admin dashboards, modals, forms, tables, status badges, UX or UI for this portal, or any P-ID, M-ID, FR-ID, or UF-ID from the PRD, even if they do not say "DLL LMSTC".
---

# DLL LMSTC Portal Builder

The source of truth is `PRD-DLL-LMSTC-001` (v1.1.1). When this file and the PRD disagree, the PRD wins. Do not invent behavior the PRD does not define; if something is missing, state the assumption in one line and continue.

## 1. Before building anything

1. Identify the page (P-ID), flow (UF-ID), modal (M-ID), and requirements (FR-ID) the task maps to.
2. Read the matching PRD sections: page spec in Section 9, modals in 10, messages in 11 and the copy deck in 24.7, rules in 13, routes in 25.5.
3. Ask at most 3 questions, and only if the answer changes the build. Otherwise state assumptions and build.
4. Build one vertical slice at a time: route, screen, form or table, API call, states (loading, empty, error), tests.

## 2. Stack and tooling (fixed, no substitutions)

| Layer | Use |
|---|---|
| SPA | Vue 3.5 (Composition API, `<script setup lang="ts">`), Vite, TypeScript `strict` |
| Routing | Vue Router 4 with guards: RequireAuth, RequireRole, RequirePermission, RequireScope, RequireStepUp |
| Server state | TanStack Query (`@tanstack/vue-query`); no global store for server data |
| Validation | Zod schemas that mirror the VR rules; the server stays authoritative |
| Styling | CSS Modules plus design tokens in `packages/ui/tokens.css`; no runtime CSS-in-JS |
| API | Laravel 13 REST under `/api/v1/`, Sanctum cookie auth, spatie roles and permissions |
| Data | Neon PostgreSQL, Redis (sessions, cache, queues), private S3-compatible storage |
| Packages | **pnpm only** (`pnpm@10.18.0`, Node 24, PHP 8.4, Composer 2.8). Never write `npm`, `npx`, or `yarn` |

Do not use: Supabase features, `localStorage` or `sessionStorage` for tokens or personal data, Inertia, Blade pages, or inline scripts.

Commands: `pnpm install`, `pnpm dev`, `pnpm build`, `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm test:e2e`, `pnpm add <pkg> --filter @dll/web`.

## 3. Repository layout

```
apps/web/src/
  app/        router, plugins, error handling
  features/   auth, applications, dms, training, documents, tickets, admin ...
  routes/     route modules mapped to P-IDs
  lib/        api-client.ts, query keys, formatters
apps/web/e2e/ Playwright specs
packages/ui/  shared components and tokens
packages/api-types/  generated API types (never hand-edit)
```

Rules:
- One feature folder per module; each has `components/`, `queries.ts`, `schemas.ts`, and a route file.
- Shared components (AppShell, DataTable, StatusBadge, ConfirmDialog, PasswordConfirmDialog, PermissionGate, FileUpload, EmptyState, ErrorState, Skeleton, ToastRegion, DateDisplay) live in `packages/ui`. Reuse them; do not recreate.
- Text content lives in a constants or copy file, not scattered in templates.

## 4. Roles, routes, and access

- Roles: `applicant`, `trainer`, `admin_staff`, `coordinator`. Learner and passer are derived states, not roles.
- Admin Staff modules are gated by five permissions: `approve_applicants`, `manage_programs`, `manage_documents`, `manage_trainors`, `manage_enrollments`.
- Use `PermissionGate` to hide or disable controls, but never treat the UI as security. The API enforces access.
- Route prefixes: public `/`, `/programs`, `/login/*`; applicant `/app/*`; trainer `/trainer/*`; admin `/admin/*`.
- Wrong role: redirect to that role's landing page, not a generic 403. Missing permission: show the 403 page and do not render the module shell.
- Records outside the user's scope return 404 (the page shows "We could not find that page or record.").

## 5. Landing page (P-01 Home) and public pages

Purpose: establish credibility, explain the center, show programs, send visitors to Register or Login.

Structure, in order:
1. Header: logo, Home, About, Programs, Contact, Login, Register. If authenticated, replace Login and Register with "Dashboard" and "Sign Out".
2. Hero: headline stating the outcome (free skills training in Lucena City), one-line subheadline, primary "Browse Programs", secondary "Register", one image.
3. Program highlight cards: image, name, schedule, short detail, "View Details". Grid is 1 column on mobile, 2 on tablet, 3 on desktop.
4. About strip: short mission summary linking to About.
5. Impact statistics: only real numbers supplied by the center. If none are provided, omit the section. Never invent figures, testimonials, or logos.
6. Contact strip: official address, phone, email, hours.
7. Footer: links, contact, privacy notice link.

States:
- No programs: "No programs are available at this time. Please check back soon."
- Programs fail to load: "We could not load programs. Please refresh the page."
- Loading: skeleton cards.

Rules:
- Replace placeholder contacts such as `hello@slothui.com` with official center contacts, or leave a clearly marked TODO.
- Apply on a program page is disabled when enrollment is closed or blocked (N-41, N-10). Guests who click Apply go to Applicant Login with `next` preserved.
- Fire analytics events from the PRD: `page_view`, `cta_browse_programs`, `cta_register`, `cta_login`, `program_view`.
- Other public pages: About (P-02), Programs with search and schedule filter (P-03), Program Information (P-04), Contact (P-05, mailto and tel links, no form in MVP).

## 6. Design system

- Language: English (Philippines), plain words, Grade 8-10 reading level.
- Color meaning: blue = primary action, green = success or approved, amber = pending or warning, red = destructive or declined, gray = inactive. Dark mode is out of scope.
- Status badges use the tokens in PRD 24.8 and always include a label plus an icon, never color alone.
- Type: system sans-serif, body at least 16 px, line length at most 80 characters on desktop.
- Layout: mobile first from 360 px; breakpoints mobile <640, tablet 640-1023, desktop >=1024; content max width 1280 px; sidebar becomes a drawer on small screens; tables become cards on mobile.
- Dates display as `DD Mon YYYY`, times as 12-hour with AM/PM, in Asia/Manila. Store and send UTC. Use `DateDisplay`.
- Touch targets at least 44 x 44 px.

## 7. Forms, validation, and states

- Required fields are marked and use Zod schemas that mirror the PRD VR rules. Server errors (`422`) map to fields; focus the first invalid field and show a summary at the top.
- Never clear valid input after a failure. Disable the submit button with a spinner while posting.
- Every list and dashboard has loading (skeleton after 200 ms), empty (with a next action), and error (with request ID and retry) states.
- Use the exact strings from the PRD copy deck (24.7). Keep the PRD spellings, including "trainor" where the PRD uses it.
- Learner profile (P-15) is a five-step form: personal, address and contact, circumstances, classification and disability, privacy and signature. Age must be at least 18 (M-05).

## 8. Modals and confirmation levels

- L0 no confirmation; L1 confirmation modal; L2 confirmation plus a reason of at least 20 characters; L3 confirmation plus password step-up (M-21) for end batch, reopen Batch 1, remove trainer, remove admin, change permissions.
- Use `ConfirmDialog` with `role="dialog"`, `aria-modal`, focus trap, focus returned on close. Escape closes only reversible modals. Destructive modals never close on backdrop click, repeat the object name, and use a red primary button.
- Use the exact modal copy for M-01 to M-21 from PRD 24.7.8.

## 9. API client rules

- All requests go through `apps/web/src/lib/api-client.ts`. Never call `fetch` from components.
- Send `credentials: "include"`, `Accept: application/json`, `X-Requested-With`, `X-XSRF-TOKEN` (and `X-CSRFToken` during transition), `X-Request-ID`, and an `Idempotency-Key` on create or state-changing POSTs.
- Call `/sanctum/csrf-cookie` before the first write; on 419 refresh and retry once.
- On 401 clear the query cache and go to the correct login with `next`. On 403 `REAUTH_REQUIRED` open M-21 and replay the action once. On 429 honor `Retry-After`.
- Time out at 15 seconds. Cancel requests with `AbortController` on route change. Cache private data in memory only (5 minute `gcTime`) and clear it on logout.

## 10. Accessibility, performance, and motion

- WCAG 2.1 AA: keyboard operable, visible focus, labels tied to inputs, contrast 4.5:1, errors announced, usable at 200% zoom and 320 px.
- Performance: route-level code splitting; keep each route's JS at or below 200 KB gzipped; images as WebP with `srcset` and lazy loading below the fold; hero image at most 200 KB.
- Motion: subtle only (fades, short transitions), and always respect `prefers-reduced-motion`. Check PRD Sections 27 and 28 for the exact budgets and timing tokens before adding motion; if they are unavailable, use 150-250 ms transitions.

## 11. Security and privacy rules for UI work

- Never show or log passwords, OTPs, tokens, or full ID numbers. Never put personal data in analytics events.
- Do not expose another user's data; sensitive documents open through short-lived presigned URLs after a server permission check.
- Escape all user content; never use `v-html` with user input.

## 12. Definition of done

- Route, guard, and permission match the PRD route table.
- Loading, empty, and error states exist and use PRD copy.
- Works at 360 px and 1280 px; keyboard-only path verified.
- Vitest tests for schemas and components; a Playwright test for the main flow.
- `pnpm lint`, `pnpm typecheck`, `pnpm test`, and `pnpm build` pass.
- Final reply: what was built, which P-ID, FR-ID, and M-ID it covers, assumptions made, and any placeholder content still to replace.