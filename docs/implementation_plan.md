# DLL LMSTC Portal — Implementation Plan

> **Document ID:** IMP-DLL-LMSTC-001  
> **Product:** DLL LMSTC Portal (Learning Management System and Training Center)  
> **Version:** 1.3  
> **Status:** Draft for technical review  
> **Date:** 29 November 2026; connection contract added 30 November 2026  
> **Owner:** Technical Owner, DLL LMSTC  
> **Prepared by:** Technical Lead with Product Management  
> **Classification:** Internal — contains security and personal-data handling detail  
> **Source requirement:** PRD-DLL-LMSTC-001 v1.1.1  
> **Format:** Lean per-phase checklists with reference appendices

---

## How This Plan Is Used

1. The main body is the phase checklist: §4 to §12, one section per phase.
2. Every work package is one checkbox line carrying its ID, epic, estimate, and PRD trace.
3. Nested checkboxes are the steps inside a work package. A work package is done only when every nested box is ticked and its "Done when" line is true.
4. Gate checkboxes close a phase. An unticked gate box blocks the next phase unless a waiver is recorded under §13.17.
5. Reference material — epic register, RACI, sprint calendar, traceability, risks, gate register, questions, command reference — lives in §13 and is not part of the phase sequence.
6. Behaviour questions are answered by the PRD. Sequencing, staffing, and evidence are answered here.

---

## Table of Contents

1. [Document Control](#1-document-control)
2. [Delivery Summary](#2-delivery-summary)
3. [Phase Map and Progress](#3-phase-map-and-progress)
4. [Phase 0 — Discovery and Baseline](#4-phase-0--discovery-and-baseline)
5. [Phase 1 — Foundation and Walking Skeleton](#5-phase-1--foundation-and-walking-skeleton)
6. [Phase 2 — Applicant and DMS](#6-phase-2--applicant-and-dms)
7. [Phase 3 — Enrollment and Training](#7-phase-3--enrollment-and-training)
8. [Phase 4 — Jobs, Reports, Analytics](#8-phase-4--jobs-reports-analytics)
9. [Phase 5 — UAT and Pilot](#9-phase-5--uat-and-pilot)
10. [Phase 6 — Release Candidate](#10-phase-6--release-candidate)
11. [Phase 7 — General Availability](#11-phase-7--general-availability)
12. [Phase 8 — Hypercare and Review](#12-phase-8--hypercare-and-review)
13. [Reference and Appendices](#13-reference-and-appendices)
14. [Approval and Sign-Off](#14-approval-and-sign-off)

---

## 1. Document Control

### 1.1 Document Information

| Attribute | Value |
|---|---|
| Document title | DLL LMSTC Portal — Implementation Plan |
| Document ID | IMP-DLL-LMSTC-001 |
| Product | DLL LMSTC Portal |
| Document type | Delivery and engineering execution plan, organised by phase |
| Target stack | Vue 3.5 + Vite + TypeScript SPA, Laravel 13 REST API, Neon PostgreSQL 17, Redis 7.4, private S3-compatible storage |
| Plan horizon | 7 December 2026 to 11 August 2027 (delivery plus hypercare) |
| Baseline scope | MVP as defined in PRD §20.4; 134 functional requirements in 16 groups |
| Structure | 9 phases, 17 epics, 110 work packages, 8 delivery gates; one checklist per phase |
| Document owner | Technical Owner |
| Approvers | Product Owner, Center Coordinator, DPO, QA Lead |
| Review cycle | Every phase gate; on any change to scope, stack pin, or release date |
| Change control | Any change to dates, scope, or gate criteria requires a revision row and product-owner approval |

### 1.2 Revision History

| Version | Date | Author | Change summary |
|---|---|---|---|
| 0.1 | 27 November 2026 | Technical Lead | Work-package skeleton and dependency map |
| 0.9 | 28 November 2026 | Technical Lead | Added phase plan, estimates, testing, migration, and gates |
| 1.0 | 29 November 2026 | Technical Lead | First complete plan; aligned to PRD v1.1 and the Vue stack; re-baselined dates proposed for OQ-24 |
| 1.1 | 29 November 2026 | Technical Lead | Reorganised phase-first and converted work packages, exit criteria, and checklists to checkbox form; no change to IDs, estimates, or dates |
| 1.2 | 29 November 2026 | Technical Lead | Rewritten as one lean checklist per phase; reference tables moved to §13; no change to IDs, estimates, or dates |
| 1.3 | 30 November 2026 | Technical Lead | Added the PRD §25.14 connection contract across Phase 1 work packages, GATE-02 to GATE-04 evidence, and §13.25; no change to IDs, estimates, or dates |

### 1.3 Related Documents

| Document | Location or status | Purpose |
|---|---|---|
| Product Requirements Document v1.1.1 | `docs/PRD-DLL-LMSTC-001-v1.1.md` | Authoritative requirements, rules, connection contract, and acceptance criteria |
| Connection contract | PRD §25.14; Plan §13.25 | End-to-end SPA → API → Neon wiring, environment matrix, and evidence |
| ADR-01 SPA + Sanctum | PRD §25.3; to be extracted to `docs/adr/ADR-01-spa-sanctum.md` | Delivery boundary and authentication decision |
| ADR-02 API error envelope | To be created, `docs/adr/ADR-02-error-envelope.md` | One error shape across API-001 to API-059 |
| ADR-03 Idempotency | To be created, `docs/adr/ADR-03-idempotency.md` | Write-retry safety for application, attendance, export, and step-up |
| ADR-04 Append-only audit | To be created, `docs/adr/ADR-04-append-only-audit.md` | Database grants and trigger strategy |
| ADR-05 Feature flags | To be created, `docs/adr/ADR-05-feature-flags.md` | How BR-APP-007 and other policy defaults ship behind flags |
| Runbooks | To be created, `docs/runbooks/` | Deploy, rollback, restore, Redis recovery, mail outage |
| Test evidence register | To be created, `docs/qa/evidence-register.md` | Proof per gate and per PRD requirement |
| API contract | Generated `apps/api/storage/api/openapi.json` and `packages/api-types` | Single source for SPA types |

### 1.4 ID Conventions

| Prefix | Meaning | Example |
|---|---|---|
| `P0-##` | Phase 0 planning item (no engineering work) | `P0-03` Decide blocking questions |
| `EPIC-##` | Delivery epic mapped to one or more PRD modules | `EPIC-07` Application and learner profile |
| `WP-E##-##` | Work package inside an epic | `WP-E07-03` Voter ID upload |
| `AC-<area>-##` | Plan-level acceptance criterion | `AC-AUTH-04` |
| `GATE-##` | Delivery gate with named approver | `GATE-03` Core workflow quality |
| `ENV-##` | Environment or platform provisioning item | `ENV-02` Redis 7.4 |
| `IQ-##` | Implementation question needing a decision | `IQ-01` Missing PRD §27 and §28 |
| `PR-##` | Plan-level risk | `PR-03` Migration freeze collides with enrollment |
| `EV-##` | Evidence artifact | `EV-13` Lighthouse report |

PRD IDs are never renumbered. Work packages cite PRD IDs directly, for example `FR-APP-005`, `BR-APP-007`, `API-014`, `P-30`.

### 1.5 Estimation Conventions

| Term | Definition |
|---|---|
| Person-day (pd) | One productive engineer-day, 6 focused hours, excluding ceremonies |
| Estimate confidence | ±25% at epic level; ±10% once work packages are groomed into a sprint |
| Must / Should / Could | Inherited from PRD §1.6; only Must items block a gate |
| Contingency | 10% of base effort held at programme level, released by the Technical Lead |
| Capacity unit | Sprint = 10 working days; 2-week cadence; no sprint carries unplanned Must work |

### 1.6 Plan Assumptions

| ID | Assumption | If false |
|---|---|---|
| AP-01 | The repository is documentation-only at plan start; the monorepo is created in Phase 1. | Work packages must include legacy-code assessment and extraction. |
| AP-02 | PRD §27 and §28 are cited but absent from PRD v1.1.1; their referenced budgets are adopted as interim limits (§13.7, IQ-01). | Performance work must be re-planned once the sections exist. |
| AP-03 | OQ-24 default holds: the phase sequence is kept, +8 weeks is applied, and GA moves to 15 July 2027. | Dates in §3 and §13.5 are re-baselined by the product owner. |
| AP-04 | OQ-25 default holds: `app.<center-domain>` and `api.<center-domain>` under one registrable domain. | Cookie, CORS, and CSP configuration and the login E2E are redone for a single origin. |
| AP-05 | OQ-21, OQ-22, and OQ-23 defaults hold: Neon paid production plan, managed Redis 7.4, private S3-compatible bucket in `ap-southeast-1`. | Provisioning work packages change provider but not sequencing. |
| AP-06 | OQ-05 and CF-02 resolve to the PRD §25.7 role model: no superuser bypass; every admin capability is a spatie permission. | RBAC and route-guard work is reworked; EPIC-03 grows. |
| AP-07 | Two Coordinators are appointed before Phase 5 (A-10, RK-08). | Pilot and break-glass drills use a second test account. |
| AP-08 | The center supplies Gmail app password, Google OAuth test client, and certificate template by Phase 2 (D-03, D-04, D-07, A-17). | Integration work uses stubs and related gate criteria are waived with expiry. |
| AP-09 | Penetration test is booked no later than five weeks before GATE-08. | Security gate slips; plan adds a pre-pen-test internal OWASP ASVS review. |
| AP-10 | Engineering capacity is 4.0 productive FTE (§13.4); holidays and ceremonies reduce nominal days by 20%. | Dates stretch linearly with the capacity gap. |

---

## 2. Delivery Summary

### 2.1 Objectives

- [ ] Convert the 134 functional requirements, 16 module groups, 39 pages, 21 modals, 125 edge cases, and 59 API endpoints into sequenced, verifiable work.
- [ ] Deliver a working authenticated vertical slice in Phase 1, then every phase as usable slices rather than layers.
- [ ] Prove the SPA → Laravel API → Neon connection contract (PRD §25.14) at the gate where each hop becomes available, not just the presence of separate layers.
- [ ] Make each gate auditable: every work package has an owner, an exit criterion, a PRD trace, and recorded evidence.
- [ ] Hold the fixed stack: no framework substitution (C-01) and no scope outside PRD §20.4.

### 2.2 Scope

| Included | Excluded |
|---|---|
| Monorepo, toolchain, environments, CI/CD | Employer self-service portal (post-MVP, OQ-14) |
| Schema build and legacy data migration | Native mobile apps (C-07) |
| API modules FR-IAM to FR-NTF | Online payments (C-08) |
| SPA routes P-01 to P-39 and modals M-01 to M-21 | SMS (OQ-12) |
| RBAC, session, step-up, audit | AI resume parsing and employer shortlisting |
| Documents, notifications, exports, reports | Multi-site partitioning (C-09) |
| Performance, accessibility, and security hardening | Public developer API |

### 2.3 Delivery Principles

| ID | Principle | Consequence |
|---|---|---|
| DP-01 | Walking skeleton first | Phase 1 ships login, bootstrap, one list page, and one write path through the SPA → API → Neon chain end to end |
| DP-02 | Vertical slices, not layers | Each phase delivers SPA route plus policy plus API plus tests plus copy |
| DP-03 | Contract first | OpenAPI precedes SPA consumption; `pnpm api:types` must be diff-free |
| DP-04 | Server is authoritative | Every Zod rule has a Form Request counterpart in the same work package |
| DP-05 | One-way doors early | Schema, auth, audit, storage keys, and error envelope are fixed in Phase 1 |
| DP-06 | Policy defaults ship behind flags | BR-APP-007, OQ-01, and OQ-02 defaults are flags with tests for both branches |
| DP-07 | Trunk-based with short branches | Feature flags replace long-lived branches; PRs ≤400 changed lines |
| DP-08 | Evidence at the gate | A gate closes only with linked evidence IDs |
| DP-09 | Migration is a feature | Legacy data and password migration are estimated, tested, and gated |
| DP-10 | Accessibility is built in | Every component and page lands with its axe and keyboard test |

### 2.4 Effort and Capacity

| Item | Value |
|---|---|
| Base effort across EPIC-01 to EPIC-17 | 482 person-days |
| Contingency at 10% | 48 person-days |
| Plan total | 530 person-days |
| Productive capacity, 4.0 FTE over 31 delivery weeks less public holidays | ≈ 572 person-days |
| Reserve for unplanned Must work and gate remediation | ≈ 42 person-days |
| Estimable scope coverage | 134 of 134 functional requirements, P-01 to P-39, API-001 to API-059 |

---

## 3. Phase Map and Progress

### 3.1 Phase Summary

| Phase | Dates | Weeks | Epics | Work packages | Gate | Progress |
|---|---|---|---|---|---|---|
| Phase 0 — Discovery and baseline | 24 Nov – 4 Dec 2026 | 2 | — | 6 planning items | GATE-01 | 0 / 6 |
| Phase 1 — Foundation and walking skeleton | 7 Dec 2026 – 12 Feb 2027 | 10 | EPIC-01 to EPIC-06, EPIC-12 (part), EPIC-15 (part) | 43 | GATE-02 | 0 / 43 |
| Phase 2 — Applicant and DMS | 15 Feb – 9 Apr 2027 | 8 | EPIC-06 (rest), EPIC-07, EPIC-08, EPIC-11 (part), EPIC-12 (rest) | 23 | GATE-03 | 0 / 23 |
| Phase 3 — Enrollment and training | 12 Apr – 7 May 2027 | 4 | EPIC-09, EPIC-10, EPIC-11 (rest) | 16 | GATE-03 | 0 / 16 |
| Phase 4 — Jobs, reports, analytics | 10 May – 28 May 2027 | 3 | EPIC-13, EPIC-14, EPIC-17 (part) | 12 | GATE-04 | 0 / 12 |
| Phase 5 — UAT and pilot | 31 May – 25 Jun 2027 | 4 | EPIC-15 (part), EPIC-16 (part), EPIC-17 (part) | 10 | GATE-05, GATE-06 | 0 / 10 |
| Phase 6 — Release candidate | 28 Jun – 9 Jul 2027 | 2 | EPIC-15 (rest), EPIC-16 (part), EPIC-17 (part) | 4 | GATE-07 | 0 / 4 |
| Phase 7 — General availability | 15 Jul 2027 | 1 | EPIC-16 (close), EPIC-17 (close) | 2 | GATE-08 | 0 / 2 |
| Phase 8 — Hypercare and review | 15 Jul – 11 Aug 2027 | 4 | EPIC-17 (hypercare) | 0 new | Post-launch review | 0 / 4 |
| **Total** | | **35** | **17** | **110** | **8 gates** | **0 / 110** |

### 3.2 Phase Dependency Chain

```mermaid
flowchart LR
    P0["Phase 0<br/>Baseline"] --> P1["Phase 1<br/>Foundation"]
    P1 --> P2["Phase 2<br/>Applicant + DMS"]
    P2 --> P3["Phase 3<br/>Enrollment + training"]
    P3 --> P4["Phase 4<br/>Jobs + reports"]
    P4 --> P5["Phase 5<br/>UAT + pilot"]
    P5 --> P6["Phase 6<br/>Release candidate"]
    P6 --> P7["Phase 7<br/>GA"]
    P7 --> P8["Phase 8<br/>Hypercare"]
```

### 3.3 Milestone Ladder

- [ ] **M0 · Plan approved** — 4 Dec 2026 — GATE-01 signed
- [ ] **M1 · Walking skeleton** — 12 Feb 2027 — authenticated write path on staging
- [ ] **M2 · Applicant journey complete** — 9 Apr 2027 — apply through approve on staging
- [ ] **M3 · Training operations complete** — 7 May 2027 — session through completion on staging
- [ ] **M4 · Feature complete** — 28 May 2027 — all 134 FRs implemented
- [ ] **M5 · UAT and pilot exit** — 25 Jun 2027 — GATE-06 signed
- [ ] **M6 · Release candidate** — 9 Jul 2027 — GATE-07 signed
- [ ] **M7 · General availability** — 15 Jul 2027 — GATE-08 signed
- [ ] **M8 · Hypercare exit** — 11 Aug 2027 — 14 days without S1/S2

### 3.4 Timeline

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    title DLL LMSTC Portal delivery by phase
    section Definition
    Phase 0 baseline and approvals      :done, p0, 2026-11-24, 11d
    section Build
    Phase 1 foundation and skeleton     :active, p1, 2026-12-07, 68d
    Phase 2 applicant and DMS           :p2, 2027-02-15, 54d
    Phase 3 enrollment and training     :p3, 2027-04-12, 26d
    Phase 4 jobs reports analytics      :p4, 2027-05-10, 19d
    section Validate
    Phase 5 UAT and pilot               :p5, 2027-05-31, 26d
    Phase 6 release candidate           :p6, 2027-06-28, 12d
    section Launch
    Release candidate                   :milestone, m1, 2027-07-09, 0d
    General availability                :milestone, m2, 2027-07-15, 0d
    Phase 8 hypercare                   :p8, 2027-07-15, 28d
```

---

## 4. Phase 0 — Discovery and Baseline

| Attribute | Value |
|---|---|
| Dates | 24 November – 4 December 2026 |
| Objective | Confirm scope, roles, rules, and known defects; approve the plan and name owners |
| Gate | GATE-01 Scope and plan — 4 Dec 2026 |
| Owner | Product Owner with Technical Lead |
| Progress | 0 / 6 planning items |

### 4.1 Checklist

- [ ] **P0-01 · Approve the PRD baseline** · PRD §1.3, §24.16
  - [ ] Approvers signed: Product Owner, Coordinator, Technical Lead, DPO
  - [ ] Blocking open questions decided or waived with an expiry date
  - [ ] **Done when:** the approval record has four signatures and zero undated waivers
- [ ] **P0-02 · Approve this plan and the re-baselined dates** · OQ-24, AP-03
  - [ ] Phase dates in §3.1 confirmed
  - [ ] Effort, capacity, and reserve in §2.4 confirmed
  - [ ] **Done when:** the Product Owner signs §14
- [ ] **P0-03 · Decide the blocking questions** · OQ-01, OQ-02, OQ-05, OQ-17, OQ-18, OQ-25, OQ-26
  - [ ] Application-window policy default accepted behind a flag
  - [ ] Walk-in source of truth confirmed
  - [ ] Admin role model confirmed as PRD §25.7
  - [ ] **Done when:** each question has a decision row in PRD §22 or an IQ entry here
- [ ] **P0-04 · Name delivery owners** · D-11, D-12, D-13, D-14
  - [ ] Neon, Redis, storage, and domain owners named
  - [ ] Gmail, Google OAuth, and certificate-template owners named
  - [ ] **Done when:** every dependency in §13.11 has a named owner and a needed-by date
- [ ] **P0-05 · Confirm ADR-01 and the stack pins** · PRD §25.2, §25.3, C-01
  - [ ] ADR-01 accepted and extracted to `docs/adr/`
  - [ ] Toolchain pins confirmed: Node 24, pnpm 10.18.0, PHP 8.4, Composer 2.8
  - [ ] **Done when:** no open objection to the SPA plus Sanctum boundary
- [ ] **P0-06 · Name the pilot and UAT cohort** · D-09, D-10
  - [ ] Pilot program, batch, staff, and trainers identified
  - [ ] Accessibility reviewer booked
  - [ ] **Done when:** the pilot calendar is agreed in writing

### 4.2 Phase Exit

- [ ] **GATE-01** — plan approved, Blocking OQs decided or waived, owners named, pilot named
- [ ] Product Owner and Coordinator have signed
- [ ] Phase 1 provisioning owners are available from 7 December 2026

**Risk focus.** RK-15 scope creep; RK-26 toolchain drift.

---

## 5. Phase 1 — Foundation and Walking Skeleton

| Attribute | Value |
|---|---|
| Dates | 7 December 2026 – 12 February 2027 (10 weeks) |
| Objective | Environments, schema, auth, RBAC, design system, public site, CI/CD, and the first end-to-end authenticated write through the SPA → API → Neon chain |
| Gate | GATE-02 Foundation and security baseline — 12 Feb 2027 |
| Owner | Technical Lead |
| Progress | 0 / 43 work packages |
| Demonstration | Coordinator logs in on the staging domain, loads bootstrap, lists applicants, and submits one write that appears in the audit log and is read back from Neon |

### 5.1 Checklist

- [ ] **WP-E01-01 · Repository bootstrap** · EPIC-01 · 3 pd · PRD §25.4.1, §25.4.2
  - [ ] `pnpm-workspace.yaml`, `apps/web`, `apps/api`, `packages/ui`, `packages/api-types`, `packages/config`
  - [ ] `.nvmrc` = 24; `packageManager: pnpm@10.18.0`; CODEOWNERS; PR template; `.editorconfig`
  - [ ] **Done when:** a clean clone passes `pnpm install --frozen-lockfile` and `composer install`, with no nested lockfile
- [ ] **WP-E01-02 · Quality toolchain** · EPIC-01 · 4 pd · PRD §25.2, §25.4.2
  - [ ] ESLint with `eslint-plugin-vue` and `eslint-plugin-vuejs-accessibility`; Prettier
  - [ ] `tsconfig` strict with `noUncheckedIndexedAccess`; Pint; PHPStan; `vue-tsc --noEmit`
  - [ ] **Done when:** `pnpm lint`, `pnpm format:check`, `pnpm typecheck`, `composer lint` pass on the skeleton
- [ ] **WP-E01-03 · API contract pipeline** · EPIC-01 · 3 pd · PRD §25.5.4, §25.12, §25.14.5
  - [ ] OpenAPI 3.1 baseline committed; Laravel export wired
  - [ ] `packages/api-types` generator and CI diff check
  - [ ] Contract declares the API origin, Sanctum cookie scheme, pagination, error envelope, and every FR-to-endpoint mapping
  - [ ] **Done when:** `pnpm api:types` produces an empty diff in CI and the SPA compiles against the generated types
- [ ] **WP-E01-04 · ADR set** · EPIC-01 · 3 pd · PRD §25.3
  - [ ] ADR-02 error envelope, ADR-03 idempotency, ADR-04 append-only audit, ADR-05 feature flags
  - [ ] ADR-01 extracted from PRD §25.3
  - [ ] **Done when:** five ADRs accepted, each with context, decision, consequences, owner
- [ ] **WP-E01-05 · Templates and registers** · EPIC-01 · 2 pd · Plan §13.17
  - [ ] DoR and DoD templates; task template with a PRD trace field
  - [ ] Evidence, risk, and decision registers created
  - [ ] **Done when:** the first three tasks use the template without edits
- [ ] **WP-E01-06 · Test harness baseline** · EPIC-01 · 3 pd · PRD §25.12
  - [ ] Pest bootstrap; Vitest with `@vue/test-utils` and Vue Testing Library
  - [ ] Playwright projects Chromium, Firefox, WebKit; axe fixture
  - [ ] **Done when:** `pnpm test`, `composer test`, and `pnpm test:e2e --list` run in CI
- [ ] **WP-E02-01 · Neon provisioning** · EPIC-02 · 4 pd · PRD §25.14.2, §26.2, §26.3, D-11, A-19
  - [ ] Production on the paid plan; Free projects for CI and staging
  - [ ] Branches per §26.8; pooled and direct DSNs in the secret store
  - [ ] API, worker, and scheduler use pooled `DB_URL`; migrations, dumps, and lock-sensitive maintenance use direct `DB_DIRECT_URL`
  - [ ] Connection from the API host proves `sslmode=require`, a 10 s connect timeout, and one 300 ms retry
  - [ ] Runtime config rejects a direct host in `DB_URL` and a pooled host in `DB_DIRECT_URL`
  - [ ] **Done when:** `psql` connects with `sslmode=require` and pooled and direct hosts differ
- [ ] **WP-E02-02 · Redis provisioning** · EPIC-02 · 3 pd · PRD §25.1, §25.14.7, §26.4, D-12, OQ-22
  - [ ] Redis 7.4 with TLS; DB 0 sessions `noeviction`, DB 1 cache `allkeys-lru`, DB 2 queues
  - [ ] Persistence enabled; dead-letter path defined
  - [ ] Redis outage drill proves protected requests fail closed and the cache does not mask the outage
  - [ ] **Done when:** session keys survive reconnect and a cache flush does not drop sessions
- [ ] **WP-E02-03 · Object storage** · EPIC-02 · 3 pd · PRD §25.11, D-13, OQ-23
  - [ ] Private bucket, SSE, versioning 35 days, orphan lifecycle rule
  - [ ] Least-privilege credentials; CORS for presigned upload
  - [ ] **Done when:** put, get, and presign round trip passes and public access is blocked
- [ ] **WP-E02-04 · Domain and TLS** · EPIC-02 · 2 pd · PRD §25.8.3, §25.14.6, A-22, OQ-25
  - [ ] `app.` and `api.` records, certificates, HSTS plan
  - [ ] `SESSION_DOMAIN` and stateful domains confirmed on both hosts
  - [ ] Credentialed CORS preflight from `app.` to `api.` passes with the exact origin and no wildcard
  - [ ] **Done when:** HTTPS is valid on both hosts and a cookie is accepted across them
- [ ] **WP-E02-05 · Configuration and secrets** · EPIC-02 · 2 pd · PRD §25.14.6, §26.10
  - [ ] `.env.example` covers every variable; secret store populated
  - [ ] `VITE_API_URL`, `SPA_URL`, `SANCTUM_STATEFUL_DOMAINS`, and `SESSION_DOMAIN` match per environment
  - [ ] Replace scaffold defaults: `DB_CONNECTION=pgsql`, `SESSION_DRIVER=redis`, `CACHE_STORE=redis`, `QUEUE_CONNECTION=redis`, `FILESYSTEM_DISK=s3`
  - [ ] No secret carries a `VITE_` prefix; the built SPA bundle contains no server credential
  - [ ] **Done when:** `php artisan config:cache` passes and the secret scan is clean
- [ ] **WP-E02-06 · Runtime host** · EPIC-02 · 1 pd · PRD §20.5, §25.14.7, D-02
  - [ ] PHP 8.4 runtime, queue worker, scheduler, health endpoint, log drain
  - [ ] `/healthz` stays dependency-free; `/readyz` checks Neon, Redis, and S3
  - [ ] **Done when:** health check is green, `/readyz` reports every component, and worker and scheduler start on boot
- [ ] **WP-E02-07 · Feature flag service** · EPIC-02 · 1 pd · DP-06, OQ-01
  - [ ] Flag registry plus database override; `BR-APP-007` flag; flag audit
  - [ ] **Done when:** a flag flip changes behaviour in staging without a deploy
- [ ] **WP-E04-01 · Schema conventions** · EPIC-04 · 4 pd · PRD §25.14.3, §26.3, §26.5
  - [ ] Naming, `bigint` identity plus `uuid` public ID, `timestamptz`, `numeric` rules
  - [ ] Check constraints, FK delete rules, `pg_trgm`; shared migration helpers
  - [ ] Connection defaults: `pgsql` driver, UTC timezone, `search_path=public`, `PDO::ATTR_EMULATE_PREPARES=false`, no session state on pooled connections
  - [ ] **Done when:** review checklist signed; no timestamp without time zone
- [ ] **WP-E04-02 · Migration batch 1 — identity and profile** · EPIC-04 · 4 pd · PRD §15.3
  - [ ] Users, profiles, trainer profiles, staff members, admin permissions
  - [ ] **Done when:** up and down pass on a Neon branch
- [ ] **WP-E04-03 · Migration batch 2 — catalog and applications** · EPIC-04 · 5 pd · PRD §15.3, §13.16
  - [ ] Programs, images, events, applications, walk-ins, DMS, approvals
  - [ ] **Done when:** unique pairs enforced and status checks reject free text
- [ ] **WP-E04-04 · Migration batch 3 — enrollment and training** · EPIC-04 · 5 pd · PRD §13.18, §26.6
  - [ ] Approved records, passers, batch cycles, semester settings, trainings, attendance, tasks, competencies
  - [ ] **Done when:** the partial unique index on one active cycle is enforced
- [ ] **WP-E04-05 · Migration batch 4 — documents and audit** · EPIC-04 · 4 pd · PRD §15.8, §25.6.3
  - [ ] Document categories, manual, policy, repository, audit log, idempotency keys
  - [ ] **Done when:** the audit trigger rejects UPDATE and DELETE
- [ ] **WP-E04-06 · Migration batch 5 — jobs, tickets, notifications** · EPIC-04 · 4 pd · PRD §11.2, §15.3
  - [ ] Job posts, saved matches, employer profile, tickets, responses, notifications
  - [ ] **Done when:** the notification dedupe unique index exists
- [ ] **WP-E04-07 · Index plan** · EPIC-04 · 4 pd · PRD §26.6, NEON-AC-07
  - [ ] Every index in §26.6 with its named query; concurrent creation in production
  - [ ] **Done when:** `EXPLAIN` shows index scans on the seven largest list queries
- [ ] **WP-E04-08 · Seeders and test accounts** · EPIC-04 · 4 pd · PRD §24.10
  - [ ] Factories for every entity; the §24.10 accounts; cycle and document fixtures
  - [ ] **Done when:** `php artisan db:seed --class=DemoSeeder` is idempotent and covers every state
- [ ] **WP-E04-09 · Guardrails** · EPIC-04 · 2 pd · PRD §25.1
  - [ ] `Model::preventLazyLoading()` outside production; query-count helper
  - [ ] N+1 budget per list endpoint
  - [ ] **Done when:** any lazy load throws in tests
- [ ] **WP-E03-01 · Identity schema and models** · EPIC-03 · 3 pd · PRD §25.1, §26.5
  - [ ] `users`, reset tokens, session support, spatie tables, `status` enum, `public_id`
  - [ ] Factories for all four roles
  - [ ] **Done when:** unique lowered email and username are enforced
- [ ] **WP-E03-02 · Sanctum SPA authentication** · EPIC-03 · 5 pd · PRD §14.1, §25.8, §25.14.4, RK-24, CF-04
  - [ ] Cookie login and logout; `/sanctum/csrf-cookie`; `X-XSRF-TOKEN` plus `X-CSRFToken` transition
  - [ ] 419 retry contract on write routes
  - [ ] Session persisted in Redis; `/api/v1/auth/me` and `/api/v1/bootstrap` return identity, role, permissions, and derived states
  - [ ] **Done when:** login, write, and 419 retry pass in Playwright on the staging domain
- [ ] **WP-E03-03 · Registration and password policy** · EPIC-03 · 5 pd · PRD §13.15, §14.3–§14.8
  - [ ] Registration with six-digit OTP; `Password::min(8)->uncompromised()`
  - [ ] `NotSimilarToIdentity`, `NotNumeric`, `NotReused`; throttles and lockout
  - [ ] **Done when:** one test per rule and VR-IAM-001 to VR-IAM-005 covered
- [ ] **WP-E03-04 · Google OAuth** · EPIC-03 · 3 pd · PRD §14.7, §25.8.2
  - [ ] Socialite driver with state and PKCE; verified email; applicant-only assignment
  - [ ] Duplicate-email link prompt and failure copy
  - [ ] **Done when:** fake-provider callback test passes and no staff role is auto-assigned
- [ ] **WP-E03-05 · RBAC and bootstrap** · EPIC-03 · 5 pd · PRD §25.7.1, §25.7.2
  - [ ] spatie roles, five toggles, Coordinator-only permissions
  - [ ] `/api/v1/bootstrap` with `states`, `permissions`, `permissions_version`
  - [ ] **Done when:** permission matrix passes and cache flush increments the version
- [ ] **WP-E03-06 · Scoping and policies** · EPIC-03 · 4 pd · PRD §25.6.2, §25.7.4
  - [ ] `scopeForUser()` on every aggregate; policy per aggregate root
  - [ ] Route model binding returns 404 outside scope
  - [ ] **Done when:** one negative test per object route passes
- [ ] **WP-E03-07 · Step-up L0–L3** · EPIC-03 · 4 pd · PRD §25.9, M-21
  - [ ] `POST /auth/confirm-password`; `auth.confirmed_at` in session
  - [ ] `REAUTH_REQUIRED`, `REAUTH_INVALID`, 10-minute server window, one replay
  - [ ] **Done when:** REAUTH-AC-01 to REAUTH-AC-05 pass with a frozen clock
- [ ] **WP-E03-08 · Session policy** · EPIC-03 · 3 pd · PRD §14.6, §25.8.1
  - [ ] Per-role idle and absolute timeouts, concurrent limits, fixation rotation, logout flush
  - [ ] Redis session index; N-36 eviction notice
  - [ ] **Done when:** timeout test passes per role and the fourth applicant session evicts the oldest
- [ ] **WP-E03-09 · Legacy password verification** · EPIC-03 · 2 pd · PRD §26.7 step 7, NEON-AC-06
  - [ ] `LegacyDjangoHasher` for `pbkdf2_sha256$` and `argon2$`; rehash to Argon2id
  - [ ] `password_legacy` column and cleanup
  - [ ] **Done when:** 20 fixture hashes verify and the legacy column clears after login
- [ ] **WP-E05-01 · Tokens and styling baseline** · EPIC-05 · 4 pd · PRD §25.2, §17.7
  - [ ] `packages/ui/tokens.css`: spacing, type, color, focus ring, durations
  - [ ] CSS Modules convention; no runtime CSS-in-JS
  - [ ] **Done when:** contrast checked on all text tokens
- [ ] **WP-E05-02 · Core components** · EPIC-05 · 6 pd · PRD §25.5.3
  - [ ] `AppShell`, `DataTable`, `Pagination`, `StatusBadge`, `ConfirmDialog`
  - [ ] `EmptyState`, `ErrorState`, `Skeleton`, `ToastRegion`, `DateDisplay`
  - [ ] **Done when:** one test and one axe check per component
- [ ] **WP-E05-03 · Form components** · EPIC-05 · 4 pd · PRD §9.1, §13.22, M-21
  - [ ] `FormField`, `SearchInput`, `FileUpload`, `PasswordConfirmDialog`, `PermissionGate`
  - [ ] Inline error contract; `aria-describedby` for disabled reasons
  - [ ] **Done when:** invalid state is announced and errors are tied to inputs
- [ ] **WP-E05-04 · Layouts** · EPIC-05 · 3 pd · PRD §7.4, §17.7
  - [ ] Public, Auth, Applicant, Trainer, Admin shells; navigation from role and state
  - [ ] Skip link; current-route announcement
  - [ ] **Done when:** keyboard-only traversal reaches main content in one tab
- [ ] **WP-E05-05 · Router and guards** · EPIC-05 · 4 pd · PRD §25.5.1, §25.5.2
  - [ ] Route table for P-01 to P-39
  - [ ] `RequireGuest`, `RequireAuth`, `RequireRole`, `RequirePermission`, `RequireScope`, `RequireStepUp`, `RequireVerified`
  - [ ] **Done when:** route table test asserts every P-ID maps to exactly one route
- [ ] **WP-E05-06 · API client** · EPIC-05 · 2 pd · PRD §25.5.4, §25.14.3
  - [ ] One `fetch` wrapper with the 15 rules; CSRF retry; 401/403/419/422/429 handling
  - [ ] Base URL comes from `VITE_API_URL`; requests send credentials and `X-Request-ID` and parse the §16.10 error envelope
  - [ ] Idempotency key, abort, 15-second timeout
  - [ ] **Done when:** each status path has a unit test and no component calls `fetch`
- [ ] **WP-E05-07 · Query layer** · EPIC-05 · 1 pd · PRD §25.5.4, §25.14.3
  - [ ] Query keys, `gcTime` 5 minutes, cache clear on logout
  - [ ] Abort on route change; error normalization
  - [ ] Mutations invalidate affected read keys; the SPA reads only through the API and never accesses the database directly
  - [ ] **Done when:** logout clears cache and query keys are covered by tests
- [ ] **WP-E06-01 · Public endpoints** · EPIC-06 · 4 pd · PRD §18.5, §25.14.2, FR-PUB-001 to 004
  - [ ] Program list, program detail, events, contact, staff directory
  - [ ] Redis cache with documented TTL and invalidation
  - [ ] Read path proven end to end: SPA → API → Redis → Neon on a cache miss, then cache set
  - [ ] **Done when:** cache hit test passes and a program update invalidates the key
- [ ] **WP-E06-02 · Home and About** · EPIC-06 · 3 pd · PRD §9.2
  - [ ] Hero, program highlights, staff, contact; responsive at 360 px
  - [ ] **Done when:** Lighthouse and screenshot review recorded
- [ ] **WP-E12-03 · Notification registry** · EPIC-12 · 3 pd · PRD §11.2, RK-04
  - [ ] One enum per canonical type; unknown type throws before dispatch
  - [ ] Model validation on save
  - [ ] **Done when:** every trigger maps to a registered type and an unknown type fails in tests
- [ ] **WP-E15-01 · CI pipeline** · EPIC-15 · 6 pd · PRD §25.13.1, §25.14.7
  - [ ] Stages 1–13; dependency caching; artifact tagging by commit SHA
  - [ ] Bundle budget check in the build stage
  - [ ] Stage 8 uses `DB_DIRECT_URL`; stage 9 runs the built SPA against a disposable API; the staging smoke checks `/readyz`
  - [ ] **Done when:** median pipeline ≤20 minutes and every stage blocks on failure
- [ ] **WP-E15-05 · Quality reporting** · EPIC-15 · 6 pd · PRD §25.12
  - [ ] Coverage, E2E, Lighthouse, axe results published per build
  - [ ] Gate evidence auto-linked from the evidence register
  - [ ] **Done when:** a failing quality gate is visible on the build without opening logs

**Sequencing note.** PRD §20.3 lists the notification registry (WP-E12-03) as a Phase 1 deliverable; dispatch and screens follow in Phase 2.

### 5.2 Epic Exits

- [ ] **EPIC-01** — CI stages 1–7 green on the skeleton; ADRs merged; CONN-AC-01 passes; EV-30 recorded.
- [ ] **EPIC-02** — NEON-AC-02 and NEON-AC-03 pass; CONN-AC-05, CONN-AC-06, and CONN-AC-07 pass; `/readyz` green over TLS; every §26.10 variable present; EV-31 recorded.
- [ ] **EPIC-04** — Up and down migrations pass on empty and legacy fixtures; seed idempotent; index review recorded as EV-33.
- [ ] **EPIC-03** — Every RBAC-AC and REAUTH-AC passes on staging; CONN-AC-02, CONN-AC-03, and CONN-AC-08 pass; login E2E green on three browsers; no route leaks outside scope; EV-32 recorded.
- [ ] **EPIC-05** — Every shared component tested and axe-clean; CONN-AC-12 passes; P-01 to P-39 mapped with guards; EV-34 recorded.

### 5.3 Connection Proof

The walking skeleton is not complete until the browser, API, and database are proven as one chain. These checks map to PRD §25.14.8 and are gate evidence, not new scope; §13.25 maps each hop to its delivering work package, smoke sequence, and failure drills.

- [ ] **CONN-AC-01 · Build-time wiring** — `VITE_API_URL` resolves to the API origin; no server secret appears in the bundle
- [ ] **CONN-AC-02 · Credentialed CORS** — exact `app.` to `api.` preflight passes; a wildcard or mismatched origin is rejected
- [ ] **CONN-AC-03 · Session and bootstrap** — the cookie is `HttpOnly`, `Secure`, and `SameSite=Lax`; `/bootstrap` returns role, permissions, and derived states
- [ ] **CONN-AC-05 · Pooled runtime** — the API uses the pooled `DB_URL` with TLS and a 10 s connect timeout
- [ ] **CONN-AC-06 · Direct migrations** — `migrate` and `pg_dump` use `DB_DIRECT_URL`, never the pooled host
- [ ] **CONN-AC-07 · Pool safety** — no session-level `SET`, temporary table, or advisory lock runs on a pooled connection
- [ ] **CONN-AC-08 · Redis fail-closed** — a protected request cannot authenticate when Redis is unavailable
- [ ] **CONN-AC-10 · Deployed smoke** — login, bootstrap, one read, one write, audit read-back, and logout pass against the staging pair
- [ ] **CONN-AC-12 · Error propagation** — the §16.10 envelope, field errors, and request ID render without a stack trace
- [ ] **Done when:** CONN-AC-01, CONN-AC-02, CONN-AC-03, CONN-AC-05, CONN-AC-06, CONN-AC-07, CONN-AC-08, CONN-AC-10, and CONN-AC-12 pass in staging, and EV-47 links the CI run, Playwright report, `/readyz` output, and audit read-back.

CONN-AC-04 (application create) is verified at GATE-03. CONN-AC-09 (presigned files) is verified at GATE-03 when download authorization lands. CONN-AC-11 (query plan) is verified at GATE-04.

### 5.4 Phase Exit

- [ ] **GATE-02** — RBAC and session suites green; login E2E on three browsers; staging matches production config; CONN-AC-01, CONN-AC-02, CONN-AC-03, CONN-AC-05, CONN-AC-06, CONN-AC-07, CONN-AC-08, CONN-AC-10, and CONN-AC-12 pass; no open S1/S2
- [ ] Security checklist passed and signed by the Technical Lead and DPO
- [ ] Migration batches 1–5 pass up and down on a Neon branch
- [ ] Accessibility baseline recorded for every Phase 1 route
- [ ] Evidence recorded: EV-01 CI report, EV-02 RBAC and REAUTH results, EV-03 login E2E, EV-04 accessibility baseline, EV-47 connection smoke
- [ ] Walking skeleton demonstrated on the staging domain with a write read back from Neon

**Risk focus.** RK-03 route separation; RK-24 cookie configuration; RK-26 toolchain drift; PR-01 schema churn; PR-07 key-person dependency; PR-02 staging versus production host behavior.

---

## 6. Phase 2 — Applicant and DMS

| Attribute | Value |
|---|---|
| Dates | 15 February – 9 April 2027 (8 weeks) |
| Objective | Complete applicant journey, DMS review, approval, walk-ins, notifications, and the file pipeline |
| Gate | GATE-03 Core workflow quality (first review) — 7 May 2027, with the applicant and DMS scope reviewed at phase exit |
| Owner | Product Owner with Backend A |
| Progress | 0 / 23 work packages |
| Demonstration | An applicant registers, completes a profile, uploads a voter ID, applies, gets corrected, and is approved |

### 6.1 Checklist

- [ ] **WP-E06-03 · Programs and detail** · EPIC-06 · 4 pd · PRD §25.11, VR-PRG
  - [ ] Catalog grid with search and filter; detail page with competencies, schedule, images
  - [ ] `srcset` variants within budget
  - [ ] **Done when:** search works at 2 characters and image budgets are met
- [ ] **WP-E06-04 · Contact and footer** · EPIC-06 · 3 pd · PRD §9.2
  - [ ] Contact details or form; footer links; privacy notice
  - [ ] **Done when:** copy matches PRD §24.7
- [ ] **WP-E07-01 · Applicant dashboard and home** · EPIC-07 · 5 pd · PRD §9.3, §25.7.3
  - [ ] State resolution for applicant, learner, and passer; next-step panel; resume application
  - [ ] **Done when:** the correct panel renders for each seeded state
- [ ] **WP-E07-02 · Learner profile form** · EPIC-07 · 8 pd · PRD §12.5, §13.3
  - [ ] VR-LPF-001 to VR-LPF-018; PSGC codes; PH phone; age ≥18; conditional employment
  - [ ] Save and resume; completeness indicator
  - [ ] **Done when:** Zod and the Form Request reject the same inputs
- [ ] **WP-E07-03 · Voter ID upload** · EPIC-07 · 5 pd · PRD §25.11, FR-LPF
  - [ ] Upload, preview, replace; validation; EXIF strip; private storage
  - [ ] Expiry-aware URL
  - [ ] **Done when:** 10 MB limit, MIME allowlist, and derivative generation verified
- [ ] **WP-E07-04 · Program application** · EPIC-07 · 8 pd · PRD §12.4, §13.2, §25.6.4, §25.14.3
  - [ ] Apply, slot limit of two, duplicate prevention; M-01 and M-02
  - [ ] Event-window rule behind the BR-APP-007 flag
  - [ ] Create path proves SPA → API → transaction → Neon plus audit plus queued notification
  - [ ] **Done when:** both flag branches pass and an idempotent create returns the original 201
- [ ] **WP-E07-05 · Applicant program detail and certificate entry** · EPIC-07 · 4 pd · PRD §25.5.1
  - [ ] P-17 wired to the API; P-18 shell only until EPIC-13
  - [ ] **Done when:** route guards and state gating are correct
- [ ] **WP-E07-06 · Admin applicant list** · EPIC-07 · 6 pd · PRD §9.5, FR-APP
  - [ ] Queue with default sort, filters, pagination, row actions
  - [ ] **Done when:** 20 rows default, maximum 100, sort stable across pages
- [ ] **WP-E07-07 · Walk-in intake** · EPIC-07 · 6 pd · PRD §12.4, §25.6.4
  - [ ] Staff-created walk-in, queue number, print slip, duplicate check
  - [ ] **Done when:** queue number is unique and idempotent create is proven
- [ ] **WP-E08-01 · DMS review workspace** · EPIC-08 · 6 pd · PRD §12.6, §9.5
  - [ ] Checklist booleans, missing-document capture, notes, applicant summary, document previews
  - [ ] **Done when:** P-30 loads within the query budget with no N+1
- [ ] **WP-E08-02 · Correction loop** · EPIC-08 · 5 pd · PRD §13.4, FR-DMS
  - [ ] Mark incomplete with fields (M-07), notify applicant, resubmission, re-check
  - [ ] **Done when:** the applicant sees the exact missing items and status returns to review
- [ ] **WP-E08-03 · Approval transaction** · EPIC-08 · 6 pd · PRD §25.6.3, §25.14.3, RK-02
  - [ ] Revalidate DMS, create the approved record, write audit, mark the application converted
  - [ ] Lock application and applicant rows
  - [ ] Response resource returns the approved record and request ID; the SPA list and dashboard refresh from it
  - [ ] **Done when:** two concurrent reviewers yield exactly one approved record
- [ ] **WP-E08-04 · Decline and rejection** · EPIC-08 · 3 pd · PRD §13.4, §25.9 L2
  - [ ] Decline reasons with a 20-character minimum for Other (M-06); reject; audit
  - [ ] **Done when:** validation copy matches PRD §24.7
- [ ] **WP-E08-05 · Approved list and bulk review** · EPIC-08 · 3 pd · PRD §9.5, FR-DMS
  - [ ] P-29 list, filters, bulk operations with per-row results
  - [ ] **Done when:** partial failures are reported per row with no silent skip
- [ ] **WP-E08-06 · Admin dashboard counts** · EPIC-08 · 3 pd · PRD §19.5
  - [ ] Queue counts, review SLA, batch-readiness widgets
  - [ ] **Done when:** dashboard numbers reconcile with list totals
- [ ] **WP-E11-01 · Upload pipeline** · EPIC-11 · 6 pd · PRD §25.11
  - [ ] Object key format; private put; metadata transaction; orphan lifecycle rule
  - [ ] MIME and signature check
  - [ ] **Done when:** a failed transaction leaves no referenced object and orphans delete within 24 hours
- [ ] **WP-E11-02 · Derivatives** · EPIC-11 · 5 pd · PRD §25.11
  - [ ] EXIF strip, auto-orient, WebP variants, thumbnails, per-asset budgets
  - [ ] **Done when:** outputs are within budget and EXIF is absent
- [ ] **WP-E11-03 · Scanned-document flow** · EPIC-11 · 3 pd · PRD §25.6.5
  - [ ] `documents:scan-uploads` every 15 minutes; malware scan contract; quarantine state
  - [ ] **Done when:** an infected fixture is quarantined and never presigned
- [ ] **WP-E12-01 · Ticket creation and list** · EPIC-12 · 5 pd · PRD §12.12, §13.9
  - [ ] P-26 and P-35; subject and description limits; attachment; status
  - [ ] **Done when:** VR-TKT rules are enforced server-side
- [ ] **WP-E12-02 · Ticket conversation** · EPIC-12 · 5 pd · PRD §13.19
  - [ ] Responses, internal notes, forward, assign, status transitions (M-11)
  - [ ] **Done when:** the state model is respected and illegal transitions fail
- [ ] **WP-E12-04 · Dispatch and dedupe** · EPIC-12 · 6 pd · PRD §25.10
  - [ ] Queued notifications, 3 retries with backoff, dedupe unique index
  - [ ] Read state; unread count cache
  - [ ] **Done when:** a duplicate reminder is suppressed and email failure does not roll back the business action
- [ ] **WP-E12-05 · Email templates and copy** · EPIC-12 · 4 pd · PRD §11.5, §24.7
  - [ ] Templates from §11.5; exact strings; no internal codes
  - [ ] **Done when:** render test per template and copy review signed
- [ ] **WP-E12-06 · Notification center** · EPIC-12 · 3 pd · PRD §11.6, DEF-07
  - [ ] Bell on P-14 and P-39; deep links validated against the role guard; mark read
  - [ ] **Done when:** every N-ID deep link opens the correct section

### 6.2 Epic Exits

- [ ] **EPIC-06** — Public page E2E and cache invalidation pass; EV-35 recorded.
- [ ] **EPIC-07** — UF-02, UF-03, and UF-04 pass end to end on staging with both flag branches; EV-36 recorded.
- [ ] **EPIC-08** — A complete journey reaches approved state; one audit entry per action; concurrency and rollback tests pass; EV-37 recorded. Legacy DEF-01, DEF-02, and DEF-03 close here with regression tests (PRD §24.12).
- [ ] **EPIC-12** — Every notification type fires once with correct copy and deep link; EV-41 recorded.

### 6.3 Phase Exit

- [ ] Applicant journey UAT passed end to end
- [ ] Reviewer journey UAT passed end to end
- [ ] Approval concurrency and audit tests green (EV-24)
- [ ] Notification registry and dedupe tests green (EV-25)
- [ ] Walk-in intake and queue number verified
- [ ] File pipeline proven with the real staging bucket
- [ ] CONN-AC-04 passes on the application create path; the upload portion of CONN-AC-09 passes
- [ ] Evidence recorded: EV-06 UAT script results, EV-07 approval concurrency, EV-08 notification registry, EV-47 connection smoke extension

**Risk focus.** RK-01 application windows; RK-02 approval conversion; RK-04 notification types; RK-09 document exposure; RK-13 email delivery.

---

## 7. Phase 3 — Enrollment and Training

| Attribute | Value |
|---|---|
| Dates | 12 April – 7 May 2027 (4 weeks) |
| Objective | Batch cycle, activation, semester matrix, training, attendance, competencies, document control, and learner completion |
| Gate | GATE-03 Core workflow quality (second review) — 7 May 2027 |
| Owner | Coordinator with Backend A |
| Progress | 0 / 16 work packages |
| Demonstration | Coordinator activates Batch 1, a trainer runs a session, records attendance and competencies, finishes a learner, and batch end is refused while one program is incomplete |

### 7.1 Checklist

- [ ] **WP-E09-01 · Event management** · EPIC-09 · 5 pd · PRD §12.7, §13.5
  - [ ] Create, edit, archive events; category, dates, batch, trimester; VR-ENR validation
  - [ ] Archive blocked when applications exist
  - [ ] **Done when:** validation messages are exact and archive rules hold
- [ ] **WP-E09-02 · Enrollment windows** · EPIC-09 · 4 pd · PRD §13.5, RK-01
  - [ ] Open and future event rules; apply enabled, queued, or disabled per BR-APP-007
  - [ ] **Done when:** both flag branches tested and no application lands outside policy
- [ ] **WP-E09-03 · Batch activation command** · EPIC-09 · 5 pd · PRD §25.6.5
  - [ ] `enrollment:activate-ended-events` every minute with `withoutOverlapping()` and `onOneServer()`
  - [ ] Activation exactly once, with audit
  - [ ] **Done when:** a duplicate run activates once
- [ ] **WP-E09-04 · Batch cycle state machine** · EPIC-09 · 6 pd · PRD §13.18
  - [ ] States and transitions; one active cycle; Batch 1 → 2 → 3 → blocked
  - [ ] Reopen creates a new cycle (OQ-17 default)
  - [ ] **Done when:** every transition and every illegal move is covered by tests
- [ ] **WP-E09-05 · Semester matrix** · EPIC-09 · 6 pd · PRD §12.7, RK-10
  - [ ] Per-program semester settings; completion matrix; incomplete-program block
  - [ ] **Done when:** batch end is refused with one incomplete program
- [ ] **WP-E09-06 · Batch end and reopen** · EPIC-09 · 8 pd · PRD §25.9, OQ-18
  - [ ] M-13 and M-14; L3 step-up; audit; cache invalidation
  - [ ] **Done when:** REAUTH-AC-01 and REAUTH-AC-04 pass and the prior cycle is retained
- [ ] **WP-E10-01 · Trainer overview and schedule** · EPIC-10 · 6 pd · PRD §12.9, §25.7.4
  - [ ] P-19 counts; P-22 calendar; create and edit sessions with VR-TRN
  - [ ] **Done when:** assigned-program scoping holds and an unassigned program returns 404
- [ ] **WP-E10-02 · Masterlist** · EPIC-10 · 5 pd · PRD §12.9, OQ-02
  - [ ] Assigned learners by program, batch, semester
  - [ ] Unified applicant and walk-in query
  - [ ] **Done when:** totals reconcile across both approval sources
- [ ] **WP-E10-03 · Attendance** · EPIC-10 · 8 pd · PRD §25.6.3, §25.6.4
  - [ ] One record per learner and date; idempotent upsert; totals recalculation; M-04 and M-05
  - [ ] **Done when:** a parallel request test yields one row and totals are correct
- [ ] **WP-E10-04 · Competencies** · EPIC-10 · 6 pd · PRD §12.10, §13.7
  - [ ] Per-program maps, percentages, four allowed keys, update flow
  - [ ] **Done when:** percentage math matches §13.21 and invalid keys are rejected
- [ ] **WP-E10-05 · Tasks and completion** · EPIC-10 · 4 pd · PRD §12.9
  - [ ] Task create, completion toggle, progress display
  - [ ] **Done when:** completion is idempotent and progress recomputes
- [ ] **WP-E10-06 · Learner finish** · EPIC-10 · 7 pd · PRD §25.6.3, FR-CERT
  - [ ] Verify competencies and semester; create passer; update approved record; audit
  - [ ] Certificate eligibility
  - [ ] **Done when:** concurrency yields one passer per applicant and program
- [ ] **WP-E10-07 · Trainer reports and documents entry** · EPIC-10 · 4 pd · PRD §12.9, §12.11
  - [ ] P-21 reports, P-25 document tab, P-24 batch and semester
  - [ ] **Done when:** export and file list are role-scoped
- [ ] **WP-E11-04 · Document management UI** · EPIC-11 · 6 pd · PRD §12.11, §25.9 L2
  - [ ] P-33 list, search, upload, bulk upload, archive, restore
  - [ ] Delete with a 20-character reason
  - [ ] **Done when:** each action writes exactly one audit entry
- [ ] **WP-E11-05 · Download authorization** · EPIC-11 · 5 pd · PRD §25.11, RK-25
  - [ ] Policy check before signing; 5-minute expiry; download audit; no PHP proxying
  - [ ] **Done when:** unauthorized requests return 403 or 404 and expired URLs fail
- [ ] **WP-E11-06 · Retention and purge** · EPIC-11 · 5 pd · PRD §15.7, RK-18
  - [ ] Retention schedule from §15.7; purge job with legal hold; export retention 7 days
  - [ ] **Done when:** purge respects schedule and hold and produces a report

### 7.2 Epic Exits

- [ ] **EPIC-09** — A three-batch cycle runs from activation to blocked and reopen with correct audit and reporting data; EV-38 recorded.
- [ ] **EPIC-10** — A trainer runs a full session week, records attendance, updates competencies, and finishes a learner with audit and correct dashboard totals; EV-39 recorded.
- [ ] **EPIC-11** — Upload, preview, download, archive, restore, and delete each produce exactly one audit entry in staging; EV-40 recorded.

### 7.3 Phase Exit

- [ ] Trainer UAT passed
- [ ] Batch-end gate proven with an incomplete program
- [ ] Attendance concurrency test green (EV-10)
- [ ] Document scope and audit test green (EV-11)
- [ ] CONN-AC-09 passes in full, including download authorization and URL expiry
- [ ] **GATE-03** — applicant, DMS, enrollment, and training UAT passed; concurrency tests green; notification registry green; CONN-AC-04 and CONN-AC-09 pass
- [ ] Evidence recorded: EV-09 batch cycle transcript, EV-10 attendance concurrency, EV-11 document audit report, EV-47 connection smoke extension

**Risk focus.** RK-10 batch gate; RK-11 attendance and competency quality; RK-18 retention.

## 8. Phase 4 — Jobs, Reports, Analytics

| Attribute | Value |
|---|---|
| Dates | 10 May – 28 May 2027 (3 weeks) |
| Objective | Jobs, matching, certificates, dashboards, reports, exports, admin accounts, audit views, and the first performance pass |
| Gate | GATE-04 Reporting and performance — 28 May 2027 |
| Owner | Product Owner with Frontend A |
| Progress | 0 / 12 work packages |
| Demonstration | A passer sees recommendations and a certificate; a Coordinator exports a report and reviews the audit log |

### 8.1 Checklist

- [ ] **WP-E13-01 · Job post management** · EPIC-13 · 5 pd · PRD §12.13
  - [ ] P-32 create, edit, archive; VR-JOB validation; skills list
  - [ ] **Done when:** limits and copy are exact
- [ ] **WP-E13-02 · PhilJobNet client** · EPIC-13 · 8 pd · PRD §18.2, RK-05, A-15
  - [ ] Isolated client, rate limit, attribution, fixture tests
  - [ ] Zero-result alert; internal fallback
  - [ ] **Done when:** fixture tests pass and a markup change fails safely
- [ ] **WP-E13-03 · Match scoring** · EPIC-13 · 5 pd · PRD §13.10
  - [ ] Transparent score from program, skills, and recency; stored per passer
  - [ ] Refresh job
  - [ ] **Done when:** scores are reproducible and explained in the UI
- [ ] **WP-E13-04 · Saved jobs and recommendations** · EPIC-13 · 4 pd · PRD §12.13
  - [ ] Save once per user and URL; list; recommendations on P-14 and P-18
  - [ ] **Done when:** duplicate save is blocked by the unique index
- [ ] **WP-E13-05 · Certificate generation** · EPIC-13 · 6 pd · PRD §25.11, OQ-07, IQ-13
  - [ ] Dompdf template, numbering default, signatory, register, download audit
  - [ ] Download served through the document policy until IQ-13 is decided
  - [ ] **Done when:** text is selectable, file ≤500 KB, and unauthorized download is blocked
- [ ] **WP-E14-01 · KPI dashboards** · EPIC-14 · 6 pd · PRD §19.3, §19.5
  - [ ] Metric definitions from §19.3 and §19.9; P-27 charts; cached aggregates
  - [ ] **Done when:** every metric traces to a definition and reconciliation passes
- [ ] **WP-E14-02 · Report catalog** · EPIC-14 · 6 pd · PRD §19.6, §19.7
  - [ ] REP-01 to REP-04; column standards; filters
  - [ ] **Done when:** totals match source lists
- [ ] **WP-E14-03 · Exports** · EPIC-14 · 5 pd · PRD §25.2, §25.11
  - [ ] Queued XLSX and PDF; 10,000-row synchronous limit; 7-day retention; 15-minute URL
  - [ ] **Done when:** a 10,001-row export queues correctly
- [ ] **WP-E14-04 · Admin accounts** · EPIC-14 · 6 pd · PRD §25.6.3, §25.9
  - [ ] P-38 create, deactivate, permission toggles; last-Coordinator guard
  - [ ] L3 step-up for permission changes
  - [ ] **Done when:** the last Coordinator cannot lose access and the cache flushes on change
- [ ] **WP-E14-05 · Audit views** · EPIC-14 · 6 pd · PRD §15.8, §25.6.5
  - [ ] P-39 activity and audit log; filters; append-only verification command
  - [ ] **Done when:** the verification command passes and document-log visibility is scoped
- [ ] **WP-E14-06 · Instrumentation** · EPIC-14 · 5 pd · PRD §19.12, OQ-13
  - [ ] Event schema from §19.4; in-house event table; no third-party tracker
  - [ ] **Done when:** events are captured once and the privacy review is signed
- [ ] **WP-E17-03 · Performance validation** · EPIC-17 · 4 pd · PRD §25.12, CF-07
  - [ ] Lighthouse on P-01, P-03, P-14, P-20, P-28; query budgets; cold-start check
  - [ ] **Done when:** budgets in §13.7 are met

### 8.2 Epic Exits

- [ ] **EPIC-13** — A passer sees recommendations and a certificate; numbering is unique; external failure leaves internal jobs working; EV-42 recorded.
- [ ] **EPIC-14** — Reports and dashboards reconcile within 2%; every admin action is audited; exports are bounded and expiring; EV-43 recorded.

### 8.3 Phase Exit

- [ ] Reports reconcile with source data within 2% (EV-12)
- [ ] Lighthouse run recorded on the five budgeted routes (EV-13)
- [ ] Accessibility audit scheduled for Phase 5 (EV-14 planned)
- [ ] CONN-AC-11 passes with the performance pass
- [ ] **GATE-04** — reports within 2%; Lighthouse budgets met; CONN-AC-11 passes; accessibility audit arranged
- [ ] Feature complete: all 134 FRs implemented, with any exception recorded in the IQ register

**Risk focus.** RK-05 PhilJobNet; RK-17 reporting trust; RK-20 certificate integrity; PR-05 bundle budget.

---

## 9. Phase 5 — UAT and Pilot

| Attribute | Value |
|---|---|
| Dates | 31 May – 25 June 2027 (4 weeks) |
| Objective | UAT, pilot, accessibility audit, migration dry run, training, and security hardening |
| Gates | GATE-05 Data and migration dry run; GATE-06 UAT and pilot — both 25 Jun 2027 |
| Owner | QA Lead with Operations Lead |
| Progress | 0 / 10 work packages |
| Demonstration | Five roles complete scripted UAT on staging; one live pilot program runs for a full week |

### 9.1 Checklist

- [ ] **WP-E16-01 · Inventory and mapping** · EPIC-16 · 5 pd · PRD §20.6
  - [ ] Table, column, and file inventory; mapping sheet
  - [ ] Duplicate and invalid-date report
  - [ ] **Done when:** every legacy column is mapped or explicitly dropped
- [ ] **WP-E16-02 · Dry run in staging** · EPIC-16 · 6 pd · PRD §26.7
  - [ ] Export, restore to branch, run migrations, normalize, import files, import records
  - [ ] **Done when:** the row-level error report has zero unhandled rows
- [ ] **WP-E16-03 · Password migration** · EPIC-16 · 3 pd · PRD §26.7 step 7
  - [ ] Legacy hash import to `password_legacy`; verifier; rehash tracking
  - [ ] 90-day column retention
  - [ ] **Done when:** 20 fixture hashes verify and rehash count equals login count
- [ ] **WP-E16-04 · File copy** · EPIC-16 · 2 pd · PRD §26.7 step 6
  - [ ] Supabase Storage to private bucket with SHA-256 verification; path rewrite
  - [ ] **Done when:** 100% checksum match with zero missing objects
- [ ] **WP-E17-01 · Security hardening** · EPIC-17 · 6 pd · PRD §17.5, §25.12
  - [ ] OWASP ASVS review, ZAP baseline, IDOR and CSRF suites
  - [ ] Dependency audit, secret scan, header scan
  - [ ] **Done when:** no high or critical finding is open
- [ ] **WP-E17-02 · Accessibility audit** · EPIC-17 · 5 pd · PRD §17.7
  - [ ] WCAG 2.1 AA audit across P-IDs at 360 px and 1280 px
  - [ ] Keyboard and screen-reader passes
  - [ ] **Done when:** no critical or serious issue remains and the remediation log is closed
- [ ] **WP-E17-05 · UAT support and defect triage** · EPIC-17 · 5 pd · Plan §13.6
  - [ ] Scripted UAT for five roles; defect workflow; severity rules
  - [ ] **Done when:** ≥90% task success with no open S1 or S2
- [ ] **WP-E17-06 · Training and materials** · EPIC-17 · 3 pd · PRD §20.7
  - [ ] Guides, videos, sandbox, quick reference per audience
  - [ ] **Done when:** each staff group completes its criterion
- [ ] **WP-E15-03 · Observability** · EPIC-15 · 5 pd · PRD §17.10
  - [ ] Structured logs with request ID; error tracking
  - [ ] Queue depth, pool wait, latency, and 5xx metrics; dashboards and alerts
  - [ ] **Done when:** alerts fire on synthetic triggers
- [ ] **WP-E15-04 · Runbooks** · EPIC-15 · 3 pd · PRD §20.9, §14.1
  - [ ] Deploy, rollback, Neon restore, Redis recovery, mail outage, break-glass coordinator
  - [ ] **Done when:** each runbook has a recorded dry run

### 9.2 Phase Exit

- [ ] **GATE-05** — migration dry run clean; reconciliation pack complete; orphans zero
- [ ] **GATE-06** — UAT ≥90% task success; no S1/S2; accessibility report clean; training criteria met
- [ ] Pilot findings triaged with owners
- [ ] Penetration test booked or ASVS review closed
- [ ] Evidence recorded: EV-15 UAT summary, EV-16 accessibility report, EV-17 migration dry-run pack

**Risk focus.** RK-12 adoption; RK-16 accessibility; RK-19 vendor terms; PR-03 freeze collision; PR-06 reconciliation gaps.

---

## 10. Phase 6 — Release Candidate

| Attribute | Value |
|---|---|
| Dates | 28 June – 9 July 2027 (2 weeks) |
| Objective | Freeze scope, complete reconciliation, rehearse migration and rollback, and prepare cutover |
| Gate | GATE-07 Release candidate — 9 Jul 2027 |
| Owner | Technical Lead |
| Progress | 0 / 4 work packages |
| Demonstration | A timed rehearsal restores the previous day's backup, deploys the RC, runs migrations, and rolls back within RTO |

### 10.1 Checklist

- [ ] **WP-E16-05 · Reconciliation** · EPIC-16 · 6 pd · PRD §20.6, §26.7
  - [ ] Counts for applicants, applications, approvals, passers, attendance, documents, audit
  - [ ] 5% sample review
  - [ ] **Done when:** 100% count match with the sample review signed
- [ ] **WP-E16-06 · Parallel verification** · EPIC-16 · 4 pd · PRD §26.7 step 9
  - [ ] 14-day read-only comparison; difference log with owners
  - [ ] **Done when:** zero unexplained differences before cutover
- [ ] **WP-E17-04 · Migration and rollback rehearsal** · EPIC-17 · 5 pd · PRD §20.8, §20.9
  - [ ] Full rehearsal on a restore branch; timed rollback; runbook corrections
  - [ ] **Done when:** RTO ≤4 business hours is demonstrated
- [ ] **WP-E15-02 · Deployment pipeline** · EPIC-15 · 6 pd · PRD §25.13.1
  - [ ] Staging and production deploy jobs; migrations with `DB_DIRECT_URL`; smoke suite; canary
  - [ ] **Done when:** rollback is executed once in staging and recorded

### 10.2 Phase Exit

- [ ] **GATE-07** — RC regression passed; backup verified; rollback rehearsed within RTO; runbooks current
- [ ] Release notes drafted and build SHA approved
- [ ] Maintenance window announced per PRD §20.8
- [ ] Evidence recorded: EV-18 rehearsal timing, EV-19 restore verification, EV-20 pen-test closure

**Risk focus.** RK-14 outage; RK-21 Neon cold start; RK-23 Redis; RK-25 presigned URLs.

---

## 11. Phase 7 — General Availability

| Attribute | Value |
|---|---|
| Dates | 15 July 2027 |
| Objective | Execute cutover, verify all portals, and open to users |
| Gate | GATE-08 Go-live — 15 Jul 2027 |
| Owner | Coordinator with Technical Lead |
| Progress | 0 / 2 work packages |
| Demonstration | Cutover log complete; smoke checklist green across all portals |

### 11.1 Checklist

- [ ] **WP-E16-07 · Cutover and decommission plan** · EPIC-16 · 4 pd · PRD §26.7 steps 10–11
  - [ ] Switch traffic; keep legacy read-only for 14 days
  - [ ] Decommission record prepared for Coordinator and DPO signature
  - [ ] **Done when:** smoke test passes with the rollback window open
- [ ] **WP-E17-07 · Go-live and hypercare (start)** · EPIC-17 · 2 pd · PRD §20.8, §20.13
  - [ ] Cutover runbook executed at T-0 per PRD §20.8
  - [ ] Smoke across login, application, approval, attendance, document download, report
  - [ ] **Done when:** maintenance page is disabled, users can log in, and hypercare stand-up is scheduled

### 11.2 Phase Exit

- [ ] **GATE-08** — smoke passed across portals; monitoring and on-call live; communication sent
- [ ] Rollback window documented and owned
- [ ] Evidence recorded: EV-21 cutover log, EV-22 smoke checklist

---

## 12. Phase 8 — Hypercare and Review

| Attribute | Value |
|---|---|
| Dates | 15 July – 11 August 2027 (4 weeks) |
| Objective | Stabilize, measure, fix, and decide on decommissioning the legacy system |
| Exit | Post-launch review; S1/S2 zero for 14 days |
| Owner | Operations Lead with Technical Lead |
| Progress | 0 / 4 items |

### 12.1 Checklist

- [ ] **Daily triage** · PRD §20.13
  - [ ] First 14 days: incidents, tickets, errors, KPI dashboard reviewed daily
  - [ ] Fix list with owners published each morning
  - [ ] **Done when:** 14 consecutive days without an S1 or S2
- [ ] **30-day review** · PRD §20.13
  - [ ] SM-01 to SM-10 reviewed; defect trend; user feedback
  - [ ] **Done when:** stabilization actions are agreed with owners
- [ ] **Decommission decision** · PRD §26.7 step 11
  - [ ] Legacy read-only window closed; data archived per retention
  - [ ] **Done when:** decommission record signed by the Coordinator and DPO
- [ ] **Post-launch report** · PRD §20.13
  - [ ] Outcomes, cost, compliance, satisfaction
  - [ ] **Done when:** report accepted at the quarterly governance review

### 12.2 Phase Exit

- [ ] Hypercare log closed with zero open S1/S2
- [ ] KPIs baselined against PRD §3 targets
- [ ] Decommission or retention decision recorded
- [ ] Next-cycle backlog seeded from pilot and hypercare findings

---

## 13. Reference and Appendices

Reference material below supports the phase checklists. It is not sequenced work and does not carry a gate on its own.

### 13.1 Epic Register

| Epic | Name | PRD trace | Phase | Effort (pd) | WPs | Owner |
|---|---|---|---|---|---|---|
| EPIC-01 | Monorepo, toolchain, engineering baseline | 25.2, 25.4, 25.13 | 1 | 18 | 6 | Technical Lead |
| EPIC-02 | Environments and platform services | 20.5, 25.8.3, 26.2, 26.10 | 1 | 16 | 7 | Technical Lead |
| EPIC-03 | Authentication, session, RBAC, step-up | 6, 14, 18.5, 25.7–25.9 | 1 | 34 | 9 | Backend A |
| EPIC-04 | Data model, migrations, seed data | 15.3–15.6, 26.5–26.6 | 1 | 36 | 9 | Backend B |
| EPIC-05 | Design system, app shell, route guards | 7, 9, 17.7, 25.5, 28 | 1 | 24 | 7 | Frontend A |
| EPIC-06 | Public site and program catalog | 8.1, 12.3, P-01 to P-05 | 1–2 | 14 | 4 | Frontend B |
| EPIC-07 | Application and learner profile | 12.4–12.5, P-13 to P-17 | 2 | 42 | 7 | Backend A, Frontend A |
| EPIC-08 | DMS review and approval | 12.6, 13.4, P-28 to P-30 | 2 | 26 | 6 | Backend B, Frontend B |
| EPIC-09 | Enrollment, batch cycle, semester | 12.7, 13.5, 13.18 | 3 | 34 | 6 | Backend A |
| EPIC-10 | Training, attendance, competencies | 12.9–12.10, P-19 to P-24 | 3 | 40 | 7 | Backend B, Frontend A |
| EPIC-11 | Documents and object storage | 12.11, 18.9, 25.11, P-33 | 2–3 | 30 | 6 | Backend A |
| EPIC-12 | Support tickets and notifications | 12.12, 12.16, 11.2 | 1–3 | 26 | 6 | Frontend B, Backend A |
| EPIC-13 | Jobs, matching, certificates | 12.13–12.14, 18.2 | 4 | 28 | 5 | Backend B, Frontend B |
| EPIC-14 | Reports, analytics, admin, audit | 12.15, 19, P-27, P-34, P-38, P-39 | 4 | 34 | 6 | Backend A, Frontend A |
| EPIC-15 | CI/CD, observability, release engineering | 20.5, 25.13, 17.10 | 1–6 | 22 | 5 | Technical Lead |
| EPIC-16 | Legacy data migration and reconciliation | 20.6, 26.7 | 5–7 | 26 | 7 | Technical Lead, Data Owner |
| EPIC-17 | Hardening, UAT support, cutover | 20.7–20.9, 20.12 | 4–8 | 32 | 7 | Technical Lead |
| **Total** | | | | **482** | **110** | |

**Register note.** The totals above are the v1.0 baseline. Summing the work-package estimates gives EPIC-15 = 26 pd, EPIC-16 = 30 pd, and EPIC-17 = 30 pd, which differs from the register values; the base total is 482 pd by register and 488 pd by work-package sum. Reconcile at GATE-01 without changing phase dates.

### 13.2 Critical Path

1. WP-E01-01, WP-E01-02 — nothing builds reproducibly without toolchain pins and gates.
2. WP-E04-01 to WP-E04-03 — schema and indexes gate policies, factories, and migration.
3. WP-E02-01 to WP-E02-05 — auth cannot be tested without Neon, Redis, S3, and the domain.
4. WP-E03-02, WP-E03-05 — Sanctum cookie flow and RBAC bootstrap gate every guarded route.
5. WP-E07-02, WP-E07-03 — profile and voter ID gate DMS, which gates enrollment.
6. WP-E08-03 — approval transaction gates batch readiness.
7. WP-E09-03 — batch activation gates training and completion.
8. WP-E16-02 — legacy reconciliation gates the release candidate.
9. WP-E17-04 — rollback rehearsal gates go-live.

A slip on this path moves GA one-for-one unless scope is removed. Non-critical work can absorb up to 5 days of slip before the buffer is consumed.

### 13.3 Backend Module Build Order

| Order | Module | FR group | Endpoints | Phase | Notes |
|---|---|---|---|---|---|
| 1 | Auth | FR-IAM-001 to 010 | API-001 to API-007, API-058, API-059 | 1 | Before any guarded route |
| 2 | PublicCatalog | FR-PUB-001 to 004 | API-008 to API-010 | 1–2 | Read-only, cached, proves contract |
| 3 | LearnerProfile | FR-LPF-001 to 010 | API-017 | 2 | Derivative generation depends on EPIC-11 |
| 4 | Application | FR-APP-001 to 020 | API-011 to API-016, API-023 | 2 | Includes walk-in creation |
| 5 | DMS | FR-DMS-001 to 008 | API-018 to API-022 | 2 | Approval transaction is the risk centre |
| 6 | Notification | FR-NTF-001 to 005 | API-049 to API-051 | 1–2 | Registry early, dispatch with DMS loop |
| 7 | Ticket | FR-TKT-001 to 008 | API-040 to API-044 | 2 | Depends on file upload |
| 8 | Document | FR-DOC-001 to 010 | API-034 to API-039 | 2–3 | Upload, derivatives, audit, purge |
| 9 | Enrollment | FR-ENR-001 to 012 | API-025 to API-027 | 3 | Batch cycle and semester matrix |
| 10 | Training | FR-TRN-001 to 012 | API-028 to API-029, API-031 to API-033 | 3 | Attendance upsert and completion |
| 11 | Competency | FR-CMP-001 to 006 | API-030 | 3 | Percentage rules |
| 12 | Program | FR-PRG-001 to 006 | API-024 | 3–4 | Admin program management and images |
| 13 | Job | FR-JOB-001 to 007 | API-045 to API-046 | 4 | External sync and scoring |
| 14 | Certificate | FR-CERT-001 to 004 | No dedicated endpoint; see IQ-13 | 4 | PDF and register |
| 15 | Report | FR-REP-001 to 004 | API-047 to API-048 | 4 | Exports and dashboards |
| 16 | Administration | FR-ADM-001 to 008 | API-052 to API-055 | 4 | Accounts, permissions, audit |
| 17 | Health | NFR-AVAIL | API-056 to API-057 | 1 | Liveness and readiness probes |

Endpoint IDs follow PRD §18.5 to §18.11 exactly; the plan does not renumber PRD IDs.

### 13.4 Team, Capacity, and RACI

| Role | Allocation | Primary epics |
|---|---|---|
| Technical Lead | 0.5 FTE | EPIC-01, EPIC-02, EPIC-15, EPIC-16, EPIC-17 |
| Backend A | 1.0 FTE | EPIC-03, EPIC-07, EPIC-09, EPIC-11, EPIC-14 |
| Backend B | 1.0 FTE | EPIC-04, EPIC-08, EPIC-10, EPIC-13 |
| Frontend A | 1.0 FTE | EPIC-05, EPIC-07, EPIC-10, EPIC-14 |
| Frontend B | 0.5 FTE | EPIC-06, EPIC-08, EPIC-12, EPIC-13 |
| Product Designer | 0.5 FTE | EPIC-05, EPIC-17 |
| QA Lead | 0.5 FTE | EPIC-17 and every gate |
| Product Owner | 0.3 FTE | Scope, copy, prioritization |
| DPO | 0.2 FTE | Privacy work items |
| Operations Lead | 0.2 FTE | Training, comms, on-call |

The seven delivery roles total 5.0 nominal FTE. After 20% overhead for ceremonies, reviews, and support, productive capacity is 4.0 FTE; across the 31-week delivery window less 12 public holidays this is ≈572 person-days. Plan base 482 plus 48 contingency leaves ≈42 days for remediation, gate support, and unplanned Must work.

| Activity | Product Owner | Coordinator | Technical Lead | DPO | QA Lead | Operations |
|---|---|---|---|---|---|---|
| Plan and scope approval | A | C | R | C | I | I |
| Architecture and ADRs | C | I | A/R | C | I | I |
| Schema and migrations | I | I | A | C | C | I |
| Auth, RBAC, step-up | I | C | A | C | R | I |
| Feature delivery | C | I | A | I | R | I |
| Data migration | C | A | R | C | C | C |
| Security testing | I | I | A | C | R | I |
| Accessibility audit | I | I | C | I | R | I |
| UAT and pilot | R | A | C | I | R | C |
| Training and comms | C | A | I | I | I | R |
| Cutover and go-live | R | A | R | C | C | R |
| Hypercare | C | A | R | I | C | R |
| Decommission | C | A | R | A | I | I |

### 13.5 Sprint Calendar

| Sprint | Dates | Primary work packages | Sprint goal |
|---|---|---|---|
| S1 | 7–18 Dec 2026 | WP-E01-01 to 06 | Monorepo builds and CI is green |
| S2 | 21 Dec 2026 – 1 Jan 2027 | WP-E02-01 to 07, WP-E04-01 | Services provisioned; schema conventions fixed |
| S3 | 4–15 Jan 2027 | WP-E04-02 to 05, WP-E05-01 to 03 | Schema batches 1–4; core components |
| S4 | 18–29 Jan 2027 | WP-E03-01 to 05, WP-E05-04 to 06, WP-E12-03 | Login, RBAC, guards, API client, type registry |
| S5 | 1–12 Feb 2027 | WP-E03-07 to 09, WP-E05-07, WP-E06-01 to 02 | Step-up, sessions, public site shell |
| S6 | 15–26 Feb 2027 | WP-E06-03 to 04, WP-E07-01 to 03, WP-E11-01 | Catalog complete; profile and upload pipeline |
| S7 | 1–12 Mar 2027 | WP-E07-04 to 07, WP-E11-02 | Apply, slot limit, walk-ins, derivatives |
| S8 | 15–26 Mar 2027 | WP-E08-01 to 03, WP-E12-01 | DMS workspace, correction loop, approval transaction |
| S9 | 29 Mar – 9 Apr 2027 | WP-E08-04 to 06, WP-E12-02, 04 | Decline, bulk review, ticket conversation, dispatch |
| S10 | 12–23 Apr 2027 | WP-E09-01 to 04 | Events, windows, activation, cycle machine |
| S11 | 26 Apr – 7 May 2027 | WP-E09-05 to 06, WP-E10-01 to 03 | Semester matrix, batch end, sessions, attendance |
| S12 | 10–21 May 2027 | WP-E10-04 to 07, WP-E11-04 to 06 | Competencies, finish, document management |
| S13 | 24 May – 4 Jun 2027 | WP-E13-01 to 05 | Jobs, matching, certificates |
| S14 | 7–18 Jun 2027 | WP-E14-01 to 06, WP-E17-03 | Dashboards, reports, exports, admin, audit |
| S15 | 21 Jun – 2 Jul 2027 | WP-E16-01 to 04, WP-E17-01, 02 | Migration dry run, security and accessibility |
| S16 | 5–16 Jul 2027 | WP-E16-05 to 07, WP-E15-03 to 04, WP-E17-04 to 07 | Release candidate, rehearsal, cutover |

Dates include Philippine holidays and a 20% ceremony allowance. If collective leave exceeds five days in a sprint, the Technical Lead performs a one-week rebase.

### 13.6 Quality Work by Layer

| Layer | Tool | Scope | Gate |
|---|---|---|---|
| API unit | Pest | Services, calculators, policies, password rules | ≥80% line on `app/Services` and `app/Policies` |
| API feature | Pest | Every API-001 to API-059, every RBAC-AC and REAUTH-AC | 100% endpoints with one failure path |
| Frontend unit | Vitest + Vue Testing Library | Schemas, formatters, query keys, guards | ≥70% line on `src/lib` and `features/*/schemas.ts` |
| Component | Vitest + Vue Testing Library | Every component in PRD §25.5.3 | One test plus one accessibility assertion |
| End-to-end | Playwright | UF-01 to UF-20, M-01 to M-21, P-01 to P-39 smoke | Three browsers, zero console errors |
| Accessibility | axe-core in Playwright | Every P-ID at 360 px and 1280 px | No critical or serious violation |
| Performance | Lighthouse CI | P-01, P-03, P-14, P-20, P-28 | Budgets in §13.7 |
| Contract | OpenAPI diff | API-001 to API-059 | No generated-type diff |
| Connection | Playwright plus Pest plus `/readyz` smoke | SPA → API → Neon, Redis, and S3 | CONN-AC split across GATE-02, GATE-03, and GATE-04 |
| Migration | Pest on Neon branch | Empty, legacy fixture, rollback | Up and down pass, no orphans |
| Security | Pest plus ZAP baseline | Auth, IDOR, CSRF, upload | No high finding |

E2E journey coverage is fixed: registration, portal separation, profile and apply, review and approve, walk-in, batch cycle, session and attendance, competencies and finish, document archive and restore, ticket lifecycle, certificate and jobs, report and audit, step-up, and session timeout. Each is required at its phase gate.

### 13.7 Interim Performance Budgets

PRD §27 is cited but absent (IQ-01). Until it is authored, these limits from the PRD body apply and are enforced in CI.

| Budget | Value | Source |
|---|---|---|
| Route JavaScript | ≤200 KB gzipped per route | CF-07, PRD §25.3 |
| Production build time | ≤120 seconds | PRD §25.2 |
| Synchronous export rows | ≤10,000; above that queued | PRD §25.2, §25.11 |
| API p95 for list endpoints | ≤500 ms at 10,000 rows with index scan | PRD §26.6, NEON-AC-07 |
| First request after idle | ≤2.5 s, else wake toast and retry | PRD §26.4, NEON-AC-01 |
| Upload limits | 10 MB documents, 5 MB ID picture, 2 MB signature | PRD §25.11 |
| Presigned URL lifetime | 5 minutes | PRD §25.11 |

### 13.8 Security and Privacy Work

- [ ] IDOR sweep on every object route with a second user's ID — each phase exit
- [ ] CSRF sweep on every state-changing route without a token — GATE-02
- [ ] Role escalation sweep for each role against each admin route — GATE-02 and GATE-06
- [ ] Upload abuse: double extension, wrong MIME, oversized, zip bomb — Phase 2
- [ ] Rate limits on login, OTP, export, search — Phase 2
- [ ] Session attacks: fixation, concurrent limit, logout replay — GATE-02
- [ ] Dependency and secret scan on every CI run — continuous
- [ ] ASVS L1 plus selected L2 review — GATE-06
- [ ] External penetration test on staging — GATE-07
- [ ] DPIA draft and sign-off — Phase 1
- [ ] Privacy notice and consent copy approved — Phase 2
- [ ] DSR workflow and one drill — Phase 3
- [ ] Retention and purge verification — Phase 4
- [ ] Breach tabletop exercise — Phase 4
- [ ] Production and restore-branch access review — Phase 4 and quarterly

### 13.9 CI/CD and Configuration Checklist

- [ ] Stages 1–13 wired per PRD §25.13.1, each blocking on failure
- [ ] `pnpm install --frozen-lockfile` and `composer.lock` drift gates
- [ ] Migration stage uses `DB_DIRECT_URL`, not the pooled host
- [ ] E2E stage runs the built SPA against a disposable API; staging smoke checks `/readyz` before traffic
- [ ] Bundle budget check in the build stage
- [ ] Artifacts tagged by commit SHA; staging deploy automated
- [ ] Production deploy requires GATE-07 and a verified backup
- [ ] Canary 10% for 15 minutes with automatic rollback above 1% error rate
- [ ] `.env.example` complete; no secret with a `VITE_` prefix
- [ ] Feature-flag log records every production flip with approver and date

### 13.10 Observability Thresholds

| Signal | Threshold | Action |
|---|---|---|
| 5xx rate | >1% for 5 minutes | Page on-call; check Neon and Redis |
| p95 latency | >800 ms | Investigate slow queries and pool wait |
| Neon pool wait | >100 ms for 5 minutes | Increase pool or find long transactions |
| Neon cold start | First request >2.5 s | Wake toast; pre-warm before enrollment |
| Queue depth | >10,000 for 10 minutes | Scale workers; inspect dead-letter |
| Failed jobs | Spike above baseline | Replay after fix; alert owner |
| Redis availability | Two failed pings in 60 s | Fail closed for sessions; status page |
| Email bounce rate | >2%, or OTP >2 minutes | Phone follow-up; consider provider |
| Audit verification | Any mutation detected | Incident; DPO notification |
| Backup | Missing or failed | Block release; restore check |
| CU-hour and storage | 70%, 80%, 90% of budget | Delete stale branches; alert owner |

### 13.11 External Dependencies

| ID | Dependency | Needed by | Work package | If missing |
|---|---|---|---|---|
| D-11 | Neon project with pooled and direct DSNs | Phase 1 | WP-E02-01 | Phase 1 blocked |
| D-12 | Managed Redis 7.4 with TLS | Phase 1 | WP-E02-02 | Sessions fall back to PostgreSQL; re-estimate |
| D-13 | Private S3-compatible bucket | Phase 1 | WP-E02-03 | Uploads blocked; EPIC-07 and EPIC-11 stall |
| D-14 | Node 24, pnpm 10, PHP 8.4, Composer 2.8 | Phase 1 | WP-E01-01 | Nothing builds reproducibly |
| D-03 | Gmail app password | Phase 2 | WP-E03-03 | OTP stubbed in staging |
| D-04 | Google OAuth test client | Phase 2 | WP-E03-04 | OAuth tested against a fake provider only |
| D-05 | PhilJobNet access | Phase 4 | WP-E13-02 | Internal jobs only |
| D-07 | Certificate template and signatory | Phase 3 | WP-E13-05 | Provisional template; register still built |
| D-08 | DPO and legal approval of privacy artifacts | Phase 1–4 | §13.8 | Launch blocked |
| D-09 | Pilot program and staff | Phase 5 | WP-E17-05 | Pilot replaced by extended staging UAT |

### 13.12 Plan Risks

| ID | Risk | Likelihood | Impact | Mitigation | Trigger |
|---|---|---|---|---|---|
| PR-01 | Schema churn after Phase 1 reworks policies and migrations | 3 | 4 | Freeze schema at GATE-02 except additive changes | Two migration edits in one sprint after freeze |
| PR-02 | Sanctum cookie behaviour differs between staging and production hosts | 3 | 4 | WP-E02-04 proves both hosts before Phase 2; Playwright login in CI | Login 419/401 above 2% |
| PR-03 | Legacy freeze window collides with an enrollment cycle | 3 | 4 | Schedule cutover against the cycle calendar; keep the read-only window | New cycle opens within 2 weeks of cutover |
| PR-04 | DMS approval concurrency defects appear late | 2 | 5 | WP-E08-03 with parallel tests on staging early | Any duplicate approved record |
| PR-05 | Bundle budget breached by admin tables and charts | 3 | 3 | Route-level splitting per work package; budget check from S1 | Any route >200 KB gzipped |
| PR-06 | Migration reconciliation finds unexplained differences | 3 | 4 | WP-E16-02 dry run in Phase 5; difference log with owners | Any unexplained count difference |
| PR-07 | Key-person dependency on one backend for auth and enrollment | 3 | 4 | Pairing on WP-E03 and WP-E09; ADRs and tests as handover | Single reviewer on those areas for two sprints |
| PR-08 | Test data drifts and E2E becomes flaky | 4 | 3 | Seeded fixtures, one factory per entity; quarantine policy | Any test failing twice without a code change |

### 13.13 Decisions Required Before the Named Phase

- [ ] OQ-01 application-window policy — before Phase 2 — default: ship BR-APP-007 behind a flag
- [ ] OQ-02 walk-in source of truth — before Phase 2 — default: keep `ApprovedWalkIn` with `original_application`
- [ ] OQ-05 and CF-02 admin role model — before GATE-02 — default: PRD §25.7 spatie model
- [ ] OQ-17 reopen as new cycle — before Phase 3 — default: new cycle ID, retain history
- [ ] OQ-18 who may reopen Batch 1 — before Phase 3 — default: Coordinator only
- [ ] OQ-24 re-baselined dates — before Phase 1 — default: §3.1 dates
- [ ] OQ-25 origin layout — before Phase 1 — default: sibling subdomains
- [ ] OQ-26 L3 action list — before Phase 3 — default: five proposed actions, 10-minute window

### 13.14 Change Control

| Change type | Approval | Plan impact |
|---|---|---|
| New Must requirement | Product Owner plus Technical Lead | Enters backlog; scope or date trade-off recorded |
| Date change | Product Owner | Revision row; milestones updated |
| Stack pin change | Technical Lead | ADR plus full regression before merge |
| New integration | Technical Lead plus DPO | New work package plus privacy review |
| Gate criterion change | Gate approver | Revision row plus evidence note |

### 13.15 Traceability

#### 13.15.1 PRD Area to Phase

| PRD area | Requirements | Phase | Primary evidence |
|---|---|---|---|
| Roles and RBAC (§5, §6) | R-01 to R-07, RBAC-AC | 1 | Policy and matrix tests |
| Information architecture and pages (§7, §9) | P-01 to P-39 | 1–4 | Route table test, E2E |
| Flows (§8) | UF-01 to UF-20 | 2–4 | E2E journey matrix |
| Modals and notices (§10, §11) | M-01 to M-21, N-01 to N-42 | 1–2 | Modal and template tests |
| Functional requirements (§12) | FR-IAM to FR-NTF, 134 items | 1–4 | Feature test per endpoint |
| Rules and validation (§13) | BR, VR groups | 1–4 | Zod plus Form Request parity |
| Authentication (§14) | 14.1–14.12 | 1 | Auth and session tests |
| Data (§15) | Entities, retention, audit | 1, 3, 5–6 | Migration and reconciliation |
| Edge cases (§16) | EC-001 to EC-125 | 1–4 | Failure-path tests |
| NFRs (§17) | NFR groups | 1, 4–6 | Reports and audits |
| Integrations (§18) | API-001 to API-059 | 1–4 | Contract and feature tests |
| Analytics (§19) | MET, EVT, DB, REP | 4 | Reconciliation and event tests |
| Release (§20) | Gates, cutover, rollback | 5–8 | Gate evidence |
| Risks (§21) | RK-01 to RK-26 | All | Risk register |
| Architecture (§25) | Stack, frontend, backend, RBAC, auth, files, CI | 1, 5–6 | ADRs, CI, tests |
| Connection contract (§25.14) | CONN-AC-01 to CONN-AC-12 | 1–4 | EV-47 connection smoke, Playwright, `/readyz` |
| Database (§26) | Plans, connections, schema, indexes, migration, backup | 1, 5–6 | Neon acceptance criteria |

#### 13.15.2 Epic to Evidence

Epic-level verification uses the EV-30 to EV-46 series; gate evidence in the phase sections uses EV-01 to EV-22 plus EV-47 for the connection smoke.

| Epic | Verification | Evidence |
|---|---|---|
| EPIC-01 | CI stages 1–7 green on skeleton | EV-30 |
| EPIC-02 | Connection, health, and bucket round trips | EV-31 |
| EPIC-03 | RBAC-AC and REAUTH-AC suites | EV-32 |
| EPIC-04 | Up and down migrations, index review, seed idempotence | EV-33 |
| EPIC-05 | Component tests, axe, route table test | EV-34 |
| EPIC-06 | Public page E2E and cache invalidation | EV-35 |
| EPIC-07 | Applicant journey E2E, slot and duplicate negatives | EV-36 |
| EPIC-08 | Concurrency, audit, correction loop tests | EV-37 |
| EPIC-09 | Cycle transcript and batch-end refusal | EV-38 |
| EPIC-10 | Attendance concurrency, competency math, finish | EV-39 |
| EPIC-11 | Upload, presign, expiry, audit, purge | EV-40 |
| EPIC-12 | Registry test, dedupe, template render | EV-41 |
| EPIC-13 | Fixture parse, scoring, certificate inspection | EV-42 |
| EPIC-14 | Reconciliation, export limits, audit command | EV-43 |
| EPIC-15 | Pipeline timing, alert fire, runbook dry run | EV-44 |
| EPIC-16 | Reconciliation pack, parallel verification | EV-45 |
| EPIC-17 | UAT, accessibility, Lighthouse, rehearsal | EV-46 |

### 13.16 Gate Register

| Gate | Name | Criteria | Approver | Date | Status |
|---|---|---|---|---|---|
| GATE-01 | Scope and plan | Plan approved; Blocking OQs decided or waived; owners named | Product Owner, Coordinator | 4 Dec 2026 | Not started |
| GATE-02 | Foundation and security baseline | RBAC and session suites green; login E2E; staging matches production config; CONN-AC-01, CONN-AC-02, CONN-AC-03, CONN-AC-05, CONN-AC-06, CONN-AC-07, CONN-AC-08, CONN-AC-10, and CONN-AC-12 pass | Technical Lead, DPO | 12 Feb 2027 | Not started |
| GATE-03 | Core workflow quality | Applicant, DMS, enrollment, training UAT; concurrency tests; registry; CONN-AC-04 and CONN-AC-09 pass | Product Owner, QA Lead | 7 May 2027 | Not started |
| GATE-04 | Reporting and performance | Reports within 2%; Lighthouse budgets; CONN-AC-11 passes; accessibility audit arranged | Product Owner, Product Designer | 28 May 2027 | Not started |
| GATE-05 | Data and migration dry run | Reconciliation pack; dry run clean; orphans zero | Data Owner, Technical Lead | 25 Jun 2027 | Not started |
| GATE-06 | UAT and pilot | ≥90% task success; no S1/S2; pen test or ASVS review closed | Product Owner, QA Lead, DPO | 25 Jun 2027 | Not started |
| GATE-07 | Release candidate | RC regression; backup verified; rollback within RTO | Technical Lead, Coordinator | 9 Jul 2027 | Not started |
| GATE-08 | Go-live | Smoke across portals; monitoring and on-call live; comms sent | Coordinator, Technical Lead | 15 Jul 2027 | Not started |

GATE-03 is reviewed twice: at the end of Phase 2 for applicant and DMS scope, and at the end of Phase 3 for enrollment and training. The same criteria apply to the included scope at each review.

### 13.17 Definitions and Waiver Rules

#### Definition of Ready

- [ ] Maps to at least one PRD ID, with exact copy where user-facing
- [ ] Owner assigned and estimate at ±10%
- [ ] Dependencies merged or scheduled earlier in the same sprint
- [ ] API contract agreed when the task crosses the SPA and API boundary
- [ ] Test approach stated, including the negative case
- [ ] Accessibility behaviour specified for any UI element
- [ ] Feature-flag behaviour defined when a policy default is unresolved

#### Definition of Done

- [ ] Feature and unit tests added, with the negative case and coverage target met
- [ ] Route, policy, and scope enforced, with a negative test
- [ ] Exactly one audit entry written per state change
- [ ] Copy matches PRD §24.7, with no internal codes or stack traces
- [ ] Error envelope and stable code match PRD §18.12
- [ ] Keyboard path and axe check pass, with correct focus order
- [ ] Verified at 360 px and 1280 px
- [ ] Timestamps stored UTC and displayed Asia/Manila
- [ ] No N+1; within query budget and bundle budget
- [ ] ADR or runbook updated when behaviour or operations change
- [ ] Migration has `down()` or a written forward fix
- [ ] Task references the PRD IDs it satisfies

#### Waiver Rules

- [ ] A gate may pass with a waiver only for Should or Could criteria
- [ ] Every waiver records owner, reason, expiry date, and compensating control
- [ ] No waiver for data integrity, authorization, session security, or audit completeness
- [ ] Expired waivers become Must work in the next sprint

### 13.18 Open Implementation Questions

| ID | Question | Owner | Due | Default if late |
|---|---|---|---|---|
| IQ-01 | Where are PRD §27 and §28? The TOC and §24.17 cite them as complete, but the document ends at §26.11, so NFR-OPT-001 to 012, NFR-MOT-001 to 008, and the budget table cannot be cited. | Product Owner | 2026-12-18 | Interim budgets in §13.7 apply |
| IQ-02 | Does the frontend test row "Vitest + Vue Testing Library / 3.x" pin Vitest or the testing library? | Technical Lead | 2026-12-11 | Vitest 3.x; `@testing-library/vue` on its current major |
| IQ-03 | Certificates sit in Phase 4 in the PRD phase plan but the certificate template is a Phase 3 dependency (D-07). Which is authoritative? | Product Owner | 2027-02-15 | Build in Phase 4; approve template by end of Phase 3 |
| IQ-04 | A-12 says Admin Staff remain superusers while PRD §25.7 defines `admin_staff` with five permissions. Which ships? | Technical Lead, Coordinator | 2026-12-11 | PRD §25.7 role model, no superuser bypass |
| IQ-05 | Who supplies the 20 legacy password fixture hashes for the verifier test? | Data Owner | 2027-01-15 | Generate synthetic hashes with Django 3.x fixtures |
| IQ-06 | Is a penetration test vendor engaged, and for which dates? | Operations Lead | 2027-04-30 | Internal ASVS review plus ZAP baseline |
| IQ-07 | Does UAT use masked production data or synthetic data? | DPO | 2027-05-14 | Synthetic data only |
| IQ-08 | Should applicant and walk-in approved records be unified into one reporting view? | Technical Lead | 2027-02-26 | Union view, no schema change |
| IQ-09 | Does the CI device matrix follow the §24.11 support table exactly, and which mobile device is the 360 px reference? | Product Designer | 2027-01-15 | Chromium, Firefox, WebKit desktop plus iOS Safari 360 px |
| IQ-10 | Who owns the OpenAPI source and the Laravel export tooling choice? | Technical Lead | 2026-12-11 | Annotated controllers exported in CI |
| IQ-11 | What is the retention and access rule for restore branches containing production data? | DPO, Technical Lead | 2027-05-14 | Technical Lead and DPO delegate only; deleted after each drill |
| IQ-12 | Is the certificate number sequence global or per program per year? | Coordinator | 2027-02-26 | Per program per year, as OQ-07 implies |
| IQ-13 | PRD §18 lists no certificate download or generation endpoint, yet P-18 and FR-CERT-001 to 004 require one. Which route serves it? | Technical Lead | 2027-02-26 | Serve through the document download policy with a dedicated certificate resource added to the contract |

### 13.19 Command Reference

| Purpose | Command |
|---|---|
| JS install | `pnpm install --frozen-lockfile` |
| PHP install | `composer --working-dir=apps/api install --no-interaction --prefer-dist` |
| Dev server | `pnpm --filter @dll/web dev` |
| API server | `php apps/api/artisan serve --host=127.0.0.1 --port=8000` |
| Queue worker | `php apps/api/artisan queue:work --tries=3 --timeout=90` |
| Scheduler | `php apps/api/artisan schedule:work` |
| Migrate | `php apps/api/artisan migrate --force` |
| Seed | `php apps/api/artisan db:seed` |
| API tests | `composer --working-dir=apps/api test` |
| JS tests | `pnpm test` |
| E2E | `pnpm --filter @dll/web test:e2e` |
| Build | `pnpm build` |
| Types | `pnpm api:types` |

### 13.20 Day 1–10 Bootstrap

- [ ] **Day 1** — `corepack enable`; `corepack prepare pnpm@10.18.0 --activate`; `.nvmrc`; Laravel skeleton; Vite Vue TypeScript scaffold
- [ ] **Day 2** — workspace wiring; package names; shared config; `pnpm -r typecheck` passes
- [ ] **Day 3** — Neon dev branch; Redis container; S3 test bucket; `.env` from `.env.example`; `key:generate`
- [ ] **Day 4** — `php artisan migrate --force`; seed; demo accounts log in
- [ ] **Day 5** — CI skeleton for lint, typecheck, test, build; green on first PR
- [ ] **Day 6–7** — Sanctum cookie login on localhost; Playwright login passes locally
- [ ] **Day 8** — roles, permissions, bootstrap endpoint; permission matrix passes
- [ ] **Day 9** — first guarded page (applicant list, read-only); trainer is blocked
- [ ] **Day 10** — staging deploy; Coordinator login on the staging domain; connection smoke green for CONN-AC-01, CONN-AC-02, CONN-AC-03, CONN-AC-05, CONN-AC-06, CONN-AC-07, CONN-AC-08, CONN-AC-10, and CONN-AC-12

### 13.21 Evidence Register Template

| Field | Content |
|---|---|
| Evidence ID | `EV-##` |
| Gate or phase | GATE-## or Phase ## |
| Artifact | Report, test run, screenshot, or signed document |
| Location | Link to CI run, file, or register entry |
| Date and version | Commit SHA plus date |
| Verified by | QA Lead or approver |
| Result | Pass, pass with waiver, or fail |

### 13.22 PRD Follow-Ups Noticed While Planning

| Item | Detail | Recommended owner |
|---|---|---|
| PRD §27 and §28 absent | TOC and §24.17 list them; body ends at §26.11 | Product Owner |
| Frontend test version pin ambiguous | "Vitest + Vue Testing Library / 3.x" cannot pin both tools | Technical Lead |
| Certificate phase inconsistency | Phase plan puts certificates in Phase 4; D-07 is needed in Phase 3 | Product Owner |
| Certificate endpoint missing | §18 has no certificate route although P-18 and FR-CERT exist (IQ-13) | Technical Lead |
| A-12 versus §25.7 | Superuser statement conflicts with the spatie role model | Coordinator |
| Revision history of the Vue change | PRD v1.1 history does not record the 29 November frontend change | Product Owner |

### 13.23 Environment Variable Ownership

| Variable group | Owner | Environments |
|---|---|---|
| `APP_*`, `SESSION_*`, `SANCTUM_*` | Backend A | All |
| `DB_URL`, `DB_DIRECT_URL`, `DB_CONNECT_TIMEOUT` | Technical Lead | All |
| `REDIS_URL`, `CACHE_STORE`, `QUEUE_CONNECTION` | Technical Lead | All |
| `AWS_*` | Technical Lead | All |
| `MAIL_*` | Operations Lead | Staging, production |
| `GOOGLE_*` | Technical Lead | Staging, production |
| `PHILJOBNET_*` | Backend B | All |
| `VITE_API_URL`, `VITE_APP_ENV` | Frontend A | All |

### 13.24 Glossary Additions

| Term | Meaning in this plan |
|---|---|
| Walking skeleton | Thinnest end-to-end slice proving auth, data, contract, deploy, and test plumbing |
| Vertical slice | One page or flow delivered across SPA, API, policy, tests, and copy |
| Work package | Group of steps with a single deliverable and exit criteria |
| Evidence | Artifact proving a gate criterion was met |
| Interim budget | Limit adopted from a PRD reference while §27 and §28 remain unwritten |
| Flag branch | Both outcomes of an unresolved policy decision, tested and toggleable |

### 13.25 Frontend–Backend–Database Connection Contract

PRD §25.14 is the behavioral source. This appendix is the delivery and verification view: which work package wires each hop, and which evidence proves it.

#### 13.25.1 Connection Ownership and Proof

| Hop | Delivered by | Proven by |
|---|---|---|
| SPA build and API base URL | WP-E02-05, WP-E05-06 | CONN-AC-01, EV-47 |
| Credentialed CORS, cookie domain, and TLS | WP-E02-04, WP-E03-02 | CONN-AC-02, CONN-AC-03 |
| Session, `/auth/me`, and `/bootstrap` | WP-E03-02, WP-E03-05, WP-E03-08 | CONN-AC-03, CONN-AC-08 |
| Write transaction, audit, and response | WP-E07-04 (approval variant: WP-E08-03) | CONN-AC-04 |
| Pooled runtime and direct migration split | WP-E02-01, WP-E04-01 | CONN-AC-05, CONN-AC-06, CONN-AC-07 |
| Redis sessions, cache, and queues | WP-E02-02, WP-E03-08, WP-E12-04 | CONN-AC-08 |
| S3 upload, download, and expiry | WP-E02-03, WP-E11-01, WP-E11-05 | CONN-AC-09 |
| Deployed connection smoke | WP-E15-01, WP-E15-02, WP-E17-07 | CONN-AC-10, EV-47 |
| Query plan and performance budget | WP-E04-07, WP-E17-03 | CONN-AC-11, EV-33, EV-13 |
| Error envelope and request ID | WP-E01-03, WP-E05-06 | CONN-AC-12 |

#### 13.25.2 Connection Smoke Sequence

Run against the staging pair after every deploy and before GATE-02, GATE-07, and GATE-08.

| Step | Browser or probe action | Expected API result | Expected data effect |
|---|---|---|---|
| 1 | Load the SPA origin | `200`; hashed static assets; no API call required | None |
| 2 | `GET /sanctum/csrf-cookie` | `204`; `XSRF-TOKEN` cookie set for the shared domain | None |
| 3 | Submit login through the correct portal | `200`; session cookie set; user summary and redirect target returned | Redis session created |
| 4 | `GET /api/v1/bootstrap` | `200`; role, permissions, derived states, unread count, and step-up expiry | None |
| 5 | Create one application or equivalent write | `201`; request ID and resource returned | Row and audit entry committed in one transaction |
| 6 | Reload the list or detail view | `200`; the new record is present | Read comes from Neon, not a fixture |
| 7 | Read the audit view as a permitted role | `200`; one audit row names the actor, action, target, and request ID | Append-only audit confirmed |
| 8 | `POST /api/v1/auth/logout` | `204`; cookie cleared | Redis session removed; next request returns `401` |
| 9 | `GET /readyz` | `200`; database, Redis, and storage report ready | Migration and smoke gates may pass |
| 10 | Stop Redis and retry a protected request | Clear `503` or session-expired response; no silent authentication | Fail-closed behavior confirmed |

#### 13.25.3 Failure Drills

| Drill | Action | Pass condition |
|---|---|---|
| Database cold start | Idle the staging branch for 6 minutes, then request a list | Wake toast after 2.5 s; one retry; response within NEON-AC-01 |
| Wrong database host | Set the runtime DSN to the direct host | Configuration test fails before deploy |
| Pool-unsafe SQL | Attempt a session-level `SET` or temporary table on the pooled connection | Test or review rejects it; transaction pooling remains safe |
| CSRF expiry | Clear the CSRF cookie, then submit a write | One refresh and retry; second failure returns the user to login |
| Cookie domain error | Use the wrong `SESSION_DOMAIN` | Login test fails; no cross-host cookie is accepted |
| Storage failure | Revoke bucket access in staging | `/readyz` fails; upload and download return a specific error; no metadata commit |
| Error propagation | Force a `422` and a `500` | §16.10 envelope, field errors, request ID, and safe copy render; no stack trace |
| Type drift | Change a response field without regenerating types | CI fails on the OpenAPI diff and `pnpm api:types` |

#### 13.25.4 Evidence Record EV-47

| Field | Content |
|---|---|
| Evidence ID | EV-47 |
| Gate | GATE-02; extended at GATE-03 and GATE-04; re-run at GATE-07 and GATE-08 |
| Artifact | Playwright connection spec report, `/readyz` JSON, audit read-back, and the relevant CI run |
| Environment | Staging SPA and API origins with secrets redacted |
| Date and version | Commit SHA plus date |
| Verified by | Technical Lead and QA Lead |
| Result | Pass, pass with waiver, or fail |

---

## 14. Approval and Sign-Off

| Role | Name | Responsibility | Signature | Date |
|---|---|---|---|---|
| Product Owner |  | Scope, priorities, dates, gate approvals |  |  |
| Center Coordinator |  | Business rules, cycle policy, pilot readiness |  |  |
| Technical Owner |  | Architecture, estimates, delivery, rollback |  |  |
| DPO |  | Privacy, retention, security controls |  |  |
| QA Lead |  | Test coverage, UAT, evidence |  |  |
| Operations Lead |  | Environments, training, on-call, cutover |  |  |

**Sign-off rule.** The plan is approved when the Product Owner, Coordinator, and Technical Owner have signed, and the DPO has signed the privacy work items in §13.8. Any Blocking open question must be decided or explicitly waived with an expiry date before GATE-01.

**Plan status:** Draft 1.3, lean per-phase checklists with the PRD §25.14 connection contract wired into Phase 1. The next action is to confirm the re-baselined dates (OQ-24), the origin layout (OQ-25), the admin role model (IQ-04), and the missing PRD sections (IQ-01) before Phase 1 begins.

---

*End of IMP-DLL-LMSTC-001.*
