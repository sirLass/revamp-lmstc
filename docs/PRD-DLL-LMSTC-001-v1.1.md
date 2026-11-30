# DLL LMSTC Portal — Product Requirements Document

> **Document ID:** PRD-DLL-LMSTC-001  
> **Product:** DLL LMSTC Portal (Learning Management System and Training Center)  
> **Version:** 1.1.1  
> **Status:** Draft for stakeholder review  
> **Date:** 25 November 2026; connection contract added 30 November 2026  
> **Owner:** Product Management, DLL LMSTC  
> **Prepared by:** Senior Product Manager and Business Analyst  
> **Classification:** Internal — contains personal-data processing requirements

---

## Table of Contents

1. [Document Control](#1-document-control)
2. [Overview](#2-overview)
3. [Goals & Success Metrics](#3-goals--success-metrics)
4. [Scope](#4-scope)
5. [User Roles & Personas](#5-user-roles--personas)
6. [RBAC](#6-rbac)
7. [Information Architecture](#7-information-architecture)
8. [User Flows](#8-user-flows)
9. [Page/Screen Specifications](#9-pagescreen-specifications)
10. [Verification & Confirmation Modals](#10-verification--confirmation-modals)
11. [Confirmation Notices & Notifications](#11-confirmation-notices--notifications)
12. [Functional Requirements](#12-functional-requirements)
13. [Business Rules & Validation Rules](#13-business-rules--validation-rules)
14. [Authentication & Session Management](#14-authentication--session-management)
15. [Data Requirements](#15-data-requirements)
16. [Edge Cases & Error Handling](#16-edge-cases--error-handling)
17. [Non-Functional Requirements](#17-non-functional-requirements)
18. [Integrations & APIs](#18-integrations--apis)
19. [Analytics & Reporting](#19-analytics--reporting)
20. [Release Plan](#20-release-plan)
21. [Risks & Mitigations](#21-risks--mitigations)
22. [Open Questions](#22-open-questions)
23. [Glossary](#23-glossary)
24. [Appendix](#24-appendix)
25. [Technical Architecture & Delivery Stack](#25-technical-architecture--delivery-stack)
26. [Database on Neon (PostgreSQL)](#26-database-on-neon-postgresql)
27. [Performance & Optimization Requirements](#27-performance--optimization-requirements)
28. [Motion & Interaction Design](#28-motion--interaction-design)

---

## 1. Document Control

### 1.1 Document Information

| Attribute | Value |
|---|---|
| Document title | DLL LMSTC Portal — Product Requirements Document |
| Document ID | PRD-DLL-LMSTC-001 |
| Product name | DLL LMSTC Portal |
| Product type | Responsive single-page application (Vue) with a stateless REST API (Laravel) |
| Primary technology | Vue 3.5 + Vite + TypeScript SPA, Laravel 13 REST API, PostgreSQL 17 on Neon, Redis 7.4, private S3-compatible object storage, pnpm 10 and Composer 2.8 |
| Primary locale | English (Philippines) |
| Primary operating context | DLL training center, Lucena City, Philippines |
| Document owner | Product Management, DLL LMSTC |
| Business owner | Center Coordinator / Administrator |
| Technical owner | Lead Developer, DLL LMSTC |
| Status | Draft for stakeholder review |
| Version | 1.1.1 |
| Date | 25 November 2026; revised 30 November 2026 |
| Review cycle | Before each major release and after any change to enrollment, DMS, or RBAC rules |
| Approvers | Center Coordinator, Operations Lead, Lead Developer, Data Protection Officer |
| Distribution | Internal product, operations, training, and engineering stakeholders only |

### 1.2 Revision History

| Version | Date | Author | Change summary |
|---|---|---|---|
| 0.1 | 18 November 2026 | Product Management | Initial discovery notes and workflow inventory |
| 0.5 | 21 November 2026 | Product Management | Added role model, page inventory, business rules, and open questions |
| 1.0 | 24 November 2026 | Product Management | Complete 24-section PRD; added acceptance criteria, modal copy, ER model, release plan, and traceability |
| 1.1 | 25 November 2026 | Product Management | Replaced the Django/Supabase stack with Vue + Laravel + Neon + Redis + S3; added Sections 25–28, A-19 to A-23, D-11 to D-14, C-11 to C-13, EC-121 to EC-125, RK-21 to RK-26, OQ-21 to OQ-27, M-21, and REAUTH error codes |
| 1.1.1 | 30 November 2026 | Product Management | Added §25.14 frontend–backend–database connection contract and CONN-AC-01 to CONN-AC-12; no change to functional scope, roles, or requirement IDs |

### 1.3 Approval Record

| Role | Name | Approval scope | Status | Date |
|---|---|---|---|---|
| Center Coordinator | To be recorded at sign-off | Business scope, enrollment policy, batch-cycle policy | Pending | — |
| Operations Lead | To be recorded at sign-off | Applicant, DMS, and document workflows | Pending | — |
| Lead Developer | To be recorded at sign-off | Feasibility, integrations, non-functional requirements | Pending | — |
| Data Protection Officer | To be recorded at sign-off | Privacy, retention, consent, access control | Pending | — |

### 1.4 Related Documents

| Document | Location | Purpose |
|---|---|---|
| Product README | `README.md` | Product overview and feature summary |
| Project Flow | `PROJECT_FLOW.txt` | Role-based operational flows |
| ERD Text Guide | `ERD_TEXT_GUIDE.txt` | Entity and relationship notes |
| Video Tutorial Script | `DOCUMENTATION/Video_Tutorial_Script.md` | End-to-end walkthrough of applicant, trainer, and admin workflows |
| API configuration | `apps/api/config/` and `apps/api/.env.example` | Authentication, session, database, Redis, mail, OAuth, and storage configuration |
| Data model | `apps/api/app/Models/` and `apps/api/database/migrations/` | Authoritative entity definitions and constraints |
| Connection contract | §25.14 | SPA, API, and database wiring, environment matrix, health checks, and CONN-AC criteria |
| Route map | `apps/web/src/routes.ts` and `apps/api/routes/api.php` | Page and API inventory |
| Enrollment validation | `apps/api/app/Services/Enrollment/` | Enrollment-window and batch-blocking behavior |
| Document validation | `apps/api/app/Services/Documents/` | File size, file type, and audit-log rules |
| Architecture decision record | `docs/adr/ADR-01-spa-sanctum.md` | SPA, Sanctum, and deployment-boundary rationale |

### 1.5 Requirement ID Conventions

| Prefix | Meaning | Example |
|---|---|---|
| `R-` | User role | `R-03` Learner/Trainee |
| `PS-` | Persona | `PS-02` First-time applicant |
| `P-` | Page or screen | `P-14` Applicant Dashboard |
| `UF-` | User flow | `UF-04` Program application |
| `M-` | Modal | `M-01` Confirm Program Enrollment |
| `N-` | Notification or message | `N-06` Maximum program limit |
| `FR-<MODULE>-###` | Functional requirement | `FR-APP-004` |
| `BR-<DOMAIN>-###` | Business rule | `BR-APP-003` |
| `VR-<AREA>-###` | Validation rule | `VR-LPF-002` |
| `NFR-<AREA>-###` | Non-functional requirement | `NFR-SEC-001` |
| `CONN-AC-##` | Connection acceptance criterion | `CONN-AC-04` |
| `EC-###` | Edge case | `EC-012` |
| `API-###` | Integration or endpoint | `API-004` |
| `SM-##` | Success metric | `SM-03` |
| `RK-##` | Risk | `RK-06` |
| `OQ-##` | Open question | `OQ-04` |
| `A-##` | Assumption | `A-03` |
| `D-##` | Dependency | `D-02` |
| `C-##` | Constraint | `C-05` |

### 1.6 Priority Definitions

| Priority | Definition | Release expectation |
|---|---|---|
| Must | Legally required, safety-critical, or blocks the core applicant-to-training lifecycle | MVP release |
| Should | Materially improves completion, accuracy, or operational efficiency; workaround exists | MVP if capacity allows, otherwise first minor release |
| Could | Valuable enhancement with limited immediate operational impact | Phase 2 |
| Won’t (this release) | Explicitly excluded from the current product boundary | Backlog or Phase 2 |

### 1.7 Reading Guide

- **Section 12** is the authoritative requirement list. Each requirement has acceptance criteria in Given/When/Then form.
- **Sections 9, 10, and 11** define the visible product: screens, modal copy, and user-facing messages.
- **Sections 13, 15, and 18** define the rules, data, and integrations that constrain implementation.
- **Section 24** contains assumptions, dependencies, constraints, the traceability matrix, and a copy deck.
- Where the current code and the intended policy differ, the requirement is stated as the intended product behavior and the discrepancy is recorded under **Risks** or **Open Questions**. No requirement silently endorses a known defect.

---

## 2. Overview

### 2.1 Product Summary

**DLL LMSTC Portal** is a role-based learning management and training-center operations platform for a publicly funded skills-training center in Lucena City, Philippines. It digitizes the complete learner lifecycle:

1. Public discovery of training programs.
2. Applicant account creation and authentication.
3. Program application and learner-profile completion.
4. Document review and approval through a Document Management System (DMS).
5. Batch, semester, and enrollment-cycle administration.
6. Trainer-led sessions, attendance, tasks, and competency tracking.
7. Certification and passer records.
8. Job recommendations and employment matching for graduates.
9. Document, reporting, audit, and support-ticket operations.

The product is a **responsive single-page application (SPA)** backed by a **stateless Laravel REST API**. It is not a native mobile app. Administrators, trainers, and applicants use the same Vue application through distinct login entry points, role-guarded routes, and dashboards; all business rules are enforced by the API, not by the client.

### 2.2 Problem Statement

The training center’s applicant-to-employment lifecycle is currently fragmented across paper forms, spreadsheets, chat messages, and manually maintained lists. This creates six recurring problems:

| Problem | Operational impact | Product response |
|---|---|---|
| Paper and spreadsheet applications | Re-keying, lost forms, slow review, inconsistent status | Digital application, learner profile, DMS checklist, and status tracking |
| Unclear enrollment windows | Applicants submit at the wrong time; staff manually explain cutoffs | Enrollment events, batch cycle, and explicit open/closed messaging |
| Manual document verification | Missing IDs, signatures, and forms discovered late | DMS completeness flags and a single review workspace |
| Attendance and competency tracking in files | Disputed records; no reliable progress view | Session-based attendance and per-competency progress calculation |
| Batch and semester transitions handled ad hoc | Students assigned to wrong batches; incomplete programs closed | Admin-controlled batch cycle with trainer semester-completion gate |
| Graduates receive generic job leads | Weak employment outcomes | Competency-based job matching with a 50% high-match threshold |

### 2.3 Product Vision

> **A single, trustworthy operating system for the training center — from first inquiry to verified completion and employment — that reduces administrative effort, protects learner data, and gives every role the exact information and actions it needs.**

### 2.4 Product Context

| Dimension | Description |
|---|---|
| Organization | DLL LMSTC — Learning Management System and Training Center |
| Location | Lucena City, Quezon, Philippines |
| Funding and mandate | Publicly funded skills training; aligned with TESDA/TWSP-style program delivery and reporting |
| Learner cost | Free to learners; no payment, checkout, or tuition module in scope |
| Primary language | English, with Filipino-language personal names and addresses |
| Regulatory context | Data Privacy Act of 2012 (RA 10173), NPC guidance, and center records-retention policy |
| Delivery model | Central web application operated by the center; applicants and trainers access remotely |
| Device context | Shared desktop computers at the center, plus personal Android and iOS browsers |
| Connectivity assumption | Intermittent mobile data; pages must remain usable on slow connections and recover cleanly from failures |

### 2.5 Users at a Glance

| Role | Primary job to be done | Frequency |
|---|---|---|
| Guest | Understand the center, browse programs, register or log in | Occasional |
| Applicant | Apply to up to two programs and complete the learner profile | During enrollment |
| Learner/Trainee | Attend training, view schedule, track competencies, download materials | Weekly |
| Passer/Alumnus | Access certificate and job recommendations | After completion |
| Trainer | Manage masterlist, sessions, attendance, competencies, documents, and tickets | Daily during a semester |
| Coordinator | Govern the center, approve applicants, manage programs, trainers, enrollment, and accounts | Daily |
| Admin Staff | Perform delegated administrative tasks | Daily |
| Employer | View/post opportunities and shortlist graduates | Phase 2 |

### 2.6 Value Proposition by Role

| Role | Value delivered | Proof point in product |
|---|---|---|
| Applicant | Clear path from interest to enrollment; no repeated form filling | One learner profile reused across applications; explicit status and correction notifications |
| Learner | Knows schedule, attendance, progress, and requirements | Dashboard with schedule, competency meters, documents, and certificate |
| Passer | Connects training to employment | Ranked job matches and saved jobs at ≥50% match |
| Trainer | One workspace for the full class | Masterlist, sessions, attendance, competencies, reports, documents, and tickets |
| Coordinator | Control without spreadsheets | DMS, applicant approvals, batch cycle, analytics, and Excel exports |
| Admin Staff | Delegated, bounded authority | Five explicit permission toggles and audited actions |
| Center | Defensible records and better outcomes | Audit logs, standardized statuses, and employment reporting |

### 2.7 Product Principles

| Principle | What it means in practice |
|---|---|
| One learner, one profile | The learner profile is created once and reused across programs; corrections are explicit and traceable. |
| State is visible | Every application, ticket, document, and batch has a named state and a next action. |
| Destructive actions require confirmation | Deleting programs, declining applications, ending a batch, and removing accounts require an explicit modal. |
| Enrollment policy is enforced in one place | The batch cycle and enrollment event determine whether an application is accepted, queued, or blocked. |
| Least privilege | Admin Staff receive only the modules granted by the Coordinator; trainers see only assigned programs. |
| No silent failure | Every failed upload, validation, or state transition produces a specific, actionable message. |
| Mobile-first resilience | Core applicant and learner tasks must work on a 360 px-wide screen and a slow 3G connection. |
| Data minimization | Collect only what is needed for TESDA-style reporting, training delivery, and employment matching. |

### 2.8 Current Capability Map

| Capability area | Current state | Product target |
|---|---|---|
| Public site | Home, About, Programs, Program Information, Contact | Consistent, accessible, content-managed public experience |
| Authentication | Applicant login, Trainer login, Coordinator login, Google OAuth, OTP reset | Predictable role routing, lockout, and session policy |
| Applications | Two-program limit, voter ID step, learner profile, DMS, approval/decline | Enforced policy, clear queue status, auditable decisions |
| Enrollment | Events, batch cycle 1→2→3, blocked state, semester gates | Reliable automated activation and explicit admin override |
| Training | Sessions, attendance, tasks, competencies | Validated records with trainer scope and learner visibility |
| Documents | Manuals, policies, LMSTC documents, audit log, bulk upload | Versioned, searchable, permissioned document repository |
| Jobs | Job posts, PhilJobNet matching, saved matches | Transparent scoring and reliable source attribution |
| Reporting | Excel exports, analytics cards, certificates | Consistent definitions and reproducible reports |
| Administration | Coordinator dashboard, five delegated permissions | Enforced permissions and complete activity audit |

### 2.9 High-Level Context Diagram

```mermaid
flowchart LR
    Guest[Guest] -->|Browse and register| Portal[DLL LMSTC Portal]
    Applicant[Applicant] -->|Apply and complete profile| Portal
    Learner[Learner] -->|Attend and track progress| Portal
    Passer[Passer] -->|Certificate and jobs| Portal
    Trainer[Trainer] -->|Sessions and competencies| Portal
    Admin[Coordinator and Admin Staff] -->|Govern operations| Portal
    Portal -->|Store records| DB[(Neon PostgreSQL)]
    Portal -->|Cache, sessions, queues| Redis[(Redis 7.4)]
    Portal -->|Store private files| S3[(S3-compatible object storage)]
    Portal -->|Send OTP and notices| Gmail[Gmail SMTP]
    Portal -->|Verify identity| Google[Google OAuth]
    Portal -->|Fetch jobs| PhilJobNet[PhilJobNet]
    Portal -->|Deploy and serve| Host[Application host: SPA + Laravel API + workers]
```

---

## 3. Goals & Success Metrics

### 3.1 Business Goals

| ID | Business goal | Why it matters | Time horizon |
|---|---|---|---|
| BG-01 | Replace paper and spreadsheet processing for applicants and trainees | Reduce lost records and re-keying | 6 months after launch |
| BG-02 | Shorten the time from application submission to decision | Improve applicant experience and seat utilization | 3 months |
| BG-03 | Enforce a consistent enrollment and batch cycle | Prevent wrong-batch assignment and premature closure | Immediately |
| BG-04 | Improve document completeness before approval | Reduce back-and-forth and DMS rework | 3 months |
| BG-05 | Give trainers a single source of truth for attendance and competencies | Defensible records and better learner feedback | 3 months |
| BG-06 | Improve employment outcomes for passers | Demonstrate training effectiveness to funders | 12 months |
| BG-07 | Protect learner personal data and demonstrate accountability | Comply with RA 10173 and funder audits | Immediately |
| BG-08 | Enable safe delegation of administrative work | Remove the Coordinator as a single point of failure | 6 months |

### 3.2 Product Goals

| ID | Product goal | Primary personas | Linked business goals |
|---|---|---|---|
| PG-01 | A first-time applicant can register, apply, and submit a complete learner profile without staff assistance | PS-01, PS-02 | BG-01, BG-02 |
| PG-02 | An applicant always knows the status of each application and the next required action | PS-02, PS-03 | BG-02 |
| PG-03 | An administrator can review, correct, approve, or decline an application from one workspace | PS-05 | BG-02, BG-04 |
| PG-04 | Enrollment and batch state transitions are explicit, gated, and auditable | PS-05, PS-06 | BG-03 |
| PG-05 | A trainer can run a session, take attendance, and update competencies in under five minutes per class | PS-04 | BG-05 |
| PG-06 | A passer can see why a job matches and save it for follow-up | PS-03 | BG-06 |
| PG-07 | Every delegated admin action is constrained by a permission toggle and recorded | PS-05, PS-06 | BG-07, BG-08 |

### 3.3 Success Metrics

Baselines marked “pre-launch” are not yet instrumented. The pilot establishes the baseline in the first 30 days; the target applies to the first full enrollment cycle after pilot.

| ID | Metric | Definition | Baseline | Target | Source | Cadence |
|---|---|---|---|---|---|---|
| SM-01 | Application completion rate | Submitted applications with a completed learner profile ÷ accounts that start an application | Pre-launch: not instrumented | ≥ 75% | Product event log | Monthly |
| SM-02 | Median time to decision | Median hours from application submission to approve/decline | Pre-launch: not instrumented | ≤ 72 hours | Application timestamps | Weekly |
| SM-03 | First-pass DMS completeness | Applications approved without a correction request ÷ all approved applications | Pre-launch: not instrumented | ≥ 80% | DMS records | Monthly |
| SM-04 | Application correction turnaround | Median hours from correction notice to resubmission | Pre-launch: not instrumented | ≤ 48 hours | Application timestamps | Weekly |
| SM-05 | Enrollment-policy incidents | Applications approved into the wrong batch or outside an open cycle per cycle | Pre-launch: unknown | 0 | Audit sample | Per cycle |
| SM-06 | Attendance capture timeliness | Sessions with attendance recorded within 24 hours of session end ÷ all sessions | Pre-launch: not instrumented | ≥ 95% | Attendance records | Weekly |
| SM-07 | Competency update currency | Enrolled learners whose competency record was updated in the last 14 days ÷ active learners | Pre-launch: not instrumented | ≥ 90% | Competency records | Weekly |
| SM-08 | Passer certificate access | Passers who viewed or downloaded their certificate within 30 days of completion | Pre-launch: not instrumented | ≥ 70% | Certificate events | Monthly |
| SM-09 | Job-match engagement | Passers who save or open at least one recommended job within 30 days | Pre-launch: not instrumented | ≥ 40% | Job events | Monthly |
| SM-10 | Support-ticket first response | Median hours from ticket creation to first staff response | Pre-launch: not instrumented | ≤ 24 hours | Ticket records | Weekly |
| SM-11 | Admin delegation coverage | Administrative tasks performed by delegated Admin Staff ÷ all administrative tasks | Pre-launch: 0% | ≥ 30% by month 6 | Audit log | Monthly |
| SM-12 | Privacy incidents | Confirmed unauthorized access or disclosure incidents per quarter | Pre-launch: unknown | 0 | Incident register | Quarterly |

### 3.4 Metric Definitions and Guardrails

| Metric area | Precise definition | Guardrail |
|---|---|---|
| Active application | A `ProgramApplication` with status `Pending`, or an `ApprovedApplicant` with status `active` | Declined, rejected, cancelled, finished, and dropped records are excluded from slot counts |
| Complete learner profile | A `Learner_Profile` linked to the user with all required personal, address, classification, privacy, signature, and ID-picture fields | An auto-created placeholder profile does not count |
| Complete DMS | `has_id_picture`, `has_learner_profile`, `has_signature`, and `has_required_documents` are all true | Manual override requires a reason and is audited |
| Attendance capture | An `Attendance` row exists for every enrolled learner for the session date | A session with zero enrolled learners is excluded |
| High match | Job match score ≥ 50.00% | Score methodology must be visible to the passer |
| First response | First `TicketResponse` or status change by a staff user | Automated acknowledgements do not count |

### 3.5 OKRs for the First Release Cycle

| Objective | Key result | Target |
|---|---|---|
| O-01 Make digital application the default | KR-01: Share of applications submitted online vs. walk-in | ≥ 70% online |
| O-01 | KR-02: Applicant-reported ease of application (post-submission survey, 5-point) | ≥ 4.0 |
| O-02 Make enrollment operations predictable | KR-03: Batch transitions completed without manual correction | 100% |
| O-02 | KR-04: Enrollment-window support tickets | ≤ 5% of applications |
| O-03 Make training records trustworthy | KR-05: Sessions with complete attendance within 24 hours | ≥ 95% |
| O-03 | KR-06: Learners with current competency records | ≥ 90% |
| O-04 Improve graduate outcomes | KR-07: Passers with a saved or opened job match | ≥ 40% |
| O-05 Protect data and delegate safely | KR-08: Confirmed privacy incidents | 0 |
| O-05 | KR-09: Admin actions with an identifiable actor | 100% |

### 3.6 Non-Goals for Measurement

- Number of page views is not a success metric; task completion is.
- Raw account registrations are not a success metric without application completion.
- Job recommendations are not measured by click volume alone; saved jobs and reported interviews are the outcome signals.
- Walk-in volume is an operational fallback, not a target.

### 3.7 Measurement Plan

| Layer | What is captured | Tool |
|---|---|---|
| Product events | Application started, submitted, corrected, approved, declined; profile submitted; ticket created; job saved; certificate downloaded | Server-side event table and structured logs |
| Record timestamps | `applied_at`, `reviewed_at`, `approved_at`, `completion_date`, `created_at`, `updated_at`, `resolved_at` | Existing database fields |
| Operational reports | Applicant list, approved list, attendance summary, competency report, document audit log | In-product reports and Excel exports |
| Qualitative feedback | Post-application micro-survey; trainer feedback at end of semester | Embedded form and coordinator review |
| Privacy-safe analytics | Aggregate counts only; no third-party advertising trackers | First-party reporting |

### 3.8 Success Review Cadence

| Forum | Frequency | Participants | Decisions |
|---|---|---|---|
| Daily operations stand-up | Daily during enrollment | Coordinator, Admin Staff, Registrar | Clear application and document queues |
| Weekly product review | Weekly | Product owner, operations lead, lead developer | Fix top friction; review SM-01, SM-02, SM-10 |
| End-of-cycle review | After each batch | Coordinator, trainers, product, DPO | Review SM-03 to SM-09; approve process changes |
| Quarterly governance review | Quarterly | Center leadership, DPO, product | Review SM-11, SM-12, risks, and roadmap |

---

## 4. Scope

### 4.1 In-Scope Capabilities for the MVP

| Capability | Included behavior | Primary roles | Priority |
|---|---|---|---|
| Public web presence | Home, About, Programs, Program Information, Contact, login selector | Guest | Must |
| Account lifecycle | Register, login, logout, role-based routing, Google OAuth, password reset via Gmail OTP | All | Must |
| Applicant onboarding | Two-program limit, application record, voter ID upload, learner profile | Applicant | Must |
| Application review | Applicant list, document checklist, mark incomplete, resubmit, approve, decline, reject | Coordinator, Admin Staff | Must |
| DMS | ID picture, learner profile, signature, required documents, final approval | Coordinator, Admin Staff | Must |
| Program management | Create, edit, archive/delete, images, competencies, job opportunities | Coordinator, Admin Staff | Must |
| Enrollment management | Enrollment and departmental events, batch cycle, batch activation, semester gates | Coordinator, Admin Staff, Trainer | Must |
| Trainer management | Create trainer accounts, assign programs, remove accounts | Coordinator, Admin Staff | Must |
| Training delivery | Sessions, schedules, tasks, attendance | Trainer, Learner | Must |
| Competency tracking | Basic, common, and core competency checklists with calculated progress | Trainer, Learner | Must |
| Documents | Manuals, policies, LMSTC documents, bulk upload, archive, audit | Trainer upload; Admin full | Must |
| Support tickets | Create, view, respond, forward, change status | Applicant, Learner, Trainer, Admin | Must |
| Jobs | Job posts, PhilJobNet search, skill matching, saved matches | Passer, Coordinator, Admin Staff | Must |
| Certification | Certificate preview and PDF download for passers | Passer, Admin | Must |
| Reporting | Applicant, approved, attendance, competency, and document exports | Trainer, Coordinator, Admin Staff | Must |
| Admin delegation | Five permission toggles | Coordinator | Must |
| Analytics | Dashboard counts, enrollment distribution, application trend, program stats | Coordinator, Admin Staff | Should |
| Walk-in processing | Create account, attach program, queue and approve walk-in applicant | Coordinator, Admin Staff | Must |
| Audit log | Admin login/logout and document actions | Coordinator | Must |

### 4.2 Explicitly Out of Scope for the MVP

| Excluded item | Rationale | Disposition |
|---|---|---|
| Employer self-service portal | Route exists but the referenced dashboard template is missing; employer workflows are not operational | Phase 2 |
| Online payments or tuition | Training is free; no financial module required | Not planned |
| Native Android or iOS applications | Responsive web is sufficient for the current operating model | Not planned |
| SMS notifications | Cost and consent management not yet established | Phase 2 candidate |
| Biometric attendance | Hardware integration not available | Not planned |
| Automatic TESDA submission | No confirmed API or file specification | Phase 2 pending integration |
| AI-based resume generation | Not required for the core employment loop | Backlog |
| Video conferencing | Center uses in-person sessions | Not planned |
| Full learning-content authoring | Existing manual and policy upload is sufficient | Not planned |
| Public job board for employers | Job posts are managed internally; PhilJobNet supplies external jobs | Phase 2 |
| Multi-center tenancy | Single-center deployment | Not planned |

### 4.3 Phase 2 Candidates

| Candidate | User value | Entry condition |
|---|---|---|
| Employer portal | Employers post jobs and shortlist passers | Employer dashboard template completed; privacy and consent model approved |
| SMS reminders | Better attendance and deadline compliance | Budget, provider, and opt-in process approved |
| TESDA export templates | Faster compliance reporting | Official file specification confirmed |
| Advanced analytics | Cohort completion, employment rate, trainer effectiveness | 2 full cycles of reliable data |
| Learner messaging | Direct trainer-to-learner communication | Moderation and retention policy approved |
| Bulk certificate issuance | Efficiency at end of semester | Certificate template and signatory workflow approved |
| Document version comparison | Stronger policy control | Document repository reaches >500 items |

### 4.4 Scope Boundaries

| Boundary | In scope | Out of scope |
|---|---|---|
| People | Applicants, learners, passers, trainers, coordinator, delegated admin staff | External employers, parents, funding-agency users |
| Learning | Attendance, tasks, competencies, manuals, certificates | Course authoring, SCORM, video hosting, assessments with automatic grading |
| Finance | None | Payments, scholarships disbursement, payroll |
| Enrollment | Batch 1–3 cycle and semester gates | Government central enrollment system integration |
| Employment | Internal job posts and PhilJobNet matching | Applicant tracking system, interviews, contracts |
| Data | Applicant, learner, training, document, ticket, and audit data | National ID verification, biometrics |
| Geography | Single center in Lucena City | Multi-branch, multi-tenant |

### 4.5 MVP Release Boundary

The MVP is complete when all of the following are true:

1. A new applicant can register, apply for up to two programs, upload a voter ID, and submit a complete learner profile on mobile and desktop.
2. An authorized administrator can review the application, mark fields incomplete, approve or decline it, and the applicant receives the correct notification.
3. An approved learner appears in the correct trainer’s masterlist with the correct batch and semester.
4. A trainer can create a session, record attendance, and update competencies, and the learner sees the results.
5. A passer can view and download a certificate and see at least one job recommendation or a clear empty state.
6. A delegated Admin Staff account cannot access a module that is toggled off.
7. All destructive actions require confirmation and are attributable to an actor.

### 4.6 MoSCoW Summary

| Priority | Capabilities |
|---|---|
| Must | Public site, auth, application, learner profile, DMS, approval, enrollment events, batch cycle, trainer masterlist, sessions, attendance, competencies, documents, tickets, jobs, certificates, RBAC, audit, reports |
| Should | Analytics cards, bulk DMS review, bulk approval, walk-in queue optimization, saved job matches, event reminders, Excel import |
| Could | Rich notification preferences, certificate templates, document version comparison, employer portal, SMS |
| Won’t | Payments, native apps, biometrics, video conferencing, multi-center tenancy |

### 4.7 Scope Assumptions

| ID | Assumption | Impact if false |
|---|---|---|
| A-01 | The center operates a single training site in Lucena City. | Multi-site data scoping and reporting would be required. |
| A-02 | Training is free to learners. | Payment, refund, and receipt workflows would enter scope. |
| A-03 | Batch progression is strictly Batch 1 → 2 → 3 → blocked until the Coordinator opens Batch 1. | Batch model and UI would need rework. |
| A-04 | Three semesters exist within each batch. | Semester model and gate logic would change. |
| A-05 | A learner may hold at most two active program slots. | Slot-limit copy, validation, and dashboards would change. |
| A-06 | All learners are at least 18 years old at application. | Guardian consent and minor safeguards would be required. |
| A-07 | The center has authority to process learner documents for training and employment matching. | Consent and lawful-basis design would change. |
| A-08 | Gmail SMTP remains the OTP delivery channel. | Alternate email provider or SMS flow required. |
| A-09 | PhilJobNet remains available for scraping/search. | Job recommendations would fall back to internal posts only. |
| A-10 | The center can appoint at least two Coordinators to avoid a single point of failure. | Continuity risk remains high. |

**v1.1 stack assumptions.** A-19 to A-23 add the Neon, Redis, S3, domain, and toolchain assumptions introduced by the fixed stack. They are recorded in the consolidated register in Section 24.1.

### 4.8 Dependencies and Constraints Summary

| ID | Type | Statement |
|---|---|---|
| D-01 | Dependency | Neon PostgreSQL (paid production plan) remains the production database, with pooled application connections and direct migration connections. |
| D-02 | Dependency | An application host with PHP 8.4, a TLS endpoint, queue workers, and the Laravel scheduler remains available. |
| D-03 | Dependency | Gmail account with app password remains available for OTP and notifications. |
| D-04 | Dependency | Google Cloud OAuth client remains configured for social login. |
| D-05 | Dependency | PhilJobNet page structure remains scrapeable or an approved API becomes available. |
| C-01 | Constraint | The product must run on the fixed Vue 3.5 + Vite + TypeScript SPA and Laravel 13 REST API stack; framework substitution is out of scope. |
| C-02 | Constraint | All timestamps are stored in UTC and displayed in Asia/Manila. |
| C-03 | Constraint | Uploaded files must be ≤10 MB and limited to approved document and image types. |
| C-04 | Constraint | The system must not expose one learner’s records to another learner. |
| C-05 | Constraint | Admin Staff authority is limited by five explicit permission toggles. |
| C-06 | Constraint | The product must remain usable on 360 px-wide screens and intermittent connectivity. |

**v1.1 stack dependencies and constraints.** D-11 to D-14 and C-11 to C-13 add the Neon, Redis, S3, single-domain, no-Supabase-feature, and pnpm-only requirements. They are recorded in Sections 24.2 and 24.3.

---

## 5. User Roles & Personas

### 5.1 Role Definitions

| ID | Role | Definition | Account creation | Login entry | Default landing |
|---|---|---|---|---|---|
| R-01 | Guest | Unauthenticated visitor | None | None | Public Home |
| R-02 | Applicant | Registered user who has not yet been approved into a program; may hold pending applications | Self-registration, Google signup, or walk-in account created by staff | Applicant Login | Applicant Home or Dashboard |
| R-03 | Learner/Trainee | User with at least one `ApprovedApplicant` or `ApprovedWalkIn` record with status `active` | Promoted from Applicant by approval | Applicant Login | Applicant Dashboard |
| R-04 | Passer/Alumnus | User with at least one `ApplicantPasser` or `WalkInPasser` record | Promoted from Learner when marked `finished` | Applicant Login | Applicant Dashboard with jobs and certificate |
| R-05 | Trainer | Staff user who is not a superuser; assigned to one or more programs | Created by Coordinator or Admin Staff with `manage_trainors` | Trainer Login or Coordinator Login | Trainer Dashboard |
| R-06 | Coordinator (Super Admin) | Primary center administrator with unrestricted authority | Created by `createsuperuser` or another Coordinator | Coordinator Login | Admin Dashboard |
| R-07 | Admin Staff (Delegated Superuser) | Administrative account with `is_superuser=True` but module access limited by `AdminPermission` toggles | Created by a Coordinator | Coordinator Login | Admin Dashboard |
| R-08 | Employer | External employer seeking graduates | Self-signup route exists but is not operational | Employer Login | Employer Dashboard (Phase 2) |

**v1.1 role implementation.** The `is_superuser` and `is_staff` labels in R-05 to R-07 describe the legacy Django baseline. In the Laravel implementation these map to the spatie roles `trainer`, `admin_staff`, and `coordinator`; see Sections 25.1 and 25.7. The role definitions, IDs, and permissions in this section do not change.

**System actor.** Automated notifications, batch activation, reminder generation, and job scraping run as the system. System-generated notifications have no human sender and must be labeled “System” in the interface.

### 5.2 Role Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Guest
    Guest --> Applicant: Register or Google signup
    Guest --> Applicant: Staff creates walk-in account
    Applicant --> Applicant: Apply and submit profile
    Applicant --> Learner: Application approved
    Learner --> Passer: Marked finished
    Learner --> Dropped: Marked dropped
    Passer --> Applicant: May apply to a second program
    Dropped --> Applicant: May apply to a new program
    Applicant --> [*]: Account deactivated or deleted
    Learner --> [*]: Account deactivated or deleted
    Passer --> [*]: Account deactivated or deleted
```

### 5.3 Personas

#### PS-01 — Maria, the First-Time Applicant

| Attribute | Detail |
|---|---|
| Snapshot | 22 years old, Lucena City, senior-high graduate, currently unemployed, applying on a mid-range Android phone |
| Goals | Find a free training program that leads to work; finish the application without visiting the center; know what to do next |
| Pains | Long forms, unclear requirements, fear of losing progress, unstable mobile data, unfamiliar government-style fields |
| Behaviors | Browses programs on mobile; screenshots requirements; asks a relative for help; abandons forms longer than 10 minutes |
| Needs | Plain-language labels, visible progress, save-and-resume behavior, clear validation, SMS-free OTP via Gmail |
| Success | Submits a complete application and learner profile in one sitting and receives an approval or correction notice |
| Quote | “Tell me exactly what you need and let me finish this on my phone.” |
| Primary role | R-02 Applicant |
| Key screens | P-01, P-03, P-04, P-07, P-08, P-11, P-13, P-15, P-16, P-17 |

#### PS-02 — Jerome, the Second-Program Applicant

| Attribute | Detail |
|---|---|
| Snapshot | 34 years old, employed as a service crew member, wants a second qualification to change careers |
| Goals | Apply to a second program without losing his first program record; see whether his schedule conflicts |
| Pains | Unsure whether the two-program limit includes completed programs; needs evening or weekend schedule information |
| Behaviors | Uses a desktop at work; compares program schedules; checks status during lunch breaks |
| Needs | Accurate slot count, schedule visibility, clear distinction between pending and approved programs |
| Success | Applies to a second program and understands exactly which two slots are occupied |
| Quote | “I already finished one course. Does that count against my two slots?” |
| Primary role | R-02 Applicant or R-04 Passer |
| Key screens | P-14, P-17, P-18 |

#### PS-03 — Ana, the Learner and Passer

| Attribute | Detail |
|---|---|
| Snapshot | 19 years old, enrolled in her first program, active on mobile, motivated by certificates and job prospects |
| Goals | Know her schedule, attendance, competency progress, and what she must complete next; get a certificate and a job lead |
| Pains | Confusing competency labels; not knowing why a job is recommended; fear that a missed session will affect completion |
| Behaviors | Checks dashboard before and after each session; downloads modules; shares certificate on social media |
| Needs | Simple progress meters, attendance history, document downloads, certificate preview, transparent match scores |
| Success | Completes all competencies, downloads a certificate, and saves at least one relevant job |
| Quote | “Show me what I’ve completed and what job I can get.” |
| Primary role | R-03 Learner, then R-04 Passer |
| Key screens | P-14, P-18 |

#### PS-04 — Ben, the Walk-In Applicant

| Attribute | Detail |
|---|---|
| Snapshot | 40 years old, limited digital access, walks into the center with a valid ID and asks staff to enroll him |
| Goals | Enroll in a program with staff assistance; receive credentials he can use later |
| Pains | No email account, low confidence with forms, may share a phone with family |
| Behaviors | Visits the center in person; relies on Admin Staff; may return for schedule and attendance questions |
| Needs | Fast staff-assisted account creation, printed or verbal credentials, simple default password change |
| Success | Leaves with a username, temporary password, queue number, and a clear next step |
| Quote | “I don’t have an email. Can the staff do it for me?” |
| Primary role | R-02 Applicant |
| Key screens | Admin Walk-in Registration modal (M-19), P-07, P-15 |

#### PS-05 — Sir Dan, the Trainer

| Attribute | Detail |
|---|---|
| Snapshot | 41 years old, handles two programs, teaches in a computer laboratory, uses a desktop at the center |
| Goals | Take attendance quickly, record competencies accurately, upload materials, and respond to trainee concerns |
| Pains | Repeating attendance for multi-day sessions; students appearing in the wrong program; unclear semester-completion gate |
| Behaviors | Works in bursts before and after class; prefers tables and bulk actions; prints reports |
| Needs | Program-scoped masterlist, one-click “mark all present,” date-specific attendance, visible semester status |
| Success | Completes attendance and competency updates for a class in under five minutes |
| Quote | “I need the list to be correct before I start marking.” |
| Primary role | R-05 Trainer |
| Key screens | P-19 to P-26 |

#### PS-06 — Grace, the Coordinator

| Attribute | Detail |
|---|---|
| Snapshot | 45 years old, accountable for enrollment, compliance, trainer performance, and funder reporting |
| Goals | Approve the right applicants quickly, keep batches correct, produce reports, and delegate work safely |
| Pains | Single point of failure; manual reconciliation of applications and documents; unclear who changed what |
| Behaviors | Works from a desktop dashboard; reviews queues in the morning; exports Excel for meetings |
| Needs | One review workspace, batch-state visibility, permission-controlled delegation, audit trail, exception alerts |
| Success | Clears the application queue daily and ends a batch only when every program is complete |
| Quote | “I need to know the state of every applicant and every batch without opening five files.” |
| Primary role | R-06 Coordinator |
| Key screens | P-27 to P-39 |

#### PS-07 — Carlo, the Delegated Admin Staff

| Attribute | Detail |
|---|---|
| Snapshot | 28 years old, administrative assistant, handles document intake and applicant follow-up |
| Goals | Do his assigned tasks without accidentally changing programs or approving applicants |
| Pains | Unclear boundaries; fear of making an irreversible change; repeated requests for Coordinator approval |
| Behaviors | Follows checklists; works quickly; asks for confirmation before destructive actions |
| Needs | Visible permission scope, disabled controls, clear denial messages, safe undo/restore where possible |
| Success | Completes document intake and applicant follow-up without needing Coordinator credentials |
| Quote | “Tell me what I’m allowed to do, and don’t let me do the rest.” |
| Primary role | R-07 Admin Staff |
| Key screens | P-28, P-30, P-33, P-35 |

#### PS-08 — Elena, the Employer (Phase 2)

| Attribute | Detail |
|---|---|
| Snapshot | 36 years old, HR officer at a local service company, seeks trained entry-level staff |
| Goals | Post openings and identify graduates with relevant competencies |
| Pains | No direct access to verified training records; relies on informal referrals |
| Behaviors | Uses email and job portals; would use a simple shortlist interface |
| Needs | Verified completion status, competency summary, consent-based contact |
| Success | Shortlists a qualified passer without accessing unnecessary personal data |
| Quote | “I need to know what they can do, not their whole life story.” |
| Primary role | R-08 Employer |
| Key screens | Employer Dashboard (not in MVP) |

### 5.4 Persona-to-Role Mapping

| Persona | Primary role | Secondary role | MVP? |
|---|---|---|---|
| PS-01 Maria | R-02 Applicant | R-03 Learner after approval | Yes |
| PS-02 Jerome | R-02 Applicant | R-04 Passer | Yes |
| PS-03 Ana | R-03 Learner | R-04 Passer | Yes |
| PS-04 Ben | R-02 Applicant | — | Yes |
| PS-05 Sir Dan | R-05 Trainer | — | Yes |
| PS-06 Grace | R-06 Coordinator | — | Yes |
| PS-07 Carlo | R-07 Admin Staff | — | Yes |
| PS-08 Elena | R-08 Employer | — | No, Phase 2 |

### 5.5 Cross-Role Needs Matrix

| Need | Guest | Applicant | Learner | Passer | Trainer | Admin Staff | Coordinator |
|---|---|---|---|---|---|---|---|
| See public programs | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Apply to a program | No | Yes | Yes, if slot available | Yes, if slot available | No | No | No |
| View own application status | No | Yes | Yes | Yes | No | No | No |
| Review applicant documents | No | No | No | No | No | If permitted | Yes |
| Approve or decline an application | No | No | No | No | No | If permitted | Yes |
| See class roster | No | No | Own cohort | Own cohort | Assigned programs | All | All |
| Record attendance | No | No | No | No | Own sessions | No | Yes, exceptional |
| Update competencies | No | No | No | No | Assigned learners | No | Yes, exceptional |
| Manage programs | No | No | No | No | No | If permitted | Yes |
| Manage enrollment cycle | No | No | No | No | Set own semester | If permitted | Yes |
| Manage admin accounts | No | No | No | No | No | No | Yes |
| View audit log | No | No | No | No | No | If permitted | Yes |

---

## 6. RBAC

### 6.1 Authority Model

The product uses three layers of authority:

| Layer | Mechanism | Scope | Notes |
|---|---|---|---|
| Django role flags | `is_superuser`, `is_staff`, `is_active` | Portal and dashboard routing | A superuser is an administrator; a staff non-superuser is a trainer |
| Module permissions | `AdminPermission` one-to-one record | Five administrative modules | Missing record defaults to all permissions for backward compatibility; this default must be replaced by explicit provisioning |
| Record ownership | Foreign keys and program assignments | Own records, assigned programs, permitted modules | Enforced in views and querysets, not only in the UI |

**Primary authority rule:** A user may perform an action only if all three conditions hold:

1. The role is allowed to access the route.
2. The role is allowed to perform the action on the module.
3. The specific record is within the user’s data scope.

**v1.1 mechanism note.** “Django role flags” and the flag names in this table are legacy labels retained to preserve the approved RBAC model. Their Laravel and spatie equivalents are defined in Section 25.1; the authority rule and the capability matrices in 6.2 to 6.5 are unchanged.

### 6.2 Role Capability Matrix — Learner-Facing Modules

Legend: **F** full within scope; **O** own records; **A** assigned records; **R** read-only; **C** create; **—** no access; **P2** Phase 2.

| Module | Guest | Applicant | Learner | Passer | Trainer | Admin Staff | Coordinator | Employer |
|---|---|---|---|---|---|---|---|---|
| Public pages | R | R | R | R | R | R | R | R |
| Registration and login | C | R | R | R | R | R | R | P2 |
| Program catalog | R | R | R | R | R | R | F | P2 |
| Program application | — | C, O | C, O | C, O | — | — | R | — |
| Learner profile | — | C, O | R, O | R, O | R, A | R | F | — |
| Application status | — | R, O | R, O | R, O | — | R, permitted | F | — |
| Class schedule | — | — | R, O | R, O | F, A | R | F | — |
| Attendance | — | — | R, O | R, O | F, A | R | F | — |
| Competencies | — | — | R, O | R, O | F, A | R | F | — |
| Modules and guidelines | — | — | R, O | R, O | C, A | F, permitted | F | — |
| Support tickets | — | C, O | C, O | C, O | R, A | R, permitted | F | — |
| Job recommendations | — | — | — | R, O | — | R | F | P2 |
| Certificate | — | — | — | R, O | — | R | F | — |
| Own profile and password | — | F, O | F, O | F, O | F, O | F, O | F, O | P2 |

### 6.3 Role Capability Matrix — Administrative Modules

| Module | Guest | Applicant | Learner | Passer | Trainer | Admin Staff | Coordinator | Employer |
|---|---|---|---|---|---|---|---|---|
| Applicant queue | — | — | — | — | — | F, if `approve_applicants` | F | — |
| DMS review | — | — | — | — | — | F, if `approve_applicants` | F | — |
| Approved applicant records | — | — | — | — | R, assigned programs | F | F | — |
| Program management | — | — | — | — | R, assigned programs | F, if `manage_programs` | F | — |
| Job post management | — | — | — | — | — | F, if `manage_programs` | F | P2 |
| Document management | — | — | — | — | C, assigned programs | F, if `manage_documents` | F | — |
| Trainer management | — | — | — | — | R, self | F, if `manage_trainors` | F | — |
| Enrollment events | — | — | — | — | R | F, if `manage_enrollments` | F | — |
| Batch cycle | — | — | — | — | Set own semester | F, if `manage_enrollments` | F | — |
| Reports and exports | — | — | — | — | R, assigned programs | F, permitted | F | — |
| Admin accounts | — | — | — | — | — | — | F | — |
| Audit log | — | — | — | — | — | R, if `manage_documents` | F | — |
| Analytics | — | — | — | — | R, assigned programs | R | F | — |

### 6.4 Delegated Admin Permission Matrix

| Permission toggle | Grants | Explicitly does not grant |
|---|---|---|
| `approve_applicants` | View applicant queue and DMS; mark fields incomplete; approve, decline, reject; bulk review and bulk approval; view applicant details and documents | Edit programs, manage trainers, manage enrollment events, manage admin accounts |
| `manage_programs` | Create, edit, delete programs; manage program images and competencies; manage job posts; view program analytics | Approve applicants, manage trainers, manage enrollment cycle |
| `manage_documents` | Upload manuals, policies, and LMSTC documents; search; download; bulk upload; archive, restore, delete; view document audit log | Approve applicants, manage programs, manage trainer accounts |
| `manage_trainors` | Create trainer accounts; assign and unassign programs; remove trainer accounts; view trainer load | Approve applicants, manage documents, manage admin accounts |
| `manage_enrollments` | Create and edit enrollment and departmental events; archive events; complete semesters; progress or end batch; open Batch 1; view batch status | Approve applicants, manage programs, manage documents, manage admin accounts |

**Default rule:** A new Admin Staff account must be created with an explicit `AdminPermission` record. The system must not rely on the legacy “no record means all permissions” fallback for new accounts. Existing accounts without a record must be audited and backfilled during the first release.

### 6.5 Action-Level Authorization

| Action | Trainer | Admin Staff | Coordinator | Additional condition |
|---|---|---|---|---|
| Create training session | Yes | No | Yes, exceptional | Trainer must be assigned to the program |
| Edit or archive session | Own sessions | No | Any session | Session must belong to trainer’s program |
| Record attendance | Own sessions | No | Any session | Learner must be in trainer’s masterlist |
| Update competency | Assigned learners | No | Any learner | Learner must be enrolled in the program |
| Mark learner finished or dropped | Assigned learners | No | Yes | Trainer must have completed the program semester |
| Upload manual or policy | Assigned programs | If `manage_documents` | Yes | File validation applies |
| Approve application | No | If `approve_applicants` | Yes | DMS checklist must be complete or override recorded |
| Decline application | No | If `approve_applicants` | Yes | Reason required |
| Create admin account | No | No | Yes | Cannot demote or delete self |
| End semester | Own assigned program | No | No | Must be on 3rd semester |
| End batch | No | If `manage_enrollments` | Yes | Every program’s trainer must have completed the semester |
| Open Batch 1 after block | No | If `manage_enrollments` | Yes | Creates or activates a Batch 1 enrollment event |
| View another user’s ticket | No | If ticket is forwarded or permitted | Yes | Trainer sees only tickets addressed to them or their trainees |

### 6.6 Route Guard Matrix

| Route pattern | Guest | Applicant | Learner/Passer | Trainer | Admin Staff | Coordinator |
|---|---|---|---|---|---|---|
| `/`, `/About/`, `/Program/`, `/Prog_Info/<id>/`, `/Contact/` | Allow | Allow | Allow | Allow | Allow | Allow |
| `/Register/`, `/Login/`, `/LoginSelect/`, `/forgot-password/` | Allow | Redirect to dashboard | Redirect | Redirect | Redirect | Redirect |
| `/Dashboard/` | Redirect to login | Allow if profile exists | Allow | Redirect to trainer dashboard | Redirect to admin dashboard | Redirect to admin dashboard |
| `/learner-form/`, `/valid-voters/<id>/` | Deny | Allow own | Allow own if incomplete | Deny | Deny | Deny |
| `/Dashboard_trainor/` | Deny | Deny | Deny | Allow | Deny | Allow read-only or redirect |
| `/Dashboard_admin/` | Deny | Deny | Deny | Deny | Allow if at least one permission | Allow |
| `/create-admin-account/`, `/update-admin-permissions/<id>/`, `/delete-admin-account/<id>/` | Deny | Deny | Deny | Deny | Deny | Allow |
| `/end-batch/`, `/api/batch-cycle/*` | Deny | Deny | Deny | Deny | Allow if `manage_enrollments` | Allow |
| `/end-semester/` | Deny | Deny | Deny | Allow own program | Deny | Deny |
| `/upload-document/`, `/archive-document/`, `/delete-document/` | Deny | Deny | Deny | Allow assigned program upload | Allow if `manage_documents` | Allow |
| `/approve-application/<id>/`, `/decline-application/`, `/mark-incomplete-fields/` | Deny | Deny | Deny | Deny | Allow if `approve_applicants` | Allow |

### 6.7 Data Scoping Rules

| Actor | Scope | Explicit exclusions |
|---|---|---|
| Applicant | Own `Applicant` record, own applications, own learner profile, own notifications, own tickets | Other applicants’ records; internal admin notes not addressed to them |
| Learner | Own profile and applications plus attendance, competencies, schedule, documents, and certificates for approved programs | Other learners’ records; other programs’ materials |
| Passer | Own learner records plus job recommendations and saved matches | Other passers’ matches |
| Trainer | Learners approved in programs assigned through `TrainerProfile.programs` or legacy `TrainerProfile.program`; sessions they created; tickets addressed to them | Unassigned programs; admin accounts; applicant DMS queue; other trainers’ sessions |
| Admin Staff | Records in modules granted by `AdminPermission`; all applicants and learners within those modules | Admin accounts; modules without a toggle; audit-log deletion |
| Coordinator | All records | None within the single-center tenant |
| Employer (P2) | Own profile, own job posts, shortlisted passers who consented | Learner documents, attendance, contact details without consent |

### 6.8 Denial Behavior

| Situation | Required behavior |
|---|---|
| Unauthenticated access to a protected page | Redirect to the correct login page with `next` preserved; after login, route to the originally requested page if permitted |
| Authenticated user accesses the wrong dashboard | Redirect to the correct dashboard, not a generic 403, unless the role has no dashboard |
| Admin Staff accesses a disabled module | Show a 403 page or return JSON `403` with the message “You do not have permission to manage this module.” Do not render the module shell |
| Trainer accesses another trainer’s session | Return 404 to avoid confirming the record exists; log the attempt |
| Applicant accesses another applicant’s record | Return 404; log the attempt with actor, target, IP, and timestamp |
| Repeated authorization failures | Rate-limit and alert the Coordinator after five failures in ten minutes from the same account |

### 6.9 Separation of Duties and Break-Glass

| Control | Requirement |
|---|---|
| Applicant approval vs. program management | The same Admin Staff account may hold both toggles, but the audit log must record the distinct actions. The Coordinator should assign them to different people when staffing permits. |
| Trainer account removal | Requires `manage_trainors`; the system must warn that the trainer’s sessions, attendance, and documents will be reassigned or retained according to the retention policy. |
| Admin account creation | Coordinator only; the new account must receive an explicit permission set and an onboarding notice. |
| Self-deletion | A Coordinator cannot delete their own account or remove their own last permission. |
| Last Coordinator | The system must prevent deactivating or deleting the last active Coordinator. |
| Break-glass | If no Coordinator can log in, an application-host administrator may create a superuser via the Django management command; the action must be recorded in the incident register within 24 hours. |

### 6.10 RBAC Acceptance Criteria

| ID | Given | When | Then |
|---|---|---|---|
| RBAC-AC-01 | An Admin Staff account has `manage_documents=false` | The user opens the Documents module | The module is not rendered and the API returns `403` with “You do not have permission to manage this module.” |
| RBAC-AC-02 | A trainer is assigned to Program A only | The trainer opens the masterlist | Only Program A learners appear; no Program B learner is returned by the API |
| RBAC-AC-03 | An applicant is logged in | The applicant requests another applicant’s profile URL | The system returns 404 and writes an authorization-failure audit entry |
| RBAC-AC-04 | A Coordinator is the only active Coordinator | The Coordinator attempts self-deletion | The action is blocked with “You cannot delete your own account.” |
| RBAC-AC-05 | An Admin Staff account has `approve_applicants=true` | The user opens the applicant queue | Approve, decline, and mark-incomplete controls are available; program and trainer controls are absent |
| RBAC-AC-06 | A trainer has not completed the program semester | The trainer attempts to mark a learner finished | The action is blocked with a message requiring semester completion first |
| RBAC-AC-07 | A user without `manage_enrollments` calls the end-batch API | The request is processed | The API returns `403` and does not change the batch cycle |
| RBAC-AC-08 | A new Admin Staff account is created | The account is saved | An explicit `AdminPermission` record exists with the selected toggles |

---

## 7. Information Architecture

### 7.1 Sitemap

```mermaid
flowchart TD
    Public[Public Site] --> Home[P-01 Home]
    Public --> About[P-02 About]
    Public --> Catalog[P-03 Programs]
    Public --> ProgramInfo[P-04 Program Information]
    Public --> Contact[P-05 Contact]

    Auth[Authentication] --> LoginSelect[P-06 Login Selector]
    Auth --> ApplicantLogin[P-07 Applicant Login]
    Auth --> Register[P-08 Registration]
    Auth --> CoordinatorLogin[P-09 Coordinator Login]
    Auth --> TrainerLogin[P-10 Trainer Login]
    Auth --> Forgot[P-11 Forgot Password]
    Forgot --> Reset[P-12 Reset Password]

    Applicant[Applicant Area] --> ApplicantHome[P-13 Applicant Home]
    Applicant --> Dashboard[P-14 Applicant Dashboard]
    Applicant --> ProfileForm[P-15 Learner Profile]
    Applicant --> VoterID[P-16 Voter ID Verification]
    Applicant --> ProgramDetail[P-17 Program Details for Applicant]
    Applicant --> Certificate[P-18 Certification]

    Trainer[Trainer Area] --> TrainerDash[P-19 Trainer Overview]
    TrainerDash --> Masterlist[P-20 Master List]
    TrainerDash --> TrainerReports[P-21 Reports]
    TrainerDash --> Schedule[P-22 Schedule]
    TrainerDash --> Competencies[P-23 Program Competencies]
    TrainerDash --> BatchSem[P-24 Batch and Semester]
    TrainerDash --> TrainerDocs[P-25 Documents]
    TrainerDash --> TrainerTickets[P-26 Support Tickets]

    Admin[Admin Area] --> AdminDash[P-27 Admin Dashboard]
    AdminDash --> Applicants[P-28 Applicant List]
    AdminDash --> Approved[P-29 Approved Applicants]
    AdminDash --> DMS[P-30 DMS Review Workspace]
    AdminDash --> Programs[P-31 Program Management]
    AdminDash --> Jobs[P-32 Job Posting]
    AdminDash --> AdminDocs[P-33 Document Management]
    AdminDash --> AdminReports[P-34 Reports and Exports]
    AdminDash --> AdminTickets[P-35 Ticket Management]
    AdminDash --> Trainers[P-36 Trainer Management]
    AdminDash --> Enrollment[P-37 Enrollment and Batch Management]
    AdminDash --> AdminAccounts[P-38 Admin Accounts]
    AdminDash --> Audit[P-39 Activity and Audit Log]
```

### 7.2 Navigation by Role

| Role | Primary navigation | Secondary navigation | Persistent actions |
|---|---|---|---|
| Guest | Home, About, Programs, Contact | Login, Register | “Apply Now” on program pages; “Login” |
| Applicant | Home, Programs, My Application, Profile | Notifications, Support, Logout | “Apply for a Program”; “Complete Profile” when incomplete |
| Learner | Dashboard, Class Schedule, Competencies, Modules and Guidelines, Documents | Notifications, Support, Logout | “View Certificate” when passed |
| Passer | Dashboard, Class Schedule, Competencies, Modules and Guidelines, Job Recommendations, Certification | Notifications, Support, Logout | “Download Certificate”; “Save Job” |
| Trainer | Overview, Master List, Reports, Schedule, Program Competencies, Batch and Semester, Documents, Support Tickets | Profile, Logout | “Create Session”; “Take Attendance”; “End Semester” when eligible |
| Admin Staff | Dashboard, Applicant Profile, Program Management, Document Management, Tickets, Trainor Management, Enrollment Management, Analytics | Reports, Audit if permitted, Logout | Contextual: “Approve”, “Decline”, “Upload” |
| Coordinator | All Admin Staff items plus Admin Accounts and full Audit | Profile, Logout | “End Batch”; “Create Admin” |

### 7.3 Content Hierarchy

| Level | Content | Owner | Example |
|---|---|---|---|
| L1 | Product area | Product | Applicant Area |
| L2 | Module | Operations lead | Application Management |
| L3 | Page or dashboard section | Module owner | Applicant List |
| L4 | Record | System of record | Application for Juan Dela Cruz |
| L5 | Action | Role with permission | Approve application |

### 7.4 Route and Page Map

| Page ID | Page name | Route | Access | Navigation location |
|---|---|---|---|---|
| P-01 | Home | `/` or `/Home/` | Public | Header logo and Home |
| P-02 | About | `/About/` | Public | Header |
| P-03 | Programs | `/Program/` | Public | Header |
| P-04 | Program Information (public) | `/Prog_Info/<int:id>/` | Public | Program card |
| P-05 | Contact | `/Contact/` | Public | Header and footer |
| P-06 | Login Selector | `/LoginSelect/` | Public | “Login” |
| P-07 | Applicant Login | `/Login/` | Public | Applicant card |
| P-08 | Registration | `/Register/` | Public | “Register” |
| P-09 | Coordinator Login | `/CoordinatorLogin/` | Public | Coordinator card |
| P-10 | Trainer Login | `/TrainorLogin/` | Public | Trainer card |
| P-11 | Forgot Password | `/forgot-password/` | Public | Login page link |
| P-12 | Reset Password | `/reset/<uidb64>/<token>/` | Public, valid token | Email link or OTP completion |
| P-13 | Applicant Home | `/Homepage_user/` | Applicant | Post-login landing if no approved program |
| P-14 | Applicant Dashboard | `/Dashboard/` | Applicant, Learner, Passer | Post-login landing and logo |
| P-15 | Learner Profile Form | `/learner-form/` | Applicant, Learner | First application or incomplete profile |
| P-16 | Voter ID Verification | `/valid-voters/<int:application_id>/` | Applicant, owner | First application without profile |
| P-17 | Program Information (applicant) | `/Prog_Info_user/<int:id>/` | Applicant, Learner, Passer | Program card |
| P-18 | Certification | `/certification/` | Passer | Dashboard sidebar |
| P-19 | Trainer Overview | `/Dashboard_trainor/` section `overview` | Trainer | Default trainer landing |
| P-20 | Trainer Master List | `/Dashboard_trainor/` section `masterlist` | Trainer | Sidebar |
| P-21 | Trainer Reports | `/Dashboard_trainor/` section `reports` | Trainer | Sidebar |
| P-22 | Trainer Schedule | `/Dashboard_trainor/` section `schedule` | Trainer | Sidebar |
| P-23 | Trainer Program Competencies | `/Dashboard_trainor/` section `task` | Trainer | Sidebar |
| P-24 | Trainer Batch and Semester | `/Dashboard_trainor/` section `clone` | Trainer | Sidebar |
| P-25 | Trainer Documents | `/Dashboard_trainor/` section `documents` | Trainer | Sidebar |
| P-26 | Trainer Support Tickets | `/Dashboard_trainor/` section `tickets` | Trainer | Sidebar |
| P-27 | Admin Dashboard and Analytics | `/Dashboard_admin/` | Admin Staff, Coordinator | Default admin landing |
| P-28 | Applicant List | `/Dashboard_admin/` section `applicants` | Admin Staff with `approve_applicants` | Sidebar |
| P-29 | Approved Applicants | `/Dashboard_admin/` section `approved` | Admin Staff, Coordinator | Sidebar |
| P-30 | DMS Review Workspace | `/Dashboard_admin/<int:application_id>/` | Admin Staff with `approve_applicants` | Applicant row action |
| P-31 | Program Management | `/Dashboard_admin/` section `programs` | Admin Staff with `manage_programs` | Sidebar |
| P-32 | Job Posting | `/Dashboard_admin/` section `jobs` | Admin Staff with `manage_programs` | Sidebar |
| P-33 | Document Management | `/Dashboard_admin/` section `documents` | Admin Staff with `manage_documents` | Sidebar |
| P-34 | Reports and Exports | `/Dashboard_admin/` section `reports` | Admin Staff, Coordinator | Sidebar |
| P-35 | Ticket Management | `/Dashboard_admin/` section `tickets` | Admin Staff, Coordinator | Sidebar |
| P-36 | Trainer Management | `/Dashboard_admin/` section `trainers` | Admin Staff with `manage_trainors` | Sidebar |
| P-37 | Enrollment and Batch Management | `/Dashboard_admin/` section `enrollment` | Admin Staff with `manage_enrollments` | Sidebar |
| P-38 | Admin Accounts | `/Dashboard_admin/` section `admins` | Coordinator | Sidebar |
| P-39 | Activity and Audit Log | `/Dashboard_admin/` section `activity` | Coordinator; Admin Staff with `manage_documents` for document logs | Sidebar |

**Route note:** Trainer and Admin modules are rendered as JavaScript-switched sections inside a single route. Deep-linking to a section is not supported in the current implementation. The target experience should support hash-based deep links such as `/Dashboard_admin/#applicants` so that notifications can open the exact record.

### 7.5 Global Layout Regions

| Region | Desktop | Tablet | Mobile |
|---|---|---|---|
| Header | Logo, primary nav, notification bell, profile menu | Logo, condensed nav, profile | Logo, hamburger, notification bell |
| Sidebar | Fixed 240 px, collapsible | Collapsible rail | Off-canvas drawer |
| Content | Max width 1280 px, 24 px gutter | Fluid, 16 px gutter | Full width, 12 px gutter |
| Footer | Links, contact, privacy notice | Same | Stacked links |
| Toast region | Top-right | Top-right | Top-center, full width minus 16 px |
| Modal | Centered, max 640 px | Centered, 90% width | Bottom sheet or full-screen, scrollable |

### 7.6 Search and Filter Taxonomy

| Module | Search fields | Filters | Sort |
|---|---|---|---|
| Programs | Program name, detail, trainer name | Schedule, competency keyword | Name, newest |
| Applicant list | Name, username, email, program | Status, program, batch, application type, date | Newest, name |
| Approved applicants | Name, username, program | Program, batch, year, status | Newest, name |
| Documents | Title, description, applicant name | Type, program, batch, semester, status, year | Newest, title |
| Tickets | Ticket ID, subject, requester | Status, priority, category, recipient, forwarded | Newest, priority |
| Trainers | Name, username, email | Program, active status | Name, newest |
| Events | Title, description | Category, batch, semester, status, date range | Start date |
| Jobs | Title, company, skills | Status, program, availability | Newest, title |
| Audit log | Actor, document name, action | Action, document type, date range | Newest |

### 7.7 Cross-Linking Rules

| Source | Link target | Rule |
|---|---|---|
| Program card | P-04 or P-17 | Public users go to P-04; authenticated applicants go to P-17 |
| Notification | Relevant record | Application notice opens P-14; correction notice opens the marked-field editor; ticket notice opens the ticket detail; document notice opens P-25 or P-14 documents |
| Applicant row | P-30 | Opens the DMS workspace for that application |
| Trainer masterlist row | Learner profile drawer | Shows profile, attendance, competency, and status |
| Document row | Preview or download | Preview for PDF and images; download for DOC and DOCX |
| Passer certificate | P-18 | Certificate preview and download |
| Job match | External job URL | Opens in a new tab with `rel="noopener noreferrer"` |

### 7.8 Empty, Loading, and Error States

| Surface | Empty state | Loading state | Error state |
|---|---|---|---|
| Programs | “No programs are available at this time. Please check back soon.” | Skeleton cards | “We could not load programs. Please refresh the page.” |
| Applications | “You have not submitted any applications yet.” + “Browse Programs” | Row skeleton | “We could not load your applications. Please try again.” |
| Schedule | “No sessions are scheduled for your program yet.” | Calendar skeleton | “The schedule is temporarily unavailable.” |
| Competencies | “Competency tracking will appear once your trainer starts your program.” | Progress skeleton | “We could not load competency progress.” |
| Documents | “No documents have been uploaded for your program yet.” | List skeleton | “Documents could not be loaded. Please refresh.” |
| Job recommendations | “Job recommendations unlock after you complete a program.” or “No matching jobs found today. Check back soon.” | Ranked list skeleton | “Job recommendations are temporarily unavailable.” |
| Tickets | “You have no support tickets.” | Row skeleton | “Tickets could not be loaded.” |
| Admin applicant queue | “No applications match the selected filters.” | Table skeleton | “The applicant queue could not be loaded.” |
| Audit log | “No activity has been recorded for the selected filters.” | Table skeleton | “The audit log could not be loaded.” |

---

## 8. User Flows

### 8.1 Flow Inventory

| ID | Flow | Primary actor | Trigger | Successful outcome | Screens |
|---|---|---|---|---|---|
| UF-01 | Register and first login | Guest | Clicks Register | Applicant account created and routed to the correct landing page | P-06, P-08, P-07, P-13 |
| UF-02 | Password reset via Gmail OTP | Applicant, Trainer, Coordinator | Clicks Forgot Password | Password changed; user logs in | P-07, P-11, P-12 |
| UF-03 | Browse and apply to a program | Applicant | Clicks Apply | Pending application created; notifications sent | P-03, P-04/P-17, M-01, P-14 |
| UF-04 | Voter ID and learner profile | Applicant | First application without a profile | Voter ID stored; complete learner profile created | P-16, P-15, P-14 |
| UF-05 | Application review and correction | Admin Staff, Applicant | Application appears in queue | Applicant corrects marked fields and resubmits | P-28, P-30, M-07, M-08, P-14 |
| UF-06 | Approve application | Admin Staff, Coordinator | DMS complete | Approved applicant record created; learner appears in trainer masterlist | P-30, FR-APP-015 |
| UF-07 | Decline or reject application | Admin Staff, Coordinator | Decision to refuse | Application declined with reason or rejected; applicant notified | P-28, M-06 |
| UF-08 | Walk-in registration | Admin Staff | Walk-in applicant at center | Account, application, queue number created | P-28, M-19 |
| UF-09 | Enrollment event and batch activation | Coordinator | Creates enrollment event | Event opens applications; event close activates batch | P-37, P-27 |
| UF-10 | End semester and end batch | Trainer, Coordinator | Semester complete | Program semester completed; batch progresses when all programs complete | P-24, P-37, M-13, M-14 |
| UF-11 | Create training session | Trainer | Schedules a class | Session visible to trainer and learners | P-22, P-14 |
| UF-12 | Record attendance | Trainer | Session occurs | Attendance saved for each learner and date | P-22, M-16 |
| UF-13 | Update competencies | Trainer | Learner demonstrates competency | Competency states and percentages updated | P-23, P-14 |
| UF-14 | Mark passer and issue certificate | Trainer, Coordinator | Learner finishes all requirements | Passer record created; certificate available | P-20, M-15, P-18 |
| UF-15 | Job matching and saved jobs | Passer | Opens Job Recommendations | Ranked jobs shown; high matches saved | P-14 |
| UF-16 | Support ticket lifecycle | Applicant, Learner, Trainer, Admin | Creates or receives ticket | Ticket resolved and closed | P-14, P-26, P-35 |
| UF-17 | Document upload, download, archive | Trainer, Admin Staff | Uploads or manages a document | Document available to correct audience; audit recorded | P-25, P-33 |
| UF-18 | Create and delegate an admin account | Coordinator | Adds Admin Staff | Account with explicit permissions created | P-38 |
| UF-19 | Onboard a trainer and assign programs | Coordinator | Adds trainer | Trainer account can log in and see assigned programs | P-36 |
| UF-20 | Generate reports and exports | Trainer, Admin Staff | Requests report | Excel or PDF downloaded with correct scope | P-21, P-34 |

### 8.2 UF-01 — Register and First Login

**Preconditions:** Guest has a valid email address and is at least 18 years old.  
**Postconditions:** `Applicant` account exists; user is authenticated; user lands on P-13 or P-14 based on application state.

```mermaid
flowchart TD
    A[Open Login Selector] --> B[Choose Applicant]
    B --> C[Open Registration]
    C --> D[Enter username, email, password, confirm password]
    D --> E{Passwords match?}
    E -- No --> E1[Show N-01 Passwords do not match]
    E1 --> C
    E -- Yes --> F{Username exists?}
    F -- Yes --> F1[Show N-02 Username already exists]
    F1 --> C
    F -- No --> G{Email exists?}
    G -- Yes --> G1[Show N-03 Email already exists]
    G1 --> C
    G -- No --> H[Create account]
    H --> I[Show N-04 Account created successfully]
    I --> J[Redirect to Applicant Login]
    J --> K[Enter credentials]
    K --> L{Credentials valid?}
    L -- No --> L1[Show N-05 Invalid username or password]
    L1 --> K
    L -- Yes --> M{Has learner profile?}
    M -- No --> N[P-13 Applicant Home]
    M -- Yes --> O[P-14 Applicant Dashboard]
```

**Alternate paths:** Google signup creates the account through Laravel Socialite (Google driver) and follows the same routing rule. A walk-in account created by staff uses a temporary password and must be encouraged to change it at first login.

### 8.3 UF-02 — Password Reset via Gmail OTP

**Preconditions:** User has a registered `@gmail.com` address.  
**Postconditions:** Password is changed; all other sessions remain valid unless the security policy requires invalidation.

```mermaid
flowchart TD
    A[Open Forgot Password] --> B[Enter username]
    B --> C{Username exists?}
    C -- No --> C1[Show generic reset guidance]
    C -- Yes --> D{Email ends with gmail.com?}
    D -- No --> D1[Show N-07 Only Gmail addresses are supported]
    D -- Yes --> E[Generate 6-digit OTP]
    E --> F[Send OTP to registered Gmail]
    F --> G[Enter OTP]
    G --> H{OTP valid and under 10 minutes?}
    H -- No --> H1[Show N-08 Invalid or expired OTP]
    H1 --> G
    H -- Yes --> I[Enter new password and confirm]
    I --> J{Password valid and matching?}
    J -- No --> J1[Show validator message]
    J1 --> I
    J -- Yes --> K[Save password]
    K --> L[Show N-09 Password reset successful]
    L --> M[Redirect to Login]
```

**Security requirements:** OTP is six digits, single-use, expires after 10 minutes, and is rate-limited to three requests per 15 minutes per account and IP. The username lookup must not reveal whether an account exists in public copy.

### 8.4 UF-03 — Browse and Apply to a Program

**Preconditions:** Applicant is authenticated and has fewer than two active program slots.  
**Postconditions:** `ProgramApplication` exists with status `Pending`; admins receive a notification; applicant sees next step.

```mermaid
flowchart TD
    A[Browse Programs] --> B[Open Program Details]
    B --> C[Click Apply]
    C --> D{Blocked after Batch 3?}
    D -- Yes --> D1[Show N-10 Applications are currently blocked]
    D1 --> E[Return to Programs]
    D -- No --> F{Active slots at least 2?}
    F -- Yes --> F1[Show M-02 Maximum Program Limit Reached]
    F1 --> E
    F -- No --> G{Already applied to this program?}
    G -- Yes --> G1[Show N-11 Duplicate application]
    G1 --> E
    G -- No --> H{Open enrollment event today?}
    H -- Yes --> I[Show M-01 Confirm Program Enrollment]
    H -- No --> J{Future active enrollment event?}
    J -- No --> J1[Show N-41 Enrollment is not open]
    J1 --> E
    J -- Yes --> K["Show M-01 with queue context"]
    I --> L{Proceed?}
    K --> L
    L -- Cancel --> E
    L -- Yes --> M{Open event?}
    M -- Yes --> N[Create application for current batch]
    M -- No --> O[Create queued application for future batch]
    N --> P[Notify admins with N-42]
    O --> P
    P --> Q{Learner profile exists?}
    Q -- No --> R[Redirect to P-16 Voter ID]
    Q -- Yes --> S[Redirect to P-14 Dashboard]
```

**Business note:** Apply is enabled only when an enrollment event is open, or when a future active enrollment event exists and the application can be queued for that event’s batch. Apply is disabled when `cycle_state=application_blocked` or when no open or future active event exists, except for staff-created walk-ins. The current code queues applications outside an active window except after Batch 3; that discrepancy is recorded as **OQ-01** and **RK-01**.

### 8.5 UF-04 — Voter ID and Learner Profile

**Preconditions:** Applicant has a pending application and no learner profile.  
**Postconditions:** Voter ID image stored on the application; `Learner_Profile` linked to the user; dashboard unlocked.

```mermaid
flowchart TD
    A[Application submitted] --> B[P-16 Voter ID Verification]
    B --> C{Upload or cancel?}
    C -- Cancel --> C1[Delete pending application]
    C1 --> C2[Show N-12 Application cancelled]
    C2 --> D[Return to Programs]
    C -- Upload --> E{File present and valid?}
    E -- No --> E1[Show N-13 Please upload your Voter's ID]
    E1 --> B
    E -- Yes --> F[Save voter ID image]
    F --> G[P-15 Learner Profile Form]
    G --> H[Step 1 Personal Information]
    H --> I[Step 2 Address and Contact]
    I --> J[Step 3 Personal Circumstances]
    J --> K[Step 4 Classification and Disability]
    K --> L[Step 5 Privacy, Signature, Review]
    L --> M{Age at least 18?}
    M -- No --> M1[Show M-05 Age Requirement]
    M1 --> M2[Cancel application and return to Programs]
    M -- Yes --> N[Show M-03 Confirm Submission]
    N --> O{Confirm?}
    O -- No --> G
    O -- Yes --> P[Save profile]
    P --> Q[Show N-14 Profile submitted successfully]
    Q --> R[Redirect to P-14 Dashboard]
```

**Field validation:** Required fields are listed in Section 9.4.1. The profile is created once; subsequent edits update the same record and are audited. The course or qualification is read-only and derived from the latest approved program.

### 8.6 UF-05 — Application Review and Correction

**Preconditions:** Application is `Pending`; reviewer has `approve_applicants`.  
**Postconditions:** Application remains `Pending` with `is_under_review=true`, or is approved/declined.

```mermaid
flowchart TD
    A[Open Applicant List] --> B[Open DMS Review Workspace]
    B --> C[Verify ID picture, profile, signature, required documents]
    C --> D{Complete?}
    D -- No --> E[Open M-07 Mark Incomplete Fields]
    E --> F[Select fields and enter review notes]
    F --> G[Save review]
    G --> H[Notify applicant with marked fields]
    H --> I[Applicant opens P-14 correction notice]
    I --> J[Edit marked fields in M-08]
    J --> K[Resubmit for review]
    K --> L[Notify reviewer]
    L --> B
    D -- Yes --> M[Mark ready for approval]
    M --> N[Open approval confirmation]
    N --> O{Approve?}
    O -- Yes --> P[Create ApprovedApplicant and notify learner]
    O -- No --> Q[Open M-06 Decline Application]
```

### 8.7 UF-06 — Approve Application

**Preconditions:** Reviewer has `approve_applicants`; DMS checklist is complete or an override reason is recorded.  
**Postconditions:** `ApprovedApplicant` exists with `batch_number`, `enrollment_year`, and `enrollment_semester`; original pending application is removed from the queue; learner receives approval notification; learner appears in the assigned trainer’s masterlist.

| Step | Actor | System behavior |
|---|---|---|
| 1 | Reviewer | Opens the application and verifies the checklist |
| 2 | Reviewer | Clicks “Approve Application” and confirms |
| 3 | System | Revalidates that no duplicate approved record exists for the applicant and program |
| 4 | System | Determines current batch from `BatchCycle` and current semester from the assigned trainer’s program setting |
| 5 | System | Creates `ApprovedApplicant` with status `active`, `application_type`, batch, year, and semester |
| 6 | System | Creates notification `N-15 Application Approved` |
| 7 | System | Removes or marks the pending application as converted, preserving an audit record |
| 8 | System | Refreshes trainer masterlist and applicant dashboard |

**Exception:** If the trainer has no program-specific semester setting, use the batch cycle’s `current_semester` and record the fallback in the audit log.

### 8.8 UF-07 — Decline or Reject Application

| Step | Actor | System behavior |
|---|---|---|
| 1 | Reviewer | Opens M-06 Decline Application |
| 2 | Reviewer | Selects a reason: “Incomplete/Incorrect Info”, “Does not meet qualifications”, or “Other” |
| 3 | Reviewer | Adds free-text detail; required when “Other” is selected |
| 4 | System | Sets status `Declined`, stores `decline_reason`, and preserves the record for reporting |
| 5 | System | Sends notification `N-16 Application Declined` |
| 6 | Reviewer | May instead choose Reject, which removes the application and sends a neutral rejection notice |

**Rule:** Decline is used when the applicant should see a reason and may reapply in a future cycle. Reject is used for invalid or duplicate records and does not promise reapplication. The current code deletes on reject and retains on decline; the product must make this distinction explicit in the UI.

### 8.9 UF-08 — Walk-In Registration

**Preconditions:** Applicant is physically present; staff has `approve_applicants`.  
**Postconditions:** Applicant account, program application, walk-in record, and queue number exist.

```mermaid
flowchart TD
    A[Open Walk-in Modal] --> B[Enter full name]
    B --> C[Create account with generated username and temporary password]
    C --> D[Show credentials to staff]
    D --> E[Select program]
    E --> F[Create ProgramApplication and WalkInApplication]
    F --> G[Assign queue number]
    G --> H[Print or give queue slip]
    H --> I[Applicant completes learner profile with staff assistance]
    I --> J[Review and approve]
```

**Credential rule:** The temporary password must be displayed once, never logged, and must be changed at first login. The generated username must be unique; append a numeric suffix if needed.

### 8.10 UF-09 — Enrollment Event and Batch Activation

**Preconditions:** Coordinator or Admin Staff with `manage_enrollments`.  
**Postconditions:** Event is active; applications are accepted for the current batch; when the event ends, the batch becomes active.

```mermaid
stateDiagram-v2
    [*] --> WaitingEnrollment: Cycle created
    WaitingEnrollment --> EnrollmentActive: Enrollment event starts
    EnrollmentActive --> BatchActive: Event ends and batch activates
    BatchActive --> Semester1: Batch starts
    Semester1 --> Semester2: Semester 1 completed
    Semester2 --> Semester3: Semester 2 completed
    Semester3 --> TrimesterCompleted: Semester 3 completed
    TrimesterCompleted --> WaitingEnrollment: Next enrollment event
    BatchActive --> WaitingEnrollment: Batch 1 or 2 ends
    Semester3 --> ApplicationBlocked: Batch 3 ends
    ApplicationBlocked --> WaitingEnrollment: Coordinator opens Batch 1
```

| Step | Actor | System behavior |
|---|---|---|
| 1 | Coordinator | Creates an event with category `enrollment`, batch, semester, dates, and times |
| 2 | System | Validates title, start date, and end date |
| 3 | System | Publishes the event to applicants and admins |
| 4 | Applicant | Applies while the event is open |
| 5 | System | Assigns the current batch to each application |
| 6 | Coordinator | Allows the event to end or archives it |
| 7 | System | Detects ended events and activates the batch exactly once |
| 8 | System | Marks event `batch_activated=true` and status `completed` |

**Single activation rule:** Only one ended event may activate a batch. Additional ended events remain completed without changing the cycle.

### 8.11 UF-10 — End Semester and End Batch

**Preconditions:** Trainer is on 3rd semester for the program; Coordinator is ready to close the batch.  
**Postconditions:** Program semester is `completed`; when every program is complete, batch progresses and all trainer semester settings reset to 1st semester.

```mermaid
flowchart TD
    A[Trainer opens Batch and Semester] --> B{Active semester is 3rd?}
    B -- No --> B1[Show N-17 End Semester available only in 3rd Semester]
    B -- Yes --> C[Show M-13 End Semester]
    C --> D{Confirm?}
    D -- No --> A
    D -- Yes --> E[Mark program semester completed]
    E --> F[Coordinator opens Enrollment Management]
    F --> G{All programs completed?}
    G -- No --> G1[Show N-18 Cannot end batch: list incomplete programs]
    G1 --> F
    G -- Yes --> H[Show M-14 End Batch]
    H --> I{Confirm?}
    I -- No --> F
    I -- Yes --> J[Progress batch 1 to 2, 2 to 3, or 3 to blocked]
    J --> K[Reset all programs to 1st semester]
    K --> L[Show N-19 Batch ended successfully]
```

**Exception:** A program with no assigned trainer is treated as incomplete. The Coordinator must assign a trainer or explicitly document an exception before ending the batch.

### 8.12 UF-11 — Create Training Session

| Step | Actor | System behavior |
|---|---|---|
| 1 | Trainer | Opens Schedule and clicks “Create Session” |
| 2 | Trainer | Selects assigned program, start date, end date, start time, end time, room or lab, category, and description |
| 3 | System | Validates that the trainer is assigned to the program and that end date is not before start date |
| 4 | System | Saves `Training` with trainer, batch, semester, and enrollment year |
| 5 | System | Shows the session in the trainer schedule and in learner schedules for approved learners in that program |
| 6 | System | Sends an optional schedule notification to affected learners |

**Categories:** Activity, Examination, Workshop, Seminar.

### 8.13 UF-12 — Record Attendance

```mermaid
flowchart TD
    A[Trainer opens session] --> B[Click Take Attendance]
    B --> C[Select attendance date for multi-day session]
    C --> D[Load masterlist]
    D --> E[Mark present or missed]
    E --> F[Show M-16 Attendance Submission]
    F --> G{Confirm?}
    G -- No --> E
    G -- Yes --> H[Upsert Attendance per learner and date]
    H --> I[Recalculate present and absent counts]
    I --> J[Show N-20 Attendance saved]
    J --> K[Learner sees updated attendance]
```

**Idempotency:** Submitting attendance twice for the same session, learner, and date updates the existing record rather than creating a duplicate.

### 8.14 UF-13 — Update Competencies

| Step | Actor | System behavior |
|---|---|---|
| 1 | Trainer | Opens Program Competencies and selects a learner |
| 2 | Trainer | Checks or unchecks Basic, Common, and Core competency items |
| 3 | System | Saves the checkbox map per competency type |
| 4 | System | Recalculates type percentages and overall percentage against program totals |
| 5 | System | Updates the learner dashboard and trainer progress chart |
| 6 | System | Records the trainer and timestamp of the update |

**Calculation:** `percentage = checked items ÷ total program items × 100`, rounded to two decimals. Overall percentage uses all three types combined, not the average of the three percentages.

### 8.15 UF-14 — Mark Passer and Issue Certificate

```mermaid
flowchart TD
    A[Trainer reviews learner] --> B{All competencies complete?}
    B -- No --> B1[Show N-21 Learner has incomplete competencies]
    B1 --> A
    B -- Yes --> C[Open M-15 Confirm Completion]
    C --> D{Confirm?}
    D -- No --> A
    D -- Yes --> E[Set ApprovedApplicant status finished]
    E --> F[Create ApplicantPasser or WalkInPasser]
    F --> G[Create N-22 Program Completion notification]
    G --> H[Unlock Job Recommendations]
    H --> I[Enable certificate preview and download]
```

**Certificate rule:** Certificate data comes from the passer record, learner profile, program, completion date, and authorized signatory. A passer may download only their own certificate; admins may download for any passer.

### 8.16 UF-15 — Job Matching and Saved Jobs

| Step | Actor | System behavior |
|---|---|---|
| 1 | Passer | Opens Job Recommendations |
| 2 | System | Collects job-opportunity keywords from passed programs |
| 3 | System | Fetches or reads active job posts and PhilJobNet results |
| 4 | System | Normalizes text, singularizes tokens, and calculates keyword coverage |
| 5 | System | Ranks jobs by score; labels ≥50% as “High Match” |
| 6 | System | Saves high-match jobs to `SavedJobMatch` using the user and job URL as a unique pair |
| 7 | Passer | Opens a job in a new tab or saves it explicitly |
| 8 | System | Records the event for analytics |

**Fallback:** If PhilJobNet is unavailable, show internal active jobs and the message “External job listings are temporarily unavailable. Showing internal opportunities.”

### 8.17 UF-16 — Support Ticket Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open: Ticket created
    Open --> InProgress: Staff claims or responds
    InProgress --> Resolved: Staff resolves and adds response
    Resolved --> Closed: Requester or staff closes
    Open --> Closed: Duplicate or invalid
    InProgress --> Open: Reopened by requester
    Resolved --> InProgress: Reopened by requester
```

| Step | Actor | System behavior |
|---|---|---|
| 1 | Requester | Opens ticket form, selects category, priority, recipient, subject, description, optional attachment |
| 2 | System | Shows M-11 Confirm Ticket Submission with a review summary |
| 3 | Requester | Confirms send |
| 4 | System | Generates `TKT-YYYYMMDD-XXXX` and notifies the recipient |
| 5 | Trainer or Admin | Opens ticket, adds response, changes status |
| 6 | Trainer | May forward to admin with a note |
| 7 | System | Notifies requester of response or status change |
| 8 | Staff | Resolves and closes; `resolved_at` recorded |

### 8.18 UF-17 — Document Upload, Download, and Archive

| Step | Actor | System behavior |
|---|---|---|
| 1 | Trainer or Admin | Opens Documents and selects manual, policy, or LMSTC document |
| 2 | Actor | Enters title, description, category, program, batch, semester, version, and optional dates |
| 3 | Actor | Selects a file |
| 4 | System | Rejects files larger than 10 MB with “File size must be less than 10MB” |
| 5 | System | Rejects unapproved MIME types with “Invalid file type. Only PDF, DOC, DOCX, JPG, PNG files are allowed” |
| 6 | System | Stores the file, metadata, uploader, size, and MIME type |
| 7 | System | Writes an `upload` entry to `DocumentAuditLog` |
| 8 | System | Publishes the document to the intended program, batch, and semester audience |
| 9 | Admin | May archive, restore, or delete; each action requires confirmation and writes an audit entry |

### 8.19 UF-18 — Create and Delegate an Admin Account

| Step | Actor | System behavior |
|---|---|---|
| 1 | Coordinator | Opens Admin Accounts and clicks “Create Admin Account” |
| 2 | Coordinator | Enters username, email, first name, last name, temporary password, and permission toggles |
| 3 | System | Validates uniqueness and password policy |
| 4 | System | Creates `is_superuser=True`, `is_staff=True`, `is_active=True` |
| 5 | System | Creates an explicit `AdminPermission` record |
| 6 | System | Shows the new account once with a prompt to share credentials securely |
| 7 | Coordinator | May later edit permissions or delete the account, except self |

### 8.20 UF-19 — Onboard a Trainer and Assign Programs

| Step | Actor | System behavior |
|---|---|---|
| 1 | Coordinator | Opens Trainer Management and clicks “Register Trainer” |
| 2 | Coordinator | Enters username, email, name, temporary password, and program assignments |
| 3 | System | Creates staff non-superuser account and `TrainerProfile` |
| 4 | System | Links one or more programs through the many-to-many field |
| 5 | System | Sends welcome instructions with the Trainer Login URL |
| 6 | Trainer | Logs in and sees only assigned programs and their learners |
| 7 | Coordinator | May unassign a program or remove the trainer; removal requires confirmation and data-retention handling |

### 8.21 UF-20 — Generate Reports and Exports

| Step | Actor | System behavior |
|---|---|---|
| 1 | Trainer or Admin | Opens Reports |
| 2 | Actor | Selects report type, program, batch, semester, date range, and format |
| 3 | System | Applies the actor’s data scope |
| 4 | System | Generates the report with consistent column definitions |
| 5 | System | Streams an `.xlsx` or PDF file with a timestamped filename |
| 6 | System | Records the export event and actor |
| 7 | System | Shows a success toast with the filename |

**Report types:** Applicant list, approved applicant list, attendance summary, competency report, document inventory, ticket summary, and passer/employment report.

---

## 9. Page/Screen Specifications

### 9.1 Global Conventions

| Area | Specification |
|---|---|
| Breakpoints | Mobile <640 px; tablet 640–1023 px; desktop ≥1024 px |
| Typography | System sans-serif; minimum body size 16 px on mobile; headings scale 20/24/30/36 px |
| Color semantics | Blue = primary action; green = success/approved; amber = pending/warning; red = destructive/declined; gray = inactive/archived |
| Forms | Required fields marked with an asterisk and `required`; inline error below field; summary error at top of form |
| Submission | Submit button disabled with a spinner during POST; server-side idempotency prevents duplicate records |
| Tables | Sticky header on desktop; horizontal scroll on mobile; row action menu; empty state row |
| Modals | Escape closes non-destructive modals; destructive modals require an explicit button and do not close on backdrop click |
| Notifications | Bell with unread count; toast for transient results; persistent notice for required action |
| Accessibility | Keyboard reachable; visible focus; 4.5:1 text contrast; labels tied to inputs; modal focus trap |
| Dates | Display `Month DD, YYYY`; times display 12-hour with AM/PM; storage in UTC |
| Privacy | Mask full contact details in lists unless the viewer has a legitimate operational need |

### 9.2 Public Pages

#### P-01 — Home

| Attribute | Specification |
|---|---|
| Route | `/` and `/Home/` |
| Purpose | Establish credibility, explain the center, surface programs, and route users to register or log in |
| Users | Guest, all authenticated roles |
| Entry | Direct URL, logo, search result, social link |
| Layout | Hero with headline, subheadline, primary “Browse Programs” and secondary “Register” buttons; program highlight cards; about strip; impact statistics; contact strip; footer |
| Content fields | Hero title, hero subtitle, hero image, program cards (name, schedule, short detail, image), about summary, contact details |
| Actions | Browse Programs, Register, Login, View Program, Contact |
| States | If no programs: “No programs are available at this time. Please check back soon.” If authenticated: replace Register/Login with “Go to Dashboard” |
| Validation | None on page; outbound links must be valid |
| Responsive | Hero stacks; cards 1 column mobile, 2 tablet, 3 desktop |
| Analytics | `page_view`, `cta_browse_programs`, `cta_register`, `cta_login` |

#### P-02 — About

| Attribute | Specification |
|---|---|
| Route | `/About/` |
| Purpose | Explain the center’s mandate, history, training approach, and learner commitments |
| Users | Public |
| Layout | Page header, mission and vision, center story, training approach, staff or facility highlights, privacy commitment, CTA |
| Content fields | Heading, body sections, images, facility list, contact CTA |
| Actions | Browse Programs, Contact, Register |
| States | Static content; if an image fails, show a neutral placeholder |
| Validation | No user input |
| Responsive | Single column; images max-width 100% |
| Analytics | `page_view`, `cta_browse_programs` |

#### P-03 — Programs

| Attribute | Specification |
|---|---|
| Route | `/Program/` |
| Purpose | Let visitors compare available training programs and open details |
| Users | Public |
| Layout | Page title, search field, schedule filter, program card grid; each card shows image, name, schedule, short detail, trainer, and “View Details” |
| Fields | Search query; filter by schedule; optional competency keyword |
| Actions | Search, filter, clear filters, view details, apply |
| States | Empty: “No programs match your search.” Loading: skeleton cards. Error: “We could not load programs. Please refresh the page.” |
| Validation | Search max 100 characters; trim whitespace |
| Responsive | 1/2/3-column grid; filters collapse into a drawer on mobile |
| Analytics | `program_search`, `program_filter`, `program_view` |

#### P-04 — Program Information (Public)

| Attribute | Specification |
|---|---|
| Route | `/Prog_Info/<int:id>/` |
| Purpose | Present full program information and drive application |
| Users | Public |
| Layout | Breadcrumb, image gallery, program name, schedule, trainer, description, competency accordion (Basic, Common, Core), career opportunities, application CTA, related programs |
| Fields | Program name, detail, schedule, trainer, images, competencies, job opportunities |
| Actions | Apply Now, Back to Programs, View Image, Contact |
| States | If program not found: 404 with “The program you are looking for is no longer available.” If guest clicks Apply: redirect to P-07 with `next`. If applications are blocked: Apply disabled with N-10. If no open or future event: Apply disabled with N-41. If the slot limit is reached: M-02. If already applied: N-11. If queued: show the target batch. |
| Validation | Program ID must exist; images must have alt text |
| Responsive | Gallery becomes swipeable; competency accordion full width |
| Analytics | `program_view`, `apply_click` |

#### P-05 — Contact

| Attribute | Specification |
|---|---|
| Route | `/Contact/` |
| Purpose | Provide accurate center contact channels and location |
| Users | Public |
| Layout | Contact heading, address, phone, official email, office hours, map or directions, privacy note |
| Fields | No form in MVP; mailto and tel links |
| Actions | Send email, call, open directions, browse programs |
| States | If contact details are unavailable, show “Please visit the center during office hours.” |
| Validation | Replace all placeholder addresses such as `hello@slothui.com` with official center contacts before launch |
| Responsive | Stacked cards; tap-to-call on mobile |
| Analytics | `contact_email_click`, `contact_phone_click`, `directions_click` |

#### P-06 — Login Selector

| Attribute | Specification |
|---|---|
| Route | `/LoginSelect/` |
| Purpose | Route each user type to the correct login portal |
| Users | Public |
| Layout | Three primary cards: Applicant, Trainer, Coordinator; Employer card marked “Coming soon” |
| Fields | None |
| Actions | Select portal, return Home |
| States | Employer card disabled with tooltip “Employer access is not yet available.” |
| Validation | None |
| Responsive | Cards stack on mobile |
| Analytics | `login_portal_select` with portal name |

#### P-07 — Applicant Login

| Attribute | Specification |
|---|---|
| Route | `/Login/` |
| Purpose | Authenticate applicants, learners, and passers |
| Users | Public |
| Layout | Centered card with logo, username, password, show-password toggle, “Forgot password?”, “Create an account”, Google sign-in button |
| Fields | `username` (required), `password` (required) |
| Actions | Login, show password, forgot password, register, Google login |
| States | Invalid credentials: “Invalid username or password.” Admin account: “Admin accounts must use the Coordinator Login page. Please use the Coordinator Login to access your dashboard.” Success: “Welcome to Online DLL LMSTC” |
| Validation | Trim username; password is case-sensitive; rate-limit after five failures |
| Responsive | Full-width card with 16 px margin on mobile |
| Analytics | `login_attempt`, `login_success`, `login_failure`, `google_login_click` |

#### P-08 — Registration

| Attribute | Specification |
|---|---|
| Route | `/Register/` |
| Purpose | Create an applicant account |
| Users | Public |
| Layout | Centered card, four fields, password guidance, privacy consent, login link |
| Fields | `username` (required, 4–30 characters, letters/numbers/underscore), `email` (required, valid, unique), `password` (required, policy-compliant), `confirm_password` (required, must match), privacy consent (required) |
| Actions | Create account, show password, go to login, Google signup |
| States | “Passwords do not match.” “Username already exists. Please choose a different username.” “Email already exists. Please use a different email.” Success: “Account created successfully! You can now log in.” |
| Validation | Server-side password validators: minimum length, common-password rejection, numeric-only rejection, similarity to username/email; email normalization to lowercase |
| Responsive | Single column; password guidance collapsible |
| Analytics | `registration_start`, `registration_submit`, `registration_success`, `registration_error` with reason |

#### P-09 — Coordinator Login

| Attribute | Specification |
|---|---|
| Route | `/CoordinatorLogin/` |
| Purpose | Authenticate Coordinator and delegated Admin Staff |
| Users | Public |
| Layout | Distinct visual treatment from applicant login; username, password, forgot password, return to portal selector |
| Fields | `username`, `password` |
| Actions | Login, forgot password |
| States | Invalid: “Invalid coordinator credentials.” Trainer attempting: “Only coordinators and admin staff can access this portal. Please use the appropriate login page.” Success: “Welcome to the coordinator portal.” |
| Validation | Only `is_superuser=True` accounts may enter; inactive accounts denied |
| Responsive | Centered card |
| Analytics | `coordinator_login_attempt`, `coordinator_login_success`, `coordinator_login_failure` |

#### P-10 — Trainer Login

| Attribute | Specification |
|---|---|
| Route | `/TrainorLogin/` |
| Purpose | Authenticate trainers only |
| Users | Public |
| Layout | Trainer-branded login card; username, password, forgot password |
| Fields | `username`, `password` |
| Actions | Login, forgot password |
| States | Invalid: “Invalid trainor credentials.” Superuser: “Admin accounts must use the Coordinator Login page.” Non-staff: “Only trainors can access this portal. Please use the appropriate login page.” Success: “Welcome to the trainor portal.” |
| Validation | Requires `is_staff=True` and `is_superuser=False` |
| Responsive | Centered card |
| Analytics | `trainer_login_attempt`, `trainer_login_success`, `trainer_login_failure` |

#### P-11 — Forgot Password

| Attribute | Specification |
|---|---|
| Route | `/forgot-password/` |
| Purpose | Start the four-step reset flow |
| Users | Public |
| Layout | Stepper: Username → Gmail address confirmation → OTP → New password; progress indicator |
| Fields | `username`, masked registered Gmail, `otp` (6 digits), `new_password`, `confirm_password` |
| Actions | Send OTP, resend OTP, verify, change password, back to login |
| States | “If the account exists and uses a Gmail address, a 6-digit code has been sent.” “Invalid or expired OTP.” “Passwords do not match.” Success: “Password reset successful. You can now log in.” |
| Validation | Gmail-only; OTP 10-minute expiry; single use; three requests per 15 minutes; password validators |
| Responsive | Stepper collapses to vertical on mobile |
| Analytics | `password_reset_start`, `otp_sent`, `otp_verified`, `password_reset_success` |

#### P-12 — Reset Password

| Attribute | Specification |
|---|---|
| Route | `/reset/<uidb64>/<token>/` and OTP completion state |
| Purpose | Complete a password reset from a valid link or OTP |
| Users | Public |
| Layout | New password and confirm password; password guidance; invalid-link state |
| Fields | `new_password`, `confirm_password` |
| Actions | Save password, return to login |
| States | Invalid or expired link: “This password reset link is invalid or has expired. Please request a new one.” Success: “Password reset successful. You can now log in.” |
| Validation | Token validity; password policy; matching confirmation |
| Responsive | Centered card |
| Analytics | `password_reset_complete`, `password_reset_invalid_link` |

### 9.3 Applicant, Learner, and Passer Pages

#### P-13 — Applicant Home

| Attribute | Specification |
|---|---|
| Route | `/Homepage_user/` |
| Purpose | Landing page for an authenticated applicant who is not yet approved |
| Users | Applicant |
| Layout | Welcome header, application status summary, profile completeness card, recommended programs, next-step panel, support link |
| Fields | Read-only name, username, email, application count, profile status |
| Actions | Browse programs, continue application, complete profile, view notifications, create ticket |
| States | No application: “You have not applied to a program yet.” Profile incomplete: “Complete your learner profile to continue.” |
| Validation | None on read; actions enforce application and profile rules |
| Responsive | Cards stack; next-step panel first on mobile |
| Analytics | `applicant_home_view`, `next_step_click` |

#### P-14 — Applicant Dashboard

| Attribute | Specification |
|---|---|
| Route | `/Dashboard/` |
| Purpose | Single workspace for application status, schedule, competencies, documents, jobs, certificate, and support |
| Users | Applicant with profile, Learner, Passer |
| Entry | Login redirect, logo, notification deep link |
| Layout | Left sidebar: Dashboard, Class Schedule, Competencies, Modules & Guidelines, Job Recommendations, Certification, Document Management, Support Tickets. Top bar: notification bell, profile menu. Main area: overview cards, application cards, departmental events, program progress, semester |
| Sections | **Overview:** applications, approved programs, progress, semester, departmental events, apply CTA. **Class Schedule:** sessions filtered by program. **Competencies:** Basic, Common, Core summary and detail. **Modules & Guidelines:** manuals and policies with program filter and refresh. **Job Recommendations:** locked until passer; ranked jobs with match score. **Certification:** certificate preview and download. **Document Management:** My Profile, ID picture, signature, documents. **Support Tickets:** create, list, detail, responses |
| Fields | Application status, program name, batch, year, semester, progress %, attendance counts, competency percentages, document metadata, ticket fields |
| Actions | Apply, view program, edit profile, download document, refresh documents, save job, open job, create ticket, view ticket, download certificate, mark notification read |
| States | Locked jobs: “Job Recommendations are only available after completing a program.” No documents: “No documents have been uploaded for your program yet.” No schedule: “No sessions are scheduled yet.” |
| Validation | Apply enforces slot, duplicate, block, and enrollment rules; ticket enforces subject, description, category, priority, recipient |
| Responsive | Sidebar becomes drawer; cards 1 column; tables scroll horizontally; certificate scales to viewport |
| Analytics | `dashboard_view`, `apply_click`, `document_download`, `job_save`, `certificate_download`, `ticket_create` |

#### P-15 — Learner Profile Form

| Attribute | Specification |
|---|---|
| Route | `/learner-form/` |
| Purpose | Collect the learner’s TESDA-style profile once and reuse it across programs |
| Users | Applicant, Learner |
| Entry | First application after voter ID; profile-completion CTA; walk-in onboarding |
| Layout | Welcome modal, five-step form, progress indicator, sticky “Save and continue” and “Cancel Application” actions, review modal |
| Step 1 fields | `uli_number` (system/read-only if available), `entry_date` (required, not future) |
| Step 2 fields | `last_name` (required), `first_name` (required), `middle_name`, `extension_name`; `region` (required), `province` (required), `district`, `city` (required), `barangay` (required), `street` (required); `email` (required, valid), `contact_number` (required, PH mobile or landline format), `skills` (optional); `nationality` (default Filipino) |
| Step 3 fields | `sex` (required), `civil_status` (required), `employment_status` (required: Employed/Unemployed), `monthly_income` (required if employed), `date_hired` (required if employed, not future), `company_name` (required if employed); `birth_month`, `birth_day`, `birth_year` (required, age ≥18); `age` (calculated, read-only); birthplace region/province/city (required); `parent_guardian` (required); `permanent_address` (required) |
| Step 4 fields | Client classification checkboxes (4Ps, Agrarian Reform, Balik Probinsya, Displaced Workers, Drug Dependents, AFP/PNP KIA, AFP/PNP WIA, Farmers and Fishermen, Indigenous People, Industry Workers, Inmates and Detainees, MILF Beneficiary, Out-of-School Youth, Persons with Disability, OFW, Solo Parent, Senior Citizen, Others); `other_classification` required when Others; disability type and cause when applicable; `educational_attainment` (required); `course_or_qualification` (read-only from approved program); `scholarship_package` (optional) |
| Step 5 fields | Privacy consent checkbox (required), `id_picture` (required, JPG/PNG, ≤5 MB), `applicant_signature` (required, JPG/PNG, ≤2 MB), `applicant_name` (required), `date_accomplished` (required, not future) |
| Actions | Next, Back, Save draft, Review, Submit, Cancel Application |
| States | Underage: M-05. Incomplete: inline errors and focus on first invalid field. Success: “Profile submitted successfully.” Duplicate: update existing profile instead of creating a second |
| Validation | See VR-LPF-001 to VR-LPF-018; names uppercased; email lowercased; phone normalized; birthdate cannot be future; age computed at submission |
| Responsive | One field per row on mobile; two or three columns on desktop; progress stepper scrollable |
| Analytics | `profile_start`, `profile_step_complete`, `profile_submit`, `profile_cancel`, `profile_underage` |

#### P-16 — Voter ID Verification

| Attribute | Specification |
|---|---|
| Route | `/valid-voters/<int:application_id>/` |
| Purpose | Verify identity before the learner profile and reduce duplicate or fraudulent applications |
| Users | Applicant who owns the application |
| Layout | Explanation, accepted file guidance, upload dropzone with preview, Continue and Cancel Application buttons |
| Fields | `voter_id_image` (required, JPG/PNG/PDF, ≤10 MB) |
| Actions | Upload, replace, remove, Continue, Cancel Application |
| States | Missing file: “Please upload your Voter's ID to continue.” Cancel: “Your application for {program} has been cancelled.” |
| Validation | File required; type and size validation; malware scan if available; image must be legible |
| Responsive | Dropzone full width; camera capture allowed on mobile |
| Analytics | `voter_id_upload`, `voter_id_continue`, `voter_id_cancel` |

#### P-17 — Program Information (Applicant)

| Attribute | Specification |
|---|---|
| Route | `/Prog_Info_user/<int:id>/` |
| Purpose | Show program details and application state to an authenticated applicant |
| Users | Applicant, Learner, Passer |
| Layout | Same content as P-04 plus application status banner and role-aware CTA |
| Fields | Program details, competencies, job opportunities, applicant’s application status for this program |
| Actions | Apply, view application, back to programs, contact |
| States | Already applied: “You already applied for {program}.” Approved: “You are enrolled in this program.” Declined: show reason and reapplication guidance |
| Validation | Same as P-04 plus slot and duplicate checks |
| Responsive | Same as P-04 |
| Analytics | `program_view_authenticated`, `apply_click` |

#### P-18 — Certification

| Attribute | Specification |
|---|---|
| Route | `/certification/` |
| Purpose | Let passers preview and download a completion certificate |
| Users | Passer, Coordinator, Admin Staff |
| Layout | Certificate preview with center name, learner name, program, completion date, certificate title, signatory, verification code; download button |
| Fields | Read-only passer name, program, completion date, final progress, attendance summary, certificate number |
| Actions | Preview, download PDF, print |
| States | Not a passer: “Certificates are available after you complete a program.” No passer record: “No completion record found. Please contact the center.” |
| Validation | Only own certificate unless admin; certificate must reference an existing passer record |
| Responsive | Preview scales; download available on mobile |
| Analytics | `certificate_view`, `certificate_download` |

### 9.4 Trainer Pages

#### P-19 — Trainer Overview

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_trainor/` section `overview` |
| Purpose | Give the trainer a snapshot of assignments, active batch, semester, and required actions |
| Users | Trainer |
| Layout | Welcome header, program assignment cards, active batch and semester card, learner count, attendance summary, unread tickets, quick actions |
| Fields | Trainer name, assigned programs, active batch, active semester, semester status, learner count, sessions this week |
| Actions | Go to Master List, Create Session, Take Attendance, Open Tickets, Set Batch and Semester |
| States | No program assigned: “You have no program assignment yet. Please contact the administrator.” |
| Validation | Read-only |
| Responsive | Cards stack; quick actions become a 2×2 grid |
| Analytics | `trainer_dashboard_view`, `quick_action_click` |

#### P-20 — Trainer Master List

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_trainor/` section `masterlist` |
| Purpose | Manage the roster of approved learners in assigned programs |
| Users | Trainer |
| Layout | Program filter, search, table with learner name, program, batch, year, present, absent, competency %, status, actions; summary counts |
| Fields | Read-only learner data; status action values `active`, `finished`, `dropped` |
| Actions | View profile, take attendance, update competency, mark finished, mark dropped, export |
| States | No learners: “No approved learners are assigned to your programs yet.” |
| Validation | Only learners in assigned programs; cannot mark finished unless all competencies complete and semester completed; drop requires confirmation |
| Responsive | Table becomes cards with expandable details |
| Analytics | `masterlist_view`, `learner_profile_open`, `status_change` |

#### P-21 — Trainer Reports

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_trainor/` section `reports` |
| Purpose | Show learner performance, attendance, and competency completion |
| Users | Trainer |
| Layout | Report type selector, program and date filters, summary cards, learner performance table, competency breakdown, export button |
| Fields | Program, batch, semester, date range, learner, attendance %, competency % |
| Actions | Generate, export Excel, print |
| States | No data: “No report data is available for the selected filters.” |
| Validation | Date range cannot exceed 365 days; program must be assigned |
| Responsive | Tables scroll; summary cards stack |
| Analytics | `trainer_report_generate`, `trainer_report_export` |

#### P-22 — Trainer Schedule and Training Sessions

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_trainor/` section `schedule` |
| Purpose | Create and manage training sessions and open attendance |
| Users | Trainer |
| Layout | Calendar or list toggle, program filter, “Create Session” button, session cards with date, time, room, category, attendance status; archive panel |
| Fields | `program_name` (required), `start_date` (required), `end_date`, `task_time`, `end_time`, `room_lab` (required), `category` (required), `description`, `batch_number`, `semester`, `enrollment_year` |
| Actions | Create, edit, archive, restore, take attendance, view attendance summary |
| States | No sessions: “You have no training sessions yet. Create your first session.” Conflict: “Another session is already scheduled in this room at this time.” |
| Validation | End date ≥ start date; end time > start time; room required; category in allowed list; trainer must be assigned to program |
| Responsive | Calendar becomes agenda list on mobile; form full-screen |
| Analytics | `session_create`, `session_edit`, `session_archive`, `attendance_open` |

#### P-23 — Trainer Program Competencies

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_trainor/` section `task` |
| Purpose | Track each learner’s Basic, Common, and Core competencies |
| Users | Trainer |
| Layout | Program selector, learner list, competency checklist grouped by type, progress summary, career opportunities panel, save state indicator |
| Fields | `basic_competencies` map, `common_competencies` map, `core_competencies` map; calculated `basic_percentage`, `common_percentage`, `core_percentage`, `overall_percentage` |
| Actions | Check or uncheck competency, select all, clear all, save, export |
| States | No program: “No program assigned.” No learners: “No learners are enrolled in this program.” |
| Validation | Only learners in assigned programs; changes saved per learner; optimistic UI must reconcile with server response |
| Responsive | Checklist full width; sticky learner selector |
| Analytics | `competency_update`, `competency_bulk_update` |

#### P-24 — Trainer Batch and Semester

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_trainor/` section `clone` |
| Purpose | Set the active batch and semester for each assigned program and end the 3rd semester |
| Users | Trainer |
| Layout | Program cards with active batch, active semester, status, remark, “Set Semester” control, “End Semester” button when eligible |
| Fields | `active_batch` (1–3), `active_semester` (1–3), `semester_status` (`ongoing`, `completed`), `completed_semester`, `completed_at` |
| Actions | Set semester, end semester, view completion history |
| States | End Semester disabled outside 3rd semester: “Can only end semester when on 3rd semester.” Completed: “3rd Sem Complete.” |
| Validation | Cannot skip semesters; cannot end semester twice; only assigned program |
| Responsive | Cards stack; controls full width |
| Analytics | `semester_set`, `semester_end` |

#### P-25 — Trainer Documents

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_trainor/` section `documents` |
| Purpose | Upload and manage modules, manuals, policies, and guidelines for assigned programs |
| Users | Trainer |
| Layout | Two upload panels (Modules and Manuals; Policy and Guidelines), metadata form, file picker, uploaded document tables with filters |
| Fields | `title` (required), `description`, `document_file` (required), `category` (required), `program` (required), `batch`, `semester`, `version`, `effective_date`, `expiry_date` (policy only) |
| Actions | Upload, replace, download, archive, filter, refresh |
| States | Upload success: “Manual document ‘{title}’ uploaded successfully.” Error: size or type message. Empty: “No documents uploaded yet.” |
| Validation | ≤10 MB; PDF/DOC/DOCX/JPG/PNG; category type must match document type; program must be assigned |
| Responsive | Upload panel stacks; table scrolls |
| Analytics | `document_upload`, `document_download`, `document_archive` |

#### P-26 — Trainer Support Tickets

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_trainor/` section `tickets` |
| Purpose | Respond to trainee tickets and forward unresolved issues to admin |
| Users | Trainer |
| Layout | Filters (status, priority, category), ticket table, detail drawer with requester, subject, description, attachment, response history, response box, status selector, forward button |
| Fields | `status` (`open`, `in_progress`, `resolved`, `closed`), `trainer_response`, `response` message, forward note |
| Actions | Open, respond, change status, forward to admin, download attachment |
| States | No tickets: “No support tickets have been sent to you.” Forwarded: badge “Forwarded to Admin.” |
| Validation | Response required when resolving; forward note required; cannot forward a closed ticket |
| Responsive | Table to cards; detail full-screen |
| Analytics | `ticket_open`, `ticket_response`, `ticket_status_change`, `ticket_forward` |

### 9.5 Admin Pages

#### P-27 — Admin Dashboard and Analytics

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` |
| Purpose | Provide operational state and trends for the center |
| Users | Admin Staff, Coordinator |
| Layout | KPI cards (total applicants, pending, approved, active learners, programs, passers), enrollment distribution chart, monthly application trend, program statistics, batch status banner, recent activity, quick actions |
| Fields | Date range, program filter, batch filter, statistics values |
| Actions | Filter, refresh, open applicant queue, open enrollment, export snapshot |
| States | No data: zero cards with “No data for the selected period.” Batch blocked: prominent “Applications are blocked after Batch 3. Open Batch 1 to restart.” |
| Validation | Date range valid; filters within permitted scope |
| Responsive | KPI cards 2×2; charts stack |
| Analytics | `admin_dashboard_view`, `analytics_filter` |

#### P-28 — Applicant List

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `applicants` |
| Purpose | Review, correct, approve, decline, and export applications |
| Users | Admin Staff with `approve_applicants`, Coordinator |
| Layout | Filter bar, search, status tabs, table with applicant, program, batch, application type, submitted date, DMS status, actions; bulk selection; “Add Walk-in” button; export |
| Fields | Read-only application data; filters: status, program, batch, type, date |
| Actions | Open DMS, approve, decline, mark incomplete, bulk review, bulk approve, add walk-in, export |
| States | Empty: “No applications match the selected filters.” Bulk action with none selected: “Select at least one application.” |
| Validation | Approval requires complete DMS; decline requires reason; bulk approval revalidates each record |
| Responsive | Table to cards; filters in drawer |
| Analytics | `applicant_list_view`, `application_open`, `application_approve`, `application_decline`, `bulk_approve` |

#### P-29 — Approved Applicants

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `approved` |
| Purpose | Manage enrolled learners, status, attendance, competencies, and certificates |
| Users | Admin Staff, Coordinator |
| Layout | Filters (program, batch, year, status), search, table with learner, program, batch, year, status, attendance, competency %, actions |
| Fields | Read-only learner data; editable `status` (`active`, `finished`, `dropped`) |
| Actions | View profile, update status, download certificate, export |
| States | Empty: “No approved applicants match the selected filters.” |
| Validation | Status transition rules; certificate only for finished learners |
| Responsive | Table to cards |
| Analytics | `approved_list_view`, `approved_status_change`, `admin_certificate_download` |

#### P-30 — DMS Review Workspace

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/<int:application_id>/` |
| Purpose | Review all documents and decide an application in one place |
| Users | Admin Staff with `approve_applicants`, Coordinator |
| Layout | Applicant summary header, program and batch, checklist (ID picture, learner profile, signature, required documents), document previews, review notes, action bar (mark incomplete, decline, approve) |
| Fields | Checklist booleans, `review_notes`, `missing_documents`, `marked_fields`, `decline_reason` |
| Actions | Preview document, mark field incomplete, save review, resubmit request, approve, decline, print |
| States | Pending: “Pending Review.” Incomplete: “Incomplete — awaiting applicant correction.” Ready: “Ready for Approval.” Approved: “Approved.” |
| Validation | Cannot approve without all checklist items true unless an override reason is recorded; cannot decline without reason |
| Responsive | Preview stacks above checklist; action bar sticky at bottom |
| Analytics | `dms_open`, `dms_check`, `dms_mark_incomplete`, `dms_approve`, `dms_decline` |

#### P-31 — Program Management

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `programs` |
| Purpose | Create and maintain training programs and competencies |
| Users | Admin Staff with `manage_programs`, Coordinator |
| Layout | Program table (name, schedule, trainer, applicants, actions), “Add Program” button, add/edit modal, image manager, competency editor |
| Fields | `program_name` (required), `program_detail` (required), `program_sched` (required), `program_trainor`, `training_image`, `training_images[]`, `program_competencies` (basic, common, core, job_opportunities), `images_to_delete` |
| Actions | Add, edit, delete, upload images, delete image, view applicants |
| States | Success: “Program '{name}' has been successfully added!” Delete: M-09. Empty: “No programs have been created yet.” |
| Validation | Name, description, and schedule required; at least one competency item recommended; image type and size validated; delete blocked if active applications exist unless force-confirmed |
| Responsive | Table to cards; modal full-screen |
| Analytics | `program_create`, `program_edit`, `program_delete`, `program_image_upload` |

#### P-32 — Job Posting Management

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `jobs` |
| Purpose | Maintain internal job opportunities for passers |
| Users | Admin Staff with `manage_programs`, Coordinator |
| Layout | Tabs Active Jobs and Archived Jobs; table with title, company, program, availability, status, posted date; add/edit job modal |
| Fields | `job_title` (required), `company` (required), `address` (required), `job_description` (required), `availability` (1 Week, 2 Weeks, 1 Month, 2 Months, 3 Months), `status` (Active, Inactive), `program`, `skills` (list), `email_or_link` (required) |
| Actions | Add, edit, archive, restore, view, search |
| States | Empty: “No job posts yet.” Archived: “No archived jobs.” |
| Validation | Required fields; `email_or_link` must be a valid email or URL; availability in allowed values; skills parsed as a list |
| Responsive | Table to cards; modal scrollable |
| Analytics | `job_create`, `job_edit`, `job_archive`, `job_restore` |

#### P-33 — Document Management

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `documents` |
| Purpose | Central repository for manuals, policies, applicant profiles, and compliance documents |
| Users | Admin Staff with `manage_documents`, Coordinator |
| Layout | Tabs Documents, Report, Archived; search and filters; upload panel; bulk upload; table with title, type, program, batch, semester, version, status, uploader, date, actions; audit log drawer |
| Fields | `document_type` (applicant_profile, manual, policy), `title`, `description`, `category_id`, `program_id`, `batch`, `semester`, `version`, `effective_date`, `expiry_date`, `document_file`, `applicant_id` |
| Actions | Upload, bulk upload, search, preview, download, archive, restore, delete, bulk archive, bulk delete, view audit |
| States | Success: “Manual document ‘{title}’ uploaded successfully.” Error: size/type. Archived: “No archived documents.” |
| Validation | ≤10 MB; PDF/DOC/DOCX/JPG/PNG; category type match; delete requires confirmation and reason; audit entry for every action |
| Responsive | Filters drawer; table to cards; preview modal full-screen |
| Analytics | `document_upload`, `document_bulk_upload`, `document_search`, `document_archive`, `document_delete`, `audit_view` |

#### P-34 — Reports and Exports

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `reports` |
| Purpose | Produce operational and compliance reports |
| Users | Admin Staff, Coordinator |
| Layout | Report catalog, filters, preview table, export buttons, recent exports |
| Fields | Report type, program, batch, semester, year, status, date range, format |
| Actions | Generate, preview, export Excel, export PDF, print |
| States | No data: “No records match the selected filters.” Large export: progress indicator and email link option |
| Validation | Date range valid; export limited to 50,000 rows per file; permission scope applied |
| Responsive | Catalog stacks; preview scrolls |
| Analytics | `report_generate`, `report_export_excel`, `report_export_pdf` |

#### P-35 — Ticket Management

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `tickets` |
| Purpose | Resolve tickets forwarded by trainers or addressed to admin |
| Users | Admin Staff, Coordinator |
| Layout | Filters (status, priority, category, requester), table, detail drawer, response box, status control, forward history |
| Fields | `status`, `admin_response`, response message, internal note |
| Actions | Open, respond, change status, close, reopen, download attachment |
| States | Empty: “No tickets have been forwarded to admin.” Resolved: “Resolved on {date}.” |
| Validation | Response required to resolve; closed tickets read-only unless reopened; only forwarded or admin-addressed tickets appear |
| Responsive | Table to cards; detail full-screen |
| Analytics | `admin_ticket_open`, `admin_ticket_response`, `admin_ticket_status` |

#### P-36 — Trainer Management

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `trainers` |
| Purpose | Create trainer accounts and manage program assignments |
| Users | Admin Staff with `manage_trainors`, Coordinator |
| Layout | Trainer table (name, username, email, programs, learner count, status, actions), “Register Trainer” button, assignment modal, remove confirmation |
| Fields | `username` (required), `email` (required), `first_name`, `last_name`, `password` (temporary), `programs[]` |
| Actions | Register, edit, assign program, unassign program, remove trainer, reset password |
| States | Success: “Trainer account created successfully.” No programs: “No programs assigned.” Remove: M-18. |
| Validation | Unique username and email; password policy; at least one program recommended; cannot remove trainer with active learners without reassignment |
| Responsive | Table to cards; modal scrollable |
| Analytics | `trainer_create`, `trainer_assign`, `trainer_unassign`, `trainer_remove` |

#### P-37 — Enrollment and Batch Management

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `enrollment` |
| Purpose | Control enrollment windows, batch progression, and semester completion |
| Users | Admin Staff with `manage_enrollments`, Coordinator |
| Layout | Current cycle banner (batch, state, semester, completed semesters), “Create Event” button, active and past event lists, batch progress panel, program completion matrix, End Batch button, Open Batch 1 button when blocked, reminder status |
| Fields | Event: `title` (required), `description`, `category` (enrollment/departmental), `start_date` (required), `end_date`, `start_time`, `end_time`, `batch`, `trimester`, `status`; batch controls |
| Actions | Create, edit, archive, delete event; complete semester; end batch; open Batch 1; refresh status; send reminders |
| States | Blocked: “Applications are blocked after Batch 3. Open Batch 1 to restart.” Incomplete: “Cannot end batch. The following programs have not completed their semester: {list}.” |
| Validation | End date ≥ start date; end time > start time; one active batch cycle; batch transition only when all programs complete; no event deletion after activation without confirmation |
| Responsive | Panels stack; matrix scrolls |
| Analytics | `event_create`, `event_archive`, `batch_end`, `batch_open_1`, `semester_complete` |

#### P-38 — Admin Accounts

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `admins` |
| Purpose | Create and govern delegated Admin Staff accounts |
| Users | Coordinator only |
| Layout | Admin table (name, username, email, permissions, last login, status, actions), “Create Admin Account” button, permission editor, delete confirmation |
| Fields | `username` (required), `email`, `first_name`, `last_name`, `password` (required), `approve_applicants`, `manage_programs`, `manage_documents`, `manage_trainors`, `manage_enrollments` |
| Actions | Create, edit permissions, reset password, delete, view activity |
| States | Success: “Admin account created successfully.” Self-delete: “You cannot delete your own account.” |
| Validation | Unique username; password policy; at least one permission; cannot delete last Coordinator; explicit permission record required |
| Responsive | Table to cards; permission matrix stacks |
| Analytics | `admin_account_create`, `admin_permission_update`, `admin_account_delete` |

#### P-39 — Activity and Audit Log

| Attribute | Specification |
|---|---|
| Route | `/Dashboard_admin/` section `activity` |
| Purpose | Provide accountability for administrative and document actions |
| Users | Coordinator; Admin Staff with `manage_documents` for document audit |
| Layout | Tabs Admin Activity and Document Audit; filters (actor, action, date, document type); table with timestamp, actor, action, target, IP, reason; export |
| Fields | `action`, `performed_by`, `performed_at`, `document_type`, `document_id`, `document_name`, `reason`, `ip_address`, `user_agent`, `previous_data`, `new_data` |
| Actions | Filter, view detail, export, investigate |
| States | Empty: “No activity has been recorded for the selected filters.” |
| Validation | Read-only; no deletion; sensitive values masked |
| Responsive | Table to cards; detail drawer |
| Analytics | `audit_view`, `audit_export` |

---

## 10. Verification & Confirmation Modals

### 10.1 Modal Standards

| Standard | Requirement |
|---|---|
| Purpose | A modal is used only when the action is destructive, irreversible, legally significant, or requires review of entered data |
| Focus | Focus moves to the modal heading on open and is trapped until the modal closes |
| Escape | Escape closes informational and reversible modals; destructive modals require an explicit button |
| Backdrop | Clicking the backdrop closes reversible modals only |
| Buttons | Primary action on the right; cancel on the left; destructive primary uses red |
| Labels | Buttons name the action (“Yes, Proceed”, “Confirm Decline”, “Delete Program”) rather than “OK”; simple confirmations may use “Yes”/“No”, and acknowledgment-only modals such as M-02 use “Okay!” |
| Loading | Primary button shows a spinner and is disabled during submission |
| Errors | Errors appear inside the modal; the modal does not close on failure |
| Analytics | Every open, confirm, and cancel event is logged with modal ID and record ID |

### 10.2 Modal Catalog

| ID | Trigger | Title | Body copy | Buttons | Destructive | Result |
|---|---|---|---|---|---|---|
| M-01 | Applicant clicks Apply on a program | Confirm Program Enrollment | “You are about to enroll in the program: **{program_name}**. Would you like to proceed?” | Cancel / Yes, Proceed | No | Submits application |
| M-02 | Applicant has two active slots | Maximum Program Limit Reached | “You have reached the maximum limit of 2 program applications. You currently have **{total_programs}** program(s) in your account.” | Okay! | No | Closes; no submission |
| M-03 | Applicant reviews learner profile | Confirm Submission | Review summary of personal, address, classification, and consent data | No / Yes | No | Submits profile |
| M-04 | Applicant clicks Cancel Application | Cancel Application | “Are you sure you want to cancel your application? This will remove your application from the system and you will need to apply again.” | Keep Application / Yes, Cancel Application | Yes | Deletes pending application |
| M-05 | Applicant’s calculated age is under 18 | Age Requirement | “Applicants must be at least 18 years old to proceed. Based on the birthdate you entered, your application will be cancelled.” | Okay, Cancel Application | Yes | Cancels application |
| M-06 | Reviewer clicks Decline | Decline Application | “Are you sure you want to decline **{applicant_name}**'s application?” plus reason dropdown and textarea | Cancel / Confirm Decline | Yes | Sets status Declined and stores reason |
| M-07 | Reviewer marks incomplete | Mark Incomplete Fields | Checklist of applicant fields, review notes, and guidance to the applicant | Cancel / Save Review | No | Sets `is_under_review=true` and notifies applicant |
| M-08 | Applicant opens correction notice | Correct Marked Fields | Editable fields flagged by the reviewer, with reviewer notes | Cancel / Resubmit for Review | No | Updates profile and resubmits |
| M-09 | Admin clicks Delete Program | Delete Program | “Are you sure you want to delete this program?” “This action cannot be undone.” | Cancel / Delete Program | Yes | Deletes program if no blocking records |
| M-10 | Admin archives or deletes a document | Archive Document / Delete Document | “Are you sure you want to archive this document? It can be restored later.” or “Are you sure you want to delete this document? This action cannot be undone.” | Cancel / Archive / Delete | Yes for delete | Updates status and writes audit |
| M-11 | Requester submits ticket | Confirm Ticket Submission | “Please review the details below before sending to your trainer.” plus category, priority, recipient, subject, description, attachment | No, edit / Yes, send | No | Creates ticket |
| M-12 | Staff changes ticket status | Update Ticket Status | “Are you sure you want to update this ticket status to: **{status}**?” | Cancel / Update Status | No | Updates status and notifies requester |
| M-13 | Trainer clicks End Semester | End Semester | “Are you sure you want to end the 3rd semester? This will mark your program's semester as complete. The admin will then be able to end the batch when all programs are complete.” | Cancel / End Semester | Yes | Marks program semester completed |
| M-14 | Admin clicks End Batch | End Batch | “Are you sure you want to end the current batch? This will progress to the next batch and reset all programs to 1st semester.” | Cancel / End Batch | Yes | Progresses batch and resets semesters |
| M-15 | Trainer marks learner finished | Confirm Completion | “Are you sure **{trainee_name}** has completed all competencies?” | Cancel / Confirm Completion | Yes | Creates passer record and unlocks jobs |
| M-16 | Trainer submits attendance | Submit Attendance | “Are you sure you want to submit this attendance? This action cannot be undone.” For multi-day: “This attendance is for Day {n} of {total} ({date}). You can take attendance for other days separately.” | Cancel / Submit Attendance | No | Upserts attendance |
| M-17 | Trainer archives a session | Archive Training Session | “Are you sure you want to archive this training session?” | Cancel / Archive Session | Yes | Moves session to archive |
| M-18 | Admin removes a trainer | Remove Trainer | “Are you sure?” “This action cannot be undone.” “You are about to remove trainer: **{name}**.” “This will permanently delete the trainer account and all associated data.” | No, Cancel / Yes, Remove Trainer | Yes | Deletes or deactivates trainer per policy |
| M-19 | Admin adds a walk-in applicant | Walk-in Registration | Two-step: enter full name; select program; show generated credentials and queue number | Cancel / Create Account / Continue / Finish | No | Creates account, application, and queue entry |
| M-20 | Coordinator deletes an admin | Remove Admin Account | “Are you sure you want to delete this admin account?” | Cancel / Delete Account | Yes | Deletes account unless self or last Coordinator |
| M-21 | User performs an L3 action (end batch, reopen Batch 1, remove trainer, remove admin, change permissions) | Confirm Your Password | “For your security, confirm your password to continue. This confirmation is valid for 10 minutes.” | Cancel / Confirm Password | No | Sets a 10-minute step-up window; the original action then proceeds |

### 10.3 Modal Detail — M-01 Confirm Program Enrollment

| Attribute | Specification |
|---|---|
| Trigger | Apply button on P-04, P-14, or P-17 |
| Preconditions | User authenticated; program exists; slot and duplicate checks passed; application not blocked |
| Title | “Confirm Program Enrollment” |
| Body | “You are about to enroll in the program: **{program_name}**. Would you like to proceed?” |
| Primary | “Yes, Proceed” submits a POST to `apply_program` with CSRF token |
| Secondary | “Cancel” closes the modal and leaves the user on the current page |
| Close behavior | Escape and backdrop close; no data is changed |
| Error behavior | If server rejects, close modal and show the relevant message: block, limit, duplicate, or generic error |
| Analytics | `modal_open` with `modal_id=M-01`; `modal_confirm`; `modal_cancel` |

### 10.4 Modal Detail — M-03 Confirm Submission

| Attribute | Specification |
|---|---|
| Trigger | “Submit” on the final step of P-15 |
| Content | Review summary generated from the form: name, address, contact, sex, civil status, birthdate, age, employment, classification, education, privacy consent, signature file name |
| Primary | “Yes” calls `confirmFormSubmission()` and posts the form |
| Secondary | “No” calls `restartApplicationFromReview()` and returns to the form with data preserved |
| Validation | Review does not bypass server validation; the server revalidates every field |
| Error behavior | Modal stays open only if the client cannot submit; server errors return to the form with a summary |
| Privacy | Do not display full ID numbers, signatures, or file contents in the review summary |

### 10.5 Modal Detail — M-06 Decline Application

| Attribute | Specification |
|---|---|
| Trigger | “Decline” in P-28 or P-30 |
| Title | “Decline Application” |
| Body | “Are you sure you want to decline **{applicant_name}**'s application?” |
| Reason dropdown | “-- Choose a reason --”, “Incomplete/Incorrect Info”, “Does not meet qualifications”, “Other” |
| Textarea | Label “Reason for Decline”; placeholder “Write custom reason or select from above” |
| Validation | Reason required; when “Other” is selected, at least 20 characters of detail required |
| Primary | “Confirm Decline” |
| Secondary | “Cancel” |
| Result | Status `Declined`, `decline_reason` stored, applicant notified, record retained |
| Analytics | `application_decline` with reason category |

### 10.6 Modal Detail — M-07 Mark Incomplete Fields

| Attribute | Specification |
|---|---|
| Trigger | “Mark Incomplete” in P-30 |
| Content | Grouped checklist: Personal Information (last name, first name, middle name, birthdate, sex, civil status, contact number, email), Address (region, province, city, barangay, street), Profile (educational attainment, employment, classification, privacy consent), Documents (ID picture, signature, voter ID, required documents) |
| Notes | Reviewer notes textarea, max 1,000 characters; visible to applicant |
| Primary | “Save Review” |
| Secondary | “Cancel” |
| Result | `marked_fields` JSON set, `is_under_review=true`, `reviewed_at` set, notification N-23 sent |
| Validation | At least one field or document must be marked; notes recommended |
| Analytics | `dms_mark_incomplete` with field count |

### 10.7 Modal Detail — M-11 Confirm Ticket Submission

| Attribute | Specification |
|---|---|
| Trigger | “Send Ticket” on P-14 or P-26 |
| Title | “Confirm Ticket Submission” |
| Subtitle | “Please review the details below before sending to your trainer.” |
| Summary rows | Category, Priority, Recipient, Subject, Description, Attachment |
| Primary | “Yes, send” |
| Secondary | “No, edit” returns to the form with all values preserved |
| Validation | Subject 5–255 characters; description 20–5,000 characters; category, priority, recipient required |
| Result | Ticket created; ID `TKT-YYYYMMDD-XXXX`; requester sees success toast |
| Analytics | `ticket_submit_confirm`, `ticket_submit_cancel` |

### 10.8 Modal Detail — M-13 and M-14 Batch Gates

| Attribute | M-13 End Semester | M-14 End Batch |
|---|---|---|
| Actor | Trainer | Admin Staff with `manage_enrollments` or Coordinator |
| Precondition | Active semester is 3rd | Every program has a trainer and a completed semester |
| Blocking message | “Can only end semester when on 3rd semester” | “Cannot end batch. The following programs have not completed their semester: {list}” |
| Confirmation | “Are you sure you want to end the 3rd semester? This will mark your program's semester as complete. The admin will then be able to end the batch when all programs are complete.” | “Are you sure you want to end the current batch? This will progress to the next batch and reset all programs to 1st semester.” |
| Primary | “End Semester” | “End Batch” |
| Result | `semester_status=completed`, `completed_semester=3`, `completed_at` set | Batch 1→2, 2→3, or 3→blocked; all program semesters reset to 1 |
| Audit | Trainer, program, timestamp | Actor, old batch, new batch, timestamp |

### 10.9 Modal Accessibility and Copy Rules

| Rule | Requirement |
|---|---|
| Title | Must state the object and action, not a generic “Warning” |
| Body | Must explain the consequence in plain language, including whether the action can be undone |
| Destructive confirmation | Must repeat the object name and use a red primary button |
| Cancel | Must be available and must not submit |
| Focus | First focusable element is the heading or the safest action, never the destructive button |
| Screen reader | `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, `aria-describedby` |
| Mobile | Destructive actions require a deliberate tap; no swipe-to-confirm |
| Localization | Copy is written in simple English; Filipino translation is a Phase 2 enhancement |

### 10.10 Modal Detail — M-21 Confirm Your Password

| Attribute | Specification |
|---|---|
| Trigger | End Batch (M-14), Reopen Batch 1, Remove Trainer (M-18), Remove Admin Account (M-20), and any permission change, when the L3 step-up window is absent or older than 10 minutes |
| Preconditions | Authenticated session; actor holds the permission required by the underlying action |
| Title | “Confirm Your Password” |
| Body | “For your security, confirm your password to continue. This confirmation is valid for 10 minutes.” |
| Field | Password, `type="password"`, `autocomplete="current-password"`, required |
| Primary | “Confirm Password” submits to `POST /api/v1/auth/confirm-password`; the button is disabled and shows a spinner during the request |
| Secondary | “Cancel” closes the modal and aborts the underlying action; no state changes |
| Success | Modal closes, `auth.confirmed_at` is set server-side, and the original action is re-issued once |
| Failure | `REAUTH_INVALID` (422): inline message “That password is incorrect. Please try again.”; the modal stays open; five failures in 10 minutes trigger `AUTH_RATE_LIMITED` |
| Expiry | `REAUTH_REQUIRED` (403): inline message “Your 10-minute confirmation window has expired. Confirm your password again.”; the modal reopens with the original action preserved |
| Security | Password is never stored client-side; failed attempts are audited with actor, IP, route, and timestamp; the modal does not reveal whether the account exists because the user is already authenticated |
| Analytics | `modal_open`, `modal_confirm`, `modal_cancel`, `reauth_success`, `reauth_failure` with `modal_id=M-21` |
| Accessibility | Focus moves to the password field; Escape cancels; the error is announced with `aria-live="assertive"`; the dialog does not close on backdrop click |

---

## 11. Confirmation Notices & Notifications

### 11.1 Channel Matrix

| Channel | Use | Persistence | Opt-out |
|---|---|---|---|
| In-app toast | Immediate result of an action | 5 seconds; dismissible | Not applicable |
| In-app banner | Persistent state requiring attention (incomplete profile, blocked enrollment) | Until resolved or dismissed | Not applicable |
| Notification center | Record of application, approval, document, event, and ticket events | Until read plus retention period | Not applicable |
| Email | Account, approval, correction, and security notices | Mailbox retention | Security emails cannot be opted out |
| Modal | Destructive or review-required action | Until confirmed or cancelled | Not applicable |
| System log | Audit and diagnostics | Per retention policy | Not applicable |

### 11.2 Notification Type Registry

The notification model must accept the following canonical values. The current code emits some values that are not declared in `NOTIFICATION_TYPES`; these must be added or normalized before release.

| Type | Meaning | Typical recipient |
|---|---|---|
| `application` | Application submitted or requires correction | Applicant, Admin |
| `new_application` | A new application needs review | Admin |
| `approval` | Application approved | Applicant |
| `rejection` | Application declined or rejected | Applicant |
| `program_completion` | Program completed | Passer |
| `document` | New document or document update | Learner |
| `departmental_event` | New departmental event | Applicant, Learner |
| `event_upcoming` | Event starts within three days | Applicant, Learner, Admin |
| `event_ending` | Event ends within three days | Applicant, Learner, Admin |
| `ticket` | Ticket created, updated, or forwarded | Requester, Trainer, Admin |
| `account` | Account or permission change | Admin, Trainer |
| `system` | Maintenance, security, or policy notice | All affected users |

### 11.3 Notification Catalog

| ID | Event | Recipient | Channel | Copy | Deep link |
|---|---|---|---|---|---|
| N-01 | Passwords do not match | Applicant | Inline toast | “Passwords do not match.” | P-08 |
| N-02 | Username exists | Applicant | Inline toast | “Username already exists. Please choose a different username.” | P-08 |
| N-03 | Email exists | Applicant | Inline toast | “Email already exists. Please use a different email.” | P-08 |
| N-04 | Account created | Applicant | Toast + email | “Account created successfully! You can now log in.” | P-07 |
| N-05 | Invalid login | Any | Inline toast | “Invalid username or password.” | P-07 |
| N-06 | Maximum program limit | Applicant | Modal + toast | “You have reached the maximum limit of 2 program applications. You currently have {n} program(s) in your account.” | P-14 |
| N-07 | Non-Gmail reset | Any | Inline toast | “Password reset is available only for registered Gmail addresses. Please contact the center for assistance.” | P-11 |
| N-08 | Invalid OTP | Any | Inline toast | “Invalid or expired OTP. Please request a new code.” | P-11 |
| N-09 | Password reset successful | Any | Toast + email | “Password reset successful. You can now log in.” | P-07 |
| N-10 | Applications blocked | Applicant | Toast | “Applications are currently blocked. The enrollment cycle has completed all batches (1, 2, and 3). Please wait for the administration to open enrollment for the next cycle (Batch 1).” | P-03 |
| N-11 | Duplicate application | Applicant | Toast | “You already applied for {program_name}.” | P-14 |
| N-12 | Application cancelled | Applicant | Toast | “Your application for {program_name} has been cancelled.” | P-03 |
| N-13 | Voter ID missing | Applicant | Inline error | “Please upload your Voter's ID to continue.” | P-16 |
| N-14 | Profile submitted | Applicant | Toast | “Profile submitted successfully.” | P-14 |
| N-15 | Application approved | Applicant | Notification + email | “Congratulations! Your application for {program_name} has been approved. You are enrolled in Batch {batch}, Year {year}.” | P-14 |
| N-16 | Application declined | Applicant | Notification + email | “Thank you for your interest in {program_name}. Unfortunately, your application was not approved at this time. Reason: {reason}.” | P-14 |
| N-17 | End semester unavailable | Trainer | Inline error | “Can only end semester when on 3rd semester.” | P-24 |
| N-18 | Batch cannot end | Admin | Inline error | “Cannot end batch. The following programs have not completed their semester: {list}.” | P-37 |
| N-19 | Batch ended | Admin, Trainer | Toast + notification | “Batch ended successfully. Progressed to Batch {n}. All programs reset to 1st semester.” | P-37 |
| N-20 | Attendance saved | Trainer | Toast | “Attendance saved successfully for {date}.” | P-22 |
| N-21 | Incomplete competencies | Trainer | Inline error | “This learner still has incomplete competencies. Complete all competencies before marking as finished.” | P-23 |
| N-22 | Program completion | Passer | Notification + email | “Congratulations! You have successfully completed the {program_name} program.” | P-18 |
| N-23 | Correction requested | Applicant | Notification + email | “Your application for {program_name} requires corrections. Please review and update the following fields: {fields}. Admin notes: {notes}.” | P-14 |
| N-24 | Application resubmitted | Admin | Notification | “{applicant_name} resubmitted an application for {program_name} for review.” | P-30 |
| N-25 | New document available | Learner | Notification | “A new {document_type} is available for {program_name}: {title}.” | P-14 |
| N-26 | Document upload success | Uploader | Toast | “Manual document ‘{title}’ uploaded successfully.” / “Policy document ‘{title}’ uploaded successfully.” | P-25 or P-33 |
| N-27 | File too large | Uploader | Inline error | “File size must be less than 10MB” | P-25 or P-33 |
| N-28 | Invalid file type | Uploader | Inline error | “Invalid file type. Only PDF, DOC, DOCX, JPG, PNG files are allowed” | P-25 or P-33 |
| N-29 | Ticket created | Requester | Toast + notification | “Support ticket created successfully. Your ticket number is {ticket_id}.” | P-14 |
| N-30 | Ticket response | Requester | Notification | “Your ticket {ticket_id} has a new response from {responder}.” | P-14 |
| N-31 | Ticket forwarded | Admin | Notification | “{trainer_name} forwarded ticket {ticket_id} to admin for review.” | P-35 |
| N-32 | Admin account created | New Admin | Email | “Your DLL LMSTC admin account has been created. Username: {username}. Please change your temporary password at first login.” | P-09 |
| N-33 | Permissions updated | Admin Staff | Notification + email | “Your DLL LMSTC permissions were updated by {actor}. Current permissions: {list}.” | P-27 |
| N-34 | Trainer account created | Trainer | Email | “Your DLL LMSTC trainer account has been created. Username: {username}. Please log in at the Trainer Login page.” | P-10 |
| N-35 | Permission denied | Any | Toast or 403 page | “You do not have permission to manage this module.” | Current page |
| N-36 | Session expired | Any | Modal + redirect | “Your session has expired for your security. Please log in again.” | P-07/P-09/P-10 |
| N-37 | Generic server error | Any | Inline banner | “Something went wrong. Please try again. If the problem continues, contact support.” | Current page |
| N-38 | Event reminder | Applicant, Learner, Admin | Notification | “The event ‘{title}’ starts {relative_time}. Schedule: {date_range}.” | P-14 or P-37 |
| N-39 | Event ending soon | Applicant, Learner, Admin | Notification | “The event ‘{title}’ ends {relative_time}. Schedule: {date_range}.” | P-14 or P-37 |
| N-40 | Departmental event | Applicant, Learner | Notification | “A new departmental event ‘{title}’ is now active. Dates: {start_date} - {end_date}.” | P-14 |
| N-41 | Enrollment not open | Applicant | Banner + toast | “Applications are not open at this time. Please check the event calendar for the next enrollment schedule.” | P-03, P-14 |
| N-42 | New application received | Admin | Notification | “{applicant_name} submitted an application for {program_name}.” | P-28 |

### 11.4 Toast and Banner Rules

| Rule | Requirement |
|---|---|
| Placement | Top-right on desktop; top-center on mobile; below the header |
| Duration | Success 5 seconds; error 8 seconds or until dismissed; actionable notice persists |
| Stacking | Maximum three visible toasts; oldest dismissed first |
| Duplication | Identical message within 3 seconds is suppressed |
| Screen reader | Toast container has `aria-live="polite"`; errors use `aria-live="assertive"` |
| Color | Success green, warning amber, error red, info blue; icon plus text, never color alone |
| Action | A toast may contain one link (“View application”, “Open ticket”) |

### 11.5 Email Notification Templates

| Template | Trigger | Subject | Key content |
|---|---|---|---|
| Welcome | Registration or admin-created account | “Welcome to DLL LMSTC” | Username, login URL, temporary-password instruction if applicable, support contact |
| Application received | Application submitted | “We received your application for {program}” | Program, batch/queue status, next step (voter ID or profile), expected review time |
| Application under review | Reviewer marks incomplete | “Action needed: correct your {program} application” | Marked fields, reviewer notes, deadline, link to dashboard |
| Application approved | Approval | “Your {program} application is approved” | Batch, year, semester, start instructions, trainer assignment if available |
| Application declined | Decline | “Update on your {program} application” | Neutral decision, reason, reapplication guidance, support contact |
| Program completion | Passer created | “Congratulations on completing {program}” | Certificate link, job recommendations link, alumni next steps |
| Password reset OTP | OTP requested | “Your DLL LMSTC verification code” | Six-digit code, 10-minute expiry, “If you did not request this, ignore this email” |
| Password changed | Reset complete | “Your DLL LMSTC password was changed” | Time, IP if available, contact for unauthorized change |
| Ticket response | Staff response | “New response on ticket {ticket_id}” | Subject, response excerpt, link to ticket |

### 11.6 Notification Center Behavior

| Behavior | Requirement |
|---|---|
| Unread count | Bell displays count of `is_read=false`; count caps at “99+” |
| Mark read | Opening a notification marks it read; “Mark all as read” available |
| Filter | All / Applications / Documents / Events / Tickets |
| Pagination | 20 per page with “Load more” |
| Retention | In-app notifications retained for 24 months, then purged unless linked to an audit requirement |
| Deep link | Each notification stores a target route and record ID; if the record is gone, show “This record is no longer available.” |
| Duplicate suppression | Event reminders deduplicate by recipient, type, event title, and date window |
| Accessibility | Notification list is keyboard navigable; unread state is announced |

### 11.7 Copy and Tone Standards

| Standard | Example |
|---|---|
| Use plain English | “We could not save your profile” rather than “Persistence failure” |
| Name the object | “Your application for Cookery NC II” rather than “Your application” |
| State the consequence | “This will remove your application and you will need to apply again.” |
| Give the next step | “Please upload a clear photo of your Voter's ID.” |
| Avoid blame | “The file is too large” rather than “You uploaded the wrong file” |
| No internal codes in user copy | Do not show stack traces, model names, or database IDs |
| Consistent button verbs | “Save”, “Submit”, “Confirm”, “Delete”, “Archive”, “Restore” |

---

## 12. Functional Requirements

### 12.1 Requirement Format

Each requirement states the behavior, its priority, its acceptance criterion in Given/When/Then form, and its trace to a page, modal, rule, or metric. Requirements are testable and do not prescribe implementation details unless a constraint requires it.

### 12.2 Identity and Access Management

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-IAM-001 | A guest can register with username, email, password, and confirmation. | Must | Given a valid unique username and email, when the guest submits matching passwords that pass policy, then an Applicant account is created and a success notice is shown. | P-08, N-04 |
| FR-IAM-002 | Registration rejects duplicate usernames and emails. | Must | Given an existing username or email, when the guest submits the form, then no account is created and the specific duplicate message is shown. | P-08, N-02, N-03 |
| FR-IAM-003 | Registration enforces the password policy server-side. | Must | Given a password shorter than 8 characters or a common/numeric password, when submitted, then the account is not created and the validator message is shown. | P-08, BR-IAM-001 |
| FR-IAM-004 | Login routes each role to the correct landing page. | Must | Given valid credentials, when a superuser logs in through Coordinator Login, then the Admin Dashboard opens; when a staff non-superuser logs in through Trainer Login, then the Trainer Dashboard opens; when an applicant logs in, then P-13 or P-14 opens based on profile and approval state. | P-07, P-09, P-10, UF-01 |
| FR-IAM-005 | Each portal rejects the wrong role. | Must | Given an applicant credential at Trainer Login, when submitted, then access is denied with the trainer-portal message and no session is created. | P-09, P-10, N-35 |
| FR-IAM-006 | Google OAuth creates or links an applicant account. | Should | Given a Google identity with a verified email, when the user completes OAuth, then an Applicant account is created or linked and the user is routed by role. | P-07, API-005 |
| FR-IAM-007 | Users can log out from every portal. | Must | Given an authenticated session, when the user clicks Sign Out, then the session is terminated and the public Home page opens. | P-14, P-19, P-27 |
| FR-IAM-008 | Password reset uses a six-digit Gmail OTP with a 10-minute expiry. | Must | Given a registered Gmail address, when the user requests a reset and enters the correct OTP within 10 minutes, then the user can set a new policy-compliant password. | P-11, P-12, UF-02 |
| FR-IAM-009 | OTP requests and login attempts are rate-limited. | Must | Given more than three OTP requests in 15 minutes or five failed logins in 10 minutes, when another attempt is made, then the request is throttled and a generic retry message is shown. | P-07, P-11, NFR-SEC-004 |
| FR-IAM-010 | Sessions expire and redirect safely. | Must | Given an idle session beyond the configured limit, when the user requests a protected page, then a session-expired notice is shown and the user is redirected to the correct login with `next` preserved. | P-07, P-09, P-10, N-36 |

### 12.3 Public Content

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-PUB-001 | Public pages render without authentication. | Must | Given a guest, when the guest opens Home, About, Programs, Program Information, or Contact, then the page renders without a login prompt. | P-01 to P-05 |
| FR-PUB-002 | The program catalog lists active programs with key details. | Must | Given at least one program, when the guest opens Programs, then each program card shows name, schedule, short detail, image, and a View Details action. | P-03 |
| FR-PUB-003 | Program details show competencies and career opportunities. | Must | Given a program with competency data, when the guest opens its details, then Basic, Common, Core, and job opportunities are displayed in labeled sections. | P-04 |
| FR-PUB-004 | Contact information is official and actionable. | Must | Given the Contact page, when it renders, then it displays the center’s official address, phone, email, and office hours with tap-to-call and mailto links. | P-05 |

### 12.4 Application Management

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-APP-001 | Only authenticated applicants may apply. | Must | Given a guest, when the guest clicks Apply, then the applicant login opens with `next` set to the program. | P-04, P-07 |
| FR-APP-002 | Applicants must have a learner profile before applying, except for the first application onboarding path. | Must | Given an authenticated applicant without a profile, when the applicant applies for the first time, then the application is created and the voter ID step opens before the profile form. | P-16, P-15, BR-APP-002 |
| FR-APP-003 | An applicant may hold at most two active program slots. | Must | Given two active applications or approved programs, when the applicant clicks Apply, then M-02 is shown and no application is created. | P-14, M-02, BR-APP-003 |
| FR-APP-004 | Duplicate applications to the same program are blocked. | Must | Given an existing non-cancelled application for a program, when the applicant applies again, then the duplicate message is shown and no new record is created. | P-17, N-11, BR-APP-004 |
| FR-APP-005 | Applications are blocked after Batch 3 until Batch 1 is reopened. | Must | Given `cycle_state=application_blocked`, when an applicant applies, then N-10 is shown and no application is created. | P-14, N-10, BR-ENR-006 |
| FR-APP-006 | The system displays the current enrollment window. | Should | Given an active, upcoming, or absent enrollment event, when the applicant opens the dashboard or program page, then the correct open, upcoming, or closed message is shown. | P-14, P-17, BR-ENR-003, N-41 |
| FR-APP-007 | Applying requires confirmation. | Must | Given a valid application attempt, when the applicant clicks Apply, then M-01 is shown and the application is submitted only after “Yes, Proceed”. | M-01, UF-03 |
| FR-APP-008 | A successful application creates a Pending record. | Must | Given a confirmed application, when the server processes it, then a `ProgramApplication` with status `Pending` is created and linked to the applicant and program. | P-14, ERD |
| FR-APP-009 | Admins are notified of new applications. | Must | Given a successful application, when the record is saved, then every active administrator receives a new-application notification. | N-42, FR-NTF-001 |
| FR-APP-010 | The first application routes to voter ID verification. | Must | Given an applicant without a learner profile, when the application is created, then P-16 opens for that application. | P-16, UF-04 |
| FR-APP-011 | Applicants can cancel a pending application before approval. | Must | Given a pending application, when the applicant confirms M-04, then the application is removed and N-12 is shown. | M-04, N-12 |
| FR-APP-012 | Applicants can see the status of every application. | Must | Given one or more applications, when the applicant opens the dashboard, then each application shows Pending, Approved, Declined, Incomplete, or Cancelled with the next action. | P-14 |
| FR-APP-013 | Reviewers can mark specific fields incomplete. | Must | Given a pending application, when the reviewer saves M-07 with at least one field, then the application remains Pending with `is_under_review=true` and the applicant is notified. | P-30, M-07, N-23 |
| FR-APP-014 | Applicants can correct and resubmit marked fields. | Must | Given an application under review, when the applicant edits the marked fields and resubmits, then the fields are updated, the review flag remains until staff action, and the reviewer is notified. | P-14, M-08, N-24 |
| FR-APP-015 | Reviewers can approve an eligible application. | Must | Given a complete DMS checklist, when the reviewer confirms approval, then an `ApprovedApplicant` record is created with batch, year, and semester, and N-15 is sent. | P-30, UF-06 |
| FR-APP-016 | Reviewers can decline with a reason. | Must | Given a pending application, when the reviewer confirms M-06 with a reason, then status becomes `Declined`, the reason is stored, and N-16 is sent. | M-06, N-16 |
| FR-APP-017 | Reviewers can reject invalid applications. | Should | Given an invalid or duplicate application, when the reviewer confirms rejection, then the application is removed from the queue and a neutral rejection notice is sent. | P-28, N-16 |
| FR-APP-018 | Staff can create a walk-in application. | Must | Given a walk-in applicant, when staff completes M-19, then an account, application, walk-in record, and queue number are created. | M-19, UF-08 |
| FR-APP-019 | Approval preserves an audit trail. | Must | Given an approved application, when the conversion completes, then the actor, timestamp, original application ID, batch, year, and semester are recorded. | FR-ADM-007 |
| FR-APP-020 | Reapplication follows the declined-application policy. | Should | Given a declined application, when the applicant attempts to apply to the same program in a later cycle, then the system follows the approved reapplication policy and does not create a duplicate. | OQ-03, BR-APP-005 |

### 12.5 Learner Profile

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-LPF-001 | A learner profile is created once per user. | Must | Given an existing profile, when the user opens P-15, then the form loads the existing values and saving updates the same record. | P-15, BR-LPF-001 |
| FR-LPF-002 | Required identity and address fields are enforced. | Must | Given a missing last name, first name, region, province, city, barangay, or street, when the user submits, then the profile is not saved and the field error is shown. | P-15, VR-LPF-001 |
| FR-LPF-003 | Age is calculated and must be at least 18. | Must | Given a birthdate that makes the applicant under 18, when the user submits, then M-05 is shown and the application is cancelled. | P-15, M-05, BR-LPF-003 |
| FR-LPF-004 | Employment fields are conditionally required. | Must | Given `employment_status=Employed`, when the user submits without monthly income, date hired, or company name, then validation fails; given Unemployed, those fields are optional. | P-15, VR-LPF-008, VR-LPF-009, VR-LPF-010 |
| FR-LPF-005 | Client classification is captured. | Must | Given the classification step, when the user selects one or more categories, then the selections are saved; selecting Others requires a specification. | P-15, VR-LPF-005 |
| FR-LPF-006 | Educational attainment is required. | Must | Given no educational attainment, when the user submits, then the profile is not saved and the field error is shown. | P-15, VR-LPF-006 |
| FR-LPF-007 | Privacy consent is explicit and required. | Must | Given the privacy checkbox is unchecked, when the user submits, then the profile is not saved and the consent message is shown. | P-15, BR-LPF-007 |
| FR-LPF-008 | ID picture and signature are required and validated. | Must | Given a missing, oversized, or unsupported ID picture or signature, when the user submits, then the profile is not saved and the specific file error is shown. | P-15, VR-LPF-013, VR-LPF-014 |
| FR-LPF-009 | Course or qualification is derived from the approved program. | Must | Given an approved program, when the profile renders, then the course field is read-only and populated from the latest approved program; without an approval it is blank. | P-15, BR-LPF-009 |
| FR-LPF-010 | Profile edits are attributable. | Should | Given a profile update, when it is saved, then the actor, timestamp, and changed fields are recorded for audit. | FR-ADM-007 |

### 12.6 Document Management System

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-DMS-001 | The DMS tracks four completeness items. | Must | Given an application, when the reviewer opens P-30, then ID picture, learner profile, signature, and required documents each show complete or missing. | P-30, BR-DMS-001 |
| FR-DMS-002 | Reviewers can preview applicant documents. | Must | Given an uploaded PDF or image, when the reviewer clicks Preview, then the document opens in a secure viewer without exposing other applicants’ files. | P-30 |
| FR-DMS-003 | Reviewers can mark fields incomplete with notes. | Must | Given a missing or incorrect field, when the reviewer saves M-07, then the field list and notes are stored and the applicant is notified. | M-07, N-23 |
| FR-DMS-004 | The DMS exposes a ready-for-approval state. | Must | Given all four checklist items are true, when the reviewer saves, then status becomes `ready_for_approval` and the approval action becomes available. | P-30, BR-DMS-004 |
| FR-DMS-005 | Approval is blocked when the checklist is incomplete. | Must | Given a missing checklist item, when the reviewer attempts approval, then the action is blocked with the missing-item message unless an override reason is recorded. | P-30, BR-DMS-005 |
| FR-DMS-006 | Overrides are explicit and audited. | Should | Given an override, when the reviewer confirms, then a reason of at least 20 characters is required and written to the audit log. | P-30, BR-DMS-006 |
| FR-DMS-007 | Decline requires a reason and updates the DMS. | Must | Given a decline, when confirmed, then the DMS approval status reflects declined and the applicant receives N-16. | M-06, N-16 |
| FR-DMS-008 | DMS status is synchronized with the application. | Must | Given any DMS action, when it completes, then the applicant-facing status and the admin queue status show the same state. | P-14, P-28, BR-DMS-008 |

### 12.7 Enrollment and Batch Cycle

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-ENR-001 | Authorized staff can create enrollment and departmental events. | Must | Given `manage_enrollments`, when the staff submits a valid event, then the event is saved with category, dates, times, batch, semester, and creator. | P-37, BR-ENR-003 |
| FR-ENR-002 | Event dates and times are validated. | Must | Given an end date before the start date or an end time before the start time, when the staff submits, then the event is not saved and the field error is shown. | P-37, VR-ENR-002 |
| FR-ENR-003 | The system computes enrollment open state from event date and time. | Must | Given an event that starts today at 09:00, when the applicant opens the dashboard at 08:59, then the event is upcoming; at 09:00 it is open. | P-14, BR-ENR-003 |
| FR-ENR-004 | An ended enrollment event activates the batch exactly once. | Must | Given an ended, active, non-activated enrollment event, when the batch cycle can start enrollment, then the batch is activated, the event is marked completed, and no second event activates the same batch. | P-37, UF-09 |
| FR-ENR-005 | The batch cycle progresses 1→2→3→blocked. | Must | Given Batch 1 or 2 ends, when the Coordinator ends the batch, then the next batch becomes current and the cycle returns to waiting for enrollment; given Batch 3 ends, then the cycle becomes blocked. | P-37, BR-ENR-005 |
| FR-ENR-006 | Applications are blocked after Batch 3. | Must | Given `application_blocked`, when any applicant applies, then N-10 is shown and no record is created. | N-10, BR-ENR-006 |
| FR-ENR-007 | The Coordinator can reopen Batch 1. | Must | Given `application_blocked`, when the Coordinator creates or activates a Batch 1 enrollment event, then the cycle returns to waiting or active and applications are accepted. | P-37, BR-ENR-007 |
| FR-ENR-008 | Trainers can set the active semester per program. | Must | Given an assigned program, when the trainer selects semester 1, 2, or 3, then the program-specific setting is saved and the remark shows Ongoing. | P-24 |
| FR-ENR-009 | Trainers can end the 3rd semester. | Must | Given active semester 3, when the trainer confirms M-13, then the program semester is marked completed with a timestamp. | P-24, M-13 |
| FR-ENR-010 | The batch can end only when every program is complete. | Must | Given any program with an incomplete or missing trainer semester, when the Coordinator attempts End Batch, then the action is blocked and the incomplete programs are listed. | P-37, M-14, N-18 |
| FR-ENR-011 | Ending a batch resets every program to the 1st semester. | Must | Given a successful End Batch, when the transaction completes, then every trainer-program semester setting is reset to semester 1 and status ongoing. | P-37, BR-ENR-010 |
| FR-ENR-012 | Event reminders are generated for upcoming and ending events. | Should | Given an event within three days, when the reminder job runs, then one reminder per recipient, type, event, and date window is created. | P-37, N-38, N-39 |

### 12.8 Program Management

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-PRG-001 | Authorized staff can create a program. | Must | Given `manage_programs`, when the staff submits a name, description, and schedule, then the program is created and appears in the catalog. | P-31 |
| FR-PRG-002 | Program required fields are enforced. | Must | Given a missing name, description, or schedule, when submitted, then the program is not created and the required-field message is shown. | P-31, VR-PRG-002 |
| FR-PRG-003 | Programs support multiple images. | Should | Given multiple valid images, when uploaded, then each is stored and the gallery shows them in order. | P-31 |
| FR-PRG-004 | Programs store Basic, Common, Core, and job-opportunity data. | Must | Given a competency editor submission, when saved, then the JSON structure contains the four keys and invalid JSON is rejected. | P-31, BR-CMP-001 |
| FR-PRG-005 | Programs can be edited. | Must | Given an existing program, when the staff saves valid changes, then the catalog and details reflect the update. | P-31 |
| FR-PRG-006 | Programs can be deleted only after impact confirmation. | Must | Given a program with applications or approved learners, when the staff clicks Delete, then M-09 explains the impact and deletion requires explicit confirmation. | P-31, M-09 |

### 12.9 Training and Attendance

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-TRN-001 | Trainers can create a session for an assigned program. | Must | Given an assigned program, when the trainer submits valid session fields, then a `Training` record is created with trainer, batch, semester, and year. | P-22 |
| FR-TRN-002 | Session dates and times are validated. | Must | Given an end date before the start date or an end time before the start time, when submitted, then the session is not created and the field error is shown. | P-22, VR-TRN-002 |
| FR-TRN-003 | Sessions appear in trainer and learner schedules. | Must | Given a created session, when the trainer and an approved learner open their schedules, then both see the session with date, time, room, and category. | P-14, P-22 |
| FR-TRN-004 | Trainers can edit and archive sessions. | Must | Given an existing session, when the trainer edits or archives it, then the change is saved and the learner schedule reflects it. | P-22, M-17 |
| FR-TRN-005 | Attendance is recorded per learner and date. | Must | Given a multi-day session, when the trainer selects a date and submits attendance, then one record per learner and date is stored. | P-22, M-16 |
| FR-TRN-006 | Attendance submission is idempotent. | Must | Given existing attendance for the same session, learner, and date, when the trainer submits again, then the record is updated, not duplicated. | P-22, BR-TRN-006 |
| FR-TRN-007 | Attendance counts are recalculated. | Must | Given an attendance change, when saved, then present and absent totals for the learner and session update consistently. | P-20, P-21 |
| FR-TRN-008 | Trainers can create tasks for learners. | Should | Given a session or program, when the trainer creates a task with a name and ID, then the task is stored and visible to assigned learners. | P-22 |
| FR-TRN-009 | Trainers can mark task completion. | Should | Given a task and learner, when the trainer marks completion, then the completion record is created or updated. | P-22 |
| FR-TRN-010 | The masterlist is scoped to assigned programs. | Must | Given a trainer assigned to Program A, when the masterlist loads, then only Program A approved learners appear. | P-20, RBAC-AC-02 |
| FR-TRN-011 | Trainers can mark learners finished or dropped. | Must | Given an eligible learner, when the trainer confirms the status change, then the status is updated and the appropriate passer or dropped outcome is recorded. | P-20, M-15 |
| FR-TRN-012 | Trainers can export class reports. | Should | Given a program and date range, when the trainer exports, then an Excel file containing only assigned learners is downloaded. | P-21 |

### 12.10 Competency Management

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-CMP-001 | Program competencies are grouped into Basic, Common, and Core. | Must | Given a program with competency data, when the trainer opens P-23, then the three groups render with their items. | P-23, BR-CMP-001 |
| FR-CMP-002 | Trainers can check and uncheck competencies per learner. | Must | Given an assigned learner, when the trainer toggles a competency, then the state is saved for that learner, program, and competency index. | P-23 |
| FR-CMP-003 | Competency percentages are calculated against program totals. | Must | Given 2 checked items out of 10 program items, when saved, then the type percentage is 20.00% and overall is recalculated from all types. | P-23, BR-CMP-003 |
| FR-CMP-004 | Learners can view their competency progress. | Must | Given saved competency data, when the learner opens the dashboard, then Basic, Common, Core, and overall percentages are shown. | P-14 |
| FR-CMP-005 | Competency data can be exported. | Should | Given a learner or class, when the trainer exports competencies, then the file contains item states and percentages. | P-21 |
| FR-CMP-006 | Competency changes are attributable. | Should | Given a competency update, when saved, then the trainer and timestamp are recorded. | FR-ADM-007 |

### 12.11 Documents

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-DOC-001 | Authorized users can upload manuals, policies, and LMSTC documents. | Must | Given the correct permission, when the user submits a valid document, then the file and metadata are stored. | P-25, P-33 |
| FR-DOC-002 | Uploads are limited to 10 MB. | Must | Given a file larger than 10 MB, when uploaded, then it is rejected with “File size must be less than 10MB”. | N-27 |
| FR-DOC-003 | Uploads are limited to approved types. | Must | Given a file that is not PDF, DOC, DOCX, JPG, or PNG, when uploaded, then it is rejected with the approved-type message. | N-28 |
| FR-DOC-004 | Document metadata is captured. | Must | Given a valid upload, when saved, then title, description, category, program, batch, semester, version, uploader, size, and MIME type are stored. | P-33 |
| FR-DOC-005 | Documents are visible only to the intended audience. | Must | Given a document assigned to Program A, Batch 1, when a learner outside that scope opens Documents, then the document is not listed or downloadable. | P-14, P-25 |
| FR-DOC-006 | Documents are searchable and filterable. | Must | Given a search term and filters, when the user searches, then matching documents are returned with title, type, program, batch, semester, and status. | P-33 |
| FR-DOC-007 | Documents can be archived and restored. | Must | Given an active document, when archived, then status becomes archived and it disappears from the active list; restore reverses this. | M-10, P-33 |
| FR-DOC-008 | Document deletion requires confirmation and a reason. | Must | Given an active or archived document, when deleted, then M-10 requires confirmation and the reason is stored in the audit log. | M-10 |
| FR-DOC-009 | Every document action is audited. | Must | Given upload, view, download, edit, archive, restore, or delete, when the action completes, then an audit entry records actor, document, action, time, IP, and reason where applicable. | P-39, BR-DOC-009 |
| FR-DOC-010 | Bulk upload and bulk archive are supported. | Should | Given a valid XLS/XLSX manifest and files, when the admin runs bulk upload, then valid rows are created and invalid rows are reported with row-level errors. | P-33 |

### 12.12 Support Tickets

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-TKT-001 | Authenticated users can create a ticket. | Must | Given a valid subject, description, category, priority, and recipient, when the user confirms M-11, then a ticket is created. | P-14, P-26, M-11 |
| FR-TKT-002 | Ticket IDs follow the required format. | Must | Given a new ticket, when saved, then its ID matches `TKT-YYYYMMDD-XXXX` with uppercase alphanumeric characters and is unique. | BR-TKT-002 |
| FR-TKT-003 | Ticket creation notifies the recipient. | Must | Given a new ticket, when saved, then the selected trainer, admin, or both receive a notification. | N-29 |
| FR-TKT-004 | Trainers can respond to their tickets. | Must | Given a ticket addressed to the trainer, when the trainer submits a response, then a `TicketResponse` is stored and the requester is notified. | P-26, N-30 |
| FR-TKT-005 | Trainers can forward a ticket to admin. | Must | Given an open or in-progress ticket, when the trainer forwards with a note, then `forwarded_to_admin=true`, the forwarder and time are stored, and admin is notified. | P-26, N-31 |
| FR-TKT-006 | Admin can respond and resolve. | Must | Given a forwarded or admin-addressed ticket, when admin submits a response and status `resolved`, then `resolved_at` is set and the requester is notified. | P-35 |
| FR-TKT-007 | Ticket status follows the allowed lifecycle. | Must | Given a ticket, when its status changes, then only `open`, `in_progress`, `resolved`, and `closed` are accepted and transitions follow the state model. | BR-TKT-007 |
| FR-TKT-008 | Ticket access is scoped. | Must | Given a learner’s ticket, when another learner requests it, then access is denied; trainers see only their tickets; admins see forwarded or admin tickets. | P-26, P-35 |

### 12.13 Jobs and Matching

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-JOB-001 | Authorized staff can create and edit job posts. | Must | Given valid job fields, when saved, then the post is active or inactive as selected and appears in the correct tab. | P-32 |
| FR-JOB-002 | Job fields and availability values are validated. | Must | Given an invalid availability or contact link, when saved, then the post is not created and the field error is shown. | P-32, VR-JOB-002 |
| FR-JOB-003 | Passers see internal active jobs and external matches. | Must | Given a passer, when the passer opens Job Recommendations, then internal active jobs and available PhilJobNet results are ranked. | P-14 |
| FR-JOB-004 | Match score uses keyword coverage. | Must | Given a job text and program keywords, when scored, then the score equals matched keywords divided by the capped keyword count, rounded to two decimals. | BR-JOB-004 |
| FR-JOB-005 | Jobs at or above 50% are labeled High Match. | Must | Given a score of 50.00% or more, when displayed, then the job shows the High Match badge. | P-14, BR-JOB-005 |
| FR-JOB-006 | High-match jobs are saved without duplication. | Must | Given a high-match job URL, when saved, then one `SavedJobMatch` exists per user and URL and updates the score if it changes. | BR-JOB-006 |
| FR-JOB-007 | Job matching degrades gracefully. | Must | Given PhilJobNet is unavailable, when the passer opens recommendations, then internal jobs and a clear external-unavailable notice are shown. | P-14, EC-085 |

### 12.14 Certification

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-CERT-001 | Finishing a learner creates a passer record. | Must | Given a learner marked finished, when saved, then an `ApplicantPasser` or `WalkInPasser` record is created with final progress, attendance, enrollment date, and completion date. | M-15, BR-CERT-001 |
| FR-CERT-002 | Certificates contain required fields. | Must | Given a passer, when the certificate renders, then it shows learner name, program, completion date, final progress, attendance summary, certificate number, and signatory. | P-18 |
| FR-CERT-003 | Passers can download their own certificate. | Must | Given a passer record, when the passer clicks Download, then a PDF is generated and downloaded. | P-18 |
| FR-CERT-004 | Certificate access is authorized. | Must | Given a user who is not the passer or an authorized admin, when the user requests the certificate, then access is denied. | P-18, RBAC-AC-03 |

### 12.15 Administration, Reporting, and Audit

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-ADM-001 | The Coordinator can create an Admin Staff account. | Must | Given valid unique credentials and at least one permission, when the Coordinator submits, then a superuser account and explicit `AdminPermission` record are created. | P-38 |
| FR-ADM-002 | Admin permissions are enforced server-side. | Must | Given a disabled permission, when the Admin Staff calls the related route or API, then the request is denied with `403`. | RBAC-AC-01 |
| FR-ADM-003 | The Coordinator can update permissions. | Must | Given an existing Admin Staff account, when toggles are saved, then the new values apply on the next request and the change is audited. | P-38 |
| FR-ADM-004 | The Coordinator can delete an Admin Staff account. | Must | Given an account other than self and not the last Coordinator, when deletion is confirmed, then the account is removed and the action is audited. | M-20 |
| FR-ADM-005 | Self-deletion and last-Coordinator deletion are blocked. | Must | Given the current user or the last active Coordinator, when deletion is attempted, then the action is blocked with the appropriate message. | BR-ADM-005 |
| FR-ADM-006 | Trainers can be created and assigned to programs. | Must | Given `manage_trainors`, when staff creates a trainer and selects programs, then a staff non-superuser account and `TrainerProfile` with program links are created. | P-36 |
| FR-ADM-007 | Administrative actions are audited. | Must | Given an admin login, logout, approval, decline, permission change, batch change, or document action, when it completes, then actor, action, target, time, and IP are recorded. | P-39, BR-ADM-007 |
| FR-ADM-008 | Reports respect the actor’s scope. | Must | Given a trainer, when the trainer exports a report, then only assigned-program learners are included; given an Admin Staff, only permitted modules are included. | P-21, P-34 |
| FR-REP-001 | Applicant and approved lists can be exported to Excel. | Must | Given a filtered list, when Export is clicked, then an `.xlsx` file with the same columns and rows is downloaded. | P-28, P-29 |
| FR-REP-002 | Attendance reports show per-learner totals. | Must | Given a program and date range, when the attendance report is generated, then each learner shows present, absent, and attendance percentage. | P-21, P-34 |
| FR-REP-003 | Competency reports show item-level states. | Must | Given a learner or class, when the competency report is generated, then each Basic, Common, and Core item and its percentage are included. | P-21, P-34 |
| FR-REP-004 | Document inventory reports show metadata and audit status. | Should | Given a document filter, when the inventory report is generated, then title, type, program, batch, semester, version, status, uploader, and date are included. | P-33, P-34 |

### 12.16 Notifications

| ID | Requirement | Priority | Acceptance criterion | Trace |
|---|---|---|---|---|
| FR-NTF-001 | In-app notifications are created for defined events. | Must | Given a triggering event, when the transaction commits, then one notification per recipient is created with type, title, message, and deep link. | N-01 to N-40 |
| FR-NTF-002 | Email notifications are sent for account and decision events. | Must | Given registration, approval, correction, decline, completion, or password reset, when the event commits, then the corresponding email is queued and sent. | 11.5 |
| FR-NTF-003 | Users can mark notifications read. | Must | Given an unread notification, when the user opens it or clicks Mark All as Read, then `is_read=true` and the unread count decreases. | P-14 |
| FR-NTF-004 | Event reminders are deduplicated. | Must | Given an event reminder already created for a recipient and date window, when the reminder job runs again, then no duplicate is created. | BR-NTF-004 |
| FR-NTF-005 | Notification types are constrained to the registry. | Must | Given a notification, when saved, then its type is one of the canonical values in 11.2; unknown values are rejected in validation. | BR-NTF-005 |

---

## 13. Business Rules & Validation Rules

### 13.1 Rule Precedence

When rules conflict, apply them in this order:

1. Legal and privacy obligations.
2. Enrollment-cycle blocking.
3. Active-slot and duplicate-application limits.
4. Age and identity eligibility.
5. Role and permission checks.
6. Record-level state and validation.
7. UI convenience rules.

A lower-priority rule never overrides a higher-priority rule. For example, a staff override cannot bypass the 18+ requirement or a Batch 3 application block.

### 13.2 Application Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-APP-001 | Applicants must be at least 18 years old at the time of profile submission. | Server calculates age from birthdate; blocks submission and cancels the pending application. | M-05, N-13 |
| BR-APP-002 | A learner profile is required before an application can be approved, but the first application creates the onboarding path. | Application may be created first; approval is blocked until the profile and DMS checklist are complete. | P-16, P-15, P-30 |
| BR-APP-003 | An applicant may hold at most two active program slots. Active slots = Pending applications + Active approved programs. Declined, rejected, cancelled, finished, and dropped records do not consume a slot. | Server counts active records at apply time and before approval. | M-02, N-06 |
| BR-APP-004 | An applicant may have only one non-cancelled application per program. | Database uniqueness plus server check. | N-11 |
| BR-APP-005 | A declined application is retained with its reason. Reapplication to the same program is allowed only after the enrollment cycle advances or an administrator explicitly resets the record. | Policy check and admin action. | P-14, OQ-03 |
| BR-APP-006 | Applications are blocked when the batch cycle is `application_blocked` after Batch 3. | Server rejects before any record creation. | N-10 |
| BR-APP-007 | An application is accepted in three enrollment states: open event → current batch; no open event but a future active enrollment event exists → queued for that event’s batch; no open or future event, or blocked → Apply disabled. Staff-created walk-ins may be queued regardless. | Enrollment service evaluates event and cycle state. | P-14, P-17, N-10, N-41 |
| BR-APP-008 | A walk-in application is a distinct record linked to a regular application and must be processed through the same DMS and approval gates. | Server creates both records and synchronizes status. | P-28, M-19 |
| BR-APP-009 | The first application without a learner profile must pass through voter ID verification. | Server redirects to P-16 after creation. | P-16 |
| BR-APP-010 | Cancelling a pending application removes it and frees the slot. | Server deletes the pending application after confirmation. | M-04, N-12 |
| BR-APP-011 | Approval creates an `ApprovedApplicant` with batch, year, and semester; the pending application is converted or removed from the queue. | Transactional approval service. | P-30, UF-06 |
| BR-APP-012 | An approval cannot create a second active record for the same applicant and program. | Server checks for an existing active or finished record. | P-30, EC-008 |

### 13.3 Learner Profile Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-LPF-001 | One learner profile exists per user. Later edits update the same record. | One-to-many lookup and update path. | P-15 |
| BR-LPF-002 | Names are stored in uppercase and trimmed. | Server normalization. | P-15 |
| BR-LPF-003 | Birthdate cannot be in the future; age is computed at submission and must be ≥18. | Server validation. | M-05 |
| BR-LPF-004 | Employment status determines conditional requirements. | Server validation. | P-15 |
| BR-LPF-005 | At least one client classification is recommended; “Others” requires a specification. | Server validation when Others is selected. | P-15 |
| BR-LPF-006 | Educational attainment is required. | Server validation. | P-15 |
| BR-LPF-007 | Privacy consent must be explicitly checked. | Server validation; consent timestamp recorded. | P-15 |
| BR-LPF-008 | ID picture and signature are required; ID ≤5 MB and signature ≤2 MB; JPG or PNG only. | Server MIME and size validation. | P-15 |
| BR-LPF-009 | Course or qualification is read-only and derived from the latest approved program. | Server sets the value; UI disables editing. | P-15 |
| BR-LPF-010 | Contact number must be a valid Philippine mobile or landline format. | Regex validation after normalization. | P-15 |
| BR-LPF-011 | The profile cannot be deleted while an active application or enrollment depends on it. | Referential check. | P-15, EC-011 |

### 13.4 DMS Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-DMS-001 | DMS completeness requires ID picture, learner profile, signature, and required documents. | Server computes `is_complete`. | P-30 |
| BR-DMS-002 | DMS statuses are `pending`, `incomplete`, and `ready_for_approval`; approval adds `pending_final_approval` or `approved`. | Server state machine. | P-30 |
| BR-DMS-003 | Marking incomplete requires at least one field or document and stores reviewer notes. | Server validation. | M-07 |
| BR-DMS-004 | Ready for approval is set only when all four checklist items are true. | Server transition guard. | P-30 |
| BR-DMS-005 | Approval is blocked when the checklist is incomplete unless an override reason is recorded. | Server guard and audit. | P-30 |
| BR-DMS-006 | Override reasons must be at least 20 characters. | Server validation. | P-30 |
| BR-DMS-007 | Decline requires a reason and is recorded on the application and DMS. | Server validation. | M-06 |
| BR-DMS-008 | The applicant-facing status and admin queue status must agree after every DMS action. | Single source of truth and status mapping. | P-14, P-28 |
| BR-DMS-009 | Documents viewed in DMS are logged with actor, document, and time. | Audit service. | P-39 |
| BR-DMS-010 | A reviewer cannot approve their own application. | Server check on applicant ID vs reviewer ID. | P-30 |

### 13.5 Enrollment and Batch Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-ENR-001 | Only one batch cycle is active at a time. | `BatchCycle.get_active_cycle()` deactivates older cycles. | P-37 |
| BR-ENR-002 | Batches are numbered 1, 2, and 3; semesters are numbered 1, 2, and 3. | Choice fields and server validation. | P-24, P-37 |
| BR-ENR-003 | An enrollment event is open when today is between start date and effective end date, and the current time is within the start and end times when provided. A missing end date means a single-day event. | Enrollment service. | P-14 |
| BR-ENR-004 | An ended enrollment event activates the batch only once. | `batch_activated` flag and transactional update. | P-37 |
| BR-ENR-005 | Batch progression is 1→2→3→blocked. Batch 1 and 2 return to waiting for enrollment; Batch 3 becomes application-blocked. | Batch service. | P-37 |
| BR-ENR-006 | In `application_blocked`, no application is accepted until Batch 1 is reopened. | Server guard. | N-10 |
| BR-ENR-007 | Reopening Batch 1 requires a new or activated Batch 1 enrollment event. | Server guard. | P-37 |
| BR-ENR-008 | A trainer’s active semester is stored per assigned program. | `TrainerProgramSemesterSetting`. | P-24 |
| BR-ENR-009 | A trainer may end only the 3rd semester, and only once per program per batch. | Server validation. | M-13 |
| BR-ENR-010 | A batch may end only when every program has at least one assigned trainer and every trainer has completed the semester for that program. | Server computes completion matrix. | M-14, N-18 |
| BR-ENR-011 | Ending a batch resets all trainer-program semesters to 1 and status to ongoing. | Transactional batch service. | N-19 |
| BR-ENR-012 | A program with no assigned trainer is incomplete for batch-ending purposes. | Completion matrix. | N-18 |
| BR-ENR-013 | Only one enrollment event may activate a batch. Other ended events remain completed without changing the cycle. | Activation guard. | P-37 |
| BR-ENR-014 | Departmental events do not open applications and do not affect batch state. | Event category handling. | P-14, P-37 |

### 13.6 Training and Attendance Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-TRN-001 | A trainer may create sessions only for assigned programs. | Server scope check. | P-22 |
| BR-TRN-002 | End date cannot precede start date; end time cannot precede start time. | Server validation. | P-22 |
| BR-TRN-003 | A session belongs to exactly one program and one trainer. | Foreign keys. | P-22 |
| BR-TRN-004 | Attendance status is `present` or `missed`. | Choice field. | P-22 |
| BR-TRN-005 | Attendance is unique per training, student, and date. | Database unique constraint. | P-22 |
| BR-TRN-006 | Re-submitting attendance updates the existing record. | Upsert logic. | P-22 |
| BR-TRN-007 | Attendance can be recorded only for learners in the trainer’s masterlist. | Server scope check. | P-22 |
| BR-TRN-008 | Attendance submitted after the scheduled end time is flagged as late but accepted. | Timestamp comparison and audit flag. | P-22 |
| BR-TRN-009 | Present and absent totals are derived from attendance records, not manually edited. | Calculation service. | P-20 |
| BR-TRN-010 | A learner can be marked finished only when all competencies are complete and the program semester is completed. | Server guard. | M-15, N-21 |
| BR-TRN-011 | Dropping a learner requires a reason and does not delete historical attendance or competency records. | Server validation and soft status. | P-20 |
| BR-TRN-012 | Archived sessions remain readable but cannot receive new attendance. | Status guard. | P-22 |

### 13.7 Competency Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-CMP-001 | Program competency data uses the keys `basic_competencies`, `common_competencies`, `core_competencies`, and `job_opportunities`. | JSON schema validation. | P-31 |
| BR-CMP-002 | Competency checkboxes are stored as an index-to-boolean map per type. | JSON field update. | P-23 |
| BR-CMP-003 | Type percentage = checked items ÷ total program items of that type × 100, rounded to two decimals; zero total yields 0.00%. | Calculation service. | P-14, P-23 |
| BR-CMP-004 | Overall percentage = all checked items ÷ all program items × 100, rounded to two decimals; zero total yields 0.00%. | Calculation service. | P-14 |
| BR-CMP-005 | Competency data is unique per applicant and program. | Database unique constraint. | P-23 |
| BR-CMP-006 | A trainer cannot update competencies for a learner outside assigned programs. | Server scope check. | P-23 |

### 13.8 Document Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-DOC-001 | Maximum file size is 10 MB (10 × 1024 × 1024 bytes). | Server validation. | N-27 |
| BR-DOC-002 | Allowed document types are PDF, DOC, DOCX, JPG, and PNG. | MIME and extension validation. | N-28 |
| BR-DOC-003 | Manual categories must have `category_type=manual`; policy categories must have `category_type=policy`. | Server validation. | P-33 |
| BR-DOC-004 | Every document has one program, batch, or semester scope; global documents are allowed only for policies. | Metadata validation. | P-33 |
| BR-DOC-005 | Version defaults to `1.0` and must match `major.minor`. | Regex validation. | P-33 |
| BR-DOC-006 | Archiving preserves the file and metadata; deleting is irreversible and requires a reason. | Status transition and audit. | M-10 |
| BR-DOC-007 | A learner sees only documents for their approved program and batch/semester. | Query scope. | P-14 |
| BR-DOC-008 | A trainer sees and uploads only for assigned programs. | Query scope. | P-25 |
| BR-DOC-009 | Every upload, view, download, edit, archive, restore, and delete writes an audit entry. | Audit service. | P-39 |
| BR-DOC-010 | Bulk upload validates every row and reports row-level errors without rolling back valid rows unless the admin selects all-or-nothing. | Batch service. | P-33 |

### 13.9 Ticket Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-TKT-001 | A ticket must have a subject, description, category, priority, and recipient. | Server validation. | P-14 |
| BR-TKT-002 | Ticket ID format is `TKT-YYYYMMDD-XXXX` using uppercase letters and digits; it must be unique. | Generator with collision retry. | P-14 |
| BR-TKT-003 | Categories are academic, technical, administrative, complaint, and other. | Choice field. | P-14 |
| BR-TKT-004 | Priorities are low, medium, and high; default is medium. | Choice field. | P-14 |
| BR-TKT-005 | Recipients are admin, trainer, or both; default is admin. | Choice field. | P-14 |
| BR-TKT-006 | Statuses are open, in_progress, resolved, and closed; resolution records `resolved_at`. | State machine. | P-26, P-35 |
| BR-TKT-007 | A trainer may respond only to tickets addressed to them or their learners; admin may respond to forwarded or admin-addressed tickets. | Scope check. | P-26, P-35 |
| BR-TKT-008 | Forwarding requires a note and sets `forwarded_to_admin`, `forwarded_by`, and `forwarded_at`. | Server validation. | P-26 |
| BR-TKT-009 | Closed tickets are read-only unless reopened by an authorized user. | State guard. | P-26 |
| BR-TKT-010 | First response target is 24 hours; high priority target is 4 business hours. | SLA report, not a hard block. | SM-10 |

### 13.10 Job Matching Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-JOB-001 | Only Active job posts appear in recommendations and public job lists. | Query filter. | P-14, P-32 |
| BR-JOB-002 | A job post must have title, company, address, description, availability, and contact link. | Server validation. | P-32 |
| BR-JOB-003 | Availability values are 1 Week, 2 Weeks, 1 Month, 2 Months, or 3 Months. | Choice field. | P-32 |
| BR-JOB-004 | Match score = number of program keywords found in normalized job text ÷ min(number of program keywords, 20) × 100, rounded to two decimals. | Matching service. | P-14 |
| BR-JOB-005 | A score ≥50.00% is labeled High Match. | Display rule. | P-14 |
| BR-JOB-006 | Saved jobs are unique per user and job URL; re-saving updates title, company, and score. | Database uniqueness and upsert. | P-14 |
| BR-JOB-007 | A passer may save jobs only from their own recommendation results. | Scope check. | P-14 |
| BR-JOB-008 | PhilJobNet results must retain source attribution and open in a new tab with `noopener noreferrer`. | UI and scraper mapping. | P-14 |

### 13.11 Certification Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-CERT-001 | A passer record is unique per applicant and program. | Database uniqueness and `get_or_create`. | M-15 |
| BR-CERT-002 | A passer record stores a snapshot of trainee name, program name, final progress, present, absent, enrollment date, and completion date. | Creation service. | P-18 |
| BR-CERT-003 | Only a user with a passer record may view their own certificate; authorized admins may view any. | Scope check. | P-18 |
| BR-CERT-004 | A certificate cannot be issued for a learner who is not `finished`. | State guard. | M-15 |

### 13.12 Administration and Audit Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-ADM-001 | Admin Staff permissions are explicit and server-enforced. | Permission decorator and query scope. | P-38 |
| BR-ADM-002 | A new Admin Staff account must have at least one permission. | Server validation. | P-38 |
| BR-ADM-003 | Only a Coordinator may create, edit, or delete Admin Staff accounts. | Role guard. | P-38 |
| BR-ADM-004 | A Coordinator cannot delete their own account. | Server guard. | M-20 |
| BR-ADM-005 | The last active Coordinator cannot be deleted or deactivated. | Server guard. | P-38 |
| BR-ADM-006 | Removing a trainer requires confirmation and a data-retention decision for sessions, attendance, and documents. | Confirmation and reassignment workflow. | M-18 |
| BR-ADM-007 | Admin login, logout, approvals, declines, permission changes, batch changes, and document actions are audited. | Audit service. | P-39 |
| BR-ADM-008 | Audit entries are immutable and retained for seven years. | Append-only table and retention policy. | P-39 |
| BR-ADM-009 | A user cannot approve their own application or change their own role. | Self-action guard. | P-30, P-38 |

### 13.13 Notification Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-NTF-001 | Notifications are created only for events in the registry. | Type validation. | 11.2 |
| BR-NTF-002 | In-app notifications are retained for 24 months; security and audit notices follow the audit retention policy. | Scheduled purge. | P-14 |
| BR-NTF-003 | Opening a notification marks it read; the unread count updates within 5 seconds. | Read-state update. | P-14 |
| BR-NTF-004 | Event reminders deduplicate by recipient, type, event, and date window. | Query before create. | N-38, N-39 |
| BR-NTF-005 | Unknown notification types are rejected in validation and logged for repair. | Model validation and monitoring. | 11.2 |

### 13.14 Authentication Rules

| ID | Rule | Enforcement | User-facing result |
|---|---|---|---|
| BR-IAM-001 | Passwords must be at least 8 characters and pass Django’s similarity, common-password, and numeric validators. | Server-side validator. | P-08, P-11 |
| BR-IAM-002 | Password reset is available only for registered Gmail addresses. | Server check on email domain. | P-11 |
| BR-IAM-003 | OTP is six digits, single-use, and expires after 10 minutes. | Server store and timestamp. | P-11 |
| BR-IAM-004 | Admin accounts must use Coordinator Login; trainers must use Trainer Login; applicants use Applicant Login. | Portal role guard. | P-07, P-09, P-10 |
| BR-IAM-005 | Five failed logins in 10 minutes trigger a temporary lock. | Rate limiter. | NFR-SEC-004 |
| BR-IAM-006 | Sessions are invalidated on logout and on password change for other devices. | Session service. | FR-IAM-007 |
| BR-IAM-007 | Inactive accounts cannot log in. | `is_active` check. | P-07, P-09, P-10 |
| BR-IAM-008 | Google accounts must have a verified email before linking. | OAuth provider check. | P-07 |

### 13.15 Field Validation Rules

| ID | Field | Rule | Error message |
|---|---|---|---|
| VR-IAM-001 | Username | 4–30 characters; letters, numbers, underscore; unique | “Username must be 4–30 characters and may contain letters, numbers, and underscores.” |
| VR-IAM-002 | Email | Valid email; unique; normalized to lowercase | “Enter a valid email address.” / “Email already exists. Please use a different email.” |
| VR-IAM-003 | Password | ≥8 characters; not common; not entirely numeric; not similar to username/email | Validator-specific message |
| VR-IAM-004 | Confirm password | Exact match | “Passwords do not match.” |
| VR-IAM-005 | OTP | Six digits; not expired; unused | “Invalid or expired OTP. Please request a new code.” |
| VR-LPF-001 | Last name, first name | Required; ≤100 characters; letters, spaces, hyphen, apostrophe | “This field is required.” |
| VR-LPF-002 | Middle name, extension | Optional; ≤100 characters | “Enter a valid name.” |
| VR-LPF-003 | Region, province, city, barangay | Required; valid PSGC code | “Please select a valid {field}.” |
| VR-LPF-004 | Street | Required; ≤255 characters | “This field is required.” |
| VR-LPF-005 | Email | Required; valid; ≤254 characters | “Enter a valid email address.” |
| VR-LPF-006 | Contact number | Required; PH mobile `09XXXXXXXXX` or landline with area code | “Enter a valid Philippine contact number.” |
| VR-LPF-007 | Birthdate | Required; not future; age ≥18 | “Applicants must be at least 18 years old to proceed.” |
| VR-LPF-008 | Monthly income | Required if employed; non-negative; ≤50 characters | “Enter a valid monthly income.” |
| VR-LPF-009 | Date hired | Required if employed; not future | “Date hired cannot be in the future.” |
| VR-LPF-010 | Company name | Required if employed; ≤255 characters | “This field is required.” |
| VR-LPF-011 | Educational attainment | Required; value from list | “Please select your educational attainment.” |
| VR-LPF-012 | Privacy consent | Must be true | “You must agree to the privacy notice to continue.” |
| VR-LPF-013 | ID picture | Required; JPG/PNG; ≤5 MB | “Upload a JPG or PNG ID picture no larger than 5 MB.” |
| VR-LPF-014 | Signature | Required; JPG/PNG; ≤2 MB | “Upload a JPG or PNG signature no larger than 2 MB.” |
| VR-LPF-015 | Applicant name | Required; ≤255 characters | “This field is required.” |
| VR-LPF-016 | Date accomplished | Required; not future | “Date accomplished cannot be in the future.” |
| VR-LPF-017 | Voter ID | Required; JPG/PNG/PDF; ≤10 MB | “Please upload your Voter's ID to continue.” |
| VR-LPF-018 | Others classification | Required when Others is selected; ≤255 characters | “Please specify your classification.” |
| VR-APP-001 | Program ID | Must exist and be active | “The program you are looking for is no longer available.” |
| VR-APP-002 | Decline reason | Required; ≥20 characters when Other | “Please provide a reason for declining this application.” |
| VR-APP-003 | Review notes | ≤1,000 characters | “Review notes must be 1,000 characters or fewer.” |
| VR-ENR-001 | Event title | Required; ≤255 characters | “Title is required.” |
| VR-ENR-002 | Event dates | Start required; end ≥ start | “End date cannot be before the start date.” |
| VR-ENR-003 | Event times | End > start when both provided | “End time must be after the start time.” |
| VR-ENR-004 | Event batch | 1, 2, or 3 | “Select a valid batch.” |
| VR-ENR-005 | Event semester | 1, 2, or 3 | “Select a valid semester.” |
| VR-TRN-001 | Program | Required; trainer must be assigned | “You are not assigned to this program.” |
| VR-TRN-002 | Session dates | Start required; end ≥ start | “End date cannot be before the start date.” |
| VR-TRN-003 | Session times | End > start when both provided | “End time must be after the start time.” |
| VR-TRN-004 | Room or lab | Required; ≤100 characters | “Room or laboratory is required.” |
| VR-TRN-005 | Category | Activity, Examination, Workshop, Seminar | “Select a valid category.” |
| VR-DOC-001 | Document title | Required; ≤255 characters | “Title is required.” |
| VR-DOC-002 | Document file | Required; ≤10 MB; approved type | “File size must be less than 10MB” / “Invalid file type. Only PDF, DOC, DOCX, JPG, PNG files are allowed” |
| VR-DOC-003 | Version | `major.minor`; default 1.0 | “Version must use the format 1.0.” |
| VR-DOC-004 | Effective and expiry dates | Expiry ≥ effective | “Expiry date cannot be before the effective date.” |
| VR-TKT-001 | Subject | Required; 5–255 characters | “Subject must be between 5 and 255 characters.” |
| VR-TKT-002 | Description | Required; 20–5,000 characters | “Description must be between 20 and 5,000 characters.” |
| VR-TKT-003 | Attachment | Optional; ≤10 MB; approved type | “Attachment must be 10 MB or smaller and a supported file type.” |
| VR-JOB-001 | Job title, company, address | Required; ≤200/200/300 characters | “This field is required.” |
| VR-JOB-002 | Email or link | Valid email or URL; ≤300 characters | “Enter a valid email address or URL.” |
| VR-JOB-003 | Skills | JSON list of strings; each ≤100 characters | “Skills must be a list of short keywords.” |
| VR-PRG-001 | Program name, detail, schedule | Required; ≤255 characters each | “Program name, description, and schedule are required.” |
| VR-PRG-002 | Competency JSON | Object with four allowed keys; arrays of strings | “Competency data is invalid.” |
| VR-ADM-001 | Admin username | Required; unique; 4–30 characters | “Username already exists.” |
| VR-ADM-002 | Admin password | Required; policy-compliant | Validator-specific message |
| VR-ADM-003 | Permissions | At least one true | “Select at least one permission.” |

### 13.16 Application State Model

```mermaid
stateDiagram-v2
    [*] --> Pending: Application submitted
    Pending --> UnderReview: Reviewer marks fields incomplete
    UnderReview --> Pending: Applicant resubmits
    Pending --> ReadyForApproval: DMS complete
    UnderReview --> ReadyForApproval: Applicant corrects and DMS complete
    ReadyForApproval --> Approved: Reviewer approves
    Pending --> Declined: Reviewer declines with reason
    UnderReview --> Declined: Reviewer declines with reason
    Pending --> Rejected: Invalid or duplicate
    Pending --> Cancelled: Applicant cancels
    UnderReview --> Cancelled: Applicant cancels
    Approved --> [*]
    Declined --> [*]
    Rejected --> [*]
    Cancelled --> [*]
```

### 13.17 DMS State Model

```mermaid
stateDiagram-v2
    [*] --> PendingReview
    PendingReview --> Incomplete: Missing or incorrect item
    Incomplete --> PendingReview: Applicant resubmits
    PendingReview --> ReadyForApproval: All four items complete
    Incomplete --> ReadyForApproval: All four items complete after correction
    ReadyForApproval --> PendingFinalApproval: Reviewer endorses
    PendingFinalApproval --> Approved: Final approval
    PendingReview --> Declined: Reviewer declines
    Incomplete --> Declined: Reviewer declines
    Approved --> [*]
    Declined --> [*]
```

### 13.18 Batch Cycle State Model

```mermaid
stateDiagram-v2
    [*] --> WaitingEnrollment
    WaitingEnrollment --> EnrollmentActive: Enrollment event open
    EnrollmentActive --> BatchActive: Event ends and activates batch
    BatchActive --> Semester1
    Semester1 --> Semester2: Semester 1 complete
    Semester2 --> Semester3: Semester 2 complete
    Semester3 --> TrimesterCompleted: Semester 3 complete
    TrimesterCompleted --> WaitingEnrollment: Next enrollment scheduled
    BatchActive --> WaitingEnrollment: End Batch 1 or 2
    Semester3 --> ApplicationBlocked: End Batch 3
    ApplicationBlocked --> WaitingEnrollment: Coordinator opens Batch 1
```

### 13.19 Ticket State Model

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> InProgress: Staff claims or responds
    InProgress --> Resolved: Resolution response
    Resolved --> Closed: Requester or staff closes
    Open --> Closed: Invalid or duplicate
    InProgress --> Open: Reopened
    Resolved --> InProgress: Reopened
    Closed --> InProgress: Reopened by staff
```

### 13.20 Learner and Document State Models

```mermaid
stateDiagram-v2
    state "Learner Status" as Learner {
        [*] --> Active
        Active --> Finished: All requirements complete
        Active --> Dropped: Drop with reason
        Finished --> [*]
        Dropped --> [*]
    }
    state "Document Status" as Document {
        [*] --> ActiveDoc
        ActiveDoc --> Archived: Archive
        Archived --> ActiveDoc: Restore
        ActiveDoc --> Deleted: Delete with reason
        Archived --> Deleted: Delete with reason
        Deleted --> [*]
    }
```

### 13.21 Calculation Rules

| Calculation | Formula | Rounding | Edge case |
|---|---|---|---|
| Age | Years between birthdate and submission date, adjusted for month and day | Whole years | Missing or future birthdate → validation error |
| Active slots | Count of Pending applications + Active approved programs | Integer | Declined, rejected, cancelled, finished, dropped excluded |
| DMS completeness | All of ID picture, learner profile, signature, required documents | Boolean | Any missing → false |
| Type competency % | Checked items ÷ total program items of that type × 100 | 2 decimals | Total 0 → 0.00 |
| Overall competency % | All checked items ÷ all program items × 100 | 2 decimals | Total 0 → 0.00 |
| Attendance % | Present ÷ (Present + Missed) × 100 | 2 decimals | No sessions → “Not yet available” |
| Job match % | Matched keywords ÷ min(keyword count, 20) × 100 | 2 decimals | No keywords → 0.00 |
| Batch completion | All programs have a trainer and a completed semester | Boolean | No trainer → false |
| Session count | Count of non-archived sessions for the learner’s program | Integer | Archived excluded |

### 13.22 Validation Behavior Standards

| Standard | Requirement |
|---|---|
| Inline errors | Display below the field; field has `aria-invalid=true` and an error description |
| Error summary | On submit, focus the first invalid field and show a summary at the top |
| Preserve input | Never clear valid input after a validation failure |
| Server authority | Client validation is convenience only; server repeats all checks |
| Idempotency | Repeated submissions of the same action do not create duplicate records |
| File validation | Check extension, MIME type, and size; reject mismatches |
| Date handling | Accept ISO dates from the picker; display localized dates |
| Concurrency | If a record changed since load, show “This record was updated by another user. Please refresh.” |

---

## 14. Authentication & Session Management

### 14.1 Authentication Methods

| Method | Users | Provider | Requirement |
|---|---|---|---|
| Username and password | Applicants, trainers, coordinators, admin staff | Django `ModelBackend` | Required |
| Google OAuth | Applicants, optionally trainers | django-allauth Google provider | Should |
| Password reset OTP | All local accounts with Gmail | Gmail SMTP | Must |
| Django admin | Coordinators and technical administrators | Django admin | Must, restricted by IP or VPN where possible |
| Employer login | Employers | Local auth | Phase 2 |

**v1.1 mechanism note.** `ModelBackend`, django-allauth, Django admin, and the session and CSRF controls elsewhere in this section describe the approved legacy behavior. The Laravel equivalents are in Section 25.1, and the per-role session values in 14.6 are unchanged and authoritative for the new stack. The security requirements in this section apply to the Vue SPA and the Laravel API.

### 14.2 Portal Routing

| Portal | Route | Allowed accounts | Rejection behavior |
|---|---|---|---|
| Applicant Login | `/Login/` | `is_superuser=False`, any staff flag false | Superuser → “Admin accounts must use the Coordinator Login page. Please use the Coordinator Login to access your dashboard.” |
| Trainer Login | `/TrainorLogin/` | `is_staff=True`, `is_superuser=False` | Superuser → “Admin accounts must use the Coordinator Login page.” Non-staff → “Only trainors can access this portal. Please use the appropriate login page.” |
| Coordinator Login | `/CoordinatorLogin/` | `is_superuser=True` | Non-superuser → “Only coordinators and admin staff can access this portal. Please use the appropriate login page.” |
| Employer Login | `/Employer_login/` | Phase 2 | “Employer access is not yet available.” |

**Target-state note:** The current code allows staff non-superusers into Coordinator Login and redirects them to the trainer dashboard. The target requirement is strict portal separation; trainers must use Trainer Login.

### 14.3 Registration Rules

| Rule | Requirement |
|---|---|
| Required fields | Username, email, password, confirm password, privacy consent |
| Username | 4–30 characters; letters, numbers, underscore; case-insensitive uniqueness |
| Email | Valid, unique, normalized to lowercase |
| Password | Minimum 8 characters; not common; not entirely numeric; not similar to username or email |
| Duplicate handling | Specific messages for username and email; no account enumeration beyond the registration form |
| Consent | Privacy notice link and explicit checkbox; consent timestamp stored |
| Verification | Email verification is not required for local accounts in MVP; Google accounts must have a verified email |
| Welcome | In-app success message and optional welcome email |
| Abuse | Rate-limit registration by IP to 10 accounts per hour |

### 14.4 Password Policy

| Control | Requirement |
|---|---|
| Minimum length | 8 characters |
| Complexity | No forced symbol requirement; length and common-password checks are mandatory |
| Similarity | Reject passwords similar to username, email, first name, or last name |
| Numeric-only | Reject |
| Common passwords | Reject using Django’s common-password list |
| Reuse | Reject the current password and the last three passwords |
| Reset | Available through Gmail OTP or a valid reset token |
| Change | Available from the profile menu; requires current password |
| Storage | Hashed with Django’s configured hasher; never logged or displayed |
| Temporary passwords | Generated for walk-ins and new staff; must be changed at first login |

### 14.5 Password Reset Flow

| Step | System behavior | Security control |
|---|---|---|
| 1 | User enters username | Generic response; do not reveal account existence |
| 2 | System checks the registered email | Gmail-only rule; masked display |
| 3 | System generates a six-digit OTP | Cryptographically random; stored hashed with expiry |
| 4 | System emails the OTP | Gmail SMTP; 10-minute expiry; no OTP in logs |
| 5 | User enters OTP | Maximum five attempts; single use |
| 6 | User sets a new password | Policy validators; confirmation match |
| 7 | System invalidates the OTP and other sessions | Current session may be preserved; all others revoked |
| 8 | System sends a password-changed email | Includes time and support contact |

### 14.6 Session Management

| Attribute | Applicant/Learner/Passer | Trainer | Admin Staff/Coordinator |
|---|---|---|---|
| Idle timeout | 2 hours | 60 minutes | 30 minutes |
| Absolute timeout | 12 hours | 12 hours | 8 hours |
| Remember me | 14 days, optional | Not offered | Not offered |
| Concurrent sessions | 3 | 3 | 2 |
| Cookie | `HttpOnly`, `Secure` in production, `SameSite=Lax` | Same | Same |
| CSRF | Required on all state-changing requests | Same | Same |
| Session fixation | Session ID rotated on login | Same | Same |
| Logout | Server-side session flush | Same | Same |
| Password change | Invalidate all other sessions | Same | Same |
| Expiry notice | Modal N-36 with redirect to the correct portal | Same | Same |

**Current-state gap:** Django’s default session age is two weeks and no idle timeout is configured. The target values above require explicit configuration and a session-expiry middleware.

### 14.7 Google OAuth

| Requirement | Detail |
|---|---|
| Provider | Google via django-allauth |
| Scope | `profile` and `email` only |
| Auto signup | Allowed for applicants |
| Email verification | Required by Google; local duplicate email must link or prompt |
| Role | OAuth users are applicants; staff roles are never auto-assigned |
| Failure | Show “Google sign-in is temporarily unavailable. Please use your username and password.” |
| Account linking | If the email matches an existing local account, require the user to log in locally and link from the profile, or use a verified linking flow |
| Consent | Privacy notice accepted before first application, not necessarily at OAuth signup |

### 14.8 Lockout and Throttling

| Control | Threshold | Duration | Response |
|---|---|---|---|
| Failed login | 5 failures in 10 minutes per account or IP | 15 minutes | “Too many failed attempts. Please try again in 15 minutes.” |
| OTP request | 3 requests in 15 minutes per account | 15 minutes | Generic throttle message |
| OTP verification | 5 failures per OTP | OTP invalidated | “Invalid or expired OTP. Please request a new code.” |
| Registration | 10 accounts per hour per IP | 1 hour | “Too many registration attempts. Please try again later.” |
| Ticket creation | 10 tickets per day per user | 24 hours | “You have reached the daily ticket limit.” |
| Document upload | 50 uploads per hour per user | 1 hour | “Upload limit reached. Please try again later.” |

### 14.9 Authentication Audit Events

| Event | Data captured | Retention |
|---|---|---|
| Login success | User ID, portal, timestamp, IP, user agent | 2 years |
| Login failure | Username attempted, portal, timestamp, IP, reason | 2 years |
| Logout | User ID, timestamp, IP | 2 years |
| Password reset request | User ID, timestamp, IP, delivery result | 2 years |
| Password change | User ID, timestamp, IP, method | 7 years |
| OTP failure | User ID, timestamp, IP, attempt count | 1 year |
| Account lockout | User ID, timestamp, IP, trigger | 2 years |
| Permission change | Actor, target, before/after, timestamp | 7 years |
| Admin account creation/deletion | Actor, target, timestamp, IP | 7 years |

### 14.10 Security Headers and Transport

| Header or control | Requirement |
|---|---|
| HTTPS | Enforced in production; HTTP redirects to HTTPS |
| HSTS | `max-age=31536000; includeSubDomains` after validation |
| Content Security Policy | Restrict scripts to self and approved CDNs; disallow inline scripts where feasible |
| `X-Frame-Options` | `DENY` except for approved embeds |
| `X-Content-Type-Options` | `nosniff` |
| Referrer policy | `strict-origin-when-cross-origin` |
| Secure cookies | `SESSION_COOKIE_SECURE=True`, `CSRF_COOKIE_SECURE=True` in production |
| CSRF | All POST, PUT, PATCH, DELETE requests require a token |
| File uploads | Store outside the web root or serve through an authorized view; never execute uploaded files |
| Secrets | Environment variables only; never committed |

### 14.11 Account Recovery and Support

| Scenario | Recovery path |
|---|---|
| Forgotten password with Gmail | Self-service OTP |
| Forgotten password without Gmail | Contact center; staff verifies identity in person; Coordinator resets |
| Lost access to Gmail | Staff-assisted identity verification and email update |
| Compromised account | Coordinator disables account, revokes sessions, resets password, reviews audit log |
| Lost device | User changes password; all other sessions invalidated |
| Duplicate account | Coordinator merges or deactivates after identity verification; audit entry required |

### 14.12 Authentication Acceptance Criteria

| ID | Given | When | Then |
|---|---|---|---|
| AUTH-AC-01 | A valid applicant credential | The user logs in at `/Login/` | The session is created and the user is routed to P-13 or P-14 |
| AUTH-AC-02 | A valid superuser credential | The user logs in at `/CoordinatorLogin/` | The Admin Dashboard opens |
| AUTH-AC-03 | A valid trainer credential | The user logs in at `/TrainorLogin/` | The Trainer Dashboard opens |
| AUTH-AC-04 | A superuser credential | The user attempts `/Login/` | Login is denied with the Coordinator Login guidance |
| AUTH-AC-05 | A non-Gmail account | The user requests a password reset | The Gmail-only guidance is shown and no OTP is sent |
| AUTH-AC-06 | Five failed logins in 10 minutes | A sixth attempt is made | The account is temporarily locked for 15 minutes |
| AUTH-AC-07 | An idle admin session beyond 30 minutes | The user requests a protected page | The session-expired modal is shown and the user is redirected to Coordinator Login |
| AUTH-AC-08 | A password change | The change completes | All other sessions are invalidated and a confirmation email is sent |

---

## 15. Data Requirements

### 15.1 Data Principles

| Principle | Requirement |
|---|---|
| Lawful basis | Process learner data for training delivery, enrollment administration, certification, employment matching, and legal reporting |
| Minimization | Collect only fields required for TESDA-style reporting, training, and employment matching |
| Accuracy | Applicants and staff can correct records; corrections are audited |
| Purpose limitation | Job matching uses competency and program data, not unrelated personal data |
| Storage limitation | Retain records only for the defined schedule in 15.5 |
| Integrity | Foreign keys, unique constraints, and transactions protect relationships |
| Confidentiality | Role-based access and least privilege |
| Accountability | Audit logs and DPO review |
| Portability | Applicant can request a copy of their data |
| Security | Encryption in transit; encryption at rest through Neon (AES-256) and S3-compatible object storage (SSE) |

### 15.2 Data Classification

| Class | Examples | Access | Handling |
|---|---|---|---|
| Public | Program catalog, About, Contact | Anyone | No restriction |
| Internal | Aggregate counts, trainer load, event calendar | Authenticated staff | Role-based |
| Confidential | Application status, attendance, competency, tickets | Applicant, assigned trainer, authorized staff | Role and record scope |
| Sensitive personal | Birthdate, address, contact, ID picture, signature, voter ID, disability information | Applicant, authorized staff with operational need | Least privilege, audit access, no export unless required |
| Restricted | Passwords, OTPs, session tokens, API keys | System only | Hashed or encrypted; never displayed |

### 15.3 Core Entity Catalog

| Entity | Purpose | Key fields | Key constraints | Retention |
|---|---|---|---|---|
| `Applicant` | Custom user account | username, email, password, first_name, last_name, is_staff, is_superuser, is_active | Unique username; unique email where used | Account life + 2 years |
| `Learner_Profile` | Learner identity and socio-economic profile | user, names, address, contact, birthdate, age, sex, civil status, employment, classification, education, privacy consent, ID picture, signature | One profile per user in practice; required fields | 7 years after last enrollment |
| `Programs` | Training program catalog | program_name, program_detail, program_sched, program_trainor, training_image, program_competencies | Name required; competency JSON schema | Permanent while active; 7 years after retirement |
| `ProgramImage` | Program gallery | program, image | FK to program | With program |
| `ProgramApplication` | Pending or queued application | applicant, program, applied_at, voter_id_image, status, decline_reason, marked_fields, is_under_review, review_notes, reviewed_at, queued_for_batch, queued_at | Unique applicant + program; status choices | 7 years |
| `ApprovedApplicant` | Enrolled learner | applicant, program, approved_at, status, application_type, progress, total_present, total_absent, batch_number, enrollment_year, enrollment_semester | Unique applicant + program; status choices | 7 years after completion |
| `ApplicantPasser` | Completed learner snapshot | applicant, program, trainee_name, program_name, final_progress, total_present, total_absent, enrollment_date, completion_date | Unique applicant + program | Permanent for certification |
| `WalkInApplication` | Walk-in intake | applicant, program, applied_at, status, decline_reason, queue_number, processed_by, processed_at | Unique applicant + program | 7 years |
| `ApprovedWalkIn` | Approved walk-in | applicant, program, original_application, approved_at, approved_by, status, progress, attendance, batch, year | Unique applicant + program | 7 years after completion |
| `WalkInPasser` | Completed walk-in | applicant, program, original_application, snapshot fields | Unique applicant + program | Permanent for certification |
| `Training` | Session | program_name, start_date, end_date, task_time, end_time, room_lab, trainer, category, description, batch_number, semester, enrollment_year | Dates and times valid; trainer staff | 7 years |
| `Attendance` | Attendance record | training, student, attendance_date, status, recorded_at, recorded_by | Unique training + student + date | 7 years |
| `Task` | Trainer task | name, task_id, created_by, created_at | Unique task_id | 3 years |
| `TaskCompletion` | Task completion | task, student, is_completed, completed_at | Unique task + student | 3 years |
| `Notification` | In-app notice | recipient, sender, notification_type, title, message, is_read, created_at | Type registry | 24 months |
| `SavedJobMatch` | Saved job | user, job_title, job_url, job_company, match_score, saved_at | Unique user + URL | 2 years after last activity |
| `DMSReview` | Document review | application_type, application_id, applicant, program, status, reviewed_at, reviewed_by, checklist booleans, notes, missing_documents | Unique application type + ID | 7 years |
| `DMSApproval` | DMS decision | dms_review, applicant, program, application_type, status, approved_at, approved_by, final approval fields, notes | One approval per review | 7 years |
| `DocumentCategory` | Document taxonomy | name, category_type, description | Type manual or policy | Permanent |
| `ManualDocument` | Manual or module | title, description, file, category, program, batch, semester, version, status, uploaded_by | Category type manual | 7 years |
| `PolicyDocument` | Policy or guideline | title, description, file, category, program, batch, semester, version, status, uploaded_by, effective_date, expiry_date | Category type policy | 7 years after expiry |
| `LMSTC_Documents` | General repository | document_name, document_type, file, description, batch, program, applicant, learner_profile, status, uploader, size, MIME | Type choices | 7 years |
| `DocumentAuditLog` | Document audit | document_type, document_id, document_name, action, performed_by, performed_at, reason, IP, user agent, previous_data, new_data | Append-only | 7 years |
| `ApplicantCompetencies` | Competency progress | applicant, program, basic/common/core maps, percentages, updated_at | Unique applicant + program | 7 years |
| `SupportTicket` | Support request | ticket_id, subject, description, category, priority, recipient, status, created_by, assigned_to, attachment, timestamps, responses, forwarded fields | Unique ticket_id | 3 years after closure |
| `TicketResponse` | Ticket conversation | ticket, responder, responder_type, message, attachment, created_at | FK to ticket | 3 years after closure |
| `AdminPermission` | Delegated permissions | user, five toggles, timestamps | One per user | 7 years |
| `AdminActivity` | Admin login/logout | user, action, created_at, IP, session_key | Action choices | 2 years |
| `BatchCycle` | Enrollment cycle | current_batch, cycle_state, current_semester, completed_semesters, active_event, dates, is_active | One active cycle | Permanent |
| `Event` | Enrollment or departmental event | title, description, category, dates, times, batch, trimester, status, batch_activated, created_by | Dates valid | 7 years |
| `ActiveSemesterSettings` | Legacy trainer semester | trainer, active_batch, active_semester, status, completed fields | One per trainer | 7 years |
| `TrainerProgramSemesterSetting` | Per-program semester | trainer, program, active_semester, status, completed fields | Unique trainer + program | 7 years |
| `TrainerProfile` | Trainer assignment | user, programs, legacy program, photo | One per trainer | 7 years after separation |
| `StaffMember` | Public staff display | full_name, role, photo | — | While published |
| `JobPost` | Job opportunity | job_title, company, address, description, availability, status, program, skills, email_or_link, posted_at | Required fields; status choices | 3 years |
| `EmployerProfile` | Employer account | user, full_name, created_at | One per user | Phase 2 |

### 15.4 Core Learner Lifecycle ER Diagram

```mermaid
erDiagram
    APPLICANT ||--o| LEARNER_PROFILE : has
    APPLICANT ||--o{ PROGRAM_APPLICATION : submits
    PROGRAMS ||--o{ PROGRAM_APPLICATION : receives
    APPLICANT ||--o{ APPROVED_APPLICANT : enrolls
    PROGRAMS ||--o{ APPROVED_APPLICANT : includes
    APPLICANT ||--o{ APPLICANT_PASSER : completes
    PROGRAMS ||--o{ APPLICANT_PASSER : certifies
    APPLICANT ||--o{ WALKIN_APPLICATION : files
    PROGRAMS ||--o{ WALKIN_APPLICATION : receives
    WALKIN_APPLICATION ||--o| APPROVED_WALKIN : converts_to
    WALKIN_APPLICATION ||--o| WALKIN_PASSER : completes_as
    APPLICANT ||--o{ APPLICANT_COMPETENCIES : has
    PROGRAMS ||--o{ APPLICANT_COMPETENCIES : defines
    APPLICANT ||--o{ ATTENDANCE : attends
    TRAINING ||--o{ ATTENDANCE : records
    APPLICANT ||--o{ TRAINING : trains
    PROGRAMS ||--o{ TRAINING : schedules
    APPLICANT ||--o{ NOTIFICATION : receives
    APPLICANT ||--o{ SUPPORT_TICKET : creates
    SUPPORT_TICKET ||--o{ TICKET_RESPONSE : has
    APPLICANT ||--o{ SAVED_JOB_MATCH : saves
    PROGRAMS ||--o{ JOB_POST : relates_to
```

### 15.5 Operations, Documents, and Administration ER Diagram

```mermaid
erDiagram
    APPLICANT ||--o| TRAINER_PROFILE : has
    PROGRAMS }o--o{ TRAINER_PROFILE : assigned_to
    APPLICANT ||--o| ADMIN_PERMISSION : granted
    APPLICANT ||--o{ ADMIN_ACTIVITY : generates
    APPLICANT ||--o{ DOCUMENT_AUDIT_LOG : performs
    BATCH_CYCLE ||--o{ EVENT : activates_from
    EVENT ||--o{ BATCH_CYCLE : referenced_by
    APPLICANT ||--o{ EVENT : creates
    PROGRAMS ||--o{ MANUAL_DOCUMENT : owns
    DOCUMENT_CATEGORY ||--o{ MANUAL_DOCUMENT : classifies
    PROGRAMS ||--o{ POLICY_DOCUMENT : owns
    DOCUMENT_CATEGORY ||--o{ POLICY_DOCUMENT : classifies
    APPLICANT ||--o{ LMSTC_DOCUMENTS : uploads
    LEARNER_PROFILE ||--o{ LMSTC_DOCUMENTS : links
    DMS_REVIEW ||--o| DMS_APPROVAL : decides
    APPLICANT ||--o{ DMS_REVIEW : reviewed
    PROGRAMS ||--o{ DMS_REVIEW : concerns
    TRAINER_PROFILE ||--o{ TRAINER_PROGRAM_SEMESTER_SETTING : configures
    PROGRAMS ||--o{ TRAINER_PROGRAM_SEMESTER_SETTING : scopes
    APPLICANT ||--o{ TASK : creates
    TASK ||--o{ TASK_COMPLETION : tracks
```

### 15.6 Relationship and Cardinality Rules

| Relationship | Cardinality | Rule |
|---|---|---|
| Applicant to Learner Profile | One to zero or one | A profile is created once; duplicate profiles are a data-quality defect |
| Applicant to Program Application | One to many | Up to two active applications; one per program |
| Program to Program Application | One to many | A program may receive many applications |
| Applicant to Approved Applicant | One to many | Up to two active enrollments; historical records retained |
| Applicant and Program to Passer | One to one per pair | Unique applicant + program |
| Training to Attendance | One to many | One attendance record per learner per date |
| Applicant to Notification | One to many | Read state per notification |
| Applicant to Ticket | One to many | Tickets retained after closure |
| Ticket to Response | One to many | Ordered by creation time |
| DMS Review to Approval | One to zero or one | Approval created only after review |
| Batch Cycle to Event | One to many | One active enrollment event per cycle |
| Trainer to Program | Many to many | A trainer may handle multiple programs; a program may have multiple trainers |
| Trainer and Program to Semester Setting | One to one per pair | Unique trainer + program |
| Document Category to Document | One to many | Category type must match document type |

### 15.7 Data Retention Schedule

| Data | Active retention | Archive retention | Disposal |
|---|---|---|---|
| Applicant account | While active | 2 years after last activity | Anonymize or delete |
| Learner profile | While enrolled | 7 years after last enrollment | Delete or anonymize |
| Application and DMS records | While active | 7 years | Delete after audit review |
| Approved and passer records | While active | Permanent for certification | Retain completion proof |
| Attendance | While enrolled | 7 years | Aggregate then delete |
| Competency records | While enrolled | 7 years | Delete |
| Training sessions | While active | 7 years | Delete |
| Documents and manuals | While active | 7 years after superseded | Delete |
| Document audit logs | 7 years | 7 years | Delete after DPO approval |
| Tickets | 3 years after closure | 3 years | Delete |
| Notifications | 24 months | None | Purge |
| Saved jobs | 2 years after last activity | None | Delete |
| Admin activity | 2 years | 2 years | Delete |
| Security logs | 2 years | 2 years | Delete |
| Backup snapshots | 35 days | 35 days | Expire |

### 15.8 Audit Requirements

| Requirement | Detail |
|---|---|
| Actor | Every administrative action records the authenticated user; system actions record `system` |
| Target | Entity type and ID |
| Action | Create, read (for sensitive documents), update, delete, approve, decline, archive, restore, login, logout |
| Before and after | Store previous and new values for edits to permissions, programs, and documents |
| Context | Timestamp in UTC, IP address, user agent, request ID |
| Immutability | Audit rows cannot be edited or deleted by application users |
| Access | Coordinator full; Admin Staff with `manage_documents` for document audit; DPO on request |
| Export | CSV or Excel with filters and a generated-by stamp |
| Monitoring | Alert on repeated authorization failures, bulk deletions, and permission changes |

### 15.9 Privacy and Data Subject Rights

| Right | Implementation |
|---|---|
| Right to be informed | Privacy notice at registration and before profile submission |
| Right to access | Applicant can view profile and application data in the dashboard; formal request through the center |
| Right to correction | Profile editing and correction workflow; staff can mark fields incomplete |
| Right to erasure | Request-based; blocked where retention is legally required for certification or audit |
| Right to object | Marketing or non-essential processing is not performed; job matching is part of the training service |
| Right to data portability | Export of profile and application data in a machine-readable format on request |
| Right to complain | Contact details for the DPO and NPC are published |
| Breach response | Contain, assess, notify NPC and affected data subjects within the required period, document remediation |

### 15.10 Data Quality Rules

| Rule | Requirement |
|---|---|
| Completeness | Required fields are enforced at the point of entry |
| Validity | Email, phone, dates, PSGC codes, and file types are validated |
| Uniqueness | Username, email, application per program, attendance per session/date, competency per applicant/program |
| Consistency | Applicant status, DMS status, and dashboard status must agree |
| Timeliness | Status changes are reflected within 5 seconds of the transaction |
| Provenance | Uploaded documents and approvals record the actor and time |
| Duplicate detection | Same applicant name and birthdate with different accounts flagged for review |
| Reconciliation | Weekly report of approved learners without trainer assignment, applications without DMS review, and passers without certificates |

### 15.11 Import, Export, and Migration

| Operation | Format | Rules |
|---|---|---|
| Applicant list export | XLSX | Respect filters and role scope; include generated timestamp |
| Approved list export | XLSX | Include batch, year, semester, status, attendance, competency |
| Attendance export | XLSX | Include per-learner present, absent, percentage |
| Competency export | XLSX | Include item-level states and percentages |
| Document inventory export | XLSX | Include metadata and audit status |
| Bulk document upload | XLSX/XLSX + files | Validate every row; report row-level errors |
| 2024 Excel import | XLSX | Map legacy columns; dry-run preview; audit import |
| Profile PDF | PDF | Generated from the learner profile; no editable fields |
| Certificate PDF | PDF | Generated from the passer snapshot |
| Data subject export | JSON/CSV | Identity-verified request; logged |

### 15.12 Backup and Recovery

| Requirement | Target |
|---|---|
| Database backup | Daily `pg_dump` retained 35 days plus Neon point-in-time restore within the plan window |
| Media backup | Daily S3-compatible bucket replication or versioned snapshot; 35-day object-version retention |
| Restore test | Quarterly restore to a staging environment |
| RPO | ≤24 hours |
| RTO | ≤8 business hours |
| Backup access | Restricted to technical owner and DPO delegate |
| Restoration audit | Record who restored, when, and why |

## 16. Edge Cases & Error Handling

### 16.1 Error Handling Principles

| Principle | Requirement |
|---|---|
| Fail closed on authorization | Any uncertainty about identity, role, ownership, or permission results in denial, never in broader access |
| Preserve committed data | A user-facing error must not roll back a transaction that already committed unless a compensating action is explicitly recorded |
| Preserve user input | Validation failures re-render the form with entered values, field-level errors, and the original context |
| Explain the next step | Every error states what happened, what the user can do, and whether the action will be retried |
| Do not leak internals | No stack traces, SQL, model names, file paths, secrets, or other applicants’ data in user-facing responses |
| Correlate every error | Each unexpected error receives a request ID that appears in the user banner and the server log |
| Idempotent writes | Retried submissions must not create duplicate applications, attendance, tickets, approvals, or notifications |
| Transient versus permanent | Network, email, and external-service failures are retried; validation and authorization failures are not |
| Audit consequential failures | Failed approvals, permission changes, document deletions, and bulk operations are logged with actor and reason |
| Recover without data loss | Backups, soft deletes, and reversible status changes are preferred over hard deletion |

### 16.2 Severity and Response Model

| Severity | Definition | Examples | Target response | Notification |
|---|---|---|---|---|
| S1 — Critical | Data loss, security breach, or total outage | Database unavailable, cross-account data exposure, credentials leaked | 15 minutes acknowledgment; 4 hours mitigation | Incident commander, DPO, center leadership |
| S2 — Major | Core workflow blocked for many users | Login down, applications cannot be submitted, approvals fail | 1 hour acknowledgment; 8 hours mitigation | Product owner, technical owner |
| S3 — Moderate | Single workflow or subset affected | One program’s documents fail to upload, email delayed | 1 business day | Module owner |
| S4 — Minor | Cosmetic or low-impact error | Misaligned badge, stale count after refresh | Next maintenance window | Backlog |
| S5 — Informational | Expected validation or user error | Wrong password, missing field | Immediate inline response | None |

### 16.3 Identity and Access Edge Cases

| ID | Scenario | Expected behavior | User message | Recovery | Trace |
|---|---|---|---|---|---|
| EC-001 | Two guests register the same username at the same time | Unique constraint wins; one account is created; the other request is rejected without a partial account | “Username already exists. Please choose a different username.” | Retry with another username; input preserved | N-02, FR-IAM-002 |
| EC-002 | Two guests register the same email with different usernames | Email uniqueness check and database constraint reject the second request | “Email already exists. Please use a different email.” | Retry with another email or reset | N-03, FR-IAM-002 |
| EC-003 | Password and confirmation differ | No account is created; both password fields are cleared; other fields remain | “Passwords do not match.” | Re-enter both passwords | N-01, VR-IAM-004 |
| EC-004 | Admin-created account receives a weak temporary password | The server generates a random password that satisfies policy; first login forces a change | Email instructs the user to change the temporary password | Password-change prompt at first login | FR-ADM-001, N-32 |
| EC-005 | Applicant credential is used at Coordinator Login | No session is created; the portal message is shown; the attempt is logged | “Only coordinators and admin staff can access this portal. Please use the appropriate login page.” | Open Applicant Login | BR-IAM-004 |
| EC-006 | Trainer credential is used at Coordinator Login | No session is created; staff non-superusers are not treated as Coordinators | “Only coordinators and admin staff can access this portal. Please use the appropriate login page.” | Open Trainer Login | BR-IAM-004, RK-03 |
| EC-007 | Superuser credential is used at Applicant Login | No session is created; the Coordinator Login guidance is shown | “Admin accounts must use the Coordinator Login page. Please use the Coordinator Login to access your dashboard.” | Open Coordinator Login | BR-IAM-004 |
| EC-008 | Two reviewers approve the same application concurrently | The first transaction creates one `ApprovedApplicant`; the second receives a conflict and no duplicate is created | “This application has already been processed. Refresh the queue to see the current status.” | Refresh P-28 or P-30 | BR-APP-012, FR-APP-015 |
| EC-009 | Applicant double-clicks Apply or refreshes the confirmation | Only one application is created; the second request is idempotent and returns the existing record | “You already applied for {program_name}.” | Open P-14 | N-11, FR-APP-004 |
| EC-010 | Applicant’s slot count changes between page render and submit | The server re-counts at submit time; if the limit is reached, no record is created | “You have reached the maximum limit of 2 program applications. You currently have {n} program(s) in your account.” | Cancel one application or wait for a decision | M-02, BR-APP-003 |
| EC-011 | User requests profile deletion while an application or enrollment depends on it | The profile is retained; deletion is blocked or converted to a correction request | “Your profile cannot be deleted while an active application or enrollment depends on it. Contact the center for assistance.” | Cancel the application first or contact staff | BR-LPF-011 |
| EC-012 | User submits the learner profile twice in quick succession | One profile is created or updated; the second request is idempotent | “Profile submitted successfully.” | Open P-14 | FR-LPF-001 |
| EC-013 | Applicant turns 18 after creating an account but before profile submission | Age is recalculated at submission; eligibility is based on the submission date | “Applicants must be at least 18 years old to proceed.” | Submit when eligible | M-05, BR-LPF-003 |
| EC-014 | Birthdate is in the future or malformed | Server rejects the value; no profile or application is changed | “Enter a valid birthdate. The date cannot be in the future.” | Correct the field | VR-LPF-007 |
| EC-015 | Selected region, province, city, and barangay do not form a valid PSGC chain | Server rejects the address and preserves the rest of the form | “Please select a valid {field}.” | Reselect the address hierarchy | VR-LPF-003 |
| EC-016 | Session expires while the applicant is completing a long profile form | The form cannot be submitted; a session-expired notice is shown; draft fields are preserved in the browser where possible | “Your session has expired for your security. Please log in again.” | Log in and resume; server-side draft is not assumed | N-36, FR-IAM-010 |
| EC-017 | Account is deactivated while a session is active | The next request is rejected; the session is terminated | “Your account is inactive. Please contact the center for assistance.” | Contact Coordinator | BR-IAM-007 |
| EC-018 | More than five failed logins occur in 10 minutes | The account or IP is throttled for 15 minutes; the response does not reveal whether the username exists | “Too many attempts. Please try again later.” | Wait 15 minutes or reset password | BR-IAM-005, NFR-SEC-004 |
| EC-019 | OTP is requested more than three times in 15 minutes | Additional requests are throttled; the last valid OTP remains valid until expiry | “Too many code requests. Please wait before requesting another code.” | Wait for the window to reset | FR-IAM-009 |
| EC-020 | OTP is entered after 10 minutes or after a successful use | The OTP is rejected and marked expired; a new code is required | “Invalid or expired OTP. Please request a new code.” | Request a new OTP | N-08, BR-IAM-003 |
| EC-021 | Gmail SMTP is unavailable during OTP request | The request is accepted but the user sees a delivery-delay notice; the OTP is not exposed | “We could not send the code right now. Please try again in a few minutes.” | Retry; staff escalation if persistent | D-03, EC-093 |
| EC-022 | Google OAuth returns an unverified email | The account is not linked; the user is asked to verify the email or use password login | “Your Google email is not verified. Please verify it or use your DLL LMSTC password.” | Verify with Google or use password login | FR-IAM-006, BR-IAM-008 |

### 16.4 Application, Enrollment, and Profile Edge Cases

| ID | Scenario | Expected behavior | User message | Recovery | Trace |
|---|---|---|---|---|---|
| EC-023 | Applicant applies when no enrollment event is open and no future event exists | Apply is disabled before the modal; no record is created | “Applications are not open at this time. Please check the event calendar for the next enrollment schedule.” | Wait for the next event | N-41, BR-APP-007 |
| EC-024 | Applicant applies during a future event’s queue window | One queued application is created for that event’s batch; the applicant sees “Queued” and the target batch | “Your application is queued for Batch {batch}. We will review it when enrollment opens.” | Wait for the event to open | BR-APP-007 |
| EC-025 | The future event is cancelled before the queue opens | Queued applications are retained but flagged; staff decide whether to move them to the next event or cancel with notice | “The enrollment schedule changed. Your application remains on file; the center will contact you.” | Staff review queue | BR-APP-007, OQ-04 |
| EC-026 | Applicant applies after Batch 3 is blocked | Apply is disabled and the server rejects any direct request | “Applications are currently blocked. The enrollment cycle has completed all batches (1, 2, and 3). Please wait for the administration to open enrollment for the next cycle (Batch 1).” | Wait for Batch 1 reopening | N-10, BR-ENR-006 |
| EC-027 | Applicant already has an active application for the program | No new record; the existing status is shown | “You already applied for {program_name}.” | Open P-14 | N-11, BR-APP-004 |
| EC-028 | Applicant has two active slots but one is declined after the page loads | The server re-counts at submit and accepts if a slot is free | No error; application is created | None | BR-APP-003 |
| EC-029 | Applicant cancels an application after approval | Cancellation is blocked; withdrawal is handled as a separate staff process | “This application has already been approved. Please contact the center to withdraw.” | Contact staff | BR-APP-011 |
| EC-030 | Applicant cancels a queued application | The queued record is removed and the slot is freed | “Your application for {program_name} has been cancelled.” | Reapply when eligible | N-12, BR-APP-010 |
| EC-031 | Reviewer marks fields incomplete but selects none | The save is rejected; no notification is sent | “Select at least one field or document that needs correction.” | Select at least one item | BR-DMS-003 |
| EC-032 | Applicant resubmits without changing any marked field | The resubmission is accepted but flagged as unchanged for reviewer attention | “Your application was resubmitted. The reviewer will check the updated details.” | Reviewer verifies | FR-APP-014 |
| EC-033 | Reviewer tries to approve their own application | The action is blocked and audited | “You cannot approve your own application.” | Another reviewer processes it | BR-DMS-010 |
| EC-034 | Reviewer approves while the DMS checklist is incomplete | Approval is blocked unless an override reason of at least 20 characters is recorded | “Complete all checklist items or provide an override reason of at least 20 characters.” | Complete checklist or record override | BR-DMS-005, BR-DMS-006 |
| EC-035 | Approval succeeds but the notification email fails | The approval remains committed; in-app notification is created; email is retried and failure is logged | “Application approved. The applicant will see the decision in their dashboard.” | Retry email; staff may contact applicant | FR-NTF-002, EC-093 |
| EC-036 | Program is deleted while applications are pending | Deletion is blocked or requires reassignment; pending applications are not silently orphaned | “This program has active applications and cannot be deleted. Archive it instead.” | Archive or reassign | M-09, FR-PRG-006 |
| EC-037 | Trainer is removed while assigned to an active program | Removal is blocked until learners and sessions are reassigned, or the trainer is deactivated | “Reassign this trainer’s programs and sessions before removal.” | Reassign then remove | M-18, BR-ADM-006 |
| EC-038 | Coordinator ends a batch while a trainer is saving a semester setting | The batch transaction locks the cycle; the late save is rejected or applied to the new cycle only if valid | “The batch has changed. Refresh the page and try again.” | Refresh P-24 | BR-ENR-010, EC-041 |
| EC-039 | Coordinator ends Batch 3 | The cycle becomes `application_blocked`; trainers see the completed state; applications are disabled | “Batch ended successfully. Enrollment is now blocked until Batch 1 is reopened.” | Reopen Batch 1 | N-19, BR-ENR-005 |
| EC-040 | Enrollment event ends exactly at midnight | The event is open through 23:59:59 and closes at 00:00:00 Asia/Manila; the batch activation job runs once | “Enrollment for this event has closed.” | Wait for activation or next event | BR-ENR-003, C-02 |
| EC-041 | Two enrollment events overlap | Only one event may be active for a batch; the second is saved as draft or rejected | “An active enrollment event already exists for this batch.” | Edit or close the existing event | BR-ENR-013 |
| EC-042 | Enrollment event is created with an end date but no end time | The event closes at 23:59:59 on the end date | No error | None | BR-ENR-003 |
| EC-043 | Event dates are edited after applications are queued | Queued applications retain the original target batch; staff must confirm any batch change | “Changing this event may affect queued applications. Continue?” | Confirm and review queue | OQ-04 |
| EC-044 | Learner profile is incomplete when the applicant tries to apply for a second program | The application may be created only if the first-application onboarding rule is satisfied; otherwise the profile gate applies | “Complete your learner profile before applying for another program.” | Complete P-15 | BR-APP-002 |
| EC-045 | Applicant has a declined application and reapplies in the same cycle | The policy blocks or requires admin reset; no duplicate active record is created | “Your previous application for this program was declined. Please contact the center before reapplying.” | Contact staff | BR-APP-005, OQ-03 |
| EC-046 | Walk-in applicant already has an account | Staff links the existing account instead of creating a duplicate; queue number is still issued | “An account with this name or email already exists. Link the existing account?” | Link or cancel | M-19, EC-057 |
| EC-047 | Walk-in approval tries to store the original application in the wrong field | Target behavior: `ApprovedWalkIn.original_application` is set; the code defect is tracked as DEF-01 | “We could not complete the approval. Please try again or contact support.” | Retry after fix; no partial approval | DEF-01, RK-02 |
| EC-048 | Batch target for a queued application no longer exists | The application is flagged `needs_review`; staff reassign or cancel with notice | “Your queued application needs review because the enrollment schedule changed.” | Staff review | BR-APP-007 |
| EC-049 | Applicant’s approved program is archived | The learner retains historical access to records and certificate; new applications are blocked for that program | “This program is no longer accepting new learners. Your records remain available.” | View records | FR-PRG-006 |
| EC-050 | Learner is marked finished but the passer record already exists | `get_or_create` returns the existing passer; no duplicate certificate is issued | “This learner is already recorded as a passer for this program.” | Open P-18 | BR-CERT-001 |

### 16.5 Training, Attendance, and Competency Edge Cases

| ID | Scenario | Expected behavior | User message | Recovery | Trace |
|---|---|---|---|---|---|
| EC-051 | Trainer submits attendance twice for the same session, learner, and date | The second submission updates the existing record; no duplicate is created | “Attendance updated successfully for {date}.” | None | BR-TRN-006, FR-TRN-006 |
| EC-052 | Trainer submits attendance for a date outside the session range | The save is rejected; the date picker is constrained to the session dates | “Select a date within the training session.” | Choose a valid date | VR-TRN-002 |
| EC-053 | Trainer submits attendance after the scheduled end time | The save is accepted and flagged late; the audit records the delay | “Attendance saved. This submission was recorded after the scheduled end time.” | None | BR-TRN-008 |
| EC-054 | Trainer tries to record attendance for an archived session | The session is read-only; no new attendance is accepted | “This session is archived and cannot receive new attendance.” | Restore or create a new session | BR-TRN-012 |
| EC-055 | Trainer opens attendance while another trainer edits the same session | The last valid write wins per learner and date; conflicts are logged; the UI refreshes totals | “Attendance was updated by another user. Review the latest values.” | Refresh P-22 | EC-041, BR-TRN-006 |
| EC-056 | Trainer checks a competency while another tab saves the same learner | The server merges by competency key; no unrelated keys are overwritten | “Competency updated. The latest saved values are shown.” | Refresh P-23 | BR-CMP-002 |
| EC-057 | Program has zero competency items of a type | The type percentage is 0.00%; no division error occurs | “No items configured for this competency type.” | Configure program competencies | BR-CMP-003 |
| EC-058 | Trainer tries to mark a learner finished with incomplete competencies | The action is blocked; a list of incomplete items is shown | “This learner still has incomplete competencies. Complete all competencies before marking as finished.” | Complete competencies | N-21, BR-TRN-010 |
| EC-059 | Trainer tries to mark a learner finished before the program semester is completed | The action is blocked with the semester requirement | “Complete the 3rd semester for this program before marking learners as finished.” | End semester via M-13 | BR-TRN-010, RBAC-AC-06 |
| EC-060 | Trainer marks a learner dropped without a reason | The save is rejected | “Provide a reason for dropping this learner.” | Enter a reason | BR-TRN-011 |
| EC-061 | Trainer tries to edit a passer record | Passer snapshots are immutable; corrections require an admin correction workflow | “Passer records cannot be edited directly. Contact the Coordinator.” | Coordinator correction | BR-CERT-002 |
| EC-062 | Trainer has no assigned program | The trainer dashboard shows an empty state and disables session creation | “You have no assigned programs yet. Contact the Coordinator.” | Coordinator assigns a program | FR-ADM-006 |
| EC-063 | A session’s program is reassigned to another trainer | Historical sessions remain with the original trainer; future sessions use the new assignment | “This session belongs to a previous trainer assignment.” | Create a new session | BR-TRN-003 |
| EC-064 | Attendance percentage denominator is zero | The percentage displays 0.00%, not an error | “No attendance records yet.” | Record attendance | BR-TRN-009 |
| EC-065 | Trainer exports a class report with no learners | The export is generated with headers and a zero-row notice | “No learners match the selected filters.” | Adjust filters | FR-TRN-012 |

### 16.6 Document and File Edge Cases

| ID | Scenario | Expected behavior | User message | Recovery | Trace |
|---|---|---|---|---|---|
| EC-066 | File exceeds 10 MB | The upload is rejected before storage; the form remains filled | “File size must be less than 10MB” | Choose a smaller file | N-27, BR-DOC-001 |
| EC-067 | File extension is allowed but MIME type is not | The file is rejected; the extension is not trusted alone | “Invalid file type. Only PDF, DOC, DOCX, JPG, PNG files are allowed” | Convert the file | N-28, BR-DOC-002 |
| EC-068 | File is renamed with a double extension such as `id.jpg.exe` | The file is rejected and logged as a suspicious upload | “Invalid file type. Only PDF, DOC, DOCX, JPG, PNG files are allowed” | Upload a genuine file | N-28, NFR-SEC-006 |
| EC-069 | Image contains malicious SVG or script content | SVG is not an allowed type; images are re-encoded or served with safe headers | “Invalid file type. Only PDF, DOC, DOCX, JPG, PNG files are allowed” | Upload JPG or PNG | NFR-SEC-006 |
| EC-070 | ID picture is larger than 5 MB or signature larger than 2 MB | The profile is rejected with the specific field error | “Upload a JPG or PNG ID picture no larger than 5 MB.” / “Upload a JPG or PNG signature no larger than 2 MB.” | Resize the image | VR-LPF-013, VR-LPF-014 |
| EC-071 | Upload is interrupted at 90% | No partial document record is created; the temporary file is cleaned up | “The upload was interrupted. Please try again.” | Retry | FR-DOC-001 |
| EC-072 | Object storage is unavailable | The metadata transaction is rolled back; the user sees a retry notice; the error is logged | “We could not save the file right now. Please try again in a few minutes.” | Retry | EC-040, D-01 |
| EC-073 | Document is deleted while a learner is downloading it | The download already started may complete; new requests return 404 | “This document is no longer available.” | Refresh the document list | FR-DOC-007 |
| EC-074 | Admin archives a document that is linked in a notification | The deep link shows the archived document with a read-only banner | “This document has been archived. It is available for reference only.” | View archive | N-25, FR-DOC-007 |
| EC-075 | Bulk upload manifest has 100 rows and 3 invalid rows | Valid rows are created; invalid rows are reported with row numbers and reasons; the import summary is downloadable | “97 rows imported. 3 rows need correction. Download the error report.” | Correct and re-upload failed rows | BR-DOC-010 |
| EC-076 | Bulk upload is set to all-or-nothing and one row fails | No rows are created; the error report lists every failure | “No rows were imported because 3 rows failed validation. Download the error report.” | Fix all rows and retry | BR-DOC-010 |
| EC-077 | Learner requests a document outside their program or batch | The document is not listed and direct access returns 404, not 403, to avoid confirming existence | “This document is not available.” | Contact staff if access is expected | BR-DOC-007, RBAC-AC-03 |
| EC-078 | Document version is entered as `v1` or `1` | The save is rejected with the format example | “Version must use the format 1.0.” | Enter `1.0` | VR-DOC-003 |
| EC-079 | Policy expiry date precedes the effective date | The save is rejected | “Expiry date cannot be before the effective date.” | Correct the dates | VR-DOC-004 |

### 16.7 Ticket, Job, and Notification Edge Cases

| ID | Scenario | Expected behavior | User message | Recovery | Trace |
|---|---|---|---|---|---|
| EC-080 | Ticket ID collision occurs | The generator retries with a new random suffix until unique; no duplicate is saved | None; the user sees the new ticket ID | None | BR-TKT-002 |
| EC-081 | Requester selects “trainer” but has no assigned trainer | The ticket is routed to admin and the requester is told | “No trainer is assigned yet, so your ticket was sent to the admin team.” | Admin responds | BR-TKT-005 |
| EC-082 | Trainer forwards a ticket already resolved | Forwarding is blocked; the ticket must be reopened first | “This ticket is resolved. Reopen it before forwarding.” | Reopen or create a new ticket | BR-TKT-009 |
| EC-083 | Learner replies to a closed ticket | The reply is blocked or creates a new linked ticket per policy | “This ticket is closed. Create a new ticket if you need further help.” | Create a new ticket | BR-TKT-009 |
| EC-084 | Attachment to a ticket exceeds 10 MB | The ticket is not created; the attachment error is shown | “Attachment must be 10 MB or smaller and a supported file type.” | Attach a smaller file | VR-TKT-003 |
| EC-085 | PhilJobNet times out | Internal active jobs are shown; external results show an unavailable notice; the event is logged | “External job listings are temporarily unavailable. Showing jobs posted by DLL LMSTC.” | Retry later | D-05, FR-JOB-007 |
| EC-086 | PhilJobNet HTML structure changes | The scraper returns zero results and raises an alert; the UI falls back gracefully | Same as EC-085 | Update the scraper or switch to an approved API | D-05, RK-05 |
| EC-087 | Saved job URL is removed | The saved record remains with a “no longer available” label; the link is disabled | “This job posting is no longer available.” | Remove the saved job | BR-JOB-006 |
| EC-088 | Job match score is exactly 50.00% | The job is labeled High Match because the rule is “at least 50%” | “High Match” badge | None | BR-JOB-005 |
| EC-089 | Job text contains no program keywords | The score is 0.00%; the job may still be shown as a low match | “Low Match” badge | None | BR-JOB-004 |
| EC-090 | Notification deep link target was deleted | The notification remains; opening it shows a safe message | “This record is no longer available.” | Return to dashboard | 11.6 |
| EC-091 | Notification type is not in the registry | The notification is rejected in validation and logged; the triggering transaction is not rolled back | No user-facing error; monitoring alert | Repair the type mapping | BR-NTF-005, DEF-03 |
| EC-092 | User marks all notifications read while a new one arrives | The new notification remains unread; the count reflects the latest state | None | Refresh | BR-NTF-003 |
| EC-093 | Email bounce occurs for an approval notice | The in-app notification remains; the bounce is logged and staff see a contact warning | “Email delivery failed. Contact the applicant by phone.” | Staff follow-up | EC-021, FR-NTF-002 |
| EC-094 | Event reminder job runs twice | Deduplication by recipient, type, event, and date window prevents duplicates | None | None | BR-NTF-004 |
| EC-095 | User has 100+ unread notifications | The badge shows “99+” and the list paginates | “99+” | Mark all read | 11.6 |

### 16.8 Platform, Data, and Concurrency Edge Cases

| ID | Scenario | Expected behavior | User message | Recovery | Trace |
|---|---|---|---|---|---|
| EC-096 | Database connection drops during a multi-step approval | The transaction rolls back; no partial approval, notification, or passer record remains | “We could not complete the action. Please try again.” | Retry; check P-30 status | FR-APP-019 |
| EC-097 | Server restarts during file upload | Temporary files are cleaned up; no document row exists without a file | “The upload was interrupted. Please try again.” | Retry | EC-071 |
| EC-098 | Two administrators edit the same program | Last valid save wins; the audit records both versions; the later editor sees a warning | “This program was updated by another user. Review the latest changes before saving.” | Refresh and merge | FR-PRG-005 |
| EC-099 | Export exceeds 50,000 rows | The export is queued and delivered by email or download link; the UI explains the delay | “Your export is being prepared. We will notify you when it is ready.” | Wait for notification | FR-REP-001 |
| EC-100 | Export contains a value beginning with `=`, `+`, `-`, or `@` | The value is prefixed with an apostrophe or quoted to prevent spreadsheet formula injection | None | None | NFR-SEC-007 |
| EC-101 | User pastes HTML or JavaScript into a text field | The input is escaped on render; scripts never execute | None | None | NFR-SEC-006 |
| EC-102 | Search query contains SQL or wildcard characters | The query is parameterized and treated as text | “No results found.” | Refine search | NFR-SEC-008 |
| EC-103 | User opens the same form in two tabs and submits both | The server applies idempotency or last-write-wins per entity; duplicate records are prevented | “This record was already updated in another tab.” | Refresh | EC-009 |
| EC-104 | Browser back button is used after logout | The cached page is not re-authorized; protected data is not shown from cache | “Your session has ended. Please log in again.” | Log in | FR-IAM-010 |
| EC-105 | CSRF token is stale after session rotation | The request is rejected; the user is asked to refresh the form | “Your session changed. Please refresh the page and try again.” | Refresh | NFR-SEC-003 |
| EC-106 | User’s system clock is wrong | Server time is authoritative; all timestamps use UTC and display in Asia/Manila | None | None | C-02 |
| EC-107 | Time zone changes from PST to another zone | Display remains Asia/Manila; stored timestamps stay UTC | None | None | C-02 |
| EC-108 | Last Coordinator tries to delete their own account | The action is blocked; at least one active Coordinator must remain | “You cannot delete your own account.” / “The last active Coordinator cannot be deleted.” | Assign another Coordinator | BR-ADM-004, BR-ADM-005 |
| EC-109 | Admin Staff permission is revoked while the user is on a page | The next request is denied; the page may render but actions fail with 403 | “You do not have permission to manage this module.” | Refresh; contact Coordinator | BR-ADM-001 |
| EC-110 | Admin Staff is promoted or demoted during a session | The next request uses the current database role; stale session flags are not trusted | “Your permissions changed. Please refresh.” | Refresh | BR-ADM-001 |
| EC-111 | Applicant requests another applicant’s record by changing the URL ID | The server checks ownership and returns 404; the attempt is audited | “This record is not available.” | Return to own dashboard | RBAC-AC-03 |
| EC-112 | Trainer requests a learner outside assigned programs | The API returns 403 or an empty scoped list; no data is exposed | “You do not have permission to view this learner.” | Contact Coordinator | RBAC-AC-02 |
| EC-113 | Orphaned media file exists without a database row | The weekly reconciliation flags it; cleanup runs after a 7-day grace period | None | Technical cleanup | 15.10 |
| EC-114 | Database row exists but the media file is missing | The UI shows a placeholder and a “file unavailable” notice; staff can request re-upload | “This file is unavailable. Please contact the center.” | Re-upload | 15.10 |
| EC-115 | Duplicate person records are detected by name and birthdate | The records are flagged for review, not merged automatically | “A possible duplicate account was found. Staff will review it.” | Staff merge or confirm | 15.10 |
| EC-116 | System email sends to an invalid address | The send fails; the account remains active; staff see a contact warning | “Email delivery failed.” | Correct the email or contact by phone | EC-093 |
| EC-117 | Notification backlog grows beyond 10,000 unsent emails | The queue drains in priority order; security and decision emails first; alerts fire | None | Scale worker or pause non-critical email | NFR-PERF-004 |
| EC-118 | Audit log write fails during an approval | The approval fails closed because the audit entry is part of the transaction | “We could not complete the action because the audit record could not be written.” | Retry; technical investigation | BR-ADM-008 |
| EC-119 | User uploads a 0-byte file | The upload is rejected as invalid | “The selected file is empty. Please choose another file.” | Choose a valid file | FR-DOC-001 |
| EC-120 | User uploads a file with no extension but valid MIME | The server decides by MIME and file signature; if unsupported, it is rejected | “Invalid file type. Only PDF, DOC, DOCX, JPG, PNG files are allowed” | Convert the file | N-28 |

### 16.9 HTTP Error Pages

| Status | When | Page behavior | User copy | Recovery action |
|---|---|---|---|---|
| 400 | Malformed request or invalid form token | Inline error on the originating page; JSON error envelope for API | “We could not process that request. Please check the form and try again.” | Correct input or refresh |
| 401 | No authenticated session | Redirect to the correct portal login with `next` | “Please log in to continue.” | Log in |
| 403 | Authenticated but not permitted | Styled 403 page or inline banner; no data rendered | “You do not have permission to access this page.” | Return to dashboard or contact Coordinator |
| 404 | Record missing or hidden by scope | Styled 404 page; do not reveal whether the record exists | “We could not find that page or record.” | Return to dashboard |
| 405 | Method not allowed | Styled 405 page; `Allow` header set | “That action is not supported on this page.” | Use the correct action |
| 409 | Conflict such as duplicate approval or stale version | Inline conflict banner with refresh action | “This record changed while you were working. Refresh and review the latest version.” | Refresh |
| 413 | Upload exceeds server limit | Inline file error; form preserved | “File size must be less than 10MB” | Choose a smaller file |
| 422 | Semantic validation failure in API | JSON error envelope with field errors | “Please correct the highlighted fields.” | Correct fields |
| 429 | Rate limit exceeded | Inline throttling notice with retry time | “Too many attempts. Please try again later.” | Wait |
| 500 | Unhandled server error | Styled 500 page with request ID; no stack trace | “Something went wrong. Please try again. If the problem continues, contact support.” | Retry or contact support with request ID |
| 502 | Upstream service error | Styled 502 page or degraded component | “A connected service is temporarily unavailable. Please try again.” | Retry |
| 503 | Maintenance or capacity | Maintenance page with expected return time | “DLL LMSTC is temporarily unavailable for maintenance. Please try again shortly.” | Retry |
| 504 | Upstream timeout | Degraded component with retry | “The request took too long. Please try again.” | Retry |

### 16.10 Standard API Error Envelope

```json
{
  "error": {
    "code": "APPLICATION_DUPLICATE",
    "message": "You already applied for this program.",
    "field_errors": {
      "program_id": "An active application already exists for this program."
    },
    "request_id": "req_01J8Z3K4M5N6P7Q8R9S0T1U2V3",
    "retryable": false
  }
}
```

| Field | Type | Rule |
|---|---|---|
| `error.code` | string | Stable uppercase code from the register in 18.6 |
| `error.message` | string | User-safe sentence; may be shown directly |
| `error.field_errors` | object | Optional map of field name to message |
| `error.request_id` | string | Correlation ID also written to logs |
| `error.retryable` | boolean | True only for transient failures |
| `error.details` | object | Optional non-sensitive context such as `current_status` |

### 16.11 Concurrency and Idempotency Matrix

| Operation | Concurrency risk | Control | Idempotency key | On conflict |
|---|---|---|---|---|
| Register account | Duplicate username or email | Unique constraints | Normalized username/email | Reject second request |
| Submit application | Double submit or slot race | Unique applicant + program; slot count in transaction | `applicant_id + program_id + cycle_id` | Return existing application |
| Approve application | Two reviewers | Row lock or conditional update on `status=Pending` | `application_id + action_version` | 409; no duplicate approved record |
| Decline application | Two reviewers | Conditional update on status | `application_id + action_version` | 409; show current status |
| Create attendance | Double submit | Unique training + student + date; upsert | `training_id + student_id + date` | Update existing row |
| Update competency | Two tabs | Merge by competency index; optimistic version | `applicant_id + program_id + version` | Merge or 409 if version stale |
| Create ticket | Double click | Server-side deduplication window of 10 seconds | `requester_id + subject_hash + 10s` | Return existing ticket |
| Add ticket response | Double click | Client disables button; server accepts one identical response per 5 seconds | `ticket_id + responder_id + body_hash` | Return existing response |
| Upload document | Retry after timeout | Content hash check within program scope | `sha256 + program_id + title` | Return existing document or 409 |
| End semester | Double click | Conditional update on `status=ongoing` and `active_semester=3` | `trainer_id + program_id + batch_id` | 409; already completed |
| End batch | Double click | Cycle row lock and `cycle_state` guard | `batch_cycle_id + current_batch` | 409; show new state |
| Mark passer | Double click | Unique applicant + program; `get_or_create` | `applicant_id + program_id` | Return existing passer |
| Save job match | Repeat save | Unique user + URL; upsert | `user_id + job_url` | Update score |
| Send notification | Retry | Dedup key per event and recipient | `event_id + recipient_id + type` | Skip duplicate |

### 16.12 Partial Failure and Compensation

| Operation | Partial failure | Compensation | User-visible result |
|---|---|---|---|
| Approval with email | Approval commits, email fails | Email retry queue; in-app notification remains; staff alert after 3 failures | Approved; “email pending” warning only for staff |
| Application with admin notification | Application commits, notification fails | Notification retry; no rollback of application | Application pending; staff still see queue count |
| Document upload | File stored, metadata fails | Delete orphan file asynchronously; audit cleanup | Upload error; retry |
| Metadata saved, file missing | Document record exists without file | Mark `file_missing`; hide download; request re-upload | “File unavailable” |
| Batch end with semester reset | Batch state changes, reset fails | Entire transaction rolls back; no partial reset | “Batch could not be ended. Please try again.” |
| Passer creation with certificate | Passer created, PDF generation fails | Certificate generated on demand; passer record remains | Certificate page offers retry |
| Bulk import | Some rows fail | Commit valid rows unless all-or-nothing; error report | Partial success summary |
| Ticket creation with attachment | Ticket saved, attachment fails | Ticket is not created; transaction rolls back | Attachment error; retry |
| Admin account creation with email | Account created, email fails | Account remains; temporary password shown once to Coordinator; email retry | Account created; Coordinator shares credentials securely |

### 16.13 Error Handling Flow

```mermaid
flowchart TD
    A["Request received"] --> B{"Authenticated?"}
    B -- No --> B1["401 or redirect to portal login"]
    B -- Yes --> C{"Authorized for record and action?"}
    C -- No --> C1["403 or 404 for hidden records"]
    C -- Yes --> D{"Input valid?"}
    D -- No --> D1["422 or inline field errors; preserve input"]
    D -- Yes --> E{"Business rule satisfied?"}
    E -- No --> E1["409 or inline rule message; no write"]
    E -- Yes --> F["Begin transaction"]
    F --> G{"Write and audit succeed?"}
    G -- No --> G1["Rollback; log request ID; 500 or 503"]
    G -- Yes --> H{"Side effects required?"}
    H -- No --> I["Commit and show success"]
    H -- Yes --> J["Commit core record; queue notifications and emails"]
    J --> K{"Side effect delivered?"}
    K -- Yes --> I
    K -- No --> K1["Keep committed record; retry side effect; alert if repeated"]
    K1 --> I
```

### 16.14 Application Status State Model

```mermaid
stateDiagram-v2
    [*] --> Pending: Submit application
    Pending --> Queued: Future event exists
    Queued --> Pending: Enrollment opens
    Pending --> UnderReview: Reviewer marks fields incomplete
    UnderReview --> Pending: Applicant resubmits
    Pending --> Approved: Reviewer approves
    Pending --> Declined: Reviewer declines with reason
    Pending --> Rejected: Invalid or duplicate application
    Pending --> Cancelled: Applicant cancels
    Queued --> Cancelled: Applicant cancels
    UnderReview --> Cancelled: Applicant cancels
    Approved --> Finished: Trainer marks finished
    Approved --> Dropped: Trainer marks dropped with reason
    Finished --> [*]
    Dropped --> [*]
    Declined --> [*]
    Rejected --> [*]
    Cancelled --> [*]
```

| State | Applicant can edit | Staff action | Visible badge | Notes |
|---|---|---|---|---|
| Pending | Limited to marked fields | Review, mark incomplete, approve, decline, reject | Pending | Default after submission |
| Queued | Cancel | Review queue, reassign target batch | Queued for Batch {n} | Not yet in the active review queue |
| Under Review | Marked fields only | Review, approve, decline | Needs Correction | `is_under_review=true` |
| Approved | Profile edits only | View, manage enrollment | Approved | Learner record exists |
| Declined | No; contact staff | View reason | Declined | Reason retained |
| Rejected | No | View audit | Rejected | Invalid or duplicate |
| Cancelled | No | View audit | Cancelled | Slot freed |
| Finished | No | View certificate | Completed | Passer record exists |
| Dropped | No | View reason | Dropped | Historical records retained |

### 16.15 Recovery Playbooks

| Playbook | Trigger | Steps | Owner | Verification |
|---|---|---|---|---|
| RP-01 Login outage | Login 5xx or auth provider failure | Check application-host status, Neon and Redis connectivity, environment variables, and Sanctum domain configuration; fail over if available; communicate status | Technical owner | Test applicant, trainer, and Coordinator logins |
| RP-02 Application submission failure | Spike in 5xx on application endpoint | Check database locks, unique constraint errors, queue state; replay failed requests from logs if idempotent | Technical owner | Submit a test application in staging |
| RP-03 Approval inconsistency | Approved record without expected application/passer link | Freeze affected queue, compare `ProgramApplication`, `ApprovedApplicant`, `DMSApproval`; repair in a transaction with audit | Data owner | Reconcile counts by program and batch |
| RP-04 File storage failure | Upload errors or missing files | Check S3-compatible bucket policy, credentials, endpoint, and lifecycle rules; restore missing files from bucket versioning; mark unavailable records | Technical owner | Upload and download test files |
| RP-05 Email delivery failure | Bounce or SMTP error spike | Check Gmail app password, quota, spam policy; retry queue; contact affected users by phone if security-related | Operations lead | Send test OTP and approval email |
| RP-06 Batch state corruption | Invalid `current_batch` or cycle state | Restore from audit log and backup; recompute completion matrix; notify Coordinator | Data owner | End-to-end batch test in staging |
| RP-07 Data exposure | Suspected cross-account access | Contain access, rotate secrets, preserve logs, assess scope, notify DPO, follow breach procedure | DPO and technical owner | Incident report and control fix |
| RP-08 PhilJobNet failure | Timeout or zero results | Confirm external availability; disable external tab; show internal jobs; monitor | Technical owner | Recommendation page loads with fallback |

### 16.16 Edge Case Acceptance Checklist

| Check | Criterion |
|---|---|
| EC-001 to EC-022 | Identity edge cases pass in staging with concurrent requests |
| EC-023 to EC-050 | Application and enrollment edge cases pass with cycle simulation |
| EC-051 to EC-065 | Training edge cases pass with multi-day sessions and concurrent trainers |
| EC-066 to EC-079 | File edge cases pass with oversized, malformed, and interrupted uploads |
| EC-080 to EC-095 | Ticket, job, and notification edge cases pass with service stubs |
| EC-096 to EC-120 | Platform edge cases pass in a failure-injection environment |
| Error pages | 400, 401, 403, 404, 405, 409, 413, 429, 500, 502, 503, and 504 render consistently |
| Idempotency | Duplicate submissions produce one record for every write in 16.11 |
| Audit | Every consequential failure and compensation is traceable by request ID |
| Copy | No error exposes internals or another applicant’s data |

---

## 17. Non-Functional Requirements

### 17.1 NFR Format and Priority

Each non-functional requirement has a measurable target, a verification method, and an owner. Priority follows the same MoSCoW scale as functional requirements. Targets apply to the production environment under normal load unless a stress condition is stated.

| Priority | Meaning | Release rule |
|---|---|---|
| Must | Required for launch; failure blocks release | Verified in staging and production smoke test |
| Should | Important; may ship with a documented exception | Exception approved by product owner |
| Could | Desirable; scheduled after launch | Backlog |
| Won’t | Explicitly excluded from this release | Documented in Section 4 |

### 17.2 Performance

| ID | Requirement | Target | Measurement | Priority |
|---|---|---|---|---|
| NFR-PERF-001 | Public page response time | P95 ≤ 1.5 s server response; P95 ≤ 3 s full load on a 4G connection | Application access logs and synthetic checks | Must |
| NFR-PERF-002 | Authenticated dashboard response time | P95 ≤ 2.0 s server response for dashboards with ≤100 records | APM or request timing | Must |
| NFR-PERF-003 | API read latency | P95 ≤ 500 ms for single-record reads; P95 ≤ 1.5 s for paginated lists | Endpoint timing | Must |
| NFR-PERF-004 | API write latency and email queue | P95 ≤ 800 ms for writes; notification/email side effects queued within 5 s; queue drains at ≥1,000 messages per hour | Timing and queue metrics | Must |
| NFR-PERF-005 | Search and filtering | P95 ≤ 1.0 s for applicant, document, and job searches over ≤50,000 rows | Query timing | Should |
| NFR-PERF-006 | File upload | A 10 MB file uploads within 30 s on a 10 Mbps connection; progress feedback shown after 300 ms | Browser and server timing | Must |
| NFR-PERF-007 | Certificate PDF generation | P95 ≤ 3 s for a single certificate; ≤30 s for a batch of 50 | Worker timing | Should |
| NFR-PERF-008 | Excel export | ≤10,000 rows within 15 s; larger exports queued with a download link | Export timing | Must |
| NFR-PERF-009 | Page weight | Initial HTML shell ≤30 KB compressed; CSS ≤60 KB; route JS ≤200 KB gzipped per route; no single JS chunk >200 KB gzipped | Lighthouse and bundle report | Should |
| NFR-PERF-010 | Image delivery | Program images served as WebP with `srcset`; hero image ≤200 KB at 1440 px | Lighthouse | Should |
| NFR-PERF-011 | Cold start | First request after deploy ≤3 s; Neon scale-to-zero wake ≤800 ms; warm requests meet NFR-PERF-001 | Neon metrics, application metrics, synthetic checks | Should |
| NFR-PERF-012 | Database query budget | ≤10 queries per list or single-record endpoint; ≤25 for dashboard bootstrap; zero N+1; eager loading with `with()` and pagination | Query count test | Must |

### 17.3 Scalability and Capacity

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-SCALE-001 | Concurrent users | Support 300 concurrent authenticated users with no degradation beyond the performance targets | Load test with 300 virtual users |
| NFR-SCALE-002 | Applicant volume | Support 10,000 applicant accounts and 25,000 applications per cycle | Seed-data load test |
| NFR-SCALE-003 | Training records | Support 500,000 attendance rows and 1,000,000 competency item states | Query plan and load test |
| NFR-SCALE-004 | Document storage | Support 50,000 documents and 100 GB object storage with no listing degradation | Storage load test |
| NFR-SCALE-005 | Notification volume | Support 100,000 notifications per cycle with pagination and 24-month retention | Volume test |
| NFR-SCALE-006 | Horizontal scaling | The SPA is served as static assets; the API tier is stateless; sessions, cache, and queues use Redis; media uses S3-compatible object storage; no local disk state | Architecture review and scale-out test |
| NFR-SCALE-007 | Background jobs | Notification, email, export, and reminder jobs run outside the request cycle and can be retried | Job runner test |
| NFR-SCALE-008 | Growth headroom | Capacity plan covers 2× the projected first-year volume before a plan change is required | Quarterly capacity review |

### 17.4 Availability and Reliability

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-AVAIL-001 | Production availability | ≥99.5% monthly uptime, excluding announced maintenance | Uptime monitor |
| NFR-AVAIL-002 | Planned maintenance | Announced ≥48 hours in advance; outside 08:00–18:00 Asia/Manila on training days | Change log |
| NFR-AVAIL-003 | Recovery point objective | ≤24 hours for database; ≤24 hours for media | Backup report |
| NFR-AVAIL-004 | Recovery time objective | ≤8 business hours for a full restore; ≤2 hours for a single-record repair | Restore drill |
| NFR-AVAIL-005 | Graceful degradation | If PhilJobNet or email is unavailable, core enrollment, training, and document workflows continue | Failure injection |
| NFR-AVAIL-006 | Database failover | Neon point-in-time restore or branch restore procedure documented and tested quarterly; pooled connection recovery within 60 s | Drill record |
| NFR-AVAIL-007 | Error budget | If monthly availability falls below 99.5%, non-critical releases pause until the cause is fixed | Incident review |
| NFR-AVAIL-008 | Data integrity | No committed transaction may leave an orphaned approval, passer, attendance, or document record | Reconciliation tests |

### 17.5 Security

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-SEC-001 | Authentication | All protected routes require an authenticated session; role and ownership checks occur server-side on every request | Route inventory and penetration test |
| NFR-SEC-002 | Password storage | Passwords hashed with Laravel `Hash::make` using Argon2id; legacy Django PBKDF2 hashes are rehashed on first successful login; never logged or displayed | Code review and database inspection |
| NFR-SEC-003 | CSRF protection | All state-changing browser requests require a valid CSRF token; API uses same-site session cookies plus CSRF or token auth | Automated tests |
| NFR-SEC-004 | Rate limiting | Login: 5 failures per 10 minutes per account/IP; OTP: 3 requests per 15 minutes; API: 60 reads and 30 writes per minute per user; file upload: 20 per hour per user | Load and abuse tests |
| NFR-SEC-005 | Transport security | TLS 1.2+ enforced; HSTS enabled in production; secure and HttpOnly cookies; `SameSite=Lax` or stricter | Header scan |
| NFR-SEC-006 | Input and output safety | All user content escaped; file uploads validated by extension, MIME, and signature; SVG and executable content rejected; images served with safe headers | SAST/DAST and manual test |
| NFR-SEC-007 | Spreadsheet safety | Exports neutralize formula injection for values beginning with `=`, `+`, `-`, or `@` | Export test |
| NFR-SEC-008 | Injection prevention | All database access uses parameterized queries or the ORM; no raw string interpolation with user input | Code review and SAST |
| NFR-SEC-009 | Authorization testing | Every object-level endpoint has a negative test for another user’s ID | Test suite |
| NFR-SEC-010 | Secrets management | Secrets stored in the application host’s secret manager or encrypted environment variables; never committed; rotated on exposure | Secret scan |
| NFR-SEC-011 | Security headers | `Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and frame protection configured | Header scan |
| NFR-SEC-012 | Dependency security | Automated dependency audit at least monthly; critical vulnerabilities patched within 7 days | Dependency report |
| NFR-SEC-013 | Logging safety | Passwords, OTPs, session tokens, and full ID numbers are redacted from logs | Log review |
| NFR-SEC-014 | Penetration test | Independent test before general availability and annually thereafter | Test report |
| NFR-SEC-015 | Admin separation | Coordinator routes require the `coordinator` role; Admin Staff routes require `admin_staff` plus an explicit permission; trainer routes require `trainer` with program scope | Authorization test |
| NFR-SEC-016 | Session security | Session ID rotated on login and privilege change; idle timeout 30 minutes for Admin Staff and Coordinators, 60 minutes for trainers, 2 hours for applicants, learners, and passers; absolute timeout 8 hours for Admin Staff and Coordinators, 12 hours for others; concurrent sessions 2 for admin roles and 3 for others | Session test |
| NFR-SEC-017 | File serving | Private files served through authorized views or signed URLs with short expiry; bucket listing disabled | Access test |
| NFR-SEC-018 | Audit integrity | Audit records are append-only to application users and retained for seven years | Database permission review |

### 17.6 Privacy and Regulatory Compliance

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-PRIV-001 | Data Privacy Act compliance | Processing follows RA 10173: lawful basis, transparency, proportionality, retention, and security | DPO review |
| NFR-PRIV-002 | Privacy notice | Notice shown at registration and before profile submission; consent timestamp and version stored | UX and database review |
| NFR-PRIV-003 | Data minimization | Only fields listed in Section 15 are collected; optional fields are labeled | Field inventory |
| NFR-PRIV-004 | Data subject rights | Access, correction, erasure where lawful, portability, and complaint channels documented and operable within 15 business days | DSR drill |
| NFR-PRIV-005 | Breach response | Detect, contain, assess, notify NPC and affected persons within the period required by law, and document remediation | Tabletop exercise |
| NFR-PRIV-006 | Vendor management | Neon, the Redis provider, the S3-compatible storage provider, the application host, Google, and Gmail are reviewed for data processing terms and security posture | Vendor register |
| NFR-PRIV-007 | Retention | Automated purge or anonymization follows the schedule in 15.7; legal holds override purge | Purge audit |
| NFR-PRIV-008 | Access logging | Sensitive document views and exports are logged with actor, time, and purpose | Audit sample |
| NFR-PRIV-009 | Privacy impact assessment | DPIA completed for learner profiles, documents, job matching, and employer features before launch | DPIA sign-off |
| NFR-PRIV-010 | Consent withdrawal | Withdrawal is recorded; processing stops where consent is the basis; lawful retention obligations are explained | Workflow test |

### 17.7 Accessibility

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-ACC-001 | WCAG conformance | WCAG 2.1 Level AA for all learner, trainer, and admin pages | Manual audit plus axe |
| NFR-ACC-002 | Keyboard access | Every interactive element reachable and operable by keyboard; visible focus indicator | Keyboard-only test |
| NFR-ACC-003 | Screen reader semantics | Landmarks, headings, labels, table headers, and live regions are correct; modals trap focus and restore it on close | NVDA/JAWS/VoiceOver test |
| NFR-ACC-004 | Color contrast | Text contrast ≥4.5:1; large text ≥3:1; UI components ≥3:1 | Contrast scan |
| NFR-ACC-005 | Color independence | Status uses text, icon, or pattern in addition to color | Visual review |
| NFR-ACC-006 | Form errors | Errors are announced, associated with fields, and summarized at the top of the form | Screen reader test |
| NFR-ACC-007 | Target size | Touch targets ≥44 × 44 CSS px | Mobile audit |
| NFR-ACC-008 | Zoom and reflow | Usable at 200% zoom and 320 px width without loss of content or function | Browser test |
| NFR-ACC-009 | Motion | Respect `prefers-reduced-motion`; no auto-playing motion that cannot be paused | Code review |
| NFR-ACC-010 | Alternative text | Informative images have alt text; decorative images are hidden | Content audit |
| NFR-ACC-011 | Document accessibility | PDFs have reading order and tagged headings where generated by the system | PDF check |
| NFR-ACC-012 | Language | Page language declared as English; Filipino terms marked where used | HTML audit |

### 17.8 Compatibility and Responsiveness

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-COMPAT-001 | Desktop browsers | Current and previous major versions of Chrome, Edge, Firefox, and Safari | Browser matrix test |
| NFR-COMPAT-002 | Mobile browsers | Chrome Android, Safari iOS, and Samsung Internet current versions | Device test |
| NFR-COMPAT-003 | Minimum viewport | Fully usable at 360 × 640 CSS px; no horizontal scrolling except wide tables with a scroll container | Responsive test |
| NFR-COMPAT-004 | Tablet layout | Sidebar collapses to a drawer; forms remain single-column below 768 px | Responsive test |
| NFR-COMPAT-005 | Intermittent connectivity | Forms warn before losing unsaved changes; retries are safe; no duplicate submissions | Network throttling test |
| NFR-COMPAT-006 | Print | Certificates and reports print on A4 with correct margins and no navigation chrome | Print preview |
| NFR-COMPAT-007 | PDF output | Text selectable; embedded fonts; correct Filipino characters | PDF inspection |
| NFR-COMPAT-008 | Email rendering | Notification emails render in Gmail web and mobile with plain-text fallback | Litmus or manual test |

### 17.9 Usability and User Experience

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-UX-001 | Task success | ≥90% of usability-test participants complete application, attendance, and approval tasks without help | Moderated test |
| NFR-UX-002 | Learnability | New staff complete the approval workflow in ≤10 minutes after training | Pilot observation |
| NFR-UX-003 | Error prevention | Destructive actions require confirmation; irreversible actions require typed confirmation or reason | Design review |
| NFR-UX-004 | Consistency | Same action uses the same label and placement across applicant, trainer, and admin surfaces | Design audit |
| NFR-UX-005 | Feedback | Every action longer than 300 ms shows a busy state; every write shows success or failure | Interaction review |
| NFR-UX-006 | Readability | Body text ≥16 px; line length ≤80 characters on desktop; plain language at Grade 8–10 reading level | Content review |
| NFR-UX-007 | Empty states | Every list and dashboard has an explanatory empty state with a next action | UI review |
| NFR-UX-008 | Mobile forms | Inputs use appropriate keyboards and autocomplete; long forms are sectioned with progress | Mobile test |
| NFR-UX-009 | Satisfaction | System Usability Scale ≥75 among pilot users | Survey |
| NFR-UX-010 | Support burden | ≤5% of active users submit a usability-related ticket per month | Ticket tagging |

### 17.10 Observability and Operations

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-OBS-001 | Structured logging | JSON logs with timestamp, level, request ID, user ID (hashed where required), route, status, latency, and error code | Log sample |
| NFR-OBS-002 | Error tracking | Unhandled exceptions grouped with stack trace, release, and request ID; PII scrubbed | Sentry or equivalent |
| NFR-OBS-003 | Metrics | Request rate, error rate, latency, database connections, queue depth, email failures, job scraper failures, login failures | Dashboard review |
| NFR-OBS-004 | Alerts | S1/S2 alerts page the on-call owner; S3 alerts create a ticket; thresholds documented | Alert test |
| NFR-OBS-005 | Audit trail | Security, approval, permission, batch, and document events searchable by actor, target, and date | Audit query |
| NFR-OBS-006 | Health checks | `/healthz` and `/readyz` report application and database status without exposing secrets | Monitoring check |
| NFR-OBS-007 | Retention | Application logs 90 days hot, 1 year cold; audit logs 7 years; metrics 13 months | Retention review |
| NFR-OBS-008 | Runbooks | Every S1/S2 alert links to a runbook with owner, diagnosis, and recovery steps | Runbook drill |

### 17.11 Maintainability and Quality

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-MAINT-001 | Automated tests | ≥80% line coverage for business-critical modules; every FR has at least one acceptance test | CI report |
| NFR-MAINT-002 | Regression suite | Smoke suite runs on every deploy; full suite runs nightly | CI pipeline |
| NFR-MAINT-003 | Code review | All changes require review by a second developer; security-sensitive changes require a security checklist | Pull request policy |
| NFR-MAINT-004 | Migrations | Every schema change is reversible or has a documented forward-fix; migrations tested on a production copy | Migration review |
| NFR-MAINT-005 | Feature flags | Risky features can be disabled without a deploy | Flag inventory |
| NFR-MAINT-006 | Documentation | Architecture, data model, runbooks, and API docs updated with each release | Docs review |
| NFR-MAINT-007 | Dependency updates | Security patches within 7 days; minor updates monthly; major updates quarterly | Dependency report |
| NFR-MAINT-008 | Technical debt | Debt register reviewed monthly; no release increases critical debt without a remediation plan | Debt review |
| NFR-MAINT-009 | Environment parity | Staging mirrors production configuration except scale and secrets | Configuration diff |
| NFR-MAINT-010 | Data seeding | Staging uses synthetic data; production data is never copied to staging without masking | Data audit |

### 17.12 Localization, Content, and Time

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-L10N-001 | Language | English is the interface language; Filipino may be used in explanatory content with English labels | Content review |
| NFR-L10N-002 | Time zone | All timestamps stored in UTC and displayed in Asia/Manila (UTC+8) | Time-zone test |
| NFR-L10N-003 | Date format | Display `DD Mon YYYY` (for example, `24 Nov 2026`); machine formats use ISO 8601 | UI review |
| NFR-L10N-004 | Time format | 12-hour with AM/PM in the interface; 24-hour in exports where configured | UI review |
| NFR-L10N-005 | Numbers and currency | Thousands separators and two decimals for percentages; Philippine peso for any monetary field | UI review |
| NFR-L10N-006 | Names | Support Filipino names with spaces, hyphens, apostrophes, and extensions such as Jr., Sr., and III | Validation test |
| NFR-L10N-007 | Address | PSGC hierarchy for region, province, city or municipality, and barangay | Address test |
| NFR-L10N-008 | Phone | Accept PH mobile `09XXXXXXXXX` and landline formats with area code | Validation test |
| NFR-L10N-009 | Content governance | Copy changes are reviewed by the product owner; legal or privacy copy is reviewed by the DPO | Content log |

### 17.13 Backup, Recovery, and Business Continuity

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-BACKUP-001 | Database backup | Daily `pg_dump` retained 35 days plus Neon point-in-time restore within the plan window | Backup report |
| NFR-BACKUP-002 | Media backup | Daily object-storage snapshot or replicated bucket | Storage report |
| NFR-BACKUP-003 | Restore drill | Quarterly restore to staging with a documented result | Drill record |
| NFR-BACKUP-004 | Backup encryption | Encrypted at rest and in transit; access restricted to two named roles | Access review |
| NFR-BACKUP-005 | Continuity | A manual paper/Excel fallback exists for application intake and attendance if the system is down for more than 4 hours | Continuity test |
| NFR-BACKUP-006 | Restoration audit | Every restore records who, when, why, and what was restored | Audit log |

### 17.14 Cost and Resource Constraints

| ID | Requirement | Target | Verification |
|---|---|---|---|
| NFR-COST-001 | Hosting cost | Stay within the approved Neon, Redis, S3-compatible storage, and application-host plan for the first year; alert at 80% of quota | Billing dashboard |
| NFR-COST-002 | Email quota | Gmail sending limits are monitored; transactional volume stays below the provider limit | Email metrics |
| NFR-COST-003 | Storage cost | Media retention and purge prevent unbounded storage growth | Storage report |
| NFR-COST-004 | Query efficiency | No full-table scan on a table over 10,000 rows in a user-facing request | Query plan review |

### 17.15 NFR Verification Matrix

| Area | Test method | Environment | Frequency | Owner |
|---|---|---|---|---|
| Performance | k6 or Locust load test; Lighthouse | Staging with production-like data | Before each major release | Technical owner |
| Scalability | Seed 10,000 accounts and 25,000 applications; run load test | Staging | Quarterly | Technical owner |
| Availability | Synthetic uptime checks every minute | Production | Continuous | Operations lead |
| Security | SAST, DAST, dependency scan, penetration test | CI and staging | Every release; annual pen test | Security owner |
| Privacy | DPO review and DSR drill | Production process | Quarterly | DPO |
| Accessibility | axe scan plus manual keyboard and screen reader test | Staging | Every major release | Product designer |
| Compatibility | Browser and device matrix | Staging | Every major release | QA |
| Usability | Moderated task test with 5–8 users | Pilot | Before GA and after major changes | Product owner |
| Observability | Alert and runbook drill | Production | Quarterly | Operations lead |
| Backup | Restore drill | Staging | Quarterly | Technical owner |

### 17.16 NFR Acceptance Criteria

| Criterion | Release gate |
|---|---|
| All Must NFRs are verified or have an approved, time-bound exception | Required |
| No open S1 or S2 security finding | Required |
| P95 performance targets met in staging at 2× expected peak | Required |
| WCAG 2.1 AA audit completed with no critical or serious issues | Required |
| Restore drill completed within RTO | Required |
| DPO signs off on privacy notice, retention, and DPIA | Required |
| On-call rota and runbooks published | Required |
| Monitoring dashboards and alerts live | Required |

---

## 18. Integrations & APIs

### 18.1 Integration Principles

| Principle | Requirement |
|---|---|
| Server-side secrets | Database, SMTP, OAuth, and storage credentials exist only in server environment variables |
| Least privilege | Each integration uses the minimum scope, role, or bucket permission required |
| Timeout and retry | Every external call has a timeout, bounded retry, and a user-visible fallback |
| Idempotency | Retried writes carry an idempotency key and cannot duplicate records |
| Data minimization | Only the fields required for the integration are sent |
| Attribution | External job data retains its source and link; no scraping of private or authenticated pages |
| Observability | Every integration records success, latency, failure reason, and correlation ID |
| Versioning | Public API changes are additive within a major version; breaking changes require a new version |
| Failure isolation | A failed email, scraper, or PDF service does not roll back a committed enrollment decision |

### 18.2 Integration Inventory

| Integration | Direction | Purpose | Protocol | Auth | Owner | Fallback |
|---|---|---|---|---|---|---|
| Neon PostgreSQL | Bidirectional | Primary relational data store; pooled runtime connections and direct migration connections | PostgreSQL over TLS (`sslmode=require`) | Database URL and least-privilege role | Technical owner | Restore from `pg_dump` or Neon point-in-time restore |
| Redis | Bidirectional | Sessions, cache, queues, rate-limit counters, step-up window state | Redis protocol over TLS | Redis URL and ACL user | Technical owner | Fail closed for sessions; cache bypass to PostgreSQL; queue retry |
| S3-compatible object storage | Bidirectional | Program images, IDs, signatures, documents, ticket attachments, export artifacts, certificates | HTTPS object API | Server-side credentials; 5-minute presigned URLs | Technical owner | Queue retry; serve placeholder; no metadata commit without a stored object |
| Application host | Deployment | SPA static assets, Laravel API, queue workers, scheduler, TLS, environment | HTTPS | Platform account | Technical owner | Manual redeploy or maintenance page |
| Gmail SMTP | Outbound | OTP, welcome, approval, correction, completion, ticket email | SMTP over TLS | App password | Operations lead | Retry queue; phone follow-up for security events |
| Google OAuth 2.0 | Inbound/outbound | Applicant social login | OAuth 2.0 / OpenID Connect | Client ID and secret; PKCE | Technical owner | Password login |
| PhilJobNet | Inbound | External job listings for passers | HTTPS HTML or approved API | None for public pages | Technical owner | Internal job posts only |
| Excel export | Outbound | Applicant, attendance, competency, document, audit exports | `.xlsx` | None | Technical owner | CSV |
| PDF generation | Outbound | Certificates and profile summaries | PDF | None | Technical owner | HTML print view |
| Browser APIs | Client | File picker, download, print, clipboard | Browser | User permission | Frontend owner | Standard form upload and link download |

### 18.3 Integration Data Flow

```mermaid
flowchart LR
    U["Applicant, Trainer, Admin"] --> SPA["Vue SPA on application host"]
    SPA -->|Sanctum cookie + JSON| API["Laravel API"]
    API --> DB[("Neon PostgreSQL (pooled)")]
    API --> RC[("Redis: session, cache, queue")]
    API --> ST[("S3-compatible private storage")]
    API --> MAIL["Gmail SMTP"]
    API --> PDF["PDF renderer"]
    API --> XLS["Excel exporter"]
    API --> PJN["PhilJobNet"]
    G["Google OAuth"] --> API
    Q["Queue worker"] --> MAIL
    Q --> ST
    SCH["Scheduler"] --> API
```

### 18.4 API Conventions

| Convention | Rule |
|---|---|
| Base path | `/api/v1/` |
| Format | JSON request and response; UTF-8 |
| Dates | ISO 8601 with timezone for timestamps; `YYYY-MM-DD` for date-only fields |
| IDs | Integer database IDs are internal; public references use opaque IDs where enumeration is a risk |
| Authentication | Same-origin session cookie for browser clients; `Authorization: Bearer` for service clients where enabled |
| CSRF | `X-CSRFToken` header required for state-changing browser requests |
| Pagination | `page` and `page_size`; default 20, maximum 100; response includes `count`, `next`, `previous`, `results` |
| Filtering | Query parameters documented per endpoint; unknown parameters ignored |
| Sorting | `ordering` with a leading `-` for descending; allowlist per endpoint |
| Idempotency | `Idempotency-Key` header for POST operations that create records |
| Errors | Standard envelope in 16.10; stable error codes in 18.6 |
| Request ID | `X-Request-ID` accepted or generated and returned on every response |
| Versioning | Major version in the path; additive fields are not breaking |
| Deprecation | 90 days’ notice, `Sunset` header, and migration note |
| CORS | Exact SPA origin allowlist with credentials on the shared registrable domain; no wildcard |
| Compression | gzip or Brotli for JSON and text responses |
| Caching | Public catalog responses may be cached for 60 seconds; private responses use `Cache-Control: no-store` |

### 18.5 Public and Authentication Endpoints

| ID | Method | Path | Auth | Purpose | Success | Key errors |
|---|---|---|---|---|---|---|
| API-001 | POST | `/api/v1/auth/login` | Public | Authenticate an applicant, trainer, or Coordinator through the correct portal | `200` with user summary and redirect target; session cookie set | `AUTH_INVALID_CREDENTIALS`, `AUTH_PORTAL_MISMATCH`, `AUTH_RATE_LIMITED`, `AUTH_INACTIVE` |
| API-002 | POST | `/api/v1/auth/logout` | Authenticated | End the session and clear the cookie | `204` | `AUTH_SESSION_EXPIRED` |
| API-003 | GET | `/api/v1/auth/me` | Authenticated | Return the current user, role, permissions, and profile state | `200` with `id`, `role`, `display_name`, `permissions`, `has_profile`, `has_approved_program` | `AUTH_SESSION_EXPIRED` |
| API-004 | POST | `/api/v1/auth/otp/request` | Public | Send a six-digit OTP to a registered Gmail address | `202` with generic delivery message | `AUTH_EMAIL_NOT_GMAIL`, `AUTH_RATE_LIMITED`, `EMAIL_DELIVERY_FAILED` |
| API-005 | GET | `/accounts/google/login/callback/` | Public callback | Complete Google OAuth, create or link an Applicant, and start a session | `302` to P-13 or P-14 | `AUTH_OAUTH_STATE`, `AUTH_EMAIL_UNVERIFIED`, `AUTH_OAUTH_DENIED` |
| API-006 | POST | `/api/v1/auth/otp/verify` | Public | Verify an OTP and issue a short-lived reset token | `200` with reset token | `AUTH_OTP_INVALID`, `AUTH_OTP_EXPIRED`, `AUTH_RATE_LIMITED` |
| API-007 | POST | `/api/v1/auth/password/reset` | Reset token | Set a new password after OTP verification | `204`; all other sessions invalidated | `AUTH_RESET_TOKEN_INVALID`, `VALIDATION_ERROR` |
| API-008 | GET | `/api/v1/programs` | Public | List active programs with summary and image | `200` paginated list | `SERVICE_UNAVAILABLE` |
| API-009 | GET | `/api/v1/programs/{id}` | Public | Return program detail, competencies, and job opportunities | `200` | `NOT_FOUND` |
| API-010 | GET | `/api/v1/events` | Public | List public departmental events and open enrollment windows | `200` list with `starts_at`, `ends_at`, `status` | `SERVICE_UNAVAILABLE` |

### 18.6 Applicant Endpoints

| ID | Method | Path | Auth | Purpose | Success | Key errors |
|---|---|---|---|---|---|---|
| API-011 | POST | `/api/v1/applications` | Applicant | Create a pending or queued application | `201` with application ID, status, batch, and next step | `APPLICATION_DUPLICATE`, `APPLICATION_LIMIT`, `APPLICATION_BLOCKED`, `APPLICATION_NOT_OPEN`, `VALIDATION_ERROR` |
| API-012 | GET | `/api/v1/applications` | Applicant | List the authenticated applicant’s applications | `200` list with status, program, batch, and timestamps | `AUTH_SESSION_EXPIRED` |
| API-013 | GET | `/api/v1/applications/{id}` | Owner | Return one application with DMS-visible status | `200` | `NOT_FOUND`, `FORBIDDEN` |
| API-014 | PATCH | `/api/v1/applications/{id}` | Owner | Update marked fields only | `200` with updated status | `APPLICATION_STATE_CONFLICT`, `VALIDATION_ERROR`, `FORBIDDEN` |
| API-015 | POST | `/api/v1/applications/{id}/cancel` | Owner | Cancel a pending or queued application | `204`; slot freed | `APPLICATION_STATE_CONFLICT`, `FORBIDDEN` |
| API-016 | POST | `/api/v1/applications/{id}/voter-id` | Owner | Upload the voter ID for first-application verification | `200` with next step | `DOC_TOO_LARGE`, `DOC_TYPE_INVALID`, `VALIDATION_ERROR` |
| API-017 | POST | `/api/v1/learner-profile` | Applicant | Create or update the learner profile | `201` or `200` with profile and derived course | `VALIDATION_ERROR`, `PROFILE_AGE_REQUIRED`, `PROFILE_LOCKED` |

### 18.7 Admin, DMS, and Enrollment Endpoints

| ID | Method | Path | Auth | Purpose | Success | Key errors |
|---|---|---|---|---|---|---|
| API-018 | GET | `/api/v1/admin/applicants` | Admin with `approve_applicants` | List applications with status, program, batch, and DMS state | `200` paginated list | `FORBIDDEN` |
| API-019 | GET | `/api/v1/admin/applicants/{id}/dms` | Admin with `approve_applicants` | Return the DMS checklist, documents, notes, and history | `200` | `NOT_FOUND`, `FORBIDDEN` |
| API-020 | PATCH | `/api/v1/admin/applicants/{id}/dms` | Admin with `approve_applicants` | Save checklist, notes, or marked fields | `200` | `DMS_INCOMPLETE`, `VALIDATION_ERROR`, `FORBIDDEN` |
| API-021 | POST | `/api/v1/admin/applicants/{id}/approve` | Admin with `approve_applicants` | Approve an application and create the enrolled record | `201` with approved record and batch | `DMS_INCOMPLETE`, `DMS_OVERRIDE_REASON_REQUIRED`, `APPLICATION_STATE_CONFLICT` |
| API-022 | POST | `/api/v1/admin/applicants/{id}/decline` | Admin with `approve_applicants` | Decline with a reason | `200` with status and reason | `VALIDATION_ERROR`, `APPLICATION_STATE_CONFLICT` |
| API-023 | POST | `/api/v1/admin/walk-ins` | Admin with `approve_applicants` | Create a walk-in account, application, and queue number | `201` with credentials and queue number | `APPLICATION_DUPLICATE`, `VALIDATION_ERROR` |
| API-024 | GET, POST | `/api/v1/admin/programs` | Admin with `manage_programs` | List or create programs | `200`; `201` | `FORBIDDEN`, `VALIDATION_ERROR` |
| API-025 | GET, POST | `/api/v1/admin/events` | Admin with `manage_enrollments` | List or create enrollment and departmental events | `200`; `201` | `ENROLLMENT_EVENT_OVERLAP`, `VALIDATION_ERROR` |
| API-026 | POST | `/api/v1/admin/batches/end` | Admin with `manage_enrollments` | End the current batch after the completion gate | `200` with new batch state | `BATCH_INCOMPLETE`, `BATCH_STATE_CONFLICT`, `FORBIDDEN` |
| API-027 | POST | `/api/v1/admin/batches/reopen` | Coordinator | Reopen Batch 1 after the cycle is blocked | `200` with cycle state | `BATCH_STATE_CONFLICT`, `FORBIDDEN` |

### 18.8 Trainer Endpoints

| ID | Method | Path | Auth | Purpose | Success | Key errors |
|---|---|---|---|---|---|---|
| API-028 | GET, POST | `/api/v1/trainer/sessions` | Trainer | List or create sessions for assigned programs | `200`; `201` | `FORBIDDEN`, `VALIDATION_ERROR` |
| API-029 | POST | `/api/v1/trainer/sessions/{id}/attendance` | Trainer | Upsert attendance for a session date | `200` with counts | `ATTENDANCE_ARCHIVED`, `VALIDATION_ERROR`, `FORBIDDEN` |
| API-030 | GET, PUT | `/api/v1/trainer/competencies/{applicant_id}` | Trainer | Read or update competency states for an assigned learner | `200` with percentages | `FORBIDDEN`, `COMPETENCY_INCOMPLETE` |
| API-031 | POST | `/api/v1/trainer/learners/{id}/finish` | Trainer | Mark a learner finished and create a passer snapshot | `201` with passer ID | `COMPETENCY_INCOMPLETE`, `SEMESTER_INCOMPLETE`, `FORBIDDEN` |
| API-032 | POST | `/api/v1/trainer/learners/{id}/drop` | Trainer | Mark a learner dropped with a reason | `200` | `VALIDATION_ERROR`, `FORBIDDEN` |
| API-033 | POST | `/api/v1/trainer/semesters/end` | Trainer | End the third semester for an assigned program | `200` with completion timestamp | `SEMESTER_STATE_CONFLICT`, `FORBIDDEN` |

### 18.9 Document Endpoints

| ID | Method | Path | Auth | Purpose | Success | Key errors |
|---|---|---|---|---|---|---|
| API-034 | GET, POST | `/api/v1/documents` | Trainer or Admin with scope | List or upload documents | `200`; `201` with document metadata | `DOC_TOO_LARGE`, `DOC_TYPE_INVALID`, `FORBIDDEN` |
| API-035 | PATCH | `/api/v1/documents/{id}` | Owner or Admin with `manage_documents` | Update metadata or version | `200` | `VALIDATION_ERROR`, `FORBIDDEN` |
| API-036 | POST | `/api/v1/documents/{id}/archive` | Admin with `manage_documents` | Archive a document | `200` with archived status | `NOT_FOUND`, `FORBIDDEN` |
| API-037 | POST | `/api/v1/documents/{id}/restore` | Admin with `manage_documents` | Restore an archived document | `200` | `NOT_FOUND`, `FORBIDDEN` |
| API-038 | DELETE | `/api/v1/documents/{id}` | Admin with `manage_documents` | Delete a document with a reason | `204`; audit written | `VALIDATION_ERROR`, `FORBIDDEN` |
| API-039 | GET | `/api/v1/documents/audit` | Admin with `manage_documents` or Coordinator | List document audit entries | `200` paginated list | `FORBIDDEN` |

### 18.10 Ticket, Job, Report, and Notification Endpoints

| ID | Method | Path | Auth | Purpose | Success | Key errors |
|---|---|---|---|---|---|---|
| API-040 | GET, POST | `/api/v1/tickets` | Authenticated | List scoped tickets or create a ticket | `200`; `201` with ticket ID | `VALIDATION_ERROR`, `TICKET_SCOPE_DENIED` |
| API-041 | GET | `/api/v1/tickets/{id}` | Owner, assigned trainer, or admin | Return ticket with responses | `200` | `NOT_FOUND`, `TICKET_SCOPE_DENIED` |
| API-042 | POST | `/api/v1/tickets/{id}/responses` | Owner or assigned staff | Add a response | `201` | `TICKET_CLOSED`, `TICKET_SCOPE_DENIED` |
| API-043 | POST | `/api/v1/tickets/{id}/forward` | Trainer | Forward to admin with a note | `200` | `TICKET_CLOSED`, `VALIDATION_ERROR` |
| API-044 | PATCH | `/api/v1/tickets/{id}/status` | Trainer or Admin | Update status through the allowed lifecycle | `200` | `TICKET_STATE_CONFLICT`, `FORBIDDEN` |
| API-045 | GET | `/api/v1/jobs/recommendations` | Passer | Return internal and external jobs with scores | `200` list with `match_score`, `source`, `saved` | `JOB_SOURCE_UNAVAILABLE` |
| API-046 | POST | `/api/v1/jobs/saved` | Passer | Save a high-match job | `201` or `200` on upsert | `VALIDATION_ERROR`, `FORBIDDEN` |
| API-047 | GET | `/api/v1/reports/{report_key}` | Trainer, Admin, Coordinator | Return report data or a download link | `200` with metadata and URL, or `202` if queued | `FORBIDDEN`, `EXPORT_TOO_LARGE` |
| API-048 | POST | `/api/v1/reports/export` | Trainer, Admin, Coordinator | Request an Excel or PDF export | `202` with job ID | `FORBIDDEN`, `EXPORT_TOO_LARGE` |
| API-049 | GET | `/api/v1/notifications` | Authenticated | List notifications with unread count | `200` paginated list | `AUTH_SESSION_EXPIRED` |
| API-050 | POST | `/api/v1/notifications/{id}/read` | Owner | Mark one notification read | `200` with unread count | `NOT_FOUND` |
| API-051 | POST | `/api/v1/notifications/read-all` | Owner | Mark all notifications read | `200` with `unread_count=0` | `AUTH_SESSION_EXPIRED` |

### 18.11 Admin Account and Audit Endpoints

| ID | Method | Path | Auth | Purpose | Success | Key errors |
|---|---|---|---|---|---|---|
| API-052 | GET, POST | `/api/v1/admin/accounts` | Coordinator | List or create Admin Staff accounts with permissions | `200`; `201` with permissions | `VALIDATION_ERROR`, `FORBIDDEN` |
| API-053 | PATCH | `/api/v1/admin/accounts/{id}` | Coordinator | Update permissions or profile | `200` | `VALIDATION_ERROR`, `FORBIDDEN` |
| API-054 | DELETE | `/api/v1/admin/accounts/{id}` | Coordinator | Delete an Admin Staff account | `204`; audit written | `LAST_COORDINATOR`, `SELF_DELETE`, `FORBIDDEN` |
| API-055 | GET | `/api/v1/admin/audit` | Coordinator or delegated document auditor | List audit entries with filters | `200` paginated list | `FORBIDDEN` |
| API-056 | GET | `/healthz` | Public minimal | Liveness check | `200` with `status=ok` | `503` |
| API-057 | GET | `/readyz` | Internal monitor | Readiness check including database and storage | `200` with component statuses | `503` |
| API-058 | POST | `/api/v1/auth/confirm-password` | Authenticated | Verify the current password and open a 10-minute L3 step-up window | `204` with `confirmed_until` | `REAUTH_INVALID`, `AUTH_RATE_LIMITED` |
| API-059 | GET | `/api/v1/bootstrap` | Authenticated | Return user, role, permissions, unread count, active cycle, profile state, and step-up expiry in one response | `200` | `AUTH_SESSION_EXPIRED` |

### 18.12 API Error Code Register

| Code | HTTP status | Meaning | Retryable | User message |
|---|---|---|---|---|
| `AUTH_INVALID_CREDENTIALS` | 401 | Username or password is wrong | No | “Invalid username or password.” |
| `AUTH_PORTAL_MISMATCH` | 403 | Correct credentials, wrong portal | No | Portal-specific guidance in P-07, P-09, P-10 |
| `AUTH_INACTIVE` | 403 | Account is inactive | No | “Your account is inactive. Please contact the center for assistance.” |
| `AUTH_SESSION_EXPIRED` | 401 | Session missing or expired | Yes after login | “Your session has expired for your security. Please log in again.” |
| `AUTH_RATE_LIMITED` | 429 | Too many attempts | Yes after delay | “Too many attempts. Please try again later.” |
| `AUTH_OTP_INVALID` | 400 | OTP is wrong | Yes | “Invalid or expired OTP. Please request a new code.” |
| `AUTH_OTP_EXPIRED` | 400 | OTP is older than 10 minutes or used | Yes with new code | “Invalid or expired OTP. Please request a new code.” |
| `AUTH_EMAIL_NOT_GMAIL` | 400 | Reset requested for non-Gmail address | No | “Password reset is available only for registered Gmail addresses. Please contact the center for assistance.” |
| `AUTH_EMAIL_UNVERIFIED` | 403 | Google email is not verified | No | “Your Google email is not verified. Please verify it or use your DLL LMSTC password.” |
| `AUTH_RESET_TOKEN_INVALID` | 400 | Reset token is invalid or expired | Yes | “This reset link is no longer valid. Please request a new code.” |
| `REAUTH_REQUIRED` | 403 | The L3 step-up window is absent or older than 10 minutes | Yes after password confirmation | “Your 10-minute confirmation window has expired. Confirm your password again.” |
| `REAUTH_INVALID` | 422 | The password entered in M-21 is incorrect | Yes | “That password is incorrect. Please try again.” |
| `FORBIDDEN` | 403 | Authenticated but not permitted | No | “You do not have permission to access this page.” |
| `NOT_FOUND` | 404 | Record missing or hidden by scope | No | “We could not find that page or record.” |
| `VALIDATION_ERROR` | 422 | One or more fields are invalid | No | “Please correct the highlighted fields.” |
| `APPLICATION_DUPLICATE` | 409 | Active application already exists for the program | No | “You already applied for {program_name}.” |
| `APPLICATION_LIMIT` | 409 | Two active slots already used | No | “You have reached the maximum limit of 2 program applications. You currently have {n} program(s) in your account.” |
| `APPLICATION_BLOCKED` | 409 | Cycle is application-blocked | No | “Applications are currently blocked. The enrollment cycle has completed all batches (1, 2, and 3). Please wait for the administration to open enrollment for the next cycle (Batch 1).” |
| `APPLICATION_NOT_OPEN` | 409 | No open or future enrollment event | No | “Applications are not open at this time. Please check the event calendar for the next enrollment schedule.” |
| `APPLICATION_STATE_CONFLICT` | 409 | Record changed since page load | Yes after refresh | “This application has already been processed. Refresh the queue to see the current status.” |
| `PROFILE_AGE_REQUIRED` | 422 | Applicant is under 18 | No | “Applicants must be at least 18 years old to proceed.” |
| `PROFILE_LOCKED` | 409 | Profile cannot be edited in its current state | No | “Your profile is locked while an approval is in progress. Contact the center for assistance.” |
| `DMS_INCOMPLETE` | 409 | Checklist is incomplete | No | “Complete all checklist items before approving this application.” |
| `DMS_OVERRIDE_REASON_REQUIRED` | 422 | Override reason missing or too short | No | “Provide an override reason of at least 20 characters.” |
| `ENROLLMENT_EVENT_OVERLAP` | 409 | Active event already exists for the batch | No | “An active enrollment event already exists for this batch.” |
| `BATCH_INCOMPLETE` | 409 | One or more programs are not complete | No | “Cannot end batch. The following programs have not completed their semester: {list}.” |
| `BATCH_STATE_CONFLICT` | 409 | Batch state changed | Yes after refresh | “The batch state changed. Refresh the page and review the current cycle.” |
| `ATTENDANCE_ARCHIVED` | 409 | Session is archived | No | “This session is archived and cannot receive new attendance.” |
| `COMPETENCY_INCOMPLETE` | 409 | Learner has incomplete competencies | No | “This learner still has incomplete competencies. Complete all competencies before marking as finished.” |
| `SEMESTER_INCOMPLETE` | 409 | Program semester is not complete | No | “Complete the 3rd semester for this program before marking learners as finished.” |
| `DOC_TOO_LARGE` | 413 | File exceeds 10 MB | No | “File size must be less than 10MB” |
| `DOC_TYPE_INVALID` | 415 | File type is not allowed | No | “Invalid file type. Only PDF, DOC, DOCX, JPG, PNG files are allowed” |
| `DOC_SCOPE_DENIED` | 404 | Document outside the user’s scope | No | “This document is not available.” |
| `TICKET_CLOSED` | 409 | Ticket is closed | No | “This ticket is closed. Create a new ticket if you need further help.” |
| `TICKET_SCOPE_DENIED` | 403 | Ticket belongs to another user or trainer | No | “You do not have permission to view this ticket.” |
| `JOB_SOURCE_UNAVAILABLE` | 503 | PhilJobNet is unavailable | Yes | “External job listings are temporarily unavailable. Showing jobs posted by DLL LMSTC.” |
| `EXPORT_TOO_LARGE` | 413 | Export exceeds the synchronous limit | Yes with queued export | “Your export is being prepared. We will notify you when it is ready.” |
| `RATE_LIMITED` | 429 | General API rate limit exceeded | Yes after delay | “Too many requests. Please try again later.” |
| `EMAIL_DELIVERY_FAILED` | 502 | SMTP delivery failed | Yes | “We could not send the email right now. Please try again in a few minutes.” |
| `SERVICE_UNAVAILABLE` | 503 | Database, storage, or dependent service is down | Yes | “A connected service is temporarily unavailable. Please try again.” |
| `SERVER_ERROR` | 500 | Unhandled server error | Yes once | “Something went wrong. Please try again. If the problem continues, contact support.” |

### 18.13 Rate Limits

| Scope | Limit | Window | Response | Notes |
|---|---|---|---|---|
| Login per account | 5 failures | 10 minutes | 429 with 15-minute lock | Successful login resets the counter |
| Login per IP | 20 failures | 10 minutes | 429 | Shared IPs use a higher threshold with monitoring |
| OTP request per account | 3 | 15 minutes | 429 | Previous OTP remains valid until expiry |
| OTP verify per account | 5 | 10 minutes | 429 | Prevents brute force |
| Password reset | 3 | 60 minutes | 429 | Token single-use |
| Application create | 5 | 10 minutes per user | 429 | Idempotency still applies |
| File upload | 20 | 60 minutes per user | 429 | Size limits apply first |
| API read | 60 | 1 minute per user | 429 with `Retry-After` | Burst of 10 allowed |
| API write | 30 | 1 minute per user | 429 with `Retry-After` | Idempotency key required |
| Export | 5 | 60 minutes per user | 429 | Large exports queued |
| Password confirmation (M-21) | 5 failures | 10 minutes per user | 429 with `AUTH_RATE_LIMITED` | Successful confirmation resets the counter |
| Public catalog | 120 | 1 minute per IP | 429 | Cached for 60 seconds |

### 18.14 External Integration Failure Modes

| Integration | Failure | Detection | User experience | System behavior | Recovery |
|---|---|---|---|---|---|
| Neon PostgreSQL | Connection refused, pool exhausted, or scale-to-zero wake exceeds 10 s | Health check, query error rate, pool saturation | “A connected service is temporarily unavailable.” | Requests fail closed; no partial writes; 503; one retry after 300 ms | Restore connectivity; Neon restore; retry |
| Redis | Connection refused, eviction, or queue backlog | Health check, queue depth, eviction count | Session expiry notice or delayed notifications | Sessions fail closed; cache bypasses to PostgreSQL; queue retries; no data loss | Restore Redis; drain queue; re-authenticate users |
| S3-compatible storage | Upload or download failure, presigned URL expiry | Storage error rate, 403 rate | Upload retry notice; download unavailable | No metadata commit without a stored object; mark missing files; lifecycle cleans orphans | Retry; restore from bucket versioning |
| Gmail SMTP | Authentication or quota failure | SMTP error log | “We could not send the email right now.” | In-app notification remains; email retry queue | Rotate app password; retry |
| Google OAuth | Provider outage or invalid client | OAuth error callback | “Google sign-in is temporarily unavailable. Please use your password.” | Password login remains available | Retry provider; check client configuration |
| PhilJobNet | Timeout, HTTP 4xx/5xx, markup change | Scraper error rate and zero-result alert | “External job listings are temporarily unavailable.” | Internal jobs shown; external tab disabled | Retry with backoff; update parser; use approved API |
| PDF renderer | Font or generation failure | Worker error | “We could not generate the certificate. Please try again.” | Passer record remains; certificate generated on demand | Retry; fallback HTML print view |
| Excel exporter | Memory or timeout | Worker error | “Your export is being prepared.” | Queue and notify; no partial file | Retry with smaller chunks |
| Notification queue | Backlog or worker down | Queue depth alert | Delayed notifications | Core writes commit; queue retries | Scale worker; drain priority events first |

### 18.15 Retry and Circuit Breaker Policy

| Operation | Timeout | Retries | Backoff | Circuit breaker |
|---|---|---|---|---|
| Database query | 5 s | 1 | 200 ms | Open after 10 failures in 30 s |
| Storage upload | 30 s | 2 | 1 s, 4 s | Open after 5 failures in 60 s |
| SMTP send | 10 s | 3 | 30 s, 2 min, 10 min | Open after 10 failures in 5 min |
| Google OAuth token exchange | 10 s | 1 | 1 s | No breaker; user can retry |
| PhilJobNet fetch | 8 s | 2 | 2 s, 8 s | Open for 15 minutes after 3 failures |
| PDF generation | 30 s | 2 | 2 s, 10 s | Open after 5 failures in 5 min |
| Excel generation | 60 s | 1 | 5 s | Queue handles retries |

### 18.16 API Data Contracts

**Create application request**

```json
{
  "program_id": 42,
  "source": "web",
  "idempotency_key": "app-7f3c2a9e-4b1d-4c8e-9f2a-1b3c5d7e9f0a"
}
```

**Create application response**

```json
{
  "id": 9812,
  "program": {
    "id": 42,
    "name": "Cookery NC II"
  },
  "status": "Pending",
  "batch": 2,
  "queued_for_batch": null,
  "next_step": "voter_id",
  "applied_at": "2026-11-24T09:15:00+08:00",
  "links": {
    "self": "/api/v1/applications/9812",
    "dashboard": "/Dashboard/"
  }
}
```

**Normalized external job**

```json
{
  "source": "PhilJobNet",
  "source_url": "https://example.invalid/job/123",
  "title": "Commis Chef",
  "company": "Sample Employer",
  "location": "Lucena City",
  "description": "Entry-level kitchen role",
  "posted_at": "2026-11-20",
  "match_score": 62.5,
  "high_match": true,
  "attribution": "Listing courtesy of PhilJobNet"
}
```

**Notification payload**

```json
{
  "id": 55102,
  "type": "application",
  "title": "Application received",
  "message": "Your application for Cookery NC II is pending review.",
  "is_read": false,
  "deep_link": "/Dashboard/?application=9812",
  "created_at": "2026-11-24T09:15:02+08:00"
}
```

### 18.17 Webhooks and Callbacks

| Callback | Direction | Verification | Processing | Retry |
|---|---|---|---|---|
| Google OAuth callback | Google to app | OAuth `state` and PKCE verifier | Exchange code, validate verified email, create or link account, start session | User-initiated retry |
| Email delivery status | Provider to app (future) | Signed webhook secret | Mark email delivered, bounced, or failed; notify staff on security email failure | Provider retry with exponential backoff |
| Neon logical replication events | Neon to app (optional) | Signed secret | Audit or cache invalidation only; not a source of truth for business rules | At-least-once with idempotency |
| Payment provider | Out of scope for this release | Not applicable | Not applicable | Not applicable |

### 18.18 Versioning and Deprecation

| Rule | Detail |
|---|---|
| Major version | `/api/v1` remains stable for the release; breaking changes create `/api/v2` |
| Additive changes | New optional fields and endpoints are non-breaking |
| Field removal | Announced 90 days ahead with a `Sunset` header and migration note |
| Error codes | Existing codes remain stable; new codes are additive |
| Deprecation log | Maintained in the appendix and release notes |
| Client compatibility | The server-rendered UI and API are deployed together; external clients receive at least one release cycle of overlap |

### 18.19 Integration Security and Privacy

| Control | Requirement |
|---|---|
| Secrets | Store in the application host’s secret manager or encrypted environment variables; rotate on suspicion; never log |
| Database roles | Application uses a least-privilege role; migrations use a separate role |
| Storage buckets | Private by default; signed URLs expire in ≤5 minutes; no public listing |
| OAuth scopes | Request only `openid`, `email`, and `profile`; no Gmail or Drive scopes |
| PhilJobNet | Fetch only public pages; respect robots and terms; do not bypass authentication or rate limits |
| Data sent to third parties | Only the minimum required; no learner documents or sensitive data sent to job sources |
| Vendor access | Neon, Redis, S3-compatible storage, and application-host access is limited to named technical owners with MFA |
| Logging | Redact tokens, passwords, OTPs, and full government IDs |
| Incident notification | Vendor breach notification terms reviewed annually |

### 18.20 Integration Acceptance Criteria

| Criterion | Test |
|---|---|
| OAuth login creates or links an applicant and routes correctly | End-to-end test with a verified Google test account |
| OTP email arrives within 60 seconds | Send to a Gmail test inbox; verify code and expiry |
| Approval email and in-app notification both occur | Approve a test application; verify both channels |
| File upload and signed download work | Upload PDF, JPG, and DOCX; download as owner and authorized staff |
| PhilJobNet failure falls back to internal jobs | Stub a timeout; verify the banner and internal list |
| Export preserves filters and scope | Export as trainer and admin; compare row counts |
| Error envelope is consistent | Contract test for every error code in 18.12 |
| Rate limits return `Retry-After` | Abuse test for login, OTP, and API |
| No secret appears in client code or logs | Secret scan and log review |
| Callback state validation rejects forged requests | OAuth state test |

---

## 19. Analytics & Reporting

### 19.1 Measurement Principles

| Principle | Requirement |
|---|---|
| Decisions over vanity | Every metric has an owner, a decision it informs, and a review cadence |
| Privacy by design | Analytics never store passwords, OTPs, document images, signatures, or free-text notes containing personal data |
| Role-scoped access | Coordinators see institution-wide data; Admin Staff see permitted modules; trainers see assigned programs; applicants see only their own progress |
| One definition | A metric is defined once in this section and reused in dashboards, reports, and exports |
| Timeliness | Operational dashboards refresh at least every 15 minutes; daily reports run after the Asia/Manila day closes |
| Reconciliability | Every aggregate can be traced to source records and a reconciliation query |
| Retention | Analytics events are retained for 24 months unless aggregated and anonymized |
| Consent and notice | Learners are informed that aggregate and operational data are used for training administration and improvement |

### 19.2 KPI Hierarchy

```mermaid
flowchart TD
    NS["North Star: qualified learners who complete training and reach a positive next step"] --> P1["Access: applications completed"]
    NS --> P2["Throughput: applications decided within 72 hours"]
    NS --> P3["Quality: first-pass DMS completeness"]
    NS --> P4["Learning: attendance and competency completion"]
    NS --> P5["Outcome: passers and job-match engagement"]
    P1 --> S1["SM-01 application completion"]
    P2 --> S2["SM-02 time to decision"]
    P3 --> S3["SM-03 first-pass completeness"]
    P4 --> S4["SM-06 attendance timeliness"]
    P4 --> S5["SM-07 competency currency"]
    P5 --> S6["SM-08 certificate access"]
    P5 --> S7["SM-09 job-match engagement"]
```

### 19.3 Metric Definitions

| ID | Metric | Definition | Formula | Source | Target | Owner | Cadence |
|---|---|---|---|---|---|---|---|
| MET-01 | Application start rate | Unique applicants who open an application form ÷ unique visitors to program pages | `starts ÷ program_page_visitors × 100` | Event log | ≥35% | Product owner | Weekly |
| MET-02 | Application completion rate | Applications submitted ÷ application forms started | `submitted ÷ started × 100` | Event log and `ProgramApplication` | ≥75% | Product owner | Weekly |
| MET-03 | Median time to decision | Median hours from application submission to first approve or decline | `median(decided_at - applied_at)` | Application and DMS timestamps | ≤72 hours | Operations lead | Weekly |
| MET-04 | First-pass DMS completeness | Approved applications with no correction request ÷ all approved applications | `clean_approvals ÷ approvals × 100` | DMS records | ≥80% | DMS lead | Monthly |
| MET-05 | Correction turnaround | Median hours from correction notice to resubmission | `median(resubmitted_at - flagged_at)` | Application and notification timestamps | ≤48 hours | Operations lead | Weekly |
| MET-06 | Queue conversion | Queued applications that become pending when the event opens ÷ queued applications | `converted ÷ queued × 100` | Application queue fields | ≥90% | Enrollment lead | Per cycle |
| MET-07 | Enrollment-policy incidents | Applications approved outside an open or valid queued cycle per cycle | Count | Audit and reconciliation | 0 | Coordinator | Per cycle |
| MET-08 | Attendance capture timeliness | Sessions with attendance recorded within 24 hours of session end ÷ all sessions | `timely ÷ sessions × 100` | Attendance and Training | ≥95% | Trainer lead | Weekly |
| MET-09 | Attendance rate | Present records ÷ all attendance records in the period | `present ÷ total × 100` | Attendance | ≥85% | Trainer lead | Monthly |
| MET-10 | Competency currency | Active learners with a competency update in the last 14 days ÷ active learners | `updated ÷ active × 100` | Competency records | ≥90% | Trainer lead | Weekly |
| MET-11 | Competency completion | Learners with overall competency ≥100% ÷ enrolled learners | `complete ÷ enrolled × 100` | Competency records | ≥80% by program end | Trainer lead | Per semester |
| MET-12 | Passer conversion | Learners marked finished ÷ learners who started the program | `finished ÷ started × 100` | Approved and passer records | ≥75% | Coordinator | Per batch |
| MET-13 | Certificate access | Passers who viewed or downloaded a certificate within 30 days ÷ passers | `accessed ÷ passers × 100` | Certificate events | ≥70% | Product owner | Monthly |
| MET-14 | Job-match engagement | Passers who save or open at least one recommended job within 30 days ÷ passers | `engaged ÷ passers × 100` | Job events | ≥40% | Employment lead | Monthly |
| MET-15 | High-match save rate | High-match jobs saved ÷ high-match jobs shown | `saved ÷ shown × 100` | Job events | ≥25% | Employment lead | Monthly |
| MET-16 | Ticket first response | Median hours from ticket creation to first staff response | `median(first_response_at - created_at)` | Ticket records | ≤24 hours; high priority ≤4 business hours | Operations lead | Weekly |
| MET-17 | Ticket resolution | Resolved tickets ÷ created tickets in the period | `resolved ÷ created × 100` | Ticket records | ≥90% | Operations lead | Monthly |
| MET-18 | Admin delegation | Administrative actions by Admin Staff ÷ all administrative actions | `staff_actions ÷ all_admin_actions × 100` | Audit log | ≥30% by month 6 | Coordinator | Monthly |
| MET-19 | Privacy incidents | Confirmed unauthorized access or disclosure incidents | Count | Incident register | 0 | DPO | Quarterly |
| MET-20 | System availability | Successful uptime checks ÷ total checks | `successful ÷ total × 100` | Uptime monitor | ≥99.5% | Technical owner | Monthly |
| MET-21 | Application drop-off by step | Users who leave at each profile step ÷ users who start the step | Step events | Event log | Improve 10% per quarter | Product owner | Monthly |
| MET-22 | Document review backlog | Pending DMS reviews older than 72 hours | Count | DMS | ≤10 | DMS lead | Daily |
| MET-23 | Walk-in processing time | Median minutes from walk-in start to queue number issued | `median(completed_at - started_at)` | Walk-in records | ≤10 minutes | Operations lead | Weekly |
| MET-24 | Email delivery rate | Delivered emails ÷ attempted emails | `delivered ÷ attempted × 100` | SMTP/provider logs | ≥98% | Operations lead | Daily |

### 19.4 Event Schema

| ID | Event name | Trigger | Required properties | Destination | Retention |
|---|---|---|---|---|---|
| EVT-01 | `page_view` | Public page render | `page_id`, `path`, `referrer`, `device_class`, `session_hash` | Event log | 12 months |
| EVT-02 | `program_view` | Program detail opened | `program_id`, `source_page`, `session_hash` | Event log | 24 months |
| EVT-03 | `apply_clicked` | Apply button clicked | `program_id`, `enrollment_state`, `session_hash` | Event log | 24 months |
| EVT-04 | `application_submitted` | Application created | `application_id`, `program_id`, `batch`, `queued`, `profile_complete` | Event log | 7 years as part of application record |
| EVT-05 | `application_blocked` | Apply blocked by cycle or limit | `program_id`, `reason_code`, `active_slots` | Event log | 24 months |
| EVT-06 | `profile_step_viewed` | Profile step rendered | `step_number`, `step_name`, `session_hash` | Event log | 12 months |
| EVT-07 | `profile_submitted` | Profile saved | `profile_id`, `age_band`, `classification_count`, `employment_status` | Event log | 7 years as part of profile record |
| EVT-08 | `document_uploaded` | Document or image uploaded | `document_type`, `file_type`, `size_bucket`, `program_id` | Event log | 24 months |
| EVT-09 | `dms_review_started` | Reviewer opens DMS workspace | `application_id`, `program_id`, `reviewer_role` | Event log | 24 months |
| EVT-10 | `dms_marked_incomplete` | Reviewer requests correction | `application_id`, `field_count`, `has_notes` | Event log | 7 years as part of DMS |
| EVT-11 | `application_approved` | Approval commits | `application_id`, `program_id`, `batch`, `year`, `semester`, `decision_minutes` | Event log | 7 years |
| EVT-12 | `application_declined` | Decline commits | `application_id`, `program_id`, `reason_category` | Event log | 7 years |
| EVT-13 | `walk_in_created` | Walk-in account created | `program_id`, `processing_minutes`, `queue_number_issued` | Event log | 7 years as part of record |
| EVT-14 | `enrollment_event_created` | Event saved | `event_id`, `category`, `batch`, `start_date`, `end_date` | Event log | 24 months |
| EVT-15 | `batch_ended` | Batch end commits | `from_batch`, `to_batch`, `program_count`, `cycle_state` | Event log | 7 years |
| EVT-16 | `semester_ended` | Trainer ends semester 3 | `trainer_id`, `program_id`, `batch`, `semester` | Event log | 7 years |
| EVT-17 | `session_created` | Training session saved | `session_id`, `program_id`, `category`, `duration_days` | Event log | 24 months |
| EVT-18 | `attendance_submitted` | Attendance saved | `session_id`, `date`, `present_count`, `absent_count`, `late_submission` | Event log | 7 years as part of attendance |
| EVT-19 | `competency_updated` | Competency saved | `applicant_id_hash`, `program_id`, `type`, `checked_count`, `total_count` | Event log | 7 years as part of competency |
| EVT-20 | `learner_finished` | Passer created | `applicant_id_hash`, `program_id`, `final_progress`, `batch` | Event log | 7 years |
| EVT-21 | `certificate_viewed` | Certificate page or PDF opened | `passer_id`, `format`, `source` | Event log | 24 months |
| EVT-22 | `job_recommendation_viewed` | Recommendations page opened | `passer_id`, `internal_count`, `external_count` | Event log | 24 months |
| EVT-23 | `job_saved` | Job saved | `job_url_hash`, `source`, `match_score`, `high_match` | Event log | 24 months |
| EVT-24 | `ticket_created` | Ticket created | `ticket_id`, `category`, `priority`, `recipient` | Event log | 3 years |
| EVT-25 | `ticket_responded` | Response added | `ticket_id`, `responder_type`, `response_minutes` | Event log | 3 years |
| EVT-26 | `document_viewed` | Sensitive document opened | `document_type`, `document_id`, `viewer_role`, `application_id` | Audit log | 7 years |
| EVT-27 | `export_generated` | Report or export generated | `report_key`, `row_count`, `format`, `actor_role` | Audit log | 7 years |
| EVT-28 | `login_attempted` | Login submitted | `portal`, `success`, `reason_code`, `ip_hash` | Security log | 2 years |
| EVT-29 | `permission_changed` | Admin permission updated | `target_user_id`, `permission`, `old_value`, `new_value` | Audit log | 7 years |
| EVT-30 | `notification_read` | Notification opened | `notification_id`, `type`, `age_hours` | Event log | 24 months |

### 19.5 Dashboard Specifications

| ID | Dashboard | Audience | Widgets | Filters | Refresh |
|---|---|---|---|---|---|
| DB-01 | Executive overview | Coordinator | Active learners, applications by status, approval SLA, passers, job engagement, availability | Cycle, program, batch | 15 minutes |
| DB-02 | Admissions funnel | Coordinator, Admin Staff with `approve_applicants` | Starts, submissions, pending, approved, declined, drop-off by step | Date range, program, batch | 15 minutes |
| DB-03 | DMS operations | Admin Staff with `approve_applicants` | Backlog, median age, corrections requested, first-pass completeness, reviewer load | Program, batch, reviewer | 5 minutes |
| DB-04 | Trainer workload | Coordinator, Admin Staff with `manage_trainors` | Programs per trainer, learners per trainer, sessions this week, attendance timeliness | Trainer, program, semester | 15 minutes |
| DB-05 | Attendance and competency | Trainer | Class attendance rate, learners below 80%, competency completion, overdue updates | Program, batch, semester, date range | 5 minutes |
| DB-06 | Enrollment cycle | Coordinator, Admin Staff with `manage_enrollments` | Current batch, cycle state, active event, queued applications, program completion matrix | Cycle, batch | 5 minutes |
| DB-07 | Ticket operations | Coordinator, Admin Staff | Open tickets, first-response SLA, aging, priority mix, forwarded tickets | Status, priority, recipient, date range | 5 minutes |
| DB-08 | Employment outcomes | Coordinator, Employment lead | Passers, certificate access, job recommendations, high-match saves, top skills | Program, batch, date range | Daily |
| DB-09 | Applicant progress | Applicant, Learner | Application status, profile completeness, attendance, competency percentages, next action | None | On request |
| DB-10 | Data quality | Coordinator, DPO delegate | Missing trainer assignments, orphaned files, duplicate persons, stale approvals, unknown notification types | Module, date range | Daily |

### 19.6 Report Catalog

| ID | Report | Audience | Filters | Columns | Format | Frequency | Access |
|---|---|---|---|---|---|---|---|
| REP-01 | Applicant masterlist | Admin Staff, Coordinator | Date range, program, status, batch | Applicant name, program, status, applied date, batch, contact, DMS status | XLSX, PDF | On demand | `approve_applicants` or Coordinator |
| REP-02 | Approved learner masterlist | Admin Staff, Coordinator, Trainer | Program, batch, year, semester, status | Learner name, program, batch, year, semester, attendance, competency, status | XLSX, PDF | On demand; monthly | Scoped by role |
| REP-03 | DMS review report | Admin Staff with `approve_applicants` | Reviewer, program, date range, status | Application, reviewer, checklist state, corrections, decision, time to decision | XLSX | Weekly | `approve_applicants` |
| REP-04 | Attendance register | Trainer, Admin Staff, Coordinator | Program, batch, semester, date range | Learner, date, session, status, present total, absent total, percentage | XLSX, PDF | Weekly | Trainer scope or admin |
| REP-05 | Competency report | Trainer, Admin Staff, Coordinator | Program, batch, learner, competency type | Learner, Basic, Common, Core, overall percentage, last update | XLSX, PDF | Per semester | Trainer scope or admin |
| REP-06 | Passer and completion report | Coordinator, Admin Staff | Program, batch, year, completion date | Passer name, program, completion date, final progress, attendance, certificate status | XLSX, PDF | Per batch | Coordinator or delegated admin |
| REP-07 | Enrollment cycle report | Coordinator | Cycle, batch, date range | Batch, state, event dates, applications, approvals, queue conversions, completion matrix | XLSX, PDF | Per batch | Coordinator |
| REP-08 | Ticket SLA report | Coordinator, Admin Staff | Priority, recipient, status, date range | Ticket ID, subject, requester, recipient, priority, created, first response, resolved, age | XLSX | Weekly | Admin or Coordinator |
| REP-09 | Document inventory | Admin Staff with `manage_documents`, Coordinator | Type, program, batch, semester, status, date range | Title, type, category, program, batch, version, status, uploader, size, uploaded date | XLSX | Monthly | `manage_documents` or Coordinator |
| REP-10 | Document audit report | Coordinator, delegated document auditor | Actor, action, document, date range | Timestamp, actor, action, document, target, reason, IP | XLSX, CSV | On demand | Coordinator or `manage_documents` |
| REP-11 | Admin activity report | Coordinator | Actor, action, date range | Timestamp, actor, action, target, IP, session | XLSX | Monthly | Coordinator |
| REP-12 | Job matching report | Coordinator, Employment lead | Program, date range, source | Passer, program, jobs shown, high matches, saved jobs, source | XLSX | Monthly | Coordinator |
| REP-13 | Privacy request log | DPO, Coordinator | Request type, status, date range | Request ID, requester, type, received, due, status, completion | XLSX | Quarterly | DPO or Coordinator |
| REP-14 | Data quality report | Coordinator, DPO delegate | Issue type, program | Issue, count, affected records, owner, age | XLSX | Weekly | Coordinator |
| REP-15 | Trainer load report | Coordinator, Admin Staff with `manage_trainors` | Trainer, program, semester | Trainer, programs, learners, sessions, attendance timeliness, competency updates | XLSX | Monthly | `manage_trainors` or Coordinator |
| REP-16 | Walk-in register | Admin Staff, Coordinator | Date range, program, status | Name, program, queue number, processed by, status, approved date | XLSX | Daily | `approve_applicants` or Coordinator |
| REP-17 | Certificate register | Coordinator | Program, batch, date range | Passer, program, certificate number, issued date, downloaded count | XLSX, PDF | Monthly | Coordinator |
| REP-18 | Notification delivery report | Operations lead, Coordinator | Type, channel, date range | Sent, delivered, bounced, failed, retry count | XLSX | Weekly | Coordinator or operations |
| REP-19 | Availability and incident report | Coordinator, technical owner | Month | Uptime, incidents, duration, affected users, root cause, remediation | PDF | Monthly | Coordinator |
| REP-20 | Audit evidence pack | DPO, Coordinator | Date range, module | Control, evidence, source, reviewer, sign-off | PDF, XLSX | Quarterly | DPO or Coordinator |

### 19.7 Report Column Standards

| Standard | Rule |
|---|---|
| Identity | Use learner full name and a stable reference; avoid showing government IDs in exports unless required |
| Dates | `DD Mon YYYY` in the interface; ISO `YYYY-MM-DD` in machine-readable exports |
| Timestamps | Include timezone in API; display Asia/Manila in UI |
| Status | Use the canonical status label, not a raw database value |
| Percentages | Two decimals with a `%` suffix |
| Empty values | Use `—` in UI and blank in exports; never `None` or `null` |
| Totals | Include a totals row where meaningful; label the calculation |
| Filters | Repeat active filters in the file header |
| Provenance | Include generated-by, generated-at, and scope in the file footer |
| Privacy | Do not include free-text reviewer notes unless the report explicitly requires them and access is restricted |

### 19.8 Analytics Pipeline

```mermaid
flowchart LR
    A["Web and API requests"] --> B["Application event logger"]
    B --> C[("Analytics event table")]
    B --> D["Audit log for sensitive actions"]
    C --> E["Daily aggregation job"]
    E --> F["Dashboard queries"]
    E --> G["Scheduled reports"]
    D --> H["Audit and compliance reports"]
    F --> I["Coordinator, Admin, Trainer views"]
    G --> J["Email or download link"]
```

### 19.9 Metric Calculation Rules

| Rule | Detail |
|---|---|
| Unique users | Count distinct applicant IDs, not sessions, unless the metric explicitly measures sessions |
| Date boundaries | Use Asia/Manila calendar days for operational reports; store UTC |
| Median | Use the 50th percentile of non-null durations; exclude cancelled or test records |
| Denominators | Never include test, staff, or deleted records in learner metrics |
| Late data | Recompute the last 7 days daily to absorb late-arriving events |
| Small groups | Suppress cells with fewer than 5 learners in external reports to reduce re-identification risk |
| Rounding | Percentages to two decimals; counts as integers |
| Duplicate events | Deduplicate by event ID or natural key before aggregation |
| Time to decision | Stop at the first decision; later corrections do not reset the clock |
| Attendance rate | Present ÷ (Present + Missed); excused absences are not currently modeled |

### 19.10 Data Quality and Reconciliation

| Check | Frequency | Expected result | Owner | Action |
|---|---|---|---|---|
| Approved learners without trainer assignment | Daily | 0 | Coordinator | Assign trainer |
| Applications pending over 72 hours | Daily | ≤10 | DMS lead | Review queue |
| Approved records without DMS approval | Weekly | 0 | DMS lead | Reconcile |
| Passers without certificate record | Weekly | 0 | Coordinator | Generate or repair |
| Attendance rows for archived sessions | Weekly | 0 | Trainer lead | Review and correct |
| Duplicate person candidates | Weekly | Reviewed within 7 days | Data owner | Merge or dismiss |
| Orphaned media files | Weekly | Cleaned within 7 days | Technical owner | Delete or relink |
| Unknown notification types | Daily | 0 | Technical owner | Fix mapping |
| Emails failed over 24 hours | Daily | 0 | Operations lead | Retry or contact user |
| Reports with row-count mismatch | Monthly | 0 | Data owner | Investigate query and source |

### 19.11 Analytics Access and Privacy

| Role | Access | Restrictions |
|---|---|---|
| Coordinator | All dashboards and reports | No raw passwords or OTPs; sensitive exports logged |
| Admin Staff | Dashboards for permitted modules | Cannot export applicant data without `approve_applicants`; document data requires `manage_documents` |
| Trainer | Assigned-program dashboards and reports | No institution-wide totals; no other trainers’ learners |
| Applicant / Learner | Own progress only | No aggregate institution data |
| Passer | Own certificate and job data | No other passer data |
| DPO | Privacy and audit reports | Access logged; purpose recorded |
| Technical owner | Operational metrics and logs | PII redacted; access reviewed quarterly |

### 19.12 Instrumentation Plan

| Phase | Work | Owner | Exit criterion |
|---|---|---|---|
| Instrumentation design | Finalize event names, properties, and retention | Product owner and technical owner | Event schema approved |
| Implementation | Add server-side events for writes and audit; client events for page and form steps | Engineering | Events visible in staging |
| Validation | Compare event counts with database counts for 7 days | QA and data owner | Difference ≤2% |
| Dashboard build | Build DB-01 to DB-10 with role scoping | Engineering | Dashboards match definitions |
| Report build | Build REP-01 to REP-20 | Engineering and operations | Sample reports signed off |
| Pilot | Use dashboards in a live cycle | Coordinator | Decisions documented from data |
| Review | Quarterly metric review | Product owner | Metrics retired or revised |

### 19.13 Analytics Acceptance Criteria

| Criterion | Test |
|---|---|
| Every Must metric has a definition, source, owner, and target | Metric catalog review |
| Dashboard access is role-scoped | Negative test for each role |
| Event counts reconcile with database counts within 2% | 7-day reconciliation |
| Reports preserve active filters and scope | Export sample comparison |
| No sensitive data appears in analytics events | Schema and log review |
| Small-group suppression works | Report with fewer than 5 learners |
| Scheduled reports deliver to the correct recipients | Test distribution list |
| Metric definitions are stable across releases | Change log review |

---

## 20. Release Plan

### 20.1 Release Strategy

| Decision | Approach |
|---|---|
| Release name | DLL LMSTC Portal Release 2.0 — production baseline |
| Current baseline | v1.5.4 codebase with the gaps recorded in Section 24.12 |
| Delivery model | Incremental phases behind feature flags, then a controlled pilot, then general availability |
| Pilot audience | One program, one batch, one Coordinator, two Admin Staff, and the assigned trainers |
| Change window | Deploy outside 08:00–18:00 Asia/Manila on training days; no deploy on enrollment opening or closing day |
| Rollback | Previous release artifact plus database backup; feature flags disable risky modules |
| Approval | Product owner, Coordinator, DPO, and technical owner sign the release gate |

### 20.2 Release Timeline

```mermaid
gantt
    title DLL LMSTC Portal Release 2.0
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Discovery
    Requirements sign-off           :milestone, m1, 2026-12-04, 0d
    Baseline and gap review         :a1, 2026-12-07, 10d
    section Foundation
    Security and data fixes         :a2, 2026-12-17, 21d
    Core model and permission work  :a3, 2027-01-07, 21d
    section Core delivery
    Applicant and DMS               :a4, 2027-01-28, 28d
    Training and documents          :a5, 2027-02-25, 21d
    Jobs, reports, analytics        :a6, 2027-03-18, 21d
    section Pilot
    UAT and accessibility audit     :a7, 2027-04-08, 14d
    Pilot program                   :a8, 2027-04-22, 21d
    section Launch
    Release candidate               :milestone, m2, 2027-05-13, 0d
    General availability            :milestone, m3, 2027-05-20, 0d
    Hypercare                       :a9, 2027-05-20, 30d
```

**v1.1 re-baseline note.** The dates in 20.2 and 20.3 assume the previous Django baseline and a framework-in-place upgrade. The Vue + Laravel + Neon build adds a stack migration and a new frontend; these dates must be re-baselined by the technical owner and product owner before Phase 1 starts. The phase sequence, gates, and owners remain valid. The re-baseline is tracked as OQ-24 and must be recorded in 20.2 before the Phase 1 security gate.

### 20.3 Phase Plan

| Phase | Dates | Objective | Key deliverables | Exit criteria | Owner |
|---|---|---|---|---|---|
| Phase 0 — Discovery and baseline | 24 Nov 2026 – 4 Dec 2026 | Confirm scope, roles, rules, and known defects | Signed PRD, defect register, pilot agreement | PRD approved; pilot program named | Product owner |
| Phase 1 — Foundation and compliance | 7 Dec 2026 – 15 Jan 2027 | Fix security and data-integrity gaps; prepare environments | Portal separation, password validators, approval field fix, notification registry, audit baseline, DPIA draft | Security checklist passed; staging matches production | Technical owner |
| Phase 2 — Applicant and DMS | 18 Jan 2027 – 19 Feb 2027 | Deliver the complete applicant journey and review workspace | Application queueing, profile onboarding, DMS checklist, correction loop, approval and decline | End-to-end applicant and reviewer UAT passed | Product owner |
| Phase 3 — Training and documents | 22 Feb 2027 – 12 Mar 2027 | Deliver trainer operations and document control | Sessions, attendance, competencies, semester end, documents, audit | Trainer UAT passed; document scope tests passed | Trainer lead |
| Phase 4 — Jobs, reports, analytics | 15 Mar 2027 – 2 Apr 2027 | Deliver outcomes and operational visibility | Job matching, saved jobs, reports, dashboards, scheduled exports | Reports reconcile with source data | Data owner |
| Phase 5 — UAT and pilot | 5 Apr 2027 – 30 Apr 2027 | Validate with real users and one live program | UAT report, accessibility audit, pilot findings, training materials | No open S1/S2; pilot tasks ≥90% success | Coordinator |
| Phase 6 — Release candidate | 3 May 2027 – 13 May 2027 | Freeze scope and prepare cutover | Release candidate, migration rehearsal, rollback rehearsal, runbooks | Release gates signed | Technical owner |
| Phase 7 — General availability | 20 May 2027 | Open to all programs and users | Production release, announcement, support rota | Smoke test passed; hypercare active | Product owner |
| Phase 8 — Hypercare and review | 20 May 2027 – 18 Jun 2027 | Stabilize and measure | Daily triage, metric review, defect fixes, post-launch report | S1/S2 zero for 14 days; KPIs baselined | Operations lead |

### 20.4 MVP Scope

| Included in MVP | Excluded from MVP |
|---|---|
| Guest registration, login, Google OAuth, OTP reset | Employer self-service portal |
| Public program catalog and details | Native mobile applications |
| Applicant profile, voter ID, application queue, slot limit | Online payments, refunds, and receipts |
| DMS checklist, correction loop, approval, decline | SMS notifications |
| Walk-in registration and queue number | Automated TESDA certificate submission |
| Enrollment events, batch cycle, semester tracking | Multi-site or branch tenancy |
| Trainer sessions, attendance, competencies, completion | AI-based job matching or resume parsing |
| Documents, manuals, policies, archives, audit | Advanced LMS content authoring and SCORM |
| Internal jobs, PhilJobNet matching, saved jobs | Employer shortlisting and interviews |
| Certificates and passers | Alumni donations or fundraising |
| Admin accounts, permissions, activity log | Public API for third-party developers |
| Core reports and dashboards | Custom report builder |
| Privacy controls, retention, DSR workflow | Automated records disposal without DPO approval |

### 20.5 Environments and Deployment Pipeline

| Environment | Purpose | Data | Access | Deploy trigger |
|---|---|---|---|---|
| Local | Development and unit tests | Synthetic | Developer | Manual |
| CI | Lint, tests, security scan, migration check | Synthetic | Automated | Every push |
| Staging | Integration, UAT, accessibility, migration rehearsal | Masked or synthetic | Product, QA, pilot leads | Merge to release branch |
| Production | Live service | Real learner data | Operations and on-call | Approved release |

| Pipeline stage | Gate |
|---|---|
| Lint and type check | No blocking errors |
| Unit and integration tests | All pass; coverage target met |
| Security scan | No critical or high findings |
| Migration check | Forward and rollback tested |
| Build artifact | Immutable image or commit SHA recorded |
| Staging deploy | Smoke suite passes |
| Production deploy | Release gate signed; backup verified |
| Post-deploy smoke | Login, application, approval, attendance, document download, report |

### 20.6 Data Migration Plan

| Step | Activity | Owner | Validation |
|---|---|---|---|
| 1 | Inventory legacy files and 2024 Excel data | Data owner | Row counts by program and batch |
| 2 | Map legacy columns to target fields | Data owner and developer | Mapping sheet approved |
| 3 | Clean duplicates and invalid dates | Data owner | Duplicate report reviewed |
| 4 | Dry-run import in staging | Developer | Row-level error report |
| 5 | Reconcile counts and spot-check records | Data owner | 100% count match; 5% sample review |
| 6 | Freeze legacy edits | Coordinator | Freeze notice sent |
| 7 | Production import | Developer | Import log and audit entry |
| 8 | Post-import verification | Data owner | Counts, certificates, and assignments verified |
| 9 | Legacy archive | Coordinator | Read-only archive retained per policy |

### 20.7 Training and Change Management

| Audience | Training | Duration | Materials | Completion criterion |
|---|---|---|---|---|
| Coordinators | Cycle control, batch end, permissions, reports, incident escalation | 3 hours | Guide, video, sandbox | Can complete a full cycle in sandbox |
| Admin Staff | Applicant review, DMS, documents, walk-ins, reports | 4 hours | Guide, checklist, sandbox | Can approve a complete application and correct an incomplete one |
| Trainers | Sessions, attendance, competencies, semester end, tickets | 3 hours | Guide, video, sandbox | Can record a session and complete a learner |
| Applicants | How to register, apply, correct, and view progress | 15 minutes | FAQ, short video, poster | Can submit a test application |
| Support staff | Triage, known issues, escalation, privacy | 2 hours | Runbook, FAQ, contact list | Can resolve the top 10 tickets |

### 20.8 Cutover Runbook

| Time | Action | Owner | Verification |
|---|---|---|---|
| T-7 days | Announce maintenance window and user impact | Coordinator | Notice sent to all users |
| T-2 days | Freeze non-critical changes; confirm backup | Technical owner | Backup timestamp and checksum |
| T-1 day | Final migration rehearsal and rollback rehearsal | Technical owner | Rehearsal report |
| T-0 18:00 | Enable maintenance page | Operations | Page displays correctly |
| T-0 18:15 | Deploy release candidate | Technical owner | Build SHA matches approval |
| T-0 18:30 | Run migrations | Technical owner | Migration log clean |
| T-0 19:00 | Import or verify data | Data owner | Counts match |
| T-0 19:30 | Smoke test all portals | QA | Checklist complete |
| T-0 20:00 | Disable maintenance page | Operations | Users can log in |
| T-0 20:15 | Announce availability | Coordinator | Email and in-app notice |
| T+1 day | Hypercare stand-up | Operations lead | Issues triaged |

### 20.9 Rollback Plan

| Trigger | Rollback action | Data consideration | Decision owner |
|---|---|---|---|
| S1 security or data-loss defect | Revert to previous artifact; restore database if needed | Preserve backup; do not discard new records without export | Technical owner and DPO |
| Core workflow unavailable >2 hours | Revert application; keep database compatible | Run reverse migration only if tested | Technical owner |
| Migration count mismatch | Stop cutover; restore pre-migration backup | Re-run after correction | Data owner |
| Performance below target | Disable non-critical modules via flags; scale resources | No data rollback | Technical owner |
| Accessibility blocker | Fix forward or disable the affected page | No data rollback | Product owner |
| Email outage | Keep application live; queue email | No rollback | Operations lead |

**Rollback steps:** announce, enable maintenance page, revert artifact, restore database only if the release changed schema incompatibly, verify login and core records, notify users, and record the incident.

### 20.10 RACI

| Activity | Coordinator | Product owner | Technical owner | DPO | Trainer lead | Operations lead |
|---|---|---|---|---|---|---|
| Scope and PRD approval | A | R | C | C | C | I |
| Security and privacy controls | C | I | R | A | I | C |
| UAT and pilot | A | R | C | I | R | C |
| Data migration | A | C | R | C | I | C |
| Training delivery | A | C | I | I | R | R |
| Cutover | A | C | R | I | I | R |
| Go-live decision | A | R | C | C | C | C |
| Hypercare | A | C | R | I | C | R |
| Post-launch review | R | A | C | C | C | C |

### 20.11 Communication Plan

| Audience | Message | Channel | Timing | Owner |
|---|---|---|---|---|
| All users | Maintenance window and what to expect | Email, in-app banner, Facebook page | T-7 days and T-1 day | Coordinator |
| Pilot users | Pilot scope, feedback channel, support hours | Email and briefing | 1 week before pilot | Product owner |
| Trainers | New session, attendance, and competency workflow | Training and guide | 2 weeks before pilot | Trainer lead |
| Admin Staff | DMS and permission changes | Training and sandbox | 2 weeks before pilot | Operations lead |
| Applicants | How to apply and correct applications | FAQ, video, poster | At launch | Coordinator |
| Leadership | Release status, risks, and metrics | Status report | Weekly during delivery | Product owner |
| DPO | Privacy controls and incidents | Report | Before launch and quarterly | DPO |

### 20.12 Release Gates

| Gate | Criteria | Approver |
|---|---|---|
| G1 — Scope | PRD approved; MVP and exclusions agreed | Product owner and Coordinator |
| G2 — Security | No open S1/S2; pen test criticals closed; secrets scanned | Technical owner and DPO |
| G3 — Data | Migration rehearsal passed; reconciliation within tolerance | Data owner |
| G4 — Quality | UAT ≥90% task success; no open severity 1 or 2 defects | QA and product owner |
| G5 — Accessibility | WCAG 2.1 AA audit with no critical or serious issues | Product designer |
| G6 — Operations | Monitoring, alerts, runbooks, and on-call rota live | Operations lead |
| G7 — Training | All staff groups trained; materials published | Trainer lead and operations |
| G8 — Go-live | Backup verified; rollback rehearsed; communication sent | Coordinator and technical owner |

### 20.13 Post-Launch Review

| Review | Timing | Inputs | Outputs | Owner |
|---|---|---|---|---|
| Daily hypercare stand-up | First 14 days | Incidents, tickets, errors, KPI dashboard | Fix list and owner | Operations lead |
| Week 4 review | After 30 days | SM-01 to SM-10, defect trend, feedback | Stabilization actions | Product owner |
| Cycle review | After first full batch | Enrollment, DMS, training, completion, jobs | Process changes | Coordinator |
| Quarterly governance | Every quarter | KPIs, risks, incidents, roadmap | Prioritized backlog | Product owner and DPO |
| Annual review | Year 1 | Outcomes, cost, compliance, user satisfaction | Roadmap and renewal plan | Center leadership |

---

## 21. Risks & Mitigations

### 21.1 Risk Management Approach

| Element | Approach |
|---|---|
| Risk appetite | Low tolerance for privacy, security, and enrollment-integrity risks; moderate tolerance for delivery-date risk if quality gates hold |
| Scoring | Likelihood 1–5 × Impact 1–5 = Score 1–25 |
| Rating | Low 1–4; Medium 5–9; High 10–16; Critical 17–25 |
| Review cadence | Weekly during delivery; monthly during hypercare; quarterly after stabilization |
| Escalation | Critical risks go to the Coordinator and product owner within 24 hours; security or privacy risks also go to the DPO immediately |
| Response types | Avoid, mitigate, transfer, or accept; every accepted risk has an owner and expiry date |
| Trigger | A measurable early-warning indicator that activates the contingency |
| Closure | Risk is closed only when the mitigation is verified or the risk is formally accepted |

### 21.2 Risk Heat Map

| Impact ↓ / Likelihood → | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 — Severe | — | RK-14, RK-18, RK-23 | RK-03, RK-08, RK-09, RK-10 | RK-02 | — |
| 4 — Major | — | RK-25 | RK-06, RK-12, RK-16, RK-24 | RK-01, RK-15, RK-21 | — |
| 3 — Moderate | — | — | RK-17, RK-19, RK-22, RK-26 | RK-04, RK-05, RK-11, RK-13 | — |
| 2 — Minor | — | — | — | RK-07 | — |
| 1 — Negligible | — | — | — | — | — |

### 21.3 Risk Register

| ID | Risk | Category | Likelihood | Impact | Score | Rating | Owner | Mitigation | Trigger | Contingency |
|---|---|---|---|---|---|---|---|---|---|---|
| RK-01 | The implemented application queue accepts applications outside an open or future event, conflicting with the intended enrollment policy | Product and data integrity | 4 | 4 | 16 | High | Product owner | Implement BR-APP-007 behind a feature flag; add server-side state checks; regression-test all cycle states; reconcile queue records before launch | Queue count grows while no event is open | Freeze new applications; review queued records; cancel or reassign with notice |
| RK-02 | Approval conversion uses the wrong walk-in foreign key or leaves partial approved records, causing data loss or orphaned learners | Data integrity | 4 | 5 | 20 | Critical | Technical owner | Fix `ApprovedWalkIn.original_application`; wrap approval in a transaction; add uniqueness and reconciliation tests; audit existing records | Approval error rate >1% or orphan report >0 | Pause approvals; repair affected records from audit; notify applicants |
| RK-03 | Staff non-superusers can enter Coordinator Login and reach admin surfaces | Security and authorization | 3 | 5 | 15 | High | Technical owner | Enforce the `coordinator` role on Coordinator routes; add negative tests; review all admin policies and route guards | Any `admin_staff` or `trainer` session on `/api/v1/admin/accounts` or `/api/v1/admin/audit` | Revoke sessions; audit actions; patch and redeploy |
| RK-04 | Notification types outside the registry are emitted, causing failed notices or silent loss | Reliability | 4 | 3 | 12 | High | Technical owner | Normalize types; add model validation; monitor unknown-type logs; test every trigger | Unknown-type count >0 | Map to canonical type; replay notifications |
| RK-05 | PhilJobNet markup or terms change, breaking external job matching | External dependency | 4 | 3 | 12 | High | Technical owner | Isolate scraper; add fixture tests and zero-result alert; show internal jobs on failure; review terms quarterly | Zero results for 2 consecutive runs | Disable external tab; use internal jobs; seek approved API |
| RK-06 | Registration bypasses the password policy, allowing weak passwords | Security | 3 | 4 | 12 | High | Technical owner | Apply the Laravel `Password` rule and a custom policy rule server-side; require strong temporary passwords for staff-created accounts; add tests | Weak-password registrations detected | Force reset at next login; notify affected users |
| RK-07 | Employer dashboard template name mismatch leaves the employer route broken | Product completeness | 4 | 2 | 8 | Medium | Product owner | Keep employer features out of MVP; remove or hide the route until Phase 2; fix template name when built | Employer route referenced in navigation or tests | Disable route with a clear “coming soon” page |
| RK-08 | Only one Coordinator exists, creating a key-person and continuity risk | Operational | 3 | 5 | 15 | High | Coordinator | Appoint at least two Coordinators; document delegation; test last-Coordinator guard; maintain break-glass procedure | Coordinator unavailable for >2 business days | Delegate Admin Staff; restore access through platform owner |
| RK-09 | Sensitive learner documents are exposed through misconfigured storage or broken authorization | Privacy and security | 3 | 5 | 15 | High | DPO and technical owner | Private buckets; signed URLs; object-level checks; audit views; penetration test; least-privilege roles | Unauthorized document access alert | Contain access; rotate credentials; notify DPO; follow breach procedure |
| RK-10 | Batch end gate is bypassed or a program without a trainer is treated as complete | Data integrity and compliance | 3 | 5 | 15 | High | Coordinator | Server-side completion matrix; block batch end; list incomplete programs; test with missing trainer and incomplete semester | Batch ends with incomplete program | Roll back cycle from audit and backup; notify affected learners |
| RK-11 | Attendance and competency records are incomplete or inconsistent, affecting completion and certificates | Data quality | 4 | 3 | 12 | High | Trainer lead | Weekly reconciliation; trainer reminders; block completion on incomplete competencies; audit changes | >10% of learners missing updates for 14 days | Remedial capture; delay completion; correct records with audit |
| RK-12 | Low staff or learner adoption leads to shadow spreadsheets and duplicate records | Change management | 3 | 4 | 12 | High | Coordinator | Training, champions, sandbox, quick-reference guides, in-app help, feedback loop | <70% of applications in the system after pilot | Additional training; simplify workflow; leadership reinforcement |
| RK-13 | Gmail SMTP limits or deliverability issues block OTP and decision emails | External dependency | 4 | 3 | 12 | High | Operations lead | Monitor quota and bounce rate; use app password; queue retries; provide staff resend; consider transactional email provider | Bounce rate >2% or OTP delivery >2 minutes | Phone follow-up; switch provider; manual verification |
| RK-14 | Neon, Redis, or application-host outage makes the portal unavailable during enrollment | Availability | 2 | 5 | 10 | High | Technical owner | Status monitoring; backups; maintenance page; documented Neon restore and Redis recovery; avoid deploys during enrollment windows | Health check fails for 5 minutes | Maintenance page; restore or failover; communicate |
| RK-15 | Scope creep delays launch and weakens quality | Delivery | 4 | 4 | 16 | High | Product owner | Freeze MVP; change control; prioritize Must requirements; publish exclusions; release phases | Two or more unplanned Must requests in one sprint | Defer to post-launch; re-baseline with sponsor |
| RK-16 | Accessibility gaps exclude users and create legal or reputational risk | Compliance and UX | 3 | 4 | 12 | High | Product designer | WCAG 2.1 AA audit; keyboard and screen reader tests; accessible components; remediation budget | Any critical accessibility finding | Fix before launch; provide assisted channel |
| RK-17 | Reports and dashboards disagree with source records, eroding trust | Analytics | 3 | 3 | 9 | Medium | Data owner | Single metric definitions; reconciliation tests; data quality dashboard; published report specs | >2% variance in weekly reconciliation | Recompute; publish correction; fix query |
| RK-18 | Retention and disposal are not enforced, violating privacy commitments | Privacy and compliance | 2 | 5 | 10 | High | DPO | Automated purge jobs; retention schedule; legal hold; quarterly audit | Records older than schedule found | Purge or anonymize; document exception |
| RK-19 | Vendor pricing or terms change, increasing cost or restricting data use | Commercial | 3 | 3 | 9 | Medium | Product owner | Annual vendor review; exportable data; budget alert; contract review | Cost increase >20% or terms change | Renegotiate; migrate; reduce retention |
| RK-20 | Certificates are altered, forged, or downloaded by unauthorized users | Integrity and privacy | 2 | 4 | 8 | Medium | Coordinator | Signed PDF or verification code; authorization check; audit downloads; certificate register | Unauthorized download or verification mismatch | Revoke certificate; investigate; reissue with new number |
| RK-21 | Neon scale-to-zero and pooled-connection limits add 500–800 ms to the first request or exhaust connections during enrollment peaks | Performance and availability | 4 | 4 | 16 | High | Technical owner | Paid production plan; pooled runtime connections; direct migration connections; pool size 10 per API instance; warm the database before enrollment opens; alert at 80% pool use | P95 first-request latency >2.5 s or pool wait >100 ms for 5 minutes | Increase pool size; pre-warm; fail over to restore branch; communicate delay |
| RK-22 | The Neon Free plan exhausts 100 CU-hours or 1 GB in CI, staging, or development and suspends the branch | Cost and delivery | 3 | 3 | 9 | Medium | Technical owner | One Free project per non-production environment; auto-suspend; 5-minute scale-to-zero; no production data; monthly usage alert at 70% and 90% | CU-hours >70% or storage >800 MB | Delete stale branches; move CI to a dedicated project; upgrade only if the paid-plan threshold is approved |
| RK-23 | A Redis outage logs out every user or grows the queue beyond the drain rate | Availability and data integrity | 2 | 5 | 10 | High | Technical owner | Managed Redis with TLS and persistence; separate logical databases for cache, sessions, and queues; queue retry with dead-letter; session re-authentication runbook | Redis ping fails twice in 60 s or queue depth >10,000 for 10 minutes | Fail closed for sessions; bypass cache; drain queue; notify users to sign in again |
| RK-24 | Sanctum cookie, `SANCTUM_STATEFUL_DOMAINS`, `SESSION_DOMAIN`, or CSRF configuration blocks login or silently drops sessions | Security and delivery | 3 | 4 | 12 | High | Technical owner | One registrable domain; `SameSite=Lax`; `Secure`; exact stateful-domain list; Playwright login test on every deploy; 419 retry once | Login 419/401 rate >2% for 10 minutes | Roll back config; clear config cache; verify cookie domain and `X-XSRF-TOKEN`; communicate |
| RK-25 | A presigned S3 URL is shared beyond its intended recipient or egress cost exceeds the approved budget | Privacy and cost | 2 | 4 | 8 | Medium | DPO and technical owner | 5-minute URL expiry; private bucket; object-level authorization before signing; download audit; egress alert at 80% of budget | URL used after expiry or from two unrelated IPs; egress >80% | Revoke the object URL; rotate credentials if leaked; notify DPO; review access logs |
| RK-26 | Node, pnpm, PHP, or Composer version drift breaks local builds or CI | Delivery and maintainability | 3 | 3 | 9 | Medium | Technical owner | Corepack-pinned pnpm; `.nvmrc`; `composer.lock`; `platform.php` in `composer.json`; CI matrix uses the same versions; `pnpm install --frozen-lockfile` | A developer or CI job fails with an engine mismatch | Pin the toolchain; rebuild the lockfile once; document the upgrade window |

### 21.4 Critical and High Risk Detail

| Risk | Early warning indicator | Preventive control | Detective control | Corrective control | Review |
|---|---|---|---|---|---|
| RK-01 Queue policy | Applications created while no event is open | Server state check and feature flag | Daily queue reconciliation | Freeze, review, reassign or cancel with notice | Weekly |
| RK-02 Approval conversion | Approval errors or orphan records | Transaction, correct field, uniqueness | Orphan and count reconciliation | Repair from audit; notify applicants | Daily during pilot |
| RK-03 Portal privilege | Non-superuser on admin route | Strict decorator and role guard | Access log alert | Revoke sessions; patch | Weekly |
| RK-04 Notification registry | Unknown type errors | Model validation | Log monitor | Normalize and replay | Weekly |
| RK-05 PhilJobNet | Zero-result runs | Scraper isolation and fixtures | Zero-result alert | Disable external tab; internal jobs | Weekly |
| RK-06 Password policy | Weak passwords accepted | `validate_password` | Registration audit | Force reset | Weekly |
| RK-08 Single Coordinator | No backup Coordinator | Appoint two; delegation guide | Access review | Break-glass restore | Quarterly |
| RK-09 Document exposure | Unauthorized access alerts | Private storage and object checks | Audit log review | Contain; notify DPO | Monthly |
| RK-10 Batch gate | Batch ends with incomplete programs | Completion matrix and server guard | Cycle reconciliation | Roll back; notify | Per batch |
| RK-11 Training data quality | Learners without updates | Reminders and blocking rules | Weekly reconciliation | Remedial capture | Weekly |
| RK-12 Adoption | Low system usage | Training and champions | Usage dashboard | Additional training | Monthly |
| RK-13 Email deliverability | Bounces or delayed OTP | Quota monitoring and retry | Delivery report | Phone follow-up; provider switch | Weekly |
| RK-14 Hosting outage | Health check failures | Managed platform and backups | Uptime monitor | Maintenance page; failover | Monthly |
| RK-15 Scope creep | Unplanned Must requests | Change control | Sprint review | Defer or re-baseline | Weekly |
| RK-16 Accessibility | Audit findings | Accessible design system | Audit and user testing | Remediate before launch | Per release |
| RK-18 Retention | Old records present | Purge jobs | Retention audit | Purge; document | Quarterly |
| RK-21 Neon cold start and pools | P95 first-request latency >2.5 s; pool wait >100 ms | Paid plan, pooling, pre-warm | Neon and application latency dashboards | Increase pool; restore branch; communicate | Weekly |
| RK-23 Redis outage | Ping failures; queue depth >10,000 | Managed Redis, persistence, separate DBs, dead-letter queue | Redis and queue alerts | Fail closed; drain queue; ask users to sign in | Weekly |
| RK-24 Sanctum cookie misconfiguration | Login 419/401 rate >2% | Single domain, exact stateful domains, E2E login test | Auth error dashboard | Roll back config; clear caches; verify cookie domain | Every deploy |

### 21.5 Risk Response Ownership

| Response | Meaning | Example | Approval |
|---|---|---|---|
| Avoid | Remove the activity that creates the risk | Do not launch employer portal in MVP | Product owner |
| Mitigate | Reduce likelihood or impact | Fix approval field and add transaction | Technical owner |
| Transfer | Shift financial or operational impact | Platform backup and insurance-like SLA | Center leadership |
| Accept | Acknowledge and monitor | Minor cosmetic defect | Product owner with expiry date |

### 21.6 Risk Review and Reporting

| Report | Audience | Frequency | Contents |
|---|---|---|---|
| Delivery risk review | Product owner, technical owner, Coordinator | Weekly | Top 5 risks, score changes, triggers, actions |
| Security and privacy risk review | DPO, technical owner | Monthly | Access findings, incidents, retention, vendor changes |
| Operational risk review | Coordinator, operations lead | Monthly during hypercare | Availability, tickets, training data quality |
| Governance risk review | Center leadership | Quarterly | Risk appetite, accepted risks, audit findings |

---

## 22. Open Questions

### 22.1 How to Use This Section

Each question has an owner, a decision deadline, an impact if unresolved, and a default assumption that the team will follow until a decision is recorded. A default assumption is not a silent decision; it must be confirmed or replaced at the next governance review. Questions marked **Blocking** prevent the related requirement from being marked complete.

| Field | Meaning |
|---|---|
| ID | Stable question identifier |
| Question | The decision needed |
| Context | Why it matters and what is ambiguous |
| Owner | Accountable decision-maker |
| Due | Date by which the decision is needed |
| Impact | What changes if the answer differs from the default |
| Default assumption | What the team will do if no decision is made |
| Status | Open, Decided, Deferred, or Superseded |

### 22.2 Open Question Register

| ID | Question | Context | Owner | Due | Impact | Default assumption | Status |
|---|---|---|---|---|---|---|---|
| OQ-01 | Should Apply be enabled outside an open enrollment event when a future event exists? | The code queues applications outside a window except after Batch 3; BR-APP-007 defines open-event and future-event behavior. This changes applicant expectations and queue volume. | Product owner and Coordinator | 2026-12-04 | High; changes application state, UI copy, and cycle reports | Follow BR-APP-007: open event → current batch; future event → queued; no event or blocked → Apply disabled | Open — Blocking |
| OQ-02 | Is `ApprovedWalkIn` the authoritative record for walk-in approvals, or should walk-ins convert into `ApprovedApplicant`? | The code has separate models and a field mismatch. Reports and trainer masterlists must use one source of truth. | Technical owner and Coordinator | 2026-12-11 | High; changes schema, reporting, and approval flow | Keep `ApprovedWalkIn` with `original_application`; mirror the learner in masterlists through a unified query | Open — Blocking |
| OQ-03 | May an applicant reapply to the same program in the same cycle after a decline? | BR-APP-005 currently allows reapplication after the cycle advances or an admin reset. The policy affects fairness and slot usage. | Coordinator | 2026-12-18 | Medium; changes validation and applicant messaging | Allow reapplication only after the cycle advances or an admin explicitly resets the record | Open |
| OQ-04 | What happens to queued applications if the target enrollment event is cancelled or rescheduled? | Queued records may become orphaned or point to a batch that no longer opens. | Coordinator and product owner | 2026-12-18 | Medium; affects queue cleanup and notifications | Keep queued records on file, flag for staff review, and notify applicants of the schedule change | Open |
| OQ-05 | Should Admin Staff be superusers with explicit permissions, or staff users with module permissions? | The current code uses `is_superuser=True` plus `AdminPermission`. Least privilege favors staff users, but the change affects routing and every admin decorator. | Technical owner and Coordinator | 2026-12-11 | High; security and role model | Keep the current superuser plus explicit permission model for MVP; schedule least-privilege migration after launch | Open |
| OQ-06 | Must password reset remain Gmail-only? | Learners may use Yahoo, Outlook, or corporate email. Gmail-only simplifies OTP but excludes valid users. | Operations lead | 2026-12-18 | Medium; changes email validation and support load | Keep Gmail-only for MVP; provide staff-assisted reset for other domains | Open |
| OQ-07 | What certificate number format and signatory should be used? | Certificates need a unique, verifiable number and an authorized signatory. | Coordinator | 2027-01-15 | Medium; affects PDF template and register | Use `DLL-{program_code}-{year}-{sequence}` and the Center Administrator as signatory | Open |
| OQ-08 | Does the 7-year retention schedule satisfy TESDA, audit, and legal requirements? | Retention drives purge jobs, storage cost, and data subject requests. | DPO and legal counsel | 2027-01-15 | High; compliance | Retain learner, attendance, competency, and DMS records for 7 years; retain passer records permanently for certification | Open |
| OQ-09 | May the center scrape PhilJobNet, or is an approved API or partnership required? | Terms and page structure may prohibit or break scraping. | Coordinator and technical owner | 2027-01-15 | Medium; external job feature viability | Use public pages with attribution and rate limiting; fall back to internal jobs if unavailable | Open |
| OQ-10 | Will the portal support multiple sites or branches in the next 24 months? | Multi-site changes data scoping, roles, and reporting. | Center leadership | 2027-02-01 | High; architecture | Design for one site now; keep `site_id` as a future extension point without exposing it in the UI | Open |
| OQ-11 | Are all programs free, or will some collect fees? | Payments add receipts, refunds, and financial controls. | Center leadership | 2027-01-15 | High; scope | All programs are free for MVP; no payment workflow | Open |
| OQ-12 | Is SMS a required fallback for OTP or event reminders? | Some learners may not reliably access email. | Operations lead | 2027-02-01 | Medium; cost and integrations | Email only for MVP; staff-assisted verification for locked-out users | Open |
| OQ-13 | Should analytics use an in-house event table or a third-party product analytics tool? | Privacy, cost, and data residency differ. | Product owner and DPO | 2027-01-15 | Medium; instrumentation and consent | In-house event table with aggregate dashboards; no third-party tracker in MVP | Open |
| OQ-14 | When will the employer portal move from Phase 2 to active delivery? | The route and model exist but the template is missing and the privacy model is incomplete. | Product owner | 2027-03-01 | Medium; roadmap | Keep employer portal out of MVP; revisit after one full cycle | Open |
| OQ-15 | What assisted channel is available for users with accessibility needs? | WCAG compliance reduces but does not eliminate the need for human assistance. | Coordinator | 2027-02-01 | Medium; service design | Publish a phone and email assisted channel with staff training | Open |
| OQ-16 | What is the service-level target for data subject requests? | The law requires timely response; the internal workflow needs a clock and owner. | DPO | 2027-01-15 | Medium; compliance | Acknowledge within 5 business days; complete within 15 business days | Open |
| OQ-17 | When Batch 1 is reopened after the cycle is blocked, is it a new cycle or a continuation? | Reports and learner records need a stable cycle identifier. | Coordinator | 2027-01-15 | High; data model and reporting | Create a new cycle with a new cycle ID while retaining prior cycle history | Open |
| OQ-18 | Who may reopen Batch 1: Coordinator only, or Admin Staff with `manage_enrollments`? | This is a high-impact control that affects enrollment integrity. | Coordinator | 2026-12-18 | High; authorization | Coordinator only | Open |
| OQ-19 | Should deleted admin accounts be hard-deleted or deactivated and anonymized? | Audit and rehire scenarios favor deactivation; privacy favors anonymization. | DPO and Coordinator | 2027-01-15 | Medium; retention and audit | Deactivate immediately; anonymize after the audit retention period | Open |
| OQ-20 | Is English-only interface copy acceptable, or is Filipino required? | Learner comprehension and inclusion may require bilingual copy. | Coordinator | 2027-02-01 | Medium; content and localization | English interface with Filipino explanations in help content; revisit after pilot feedback | Open |
| OQ-21 | Which Neon plan and compute ceiling apply to production? | Scale-to-zero, CU-hours, restore window, and connection limits differ by plan. Production cannot share the Free plan with CI. | Technical owner | 2026-12-11 | High; availability and cost | Neon Launch paid plan for production, autoscaling 0.25–2 CU, alert at 80% of the monthly CU budget; Free plan for development, CI, and staging | Open |
| OQ-22 | Which managed Redis provider and eviction policy apply? | Sessions cannot be evicted like cache; queues need persistence and a dead-letter path. | Technical owner | 2026-12-11 | High; session stability and queue durability | Redis 7.4 with TLS, 1 GB, persistence enabled; logical DB 0 for sessions with `noeviction`, DB 1 for cache with `allkeys-lru`, DB 2 for queues | Open |
| OQ-23 | Which S3-compatible provider, region, and retention policy apply? | Privacy, latency, egress cost, and versioning differ by provider and region. | Technical owner and DPO | 2026-12-11 | High; privacy and cost | Private bucket in the ap-southeast-1 region, SSE enabled, versioning for 35 days, 5-minute presigned URLs, no public objects | Open |
| OQ-24 | What are the re-baselined release dates for the Vue + Laravel build? | The 20.2 and 20.3 dates assume the old Django baseline and must not be used to commit to stakeholders. | Product owner and technical owner | 2026-12-04 | High; delivery commitments | Add 8 weeks to the current plan, keep the phase sequence and gates, and move general availability from 20 May 2027 to 15 July 2027 | Open — Blocking |
| OQ-25 | Are the SPA and API served from sibling subdomains or from one origin with `/api`? | Sanctum stateful domains, cookie scope, CORS, and CSP depend on the final origin layout. | Technical owner | 2026-12-11 | High; authentication and deployment | `app.<center-domain>` for the SPA and `api.<center-domain>` for the API, both under one registrable domain, with `SESSION_DOMAIN=.<center-domain>` and exact `SANCTUM_STATEFUL_DOMAINS` | Open |
| OQ-26 | Which actions require L3 password step-up, and is the 10-minute window correct? | Section 25.9 proposes L3 for five high-impact actions. The choice affects Coordinator and Admin Staff flow time and audit strength. | Coordinator and DPO | 2026-12-18 | Medium; security and usability | Require L3 for end batch, reopen Batch 1, remove trainer, remove admin, and permission changes; 10-minute window; password only, no OTP | Open |
| OQ-27 | Does Gmail SMTP remain the production email channel at projected volume? | Gmail app-password sending limits and deliverability may not cover OTP and decision email at peak enrollment. | Operations lead | 2027-01-15 | Medium; deliverability and cost | Keep Gmail SMTP for MVP with a 500-message-per-day queue cap; staff-assisted reset when the cap is reached; revisit after the first cycle | Open |

### 22.3 Blocking Questions and Workarounds

| ID | Blocks | Workaround until decided | Decision needed by |
|---|---|---|---|
| OQ-01 | FR-APP-005, FR-APP-006, BR-APP-007, UF-03 | Implement the default policy behind a feature flag; keep queue records reversible | Before Phase 2 UAT |
| OQ-02 | FR-APP-018, FR-APP-019, walk-in reports | Fix the field mapping to `original_application`; build reports against the corrected model | Before Phase 2 UAT |
| OQ-05 | RBAC model and admin routing | Keep current model but add negative tests for Coordinator-only routes | Before Phase 1 security gate |
| OQ-17 | Cycle reporting and batch reopening | Use a new cycle ID; do not reuse a blocked cycle | Before Phase 3 |
| OQ-18 | Reopen Batch 1 endpoint | Restrict to Coordinator in the API and UI | Before Phase 3 |
| OQ-24 | Release timeline and stakeholder commitments | Keep the phase sequence; do not publish dates until re-baselined | Before Phase 1 |
| OQ-25 | Sanctum domain, cookie, and CORS configuration | Use sibling subdomains under one registrable domain; test login in staging | Before Phase 1 |
| OQ-26 | L3 step-up scope | Implement the five actions behind a feature flag; default to password confirmation | Before Phase 5 UAT |

### 22.4 Decision Log

| Decision | Date | Decider | Rationale | Affected sections |
|---|---|---|---|---|
| Product name is DLL LMSTC Portal | 2026-11-24 | Product owner | Matches the center’s identity and the existing codebase | 1, 2, 23 |
| The product is a responsive server-rendered web app, not native mobile | 2026-11-24 | Product owner | Matches the legacy Django template stack (superseded by the v1.1 stack decision below) | 2, 17 |
| Role model is Guest, Applicant, Learner, Passer, Trainer, Coordinator, Admin Staff, Employer | 2026-11-24 | Product owner | Matches the code and operational need | 5, 6 |
| Maximum two active program slots | 2026-11-24 | Coordinator | Existing business rule and copy | 13 |
| Batch progression is 1 → 2 → 3 → blocked | 2026-11-24 | Coordinator | Existing cycle model | 13, 20 |
| The employer portal is Phase 2 | 2026-11-24 | Product owner | Missing template and incomplete privacy model | 4, 20 |
| Fixed stack is Vue + Vite + TypeScript SPA, Laravel REST API with Sanctum, Neon PostgreSQL, Redis, private S3-compatible storage, pnpm, and Composer | 2026-11-25 | Product owner and technical owner | Removes the Django/Supabase dependency, separates the client from the API, and keeps PostgreSQL while making the runtime stateless | 1, 2, 4, 15, 17, 18, 24, 25, 26 |

### 22.5 Resolution Process

| Step | Action | Owner | Output |
|---|---|---|---|
| 1 | Raise the question with context and affected requirements | Any team member | Question in the register |
| 2 | Assign owner and due date | Product owner | Owner and deadline |
| 3 | Analyze options and impact | Owner and technical lead | Option paper or meeting notes |
| 4 | Decide and record rationale | Accountable owner | Decision log entry |
| 5 | Update requirements, copy, and tests | Product owner and engineering | Changed sections and test cases |
| 6 | Communicate to affected users or staff | Coordinator | Notice or training update |

### 22.6 Version 1.1 Conflict Flags

The v1.1 stack instruction conflicts with content that was retained to preserve approved behavior. Each conflict is recorded here; the existing content stays in place, and the stated default governs the new build until the owner decides.

| ID | Conflict | Existing content | v1.1 resolution and default | Owner | Due |
|---|---|---|---|---|---|
| CF-01 | The fixed stack replaces Django and Supabase, but legacy Django mechanisms remain in Sections 6, 13, 14, 16, and 18 by instruction. | `is_superuser`, `ModelBackend`, django-allauth, CSRF, `get_or_create`, `validate_password`, Django admin | Section 25.1 maps each mechanism to its Laravel equivalent. The legacy text is descriptive, not prescriptive; the Laravel mapping governs implementation. | Technical owner | 2026-12-11 |
| CF-02 | A-12 says Admin Staff remain superusers with `AdminPermission`; 25.7 defines `admin_staff` as a spatie role with five permissions and no superuser flag. | A-12, OQ-05 | A-12 applies only to the legacy baseline. The new build uses 25.7. OQ-05 remains open and must be closed explicitly; the default is the 25.7 role model. | Coordinator and technical owner | 2026-12-11 |
| CF-03 | OQ-05 asks whether Admin Staff should be superusers or staff users; the fixed stack already removes superuser semantics. | OQ-05 | Keep OQ-05 for the record. Its default is superseded by 25.7 for v1.1; record the closure in the decision log. | Technical owner | 2026-12-11 |
| CF-04 | Section 18.4 requires `X-CSRFToken`; Laravel Sanctum expects `X-XSRF-TOKEN`. | 18.4 | Keep 18.4 unchanged by instruction. The SPA sends `X-XSRF-TOKEN` and `X-CSRFToken` during the transition; 25.1 records the mapping. | Technical owner | 2026-12-11 |
| CF-05 | Section 20 dates and phase assumptions were built on the Django baseline. | 20.2, 20.3 | Keep the phase sequence and gates; re-baseline dates under OQ-24. The default is GA on 15 July 2027. | Product owner | 2026-12-04 |
| CF-06 | DEF-04 and DEF-06 describe Django password-validator and `is_superuser` defects that cannot exist in the Laravel build. | 24.12 | Keep the rows as legacy history. Close them as “superseded by stack migration” when the Laravel authentication and role tests pass. | Technical owner | 2027-01-15 |
| CF-07 | NFR-PERF-009 previously allowed 250 KB of JS per page; Section 27 sets 200 KB gzipped per route. | NFR-PERF-009 | NFR-PERF-009 is updated to the stricter 200 KB budget; Section 27 is authoritative for the budget table. | Technical owner | 2026-12-18 |

---

## 23. Glossary

| Term | Definition | Context |
|---|---|---|
| Academic record | The collection of attendance, competency, completion, and certificate data for a learner in a program | Used in reports, completion checks, and data subject requests |
| Active slot | A pending application or active approved enrollment that counts toward the two-program limit | Declined, rejected, cancelled, finished, and dropped records do not count |
| Admin Staff | A delegated administrative user with explicit module toggles and no Coordinator-only powers | Created by the Coordinator; access is enforced server-side |
| Applicant | A registered user who has not yet been approved into a program, or who is applying for an additional program | May also be an approved learner in another program |
| Approved Applicant | A learner with an approved enrollment record in `ApprovedApplicant` | Appears in trainer masterlists and learner dashboards |
| Assessment | The process of evaluating competency evidence and recording completion | Conducted by trainers; reflected in competency percentages |
| Attendance | A record of a learner’s presence or absence for a training session on a specific date | Status is `present` or `missed`; unique per training, student, and date |
| Audit log | An append-only record of security-relevant and administrative actions | Retained for seven years; used for investigation and compliance |
| Batch | A cohort cycle numbered 1, 2, or 3 within an enrollment cycle | Batch progression is 1 → 2 → 3 → blocked until Batch 1 reopens |
| Batch cycle | The state machine that tracks the current batch, semester, active event, and enrollment blocking | One active cycle at a time |
| Basic competency | A foundational competency defined in a program’s competency set | Displayed separately from Common and Core |
| Certificate | A generated PDF proving program completion for a passer | Contains learner name, program, completion date, progress, attendance, certificate number, and signatory |
| Common competency | A competency shared across related programs or occupations | Defined in the program competency JSON |
| Competency | A knowledge, skill, or attitude statement that a learner must demonstrate | Stored as item-level states with type and overall percentages |
| Competency percentage | Checked items ÷ total items × 100, rounded to two decimals | Zero total yields 0.00% |
| Coordinator | The superuser role accountable for enrollment cycles, batch changes, admin accounts, and institution-wide reports | Also called Super Admin in some copy |
| Core competency | A competency specific to the program’s core occupation or trade | Required for completion |
| Data subject | The individual whose personal data is processed, usually the applicant or learner | Rights are described in 15.9 |
| Declined | An application decision that retains the record and reason but does not enroll the applicant | The applicant may reapply only under the cycle policy |
| Departmental event | A non-enrollment event such as a seminar, orientation, or announcement | Does not open applications or change batch state |
| DMS | Document Management System used for applicant document review, completeness checking, and approval | Tracks ID picture, learner profile, signature, and required documents |
| DPO | Data Protection Officer responsible for privacy compliance and data subject requests | Reviews notices, retention, incidents, and DPIAs |
| Drop | A learner status indicating the learner left the program before completion | Requires a reason; historical records remain |
| Enrollment event | A dated event that opens applications for a batch | An ended event can activate the batch exactly once |
| External job | A job listing sourced from PhilJobNet or another approved external source | Shown with attribution and a safe external link |
| Guest | An unauthenticated visitor who can view public pages | Cannot access applications or learner data |
| High Match | A job whose match score is at least 50.00% | Receives a badge and may be auto-saved |
| Internal job | A job posted by DLL LMSTC staff | Stored in `JobPost` and visible to passers when active |
| Learner | An approved applicant currently enrolled in a program | Uses the learner dashboard, schedule, documents, and tickets |
| Learner profile | The personal, address, socio-economic, classification, and consent record for a learner | Created once per user; required before approval |
| LMS | Learning Management System; in this product, the training, attendance, competency, and document features | The product is not a full content-authoring LMS |
| Manual | A training manual or module document uploaded for a program, batch, or semester | Stored in `ManualDocument` |
| Masterlist | The trainer’s scoped list of approved learners | Filtered by assigned program, batch, and semester |
| NC II | National Certificate Level II issued under the Philippine TVET system | The product tracks completion; external issuance is out of scope |
| Notification | An in-app or emailed message about an event, decision, or reminder | Types are constrained to the canonical registry |
| OTP | One-time password, six digits, single-use, valid for 10 minutes | Used for password reset |
| Passer | A learner marked finished and recorded in `ApplicantPasser` or `WalkInPasser` | Can view a certificate and job recommendations |
| Pending | The default application status after submission and before a decision | May be queued for a future event |
| PhilJobNet | The Philippine government job matching portal used for external listings | Scraped or accessed through an approved interface; attribution required |
| PII | Personally identifiable information, such as name, contact details, birthdate, and ID images | Handled under the Data Privacy Act and Section 15 |
| Policy document | A policy, guideline, or procedure document with effective and expiry dates | Stored in `PolicyDocument` |
| Program | A training qualification such as Cookery NC II | Has schedule, trainer, images, competencies, and job opportunities |
| Program application | A record of an applicant’s request to enroll in a program | Unique per applicant and program; status tracked |
| PSGC | Philippine Standard Geographic Code used for region, province, city or municipality, and barangay | Address validation uses the PSGC hierarchy |
| Queue | A holding state for applications created when a future enrollment event exists | Converted to pending when the event opens |
| RBAC | Role-based access control | Roles and permissions are defined in Section 6 |
| Rejected | An application removed from the queue because it is invalid or duplicate | Distinct from declined; neutral notice is sent |
| Retention | The period for which records are kept before archive or disposal | Defined in 15.7 |
| RPO | Recovery point objective, the maximum acceptable data loss | ≤24 hours |
| RTO | Recovery time objective, the maximum acceptable downtime | ≤8 business hours |
| Semester | A training period numbered 1, 2, or 3 within a batch | Trainers set and end semesters per program |
| Session | An authenticated login period; also used for a training class | Context distinguishes authentication session from `Training` |
| Support ticket | A request for help with a category, priority, recipient, status, and responses | ID format `TKT-YYYYMMDD-XXXX` |
| TESDA | Technical Education and Skills Development Authority | The center aligns with TESDA-style training and reporting |
| Trainer | A staff non-superuser assigned to one or more programs | Manages sessions, attendance, competencies, and completion |
| Training session | A scheduled class or activity with dates, times, room, category, batch, and semester | Stored in `Training` |
| TWSP | Training for Work Scholarship Program | A funding context for free training; no payment workflow in the product |
| UAT | User acceptance testing | Conducted with Coordinator, Admin Staff, and trainers before launch |
| Walk-in | An applicant who registers at the center with staff assistance | Creates an account, application, queue number, and audit trail |
| WCAG 2.1 AA | Web Content Accessibility Guidelines, version 2.1, Level AA | The accessibility target for all user interfaces |
| Withdrawal | A learner-initiated or staff-assisted exit after approval | Handled through a staff process; not the same as cancelling a pending application |
| 18+ rule | Applicants must be at least 18 years old at profile submission | Underage applicants are cancelled with a clear notice |
| SPA | Single-page application; the Vue client loads once and requests JSON from the Laravel API | Replaces server-rendered templates in v1.1 |
| Sanctum | Laravel’s cookie-based SPA authentication package | Uses HttpOnly session cookies and CSRF protection; no bearer token in browser storage |
| CU-hour | Neon compute unit-hour; the billing and quota measure for database compute | Free plan includes 100 CU-hours per project per month |
| Scale-to-zero | Neon suspends compute after 5 minutes of inactivity and resumes on the next connection | Production uses a paid plan; dev, CI, and staging may use Free |
| Step-up verification | Re-confirmation of the current password before an L3 action, valid for 10 minutes | Proposed in Section 25.9; tracked as OQ-26 |
| Idempotency-Key | Client-generated header that makes a repeated write return the original result | Required for application creation and other write endpoints |
| Corepack | Node.js tool that activates the pnpm version pinned in `packageManager` | Ensures the same pnpm version in local and CI |
| PITR | Point-in-time restore from a database backup or change history | Neon restore window depends on the plan; daily `pg_dump` covers 35 days |
| pg_dump | PostgreSQL logical backup utility | Produces the daily 35-day backup retained in S3-compatible storage |

---

## 24. Appendix

### 24.1 Assumptions

A-01 to A-10 restate the assumptions in Section 4.7; A-11 to A-18 are additional assumptions introduced by the detailed design; A-19 to A-23 are introduced by the v1.1 stack. They are repeated here as a consolidated register.

| ID | Assumption | If false |
|---|---|---|
| A-01 | The center operates a single training site in Lucena City. | Multi-site data scoping, roles, and reporting would be required. |
| A-02 | Training is free to learners. | Payment, refund, receipt, and financial reconciliation workflows would enter scope. |
| A-03 | Batch progression is strictly Batch 1 → 2 → 3 → blocked until the Coordinator opens Batch 1. | The batch model and cycle UI would need rework. |
| A-04 | Three semesters exist within each batch. | Semester gates, completion rules, and reports would change. |
| A-05 | A learner may hold at most two active program slots. | Slot-limit copy, validation, and dashboards would change. |
| A-06 | All learners are at least 18 years old at application. | Guardian consent and minor safeguards would be required. |
| A-07 | The center has authority to process learner documents for training and employment matching. | Consent and lawful-basis design would change. |
| A-08 | Gmail SMTP remains the OTP delivery channel. | An alternate email provider or SMS flow is required. |
| A-09 | PhilJobNet remains available for scraping or approved access. | Job recommendations fall back to internal posts only. |
| A-10 | The center can appoint at least two Coordinators to avoid a single point of failure. | Continuity risk remains high. |
| A-11 | Queue state is represented by `ProgramApplication.queued_for_batch` and `queued_at`, added by migration. | A separate queue table or event-linked record would be required. |
| A-12 | Admin Staff remain superusers with explicit `AdminPermission` toggles for the MVP. | A least-privilege staff-user model and a broader decorator migration would be required. |
| A-13 | The portal generates completion certificates, but official TESDA certificate issuance remains external. | Integration with a TESDA issuance system would be required. |
| A-14 | English is the interface language, with Filipino explanations allowed in help content. | Full bilingual interface and translation workflow would be required. |
| A-15 | PhilJobNet public pages may be accessed with attribution and rate limiting. | The external job feature must be disabled or replaced with an approved API. |
| A-16 | One enrollment cycle is active at a time, and prior cycles are retained for history. | Concurrent cycles would require a different cycle key and reporting model. |
| A-17 | The center can provide a dedicated Gmail test account and a Google OAuth test client. | Email and OAuth end-to-end tests would use stubs until credentials exist. |
| A-18 | The production migration covers the existing portal records and the 2024 Excel file; paper-only records are entered separately if provided. | A larger scanning and encoding project would be required. |
| A-19 | Production runs on a paid Neon plan; development, CI, and staging use Neon Free projects or branches. | Production would be exposed to scale-to-zero latency and the 100 CU-hour / 1 GB Free limits. |
| A-20 | A managed Redis 7.4 instance with TLS, persistence, and at least 1 GB is available before Phase 1. | Sessions, cache, and queues must fall back to PostgreSQL and local workers, changing the availability design. |
| A-21 | A private S3-compatible bucket with versioning, SSE, and lifecycle rules is available before Phase 1. | Files must remain on local disk, violating the stateless-hosting requirement and the backup target. |
| A-22 | The center controls a single registrable domain and can create the SPA and API subdomains plus TLS certificates. | Sanctum cookie scope and CORS cannot be finalized; authentication and deployment are blocked. |
| A-23 | Developers and CI use Node 24 LTS, pnpm 10 via Corepack, PHP 8.4, and Composer 2.8; no other package manager is used. | Toolchain drift breaks `--frozen-lockfile`, reproduces different builds, and invalidates the CI gates. |

### 24.2 Dependencies

D-01 to D-05 restate Section 4.8; D-06 to D-10 are additional delivery dependencies; D-11 to D-14 are the v1.1 stack dependencies.

| ID | Dependency | Owner | Needed by | Impact if unavailable |
|---|---|---|---|---|
| D-01 | Neon PostgreSQL remains the production database, with a paid plan, pooled runtime connections, and direct migration connections. | Technical owner | Phase 1 | No production data store; restore from `pg_dump` or migrate to a new Neon project |
| D-02 | An application host with PHP 8.4, a TLS endpoint, queue workers, and the Laravel scheduler remains available. | Technical owner | Phase 1 | No deployment target; use an alternate host |
| D-03 | Gmail account with app password remains available for OTP and notifications. | Operations lead | Phase 2 | Password reset and email notices fail; use staff-assisted reset |
| D-04 | Google Cloud OAuth client remains configured for social login. | Technical owner | Phase 2 | Google login unavailable; password login still works |
| D-05 | PhilJobNet page structure remains scrapeable or an approved API becomes available. | Technical owner | Phase 4 | External jobs disabled; internal jobs only |
| D-06 | Domain, DNS, and TLS certificates remain under center control. | Technical owner | Phase 1 | Public site and email links may break |
| D-07 | Center approves the certificate template, signatory, and numbering. | Coordinator | Phase 3 | Certificate generation blocked or uses a provisional template |
| D-08 | DPO and legal counsel approve privacy notice, retention, and DPIA. | DPO | Phase 1 | Launch blocked for compliance |
| D-09 | Pilot program, batch, staff, and trainers are available for UAT. | Coordinator | Phase 5 | Pilot slips; extend staging UAT |
| D-10 | Accessibility reviewer is available for the WCAG audit. | Product designer | Phase 5 | Accessibility gate cannot be signed |
| D-11 | Neon project, paid production plan, pooled connection string, and direct migration connection string are provisioned. | Technical owner | Phase 1 | No production database or migrations; block Phase 1 |
| D-12 | Managed Redis 7.4 with TLS, persistence, and separate logical databases for sessions, cache, and queues is provisioned. | Technical owner | Phase 1 | Sessions and queues fall back to PostgreSQL; performance and availability targets at risk |
| D-13 | Private S3-compatible bucket with versioning, SSE, lifecycle rules, and least-privilege credentials is provisioned. | Technical owner | Phase 1 | File upload, preview, and export blocked |
| D-14 | Node 24 LTS, pnpm 10 via Corepack, PHP 8.4, and Composer 2.8 are available in developer environments and CI. | Technical owner | Phase 1 | Build and test pipeline cannot reproduce; Phase 1 exit blocked |

### 24.3 Constraints

C-01 to C-06 restate Section 4.8; C-07 to C-10 are additional constraints; C-11 to C-13 are the v1.1 stack constraints.

| ID | Constraint | Implication |
|---|---|---|
| C-01 | The product must run on the fixed Vue 3.5 + Vite + TypeScript SPA and Laravel 13 REST API stack. | No framework rewrite in this release; the SPA and API are the only delivery targets. |
| C-02 | All timestamps are stored in UTC and displayed in Asia/Manila. | Date and time logic must not rely on server-local time. |
| C-03 | Uploaded files must be ≤10 MB and limited to approved document and image types. | File validation is mandatory at the server, not only the browser. |
| C-04 | The system must not expose one learner’s records to another learner. | Every object-level route requires ownership checks and negative tests. |
| C-05 | Admin Staff authority is limited by five explicit permission toggles. | New admin features must map to an existing toggle or add one deliberately. |
| C-06 | The product must remain usable on 360 px-wide screens and intermittent connectivity. | Responsive layouts and retry-safe forms are required. |
| C-07 | The product is a responsive web app, not a native mobile app. | No app-store release, push notifications, or native file-system assumptions. |
| C-08 | Training is free and no payment processing is in scope. | No checkout, refund, or receipt features in this release. |
| C-09 | The product supports one site in this release. | No branch switcher or multi-tenant data partitioning. |
| C-10 | The interface language is English. | Filipino copy, if added, must not break layout or validation. |
| C-11 | The SPA and API must be served from one registrable domain, either as sibling subdomains or as one origin with `/api`. | Third-party cookie blocking cannot break authentication; Sanctum stateful domains and CORS are configured once. |
| C-12 | No Supabase-only feature may be used: no `supabase-js`, no Row Level Security as the authorization layer, no Supabase Auth, Storage, Realtime, or Edge Functions. | Authorization is enforced by Laravel policies; files use S3-compatible storage; database features must exist in Neon PostgreSQL. |
| C-13 | pnpm is the only JavaScript package manager; one committed `pnpm-lock.yaml`; npm and yarn commands are prohibited. | CI uses `pnpm install --frozen-lockfile`; Corepack pins the pnpm version; dependency review uses `pnpm audit`. |

### 24.4 Requirements Traceability Matrix

| Business goal | Product goal | Functional requirements | Key pages | Rules | Metrics |
|---|---|---|---|---|---|
| BG-01 Replace paper and spreadsheets | PG-01, PG-02 | FR-IAM-001 to FR-IAM-010, FR-APP-001 to FR-APP-020, FR-LPF-001 to FR-LPF-010 | P-06 to P-17 | BR-IAM, BR-APP, BR-LPF | SM-01, SM-02 |
| BG-02 Shorten time to decision | PG-02, PG-03 | FR-APP-013 to FR-APP-019, FR-DMS-001 to FR-DMS-008 | P-14, P-28, P-30 | BR-DMS, BR-APP | SM-02, SM-04 |
| BG-03 Consistent enrollment and batch cycle | PG-04 | FR-ENR-001 to FR-ENR-012 | P-27, P-37 | BR-ENR-001 to BR-ENR-014 | SM-05 |
| BG-04 Improve document completeness | PG-03 | FR-DMS-001 to FR-DMS-006, FR-DOC-001 to FR-DOC-010 | P-25, P-30, P-33 | BR-DMS, BR-DOC | SM-03 |
| BG-05 Single source of truth for training | PG-05 | FR-TRN-001 to FR-TRN-012, FR-CMP-001 to FR-CMP-006 | P-20 to P-24 | BR-TRN, BR-CMP | SM-06, SM-07 |
| BG-06 Improve employment outcomes | PG-06 | FR-JOB-001 to FR-JOB-007, FR-CERT-001 to FR-CERT-004 | P-14, P-18 | BR-JOB, BR-CERT | SM-08, SM-09 |
| BG-07 Protect learner data | PG-07 | FR-ADM-001 to FR-ADM-008, FR-DOC-009, FR-NTF-005 | P-27 to P-39 | BR-ADM, BR-DOC, BR-NTF | SM-12 |
| BG-08 Safe delegation | PG-07 | FR-ADM-001 to FR-ADM-008, FR-REP-001 to FR-REP-004 | P-34, P-38, P-39 | BR-ADM | SM-11 |

**v1.1 architecture and optimization trace.** The new sections do not change functional scope; they define how the approved requirements are delivered and verified.

| Capability | Requirements and constraints | Architecture section | Verification |
|---|---|---|---|
| SPA and API boundary | C-01, C-11, A-22, A-23 | 25.3, 25.4 | ADR-01 review; Playwright login on the production-like domain |
| Laravel authorization | FR-ADM-002, RBAC-AC-01 to RBAC-AC-08, C-05 | 25.1, 25.6, 25.7 | Pest policy tests; negative tests for every object-level endpoint |
| Authentication and step-up | FR-IAM-004, FR-IAM-010, NFR-SEC-016 | 25.1, 25.8, 25.9 | Pest feature tests; M-21 E2E; 10-minute window test |
| Neon PostgreSQL | NFR-AVAIL-006, NFR-BACKUP-001, NFR-DB-001 to NFR-DB-006 | 26 | Migration, index, restore, and branch-isolation drills |
| Performance budgets | NFR-PERF-009, NFR-PERF-012, NFR-OPT-001 to NFR-OPT-012 | 27 | Lighthouse CI, bundle report, query-count assertions |
| Motion and accessibility | NFR-ACC-009, NFR-MOT-001 to NFR-MOT-008 | 28 | Reduced-motion Playwright test; 60 fps trace on a mid-range phone |

### 24.5 Requirements Priority Summary

| Module | Must | Should | Could | Total |
|---|---|---|---|---|
| Identity and access | 9 | 1 | 0 | 10 |
| Public content | 4 | 0 | 0 | 4 |
| Application management | 17 | 3 | 0 | 20 |
| Learner profile | 9 | 1 | 0 | 10 |
| DMS | 7 | 1 | 0 | 8 |
| Enrollment and batch | 11 | 1 | 0 | 12 |
| Program management | 5 | 1 | 0 | 6 |
| Training and attendance | 9 | 3 | 0 | 12 |
| Competency | 4 | 2 | 0 | 6 |
| Documents | 9 | 1 | 0 | 10 |
| Tickets | 8 | 0 | 0 | 8 |
| Jobs | 7 | 0 | 0 | 7 |
| Certificates | 4 | 0 | 0 | 4 |
| Administration | 8 | 0 | 0 | 8 |
| Reports | 3 | 1 | 0 | 4 |
| Notifications | 5 | 0 | 0 | 5 |
| **Total** | **119** | **15** | **0** | **134** |

### 24.6 Page, Modal, and Notification Index

| Range | Purpose | Notes |
|---|---|---|
| P-01 to P-05 | Public pages | Home, About, Programs, Program Information, Contact |
| P-06 to P-12 | Authentication | Selector, three portals, registration, forgot and reset |
| P-13 to P-18 | Applicant and learner | Home, dashboard, profile, voter ID, program information, certification |
| P-19 to P-26 | Trainer | Overview, masterlist, reports, schedule, competencies, batch and semester, documents, tickets |
| P-27 to P-39 | Admin | Dashboard, applicants, approved, DMS, programs, jobs, documents, reports, tickets, trainers, enrollment, admin accounts, audit |
| M-01 to M-21 | Modals | Application, profile, approval, decline, documents, tickets, training, completion, walk-in, admin removal, password confirmation |
| N-01 to N-42 | Notifications and inline messages | Includes enrollment-closed N-41 and new-application N-42 |
| API-001 to API-059 | API endpoints | Includes API-058 password confirmation and API-059 bootstrap |
| Sections 25 to 28 | Architecture, Neon, performance, and motion | Delivery stack, database, optimization budgets, and interaction timing |

---

### 24.7 Copy Deck

#### 24.7.1 Global Navigation and Actions

| Surface | Exact copy | Notes |
|---|---|---|
| Header | `Home` | Public and authenticated |
| Header | `About` | Public |
| Header | `Programs` | Public |
| Header | `Contact` | Public |
| Header | `Login` | Opens P-06 |
| Header | `Register` | Opens P-08 |
| Authenticated header | `Dashboard` | Role-specific dashboard |
| Authenticated header | `Sign Out` | Ends session |
| Notification bell | `Notifications` | Accessible label |
| Notification empty state | `You have no notifications yet.` | Empty state |
| Notification action | `Mark all as read` | Bulk read |
| Pagination | `Previous` / `Next` | List navigation |
| Table empty state | `No records found.` | Generic list |
| Loading | `Loading…` | Busy state |
| Retry | `Try again` | Transient error |

#### 24.7.2 Authentication and Account

| Surface | Exact copy | Notes |
|---|---|---|
| Registration success | `Account created successfully! You can now log in.` | N-04 |
| Password mismatch | `Passwords do not match.` | N-01 |
| Duplicate username | `Username already exists. Please choose a different username.` | N-02 |
| Duplicate email | `Email already exists. Please use a different email.` | N-03 |
| Invalid login | `Invalid username or password.` | N-05; generic to avoid enumeration |
| Login success | `Welcome to Online DLL LMSTC` / `Welcome to the coordinator portal` / `Welcome to the trainor portal` | P-07 / P-09 / P-10 |
| Invalid coordinator credentials | `Invalid coordinator credentials.` | P-09 |
| Invalid trainer credentials | `Invalid trainor credentials.` | P-10; spelling matches current copy |
| Applicant portal with admin account | `Admin accounts must use the Coordinator Login page. Please use the Coordinator Login to access your dashboard.` | P-07 |
| Coordinator portal with non-superuser | `Only coordinators and admin staff can access this portal. Please use the appropriate login page.` | P-09 |
| Trainer portal with superuser | `Admin accounts must use the Coordinator Login page.` | P-10 |
| Trainer portal with applicant | `Only trainors can access this portal. Please use the appropriate login page.` | P-10; spelling matches current copy |
| Non-Gmail reset | `Password reset is available only for registered Gmail addresses. Please contact the center for assistance.` | N-07 |
| Invalid OTP | `Invalid or expired OTP. Please request a new code.` | N-08 |
| OTP resent | `A new verification code has been sent to your Gmail address.` | Inline |
| Reset success | `Password reset successful. You can now log in.` | N-09 |
| Session expired | `Your session has expired for your security. Please log in again.` | N-36 |
| Rate limited | `Too many attempts. Please try again later.` | 429 |
| Inactive account | `Your account is inactive. Please contact the center for assistance.` | 403 |
| Password confirmation required | `For your security, confirm your password to continue. This confirmation is valid for 10 minutes.` | M-21; `REAUTH_REQUIRED` |
| Password confirmation invalid | `That password is incorrect. Please try again.` | `REAUTH_INVALID` |
| Password confirmed | `Password confirmed. You can continue for the next 10 minutes.` | M-21 success |
| Confirmation window expired | `Your 10-minute confirmation window has expired. Confirm your password again.` | `REAUTH_REQUIRED`; original action preserved |
| Password confirmation throttled | `Too many password attempts. Please try again in 10 minutes.` | 429; `AUTH_RATE_LIMITED` |

#### 24.7.3 Applicant, Application, and Profile

| Surface | Exact copy | Notes |
|---|---|---|
| Apply modal title | `Confirm Program Enrollment` | M-01 |
| Apply modal body | `You are about to enroll in the program: {program_name}. Would you like to proceed?` | M-01 |
| Apply modal buttons | `Cancel` / `Yes, Proceed` | M-01 |
| Queue modal body | `You are about to join the queue for {program_name} for Batch {batch}. We will review your application when enrollment opens. Would you like to proceed?` | M-01 variant |
| Limit modal title | `Maximum Program Limit Reached` | M-02 |
| Limit modal body | `You have reached the maximum limit of 2 program applications. You currently have {total_programs} program(s) in your account.` | M-02 |
| Limit modal button | `Okay!` | M-02 |
| Cancel modal title | `Cancel Application` | M-04 |
| Cancel modal body | `Are you sure you want to cancel your application? This will remove your application from the system and you will need to apply again.` | M-04 |
| Cancel modal buttons | `Keep Application` / `Yes, Cancel Application` | M-04 |
| Underage modal title | `Age Requirement` | M-05 |
| Underage modal body | `Applicants must be at least 18 years old to proceed. Based on the birthdate you entered, your application will be cancelled.` | M-05 |
| Underage modal button | `Okay, Cancel Application` | M-05 |
| Application cancelled | `Your application for {program_name} has been cancelled.` | N-12 |
| Duplicate application | `You already applied for {program_name}.` | N-11 |
| Applications blocked | `Applications are currently blocked. The enrollment cycle has completed all batches (1, 2, and 3). Please wait for the administration to open enrollment for the next cycle (Batch 1).` | N-10 |
| Applications closed | `Applications are not open at this time. Please check the event calendar for the next enrollment schedule.` | N-41 |
| Queued confirmation | `Your application is queued for Batch {batch}. We will review it when enrollment opens.` | Inline |
| Voter ID missing | `Please upload your Voter's ID to continue.` | N-13 |
| Profile success | `Profile submitted successfully.` | N-14 |
| Approval notice | `Congratulations! Your application for {program_name} has been approved. You are enrolled in Batch {batch}, Year {year}.` | N-15 |
| Decline notice | `Thank you for your interest in {program_name}. Unfortunately, your application was not approved at this time. Reason: {reason}.` | N-16 |
| Correction notice | `Your application for {program_name} requires corrections. Please review and update the following fields: {fields}. Admin notes: {notes}.` | N-23 |
| Resubmitted | `Your application was resubmitted. The reviewer will check the updated details.` | Inline |
| Profile locked | `Your profile is locked while an approval is in progress. Contact the center for assistance.` | Error |
| Required field | `This field is required.` | Field error |
| Invalid email | `Enter a valid email address.` | Field error |
| Invalid phone | `Enter a valid Philippine contact number.` | Field error |
| Invalid birthdate | `Enter a valid birthdate. The date cannot be in the future.` | Field error |
| Underage field | `Applicants must be at least 18 years old to proceed.` | Field error |
| Invalid address | `Please select a valid {field}.` | Field error |
| Invalid income | `Enter a valid monthly income.` | Field error |
| Future hire date | `Date hired cannot be in the future.` | Field error |
| Education required | `Please select your educational attainment.` | Field error |
| Privacy consent | `You must agree to the privacy notice to continue.` | Field error |
| ID picture error | `Upload a JPG or PNG ID picture no larger than 5 MB.` | Field error |
| Signature error | `Upload a JPG or PNG signature no larger than 2 MB.` | Field error |
| Others classification | `Please specify your classification.` | Field error |

#### 24.7.4 DMS and Enrollment

| Surface | Exact copy | Notes |
|---|---|---|
| DMS incomplete save | `Select at least one field or document that needs correction.` | Validation |
| DMS override | `Complete all checklist items or provide an override reason of at least 20 characters.` | Validation |
| Self-approval | `You cannot approve your own application.` | Validation |
| Already processed | `This application has already been processed. Refresh the queue to see the current status.` | 409 |
| End semester unavailable | `Can only end semester when on 3rd semester.` | N-17 |
| Batch cannot end | `Cannot end batch. The following programs have not completed their semester: {list}.` | N-18 |
| Batch ended | `Batch ended successfully. Progressed to Batch {n}. All programs reset to 1st semester.` | N-19 |
| Batch blocked | `Enrollment is blocked until Batch 1 is reopened by the Coordinator.` | Cycle banner |
| Event overlap | `An active enrollment event already exists for this batch.` | Validation |
| Event dates | `End date cannot be before the start date.` | Validation |
| Event times | `End time must be after the start time.` | Validation |
| Event saved | `Event saved successfully.` | Toast |
| Queue empty | `No applications are queued for this event.` | Empty state |

#### 24.7.5 Training and Completion

| Surface | Exact copy | Notes |
|---|---|---|
| Attendance saved | `Attendance saved successfully for {date}.` | N-20 |
| Attendance updated | `Attendance updated successfully for {date}.` | Idempotent update |
| Attendance late | `Attendance saved. This submission was recorded after the scheduled end time.` | Late flag |
| Attendance archived | `This session is archived and cannot receive new attendance.` | Error |
| Incomplete competencies | `This learner still has incomplete competencies. Complete all competencies before marking as finished.` | N-21 |
| Semester incomplete | `Complete the 3rd semester for this program before marking learners as finished.` | Error |
| Completion notice | `Congratulations! You have successfully completed the {program_name} program.` | N-22 |
| Completion modal | `Are you sure {trainee_name} has completed all competencies?` | M-15 |
| Drop reason | `Provide a reason for dropping this learner.` | Validation |
| No assigned program | `You have no assigned programs yet. Contact the Coordinator.` | Empty state |
| No competency items | `No items configured for this competency type.` | Empty state |

#### 24.7.6 Documents, Tickets, and Jobs

| Surface | Exact copy | Notes |
|---|---|---|
| File too large | `File size must be less than 10MB` | N-27; no space before MB |
| Invalid file type | `Invalid file type. Only PDF, DOC, DOCX, JPG, PNG files are allowed` | N-28 |
| Empty file | `The selected file is empty. Please choose another file.` | Validation |
| Upload success | `Manual document ‘{title}’ uploaded successfully.` / `Policy document ‘{title}’ uploaded successfully.` | N-26 |
| Version format | `Version must use the format 1.0.` | Validation |
| Policy dates | `Expiry date cannot be before the effective date.` | Validation |
| Document unavailable | `This document is not available.` | 404 |
| Document archived | `This document has been archived. It is available for reference only.` | Banner |
| Ticket created | `Support ticket created successfully. Your ticket number is {ticket_id}.` | N-29 |
| Ticket response | `Your ticket {ticket_id} has a new response from {responder}.` | N-30 |
| Ticket forwarded | `{trainer_name} forwarded ticket {ticket_id} to admin for review.` | N-31 |
| Ticket closed | `This ticket is closed. Create a new ticket if you need further help.` | Error |
| Ticket resolved | `This ticket is resolved. Reopen it before forwarding.` | Error |
| Ticket review | `Please review the details below before sending to your trainer.` | M-11 |
| Ticket buttons | `No, edit` / `Yes, send` | M-11 |
| External jobs unavailable | `External job listings are temporarily unavailable. Showing jobs posted by DLL LMSTC.` | Fallback |
| Job unavailable | `This job posting is no longer available.` | Saved job |
| High match | `High Match` | Badge |
| Low match | `Low Match` | Badge |
| Certificate unavailable | `We could not generate the certificate. Please try again.` | Error |
| Certificate unauthorized | `You do not have permission to view this certificate.` | 403 |

#### 24.7.7 System and Error Copy

| Surface | Exact copy | Notes |
|---|---|---|
| Generic server error | `Something went wrong. Please try again. If the problem continues, contact support.` | N-37 |
| Permission denied | `You do not have permission to access this page.` | 403 |
| Permission module | `You do not have permission to manage this module.` | N-35 |
| Not found | `We could not find that page or record.` | 404 |
| Method not allowed | `That action is not supported on this page.` | 405 |
| Conflict | `This record changed while you were working. Refresh and review the latest version.` | 409 |
| Maintenance | `DLL LMSTC is temporarily unavailable for maintenance. Please try again shortly.` | 503 |
| Service waking | `The service is waking up. This can take up to 10 seconds.` | First request after Neon scale-to-zero |
| Session limit reached | `You have reached the maximum number of active sessions. The oldest session has been signed out.` | 25.8 concurrent-session rule |
| Upstream timeout | `The request took too long. Please try again.` | 504 |
| Email failure | `We could not send the email right now. Please try again in a few minutes.` | 502 |
| Export queued | `Your export is being prepared. We will notify you when it is ready.` | 202 |
| Record unavailable | `This record is no longer available.` | Deleted deep link |
| Delete confirmation | `This action cannot be undone.` | Used with destructive modals |
| Save success | `Changes saved successfully.` | Generic toast |
| Copy success | `Copied to clipboard.` | Utility |

#### 24.7.8 Modal Copy

| Modal | Title | Body | Buttons |
|---|---|---|---|
| M-01 | `Confirm Program Enrollment` | `You are about to enroll in the program: {program_name}. Would you like to proceed?` | `Cancel` / `Yes, Proceed` |
| M-02 | `Maximum Program Limit Reached` | `You have reached the maximum limit of 2 program applications. You currently have {total_programs} program(s) in your account.` | `Okay!` |
| M-03 | `Confirm Submission` | Review summary of personal, address, classification, and consent data | `No` / `Yes` |
| M-04 | `Cancel Application` | `Are you sure you want to cancel your application? This will remove your application from the system and you will need to apply again.` | `Keep Application` / `Yes, Cancel Application` |
| M-05 | `Age Requirement` | `Applicants must be at least 18 years old to proceed. Based on the birthdate you entered, your application will be cancelled.` | `Okay, Cancel Application` |
| M-06 | `Decline Application` | `Are you sure you want to decline {applicant_name}'s application?` plus reason | `Cancel` / `Confirm Decline` |
| M-07 | `Mark Incomplete Fields` | Checklist of applicant fields, review notes, and guidance | `Cancel` / `Save Review` |
| M-08 | `Correct Marked Fields` | Editable fields flagged by the reviewer, with notes | `Cancel` / `Resubmit for Review` |
| M-09 | `Delete Program` | `Are you sure you want to delete this program?` `This action cannot be undone.` | `Cancel` / `Delete Program` |
| M-10 | `Archive Document` / `Delete Document` | `Are you sure you want to archive this document? It can be restored later.` / `Are you sure you want to delete this document? This action cannot be undone.` | `Cancel` / `Archive` / `Delete` |
| M-11 | `Confirm Ticket Submission` | `Please review the details below before sending to your trainer.` | `No, edit` / `Yes, send` |
| M-12 | `Update Ticket Status` | `Are you sure you want to update this ticket status to: {status}?` | `Cancel` / `Update Status` |
| M-13 | `End Semester` | `Are you sure you want to end the 3rd semester? This will mark your program's semester as complete. The admin will then be able to end the batch when all programs are complete.` | `Cancel` / `End Semester` |
| M-14 | `End Batch` | `Are you sure you want to end the current batch? This will progress to the next batch and reset all programs to 1st semester.` | `Cancel` / `End Batch` |
| M-15 | `Confirm Completion` | `Are you sure {trainee_name} has completed all competencies?` | `Cancel` / `Confirm Completion` |
| M-16 | `Submit Attendance` | `Are you sure you want to submit this attendance? This action cannot be undone.` For multi-day: `This attendance is for Day {n} of {total} ({date}). You can take attendance for other days separately.` | `Cancel` / `Submit Attendance` |
| M-17 | `Archive Training Session` | `Are you sure you want to archive this training session?` | `Cancel` / `Archive Session` |
| M-18 | `Remove Trainer` | `Are you sure?` `This action cannot be undone.` `You are about to remove trainer: {name}.` `This will permanently delete the trainer account and all associated data.` | `No, Cancel` / `Yes, Remove Trainer` |
| M-19 | `Walk-in Registration` | Two-step: enter full name; select program; show generated credentials and queue number | `Cancel` / `Create Account` / `Continue` / `Finish` |
| M-20 | `Remove Admin Account` | `Are you sure you want to delete this admin account?` | `Cancel` / `Delete Account` |
| M-21 | `Confirm Your Password` | `For your security, confirm your password to continue. This confirmation is valid for 10 minutes.` | `Cancel` / `Confirm Password` |

### 24.8 Status Tokens and Badges

| Status group | Value | Label | Background | Text | Icon or pattern |
|---|---|---|---|---|---|
| Application | `Pending` | Pending | `#FEF3C7` | `#92400E` | Clock |
| Application | `Queued` | Queued for Batch {n} | `#EDE9FE` | `#5B21B6` | Queue |
| Application | `UnderReview` | Needs Correction | `#DBEAFE` | `#1E40AF` | Pencil |
| Application | `Approved` | Approved | `#D1FAE5` | `#065F46` | Check |
| Application | `Declined` | Declined | `#FEE2E2` | `#991B1B` | X |
| Application | `Rejected` | Rejected | `#FEE2E2` | `#7F1D1D` | Ban |
| Application | `Cancelled` | Cancelled | `#E5E7EB` | `#374151` | Slash |
| Learner | `active` | Active | `#D1FAE5` | `#065F46` | Check |
| Learner | `finished` | Completed | `#CCFBF1` | `#115E59` | Ribbon |
| Learner | `dropped` | Dropped | `#FEE2E2` | `#7F1D1D` | Arrow down |
| DMS | `pending` | Pending Review | `#E5E7EB` | `#374151` | Clock |
| DMS | `incomplete` | Incomplete | `#FEF3C7` | `#92400E` | Alert |
| DMS | `ready_for_approval` | Ready for Approval | `#DBEAFE` | `#1E40AF` | Check |
| DMS | `approved` | Approved | `#D1FAE5` | `#065F46` | Check |
| DMS | `declined` | Declined | `#FEE2E2` | `#991B1B` | X |
| Attendance | `present` | Present | `#D1FAE5` | `#065F46` | Check |
| Attendance | `missed` | Missed | `#FEE2E2` | `#991B1B` | X |
| Batch cycle | `waiting` | Waiting for Enrollment | `#E5E7EB` | `#374151` | Hourglass |
| Batch cycle | `active` | Enrollment Open | `#D1FAE5` | `#065F46` | Open door |
| Batch cycle | `blocked` | Enrollment Blocked | `#FEE2E2` | `#991B1B` | Lock |
| Ticket | `open` | Open | `#DBEAFE` | `#1E40AF` | Inbox |
| Ticket | `in_progress` | In Progress | `#FEF3C7` | `#92400E` | Spinner |
| Ticket | `resolved` | Resolved | `#D1FAE5` | `#065F46` | Check |
| Ticket | `closed` | Closed | `#E5E7EB` | `#374151` | Lock |
| Priority | `low` | Low | `#E5E7EB` | `#374151` | Down arrow |
| Priority | `medium` | Medium | `#FEF3C7` | `#92400E` | Dash |
| Priority | `high` | High | `#FEE2E2` | `#991B1B` | Up arrow |
| Job | `high_match` | High Match | `#D1FAE5` | `#065F46` | Star |
| Job | `low_match` | Low Match | `#E5E7EB` | `#374151` | Dash |

**Token rules:** Do not rely on color alone; every badge includes a label and icon. Text and background pairs meet WCAG 2.1 AA contrast. Dark mode is not in scope for this release. Print styles render badges in grayscale with labels intact.

### 24.9 Test Scenarios

| ID | Scenario | Preconditions | Steps | Expected result | Trace |
|---|---|---|---|---|---|
| TS-01 | Applicant registration success | Unique username and email; valid password | Open P-08, fill form, submit, log in | Account created; N-04; routed to P-13 | FR-IAM-001, UF-01 |
| TS-02 | Duplicate username and email | Existing account | Register with the same username, then the same email | Specific duplicate messages; no account created | FR-IAM-002, N-02, N-03 |
| TS-03 | Portal separation | Applicant, trainer, and Coordinator accounts | Attempt each credential at each portal | Only the correct portal accepts; no session on mismatch | FR-IAM-004, FR-IAM-005 |
| TS-04 | OTP password reset | Registered Gmail account | Request OTP, receive code, set new password, log in | Reset succeeds; old password fails; N-09 | FR-IAM-008, UF-02 |
| TS-05 | First application onboarding | Applicant without profile | Apply to a program, upload voter ID, complete profile | Application pending; profile saved; P-14 opens | FR-APP-002, FR-APP-010, UF-04 |
| TS-06 | Underage application | Birthdate under 18 | Submit profile | M-05 shown; application cancelled; no profile saved | FR-LPF-003, M-05 |
| TS-07 | Two-slot limit | Two active applications | Apply to a third program | M-02; no record created | FR-APP-003, M-02 |
| TS-08 | Duplicate application | Existing application for the program | Apply again | N-11; no duplicate record | FR-APP-004, N-11 |
| TS-09 | Blocked after Batch 3 | `cycle_state=application_blocked` | Attempt to apply | Apply disabled; direct API rejected; N-10 | FR-APP-005, N-10 |
| TS-10 | Future event queue | No open event; future active event exists | Apply and confirm | Application queued for target batch; N-42 to admins | BR-APP-007, N-42 |
| TS-11 | No event closed | No open or future event | Open program page | Apply disabled; N-41 on direct attempt | FR-APP-006, N-41 |
| TS-12 | DMS correction loop | Pending application | Mark fields incomplete, applicant corrects, resubmit | Status under review; N-23; resubmission notifies admin | FR-APP-013, FR-APP-014, M-07, M-08 |
| TS-13 | Approval | Complete DMS checklist | Approve application | `ApprovedApplicant` created with batch, year, semester; N-15 | FR-APP-015, UF-06 |
| TS-14 | Concurrent approval | Two reviewers on the same application | Approve simultaneously | One approved record; second gets 409 | BR-APP-012, EC-008 |
| TS-15 | Decline with reason | Pending application | Decline with reason | Status Declined; reason stored; N-16 | FR-APP-016, M-06 |
| TS-16 | Walk-in registration | Staff with `approve_applicants` | Create walk-in account and queue number | Account, application, queue number; credentials shown once | FR-APP-018, M-19 |
| TS-17 | Batch end gate | One program semester incomplete | Attempt End Batch | Blocked; N-18 lists the program | FR-ENR-010, N-18 |
| TS-18 | Semester end and reset | Active semester 3 | End semester; complete all; end batch | Semester completed; batch progresses; all reset to semester 1 | FR-ENR-009, FR-ENR-011, M-13, M-14 |
| TS-19 | Multi-day attendance | Session spans three days | Record attendance per day | One record per learner per date; totals correct | FR-TRN-005, M-16 |
| TS-20 | Attendance idempotency | Existing attendance | Submit the same date again | Update, not duplicate | FR-TRN-006, EC-051 |
| TS-21 | Competency percentage | Program with 10 Basic items | Check 2 items | Basic 20.00%; overall recalculated | FR-CMP-003, BR-CMP-003 |
| TS-22 | Finish learner and certificate | Complete competencies and semester | Mark finished; open certificate | Passer created; certificate downloads | FR-CERT-001, FR-CERT-003, M-15 |
| TS-23 | File validation | Upload controls | Upload 11 MB file, then EXE, then valid PDF | Specific errors for each; valid file saves | FR-DOC-002, FR-DOC-003 |
| TS-24 | Document scope and audit | Program A learner, Program B document | Request Program B document | Not listed; direct request 404; audit entry | FR-DOC-005, FR-DOC-009 |
| TS-25 | Ticket lifecycle | Learner and trainer | Create, respond, forward, resolve, close | Status transitions allowed; notifications sent | FR-TKT-001 to FR-TKT-007 |
| TS-26 | Job match and save | Passer with program keywords | Open recommendations, save a high match | Score shown; badge at ≥50%; saved once | FR-JOB-004 to FR-JOB-006 |
| TS-27 | PhilJobNet fallback | External service stub fails | Open recommendations | Internal jobs shown; fallback notice | FR-JOB-007, EC-085 |
| TS-28 | Report scope and export | Trainer assigned to Program A | Export class report | Only Program A learners; file headers and totals correct | FR-TRN-012, FR-REP-001 |
| TS-29 | Admin permission enforcement | Admin Staff without `manage_documents` | Open Documents and call API | Module hidden; API 403 | FR-ADM-002, RBAC-AC-01 |
| TS-30 | Session expiry | Idle beyond timeout | Request a protected page | N-36; redirect to correct login; `next` preserved | FR-IAM-010, N-36 |
| TS-31 | Keyboard and modal accessibility | Keyboard-only user | Navigate to Apply, open modal, confirm, close | Focus trapped and restored; all actions keyboard operable | NFR-ACC-002, NFR-ACC-003 |
| TS-32 | Data subject access | Verified applicant | Request profile and application export | Machine-readable export; request logged | NFR-PRIV-004, 15.9 |

---

### 24.10 Seed Data and Test Accounts

| Record | Value | Purpose |
|---|---|---|
| Program | `COOK-101` — Cookery NC II | Primary pilot program with Basic, Common, Core competencies |
| Program | `BPP-101` — Bread and Pastry Production NC II | Secondary program for slot-limit and catalog tests |
| Program | `FBS-101` — Food and Beverage Services NC II | Report and job-match variety |
| Program | `HK-101` — Housekeeping NC II | Batch-completion and trainer-load tests |
| Batch cycle | Batch 1, semester 2, cycle state `active` | Default scenario for most tests |
| Enrollment event | “Batch 1 Enrollment — AY 2026–2027”, open today through +14 days | Open-window tests |
| Future event | “Batch 2 Enrollment — AY 2026–2027”, starts +30 days | Queue tests |
| Departmental event | “Orientation and Career Talk”, +7 days | Departmental event tests |
| Coordinator account | `coordinator.test` | Full access; staging only |
| Admin Staff — admissions | `admin.approve` with `approve_applicants=true` | DMS and approval tests |
| Admin Staff — documents | `admin.docs` with `manage_documents=true` | Document scope tests |
| Admin Staff — programs | `admin.programs` with `manage_programs=true` | Program and job tests |
| Admin Staff — trainers | `admin.trainers` with `manage_trainors=true` | Trainer management tests |
| Admin Staff — enrollment | `admin.enrollment` with `manage_enrollments=true` | Event and batch tests |
| Trainer | `trainer.cookery` assigned to `COOK-101` | Attendance and competency tests |
| Applicant — pending | `applicant.pending` with complete profile and one pending application | DMS tests |
| Applicant — queued | `applicant.queue` with a queued application for Batch 2 | Queue tests |
| Learner — active | `learner.active` approved in Batch 1, semester 2 | Attendance and document tests |
| Passer | `passer.demo` finished with certificate | Certificate and job tests |
| Walk-in | `walkin.demo` created by staff | Walk-in and approval tests |
| Test password | `TestOnly!2026` | Staging only; never use in production |
| Documents | One manual, one policy, one learner record, one archived record | Document and audit tests |
| Tickets | One open, one in progress, one resolved | Ticket lifecycle tests |
| Jobs | One active internal job, one inactive internal job, one external stub | Job matching tests |

**Seed rules:** Use clearly fictitious names, birthdates, addresses, emails, and ID images. Do not copy production data into staging. Reset the seed between test cycles and record the seed version in the test report.

### 24.11 Browser and Device Support Matrix

| Platform | Browser | Minimum version | Support level | Notes |
|---|---|---|---|---|
| Windows | Chrome | Current and previous major | Full | Primary desktop browser |
| Windows | Edge | Current and previous major | Full | Primary enterprise browser |
| Windows | Firefox | Current and previous major | Full | Test date and file inputs |
| macOS | Safari | Current and previous major | Full | Test modal focus and PDF |
| macOS | Chrome | Current and previous major | Full | — |
| Android | Chrome | Current | Full | 360 px and 412 px widths |
| Android | Samsung Internet | Current | Full | File picker differences |
| iOS | Safari | Current and previous major | Full | Test camera upload and PDF |
| iOS | Chrome | Current | Partial | Uses iOS WebKit; verify upload |
| Tablet | Safari or Chrome | Current | Full | 768 px layout |
| Desktop | 1366 × 768 | — | Full | Common center workstation |
| Desktop | 1920 × 1080 | — | Full | — |
| Mobile | 360 × 640 | — | Full | Minimum supported viewport |
| Print | A4 | — | Full | Certificates and reports |

**Unsupported:** Internet Explorer, browsers without TLS 1.2, and viewports below 320 px. Users on unsupported browsers see a plain compatibility notice with a supported-browser recommendation.

### 24.12 Implementation Discrepancy Register

| ID | Discrepancy | Evidence | Severity | Target fix | Owner | Phase | Risk |
|---|---|---|---|---|---|---|---|
| DEF-01 | Walk-in approval creates `ApprovedWalkIn` with `walkin_application=` while the model field is `original_application` | `approve_application` view and `ApprovedWalkIn` model | Critical | Change the keyword and add a transaction test | Technical owner | Phase 1 | RK-02 |
| DEF-02 | Applicant dashboard redirects to a nonexistent `learner_profile` URL instead of `learner_form` | `Dashboard` view and URL configuration | High | Use the named `learner_form` route and add a redirect test | Technical owner | Phase 1 | FR-LPF-001 |
| DEF-03 | Notification types are emitted that are not declared in `NOTIFICATION_TYPES` | Notification creation sites and model registry | High | Normalize types, validate on save, and replay failed notices | Technical owner | Phase 1 | RK-04 |
| DEF-04 | Registration uses `make_password` without Django password validators | Registration view | High | Call `validate_password` and show validator messages | Technical owner | Phase 1 | RK-06 |
| DEF-05 | Employer dashboard references `Dashboard_employer.html` while the file is `Dashboard_Employer.html`; the employer workflow is incomplete | Employer view and template directory | Medium | Hide the route for MVP; fix the template name when Phase 2 starts | Product owner | Phase 2 | RK-07 |
| DEF-06 | Coordinator Login accepts staff non-superusers and redirects them to the trainer dashboard | Coordinator login view | High | Require `is_superuser=True`; add negative tests | Technical owner | Phase 1 | RK-03 |
| DEF-07 | Dashboard route and section deep links are missing, so notifications cannot always open the target section | Dashboard view and notification deep links | Medium | Add named routes and section query parameters; test every N-ID link | Technical owner | Phase 2 | 11.6 |
| DEF-08 | Application queue accepts applications outside an open or future event, contrary to BR-APP-007 | `apply_program` view | High | Implement state checks behind a feature flag; add cycle tests | Technical owner | Phase 2 | RK-01 |
| DEF-09 | The `/api/v1` contract in Section 18 is a target-state interface; the current app is primarily server-rendered template views | URL configuration and views | Medium | Implement the API incrementally for AJAX and integrations, or document internal-only endpoints | Technical owner | Phase 3 | 18.4 |
| DEF-10 | Automated negative tests for portal separation, notification registry, and object-level authorization are incomplete | Test suite | Medium | Add tests to the CI gate before Phase 1 exit | QA lead | Phase 1 | RK-03, RK-04 |

**Discrepancy rules:** A DEF item is closed only when the fix is merged, a regression test exists, and the related requirement passes in staging. Critical and High defects block the release gate. The register is reviewed at every weekly risk review.

**v1.1 legacy note.** DEF-01 to DEF-10 describe the Django baseline and the v1.5.4 codebase. They remain as migration evidence. DEF-04 and DEF-06 are superseded by the Laravel password policy and spatie role model; close them only after the corresponding Laravel tests pass (Section 25.1, CF-06).

### 24.13 Requirements Coverage Checklist

| Area | Evidence | Status |
|---|---|---|
| Document control and approvals | Section 1 | Drafted; signatures pending |
| Product overview and positioning | Section 2 | Drafted |
| Goals, metrics, and OKRs | Section 3 | Drafted |
| Scope, assumptions, dependencies, constraints | Sections 4 and 24 | Drafted |
| Roles, personas, and RBAC | Sections 5 and 6 | Drafted |
| Information architecture and navigation | Section 7 | Drafted |
| User flows | Section 8, UF-01 to UF-20 | Drafted |
| Page and screen specifications | Section 9, P-01 to P-39 | Drafted |
| Verification and confirmation modals | Section 10, M-01 to M-21 | Drafted |
| Notices and notifications | Section 11, N-01 to N-42 | Drafted |
| Functional requirements | Section 12, 134 requirements | Drafted |
| Business and validation rules | Section 13 | Drafted |
| Authentication and session management | Section 14 | Drafted |
| Data requirements and ER diagrams | Section 15 | Drafted |
| Edge cases and error handling | Section 16, EC-001 to EC-125 | Drafted |
| Non-functional requirements | Section 17 | Drafted |
| Integrations and APIs | Section 18, API-001 to API-059 | Drafted |
| Analytics and reporting | Section 19, MET, EVT, DB, REP | Drafted |
| Release plan | Section 20 | Drafted; dates require re-baseline under OQ-24 |
| Risks and mitigations | Section 21, RK-01 to RK-26 | Drafted |
| Open questions | Section 22, OQ-01 to OQ-27 | Drafted |
| Glossary | Section 23 | Drafted |
| Appendix, traceability, copy, tests | Section 24 | Drafted |
| Technical architecture and delivery stack | Section 25 | Drafted |
| Neon PostgreSQL database design | Section 26 | Drafted |
| Performance and optimization requirements | Section 27 | Drafted |
| Motion and interaction design | Section 28 | Drafted |

### 24.14 Change Log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | 2026-11-24 | Product owner | Initial PRD structure and codebase analysis |
| 0.5 | 2026-11-24 | Product owner | Added roles, flows, pages, modals, notifications, and functional requirements |
| 0.8 | 2026-11-24 | Product owner | Added data model, edge cases, NFRs, APIs, analytics, release plan, and risks |
| 0.9 | 2026-11-24 | Product owner | Added open questions, glossary, appendix, copy deck, and test scenarios |
| 1.0 | 2026-11-24 | Product owner | Draft complete for review; approvals pending |
| 1.1 | 2026-11-25 | Product owner | Stack replaced with Vue + Laravel + Neon + Redis + S3; Sections 25–28 added; v1.1 IDs, modal M-21, reauthentication codes, and conflict flags added |

### 24.15 References

| Reference | Use |
|---|---|
| `README.md` | Project setup, stack, and environment |
| `PROJECT_FLOW.txt` | End-to-end role and process flows |
| `ERD_TEXT_GUIDE.txt` | Entity relationships and field intent |
| `Video_Tutorial_Script.txt` | User-facing terminology and walkthrough context |
| `apps/api/config/` | Authentication, session, database, Redis, mail, OAuth, and security configuration |
| `apps/api/app/Models/` and `apps/api/database/migrations/` | Authoritative entities, fields, statuses, and constraints |
| `apps/api/routes/api.php` and `apps/web/src/routes.ts` | API and page route inventory |
| `apps/api/app/Policies/` | Object-level authorization rules |
| `apps/api/app/Services/Enrollment/` | Enrollment active and blocked rules |
| `apps/api/app/Services/Documents/` | Upload validation and document audit |
| `apps/api/app/Services/Jobs/` | Match scoring and saved jobs |
| `docs/adr/ADR-01-spa-sanctum.md` | SPA, Sanctum, and deployment-boundary decision |
| Data Privacy Act of 2012 (RA 10173) and NPC issuances | Privacy, consent, breach, and data subject rights |
| WCAG 2.1 | Accessibility conformance |
| OWASP ASVS and Top 10 | Security verification |
| TESDA TVET regulations and TWSP guidance | Training, assessment, and reporting context |
| Laravel 13 documentation | Framework, Eloquent, queue, scheduler, and security behavior |
| Laravel Sanctum documentation | SPA cookie authentication and CSRF behavior |
| spatie/laravel-permission documentation | Roles, permissions, and permission-cache behavior |
| Vue 3.5, Vite, TypeScript, Vue Router, TanStack Query (Vue Query), and Zod documentation | SPA routing, data fetching, and validation behavior |
| Neon documentation (checked 25 November 2026) | PostgreSQL branching, scale-to-zero, pooling, and restore behavior |
| Redis 7.4 documentation | Session, cache, and queue configuration |
| Pest, Vitest, and Playwright documentation | Unit, component, and end-to-end testing |
| pnpm and Corepack documentation | Workspace, lockfile, and toolchain pinning |
| Legacy Django reference set (`DLL_LMSTC/settings.py`, `Applicant/models.py`, `Applicant/urls.py`, `Applicant/views.py`) | Historical behavior and migration input only; not the target stack |

### 24.16 Approval and Sign-Off

| Role | Name | Responsibility | Signature | Date |
|---|---|---|---|---|
| Product owner |  | Scope, priorities, and release recommendation |  |  |
| Coordinator |  | Business rules, cycle policy, and operational readiness |  |  |
| Technical owner |  | Architecture, security, delivery, and rollback |  |  |
| DPO |  | Privacy, retention, DPIA, and breach readiness |  |  |
| QA lead |  | Test coverage, UAT, and release quality |  |  |
| Center leadership |  | Funding, policy, and go-live approval |  |  |

**Sign-off rule:** The document is approved when the product owner, Coordinator, technical owner, and DPO have signed. QA and center leadership sign at the release gate. Any open Blocking question in Section 22 must be decided or explicitly waived with an expiry date.

### 24.17 Final Validation Checklist

| Check | Criterion | Status |
|---|---|---|
| Section coverage | All 28 required sections appear in order | Complete |
| Table of contents | Every section link resolves to the correct heading | Complete |
| Heading hierarchy | One H1, H2 for sections, H3 for subsections | Complete |
| Unique IDs | IDs are unique within each register; Sections 24.1 to 24.3 restate existing definitions and add A-19 to A-23, D-11 to D-14, and C-11 to C-13 without renumbering | Complete |
| Cross-references | Referenced IDs exist and point to the intended item | Complete |
| Mermaid diagrams | Flowcharts, state diagram, ER diagrams, and Gantt parse without errors | Complete |
| Tables | Every table has a header row and consistent column counts | Complete |
| Exact copy | Messages and button labels match the copy deck and source behavior | Complete |
| Assumptions | Missing information is captured as an assumption, not a silent gap | Complete |
| Open questions | Unresolved decisions are in Section 22 with owner, due date, and default | Complete |
| No placeholders | No unresolved placeholder or template markers remain | Complete |
| Privacy | Sensitive data handling, retention, and rights are specified | Complete |
| Security | Authentication, authorization, session, and input controls are specified | Complete |
| Accessibility | WCAG 2.1 AA requirements and verification are specified | Complete |
| Architecture coverage | Sections 25.1 to 25.14 cover stack translation, repository, frontend, backend, RBAC, authentication, step-up, notifications, files, testing, CI/CD, and the SPA → API → Neon connection contract | Complete |
| Neon database coverage | Section 26 covers plans, pooled and direct connections, scale-to-zero, schema conventions, index plan, migration, branching, and backup | Complete |
| Performance coverage | Section 27 covers NFR-OPT, NFR-IMG, NFR-DB, NFR-API, NFR-INP, NFR-LAZY, NFR-LOAD, and NFR-BUILD | Complete |
| Motion coverage | Section 28 covers NFR-MOT timing, modal motion, reduced motion, and tooling | Complete |
| Release readiness | Gates, rollback, training, and hypercare are specified | Complete |
| Implementation gaps | Known code discrepancies are recorded with owner and phase | Complete |

---

## 25. Technical Architecture & Delivery Stack

### 25.1 Django to Laravel Translation Table

The following table preserves the approved behavior in Sections 6, 13, 14, 16, and 18 while translating each Django-specific mechanism to the fixed Laravel stack. The legacy wording remains in those sections by instruction; this table is the implementation authority for v1.1.

| Django mechanism | Where it appears | Laravel equivalent | Behavior that must not change | Verification |
|---|---|---|---|---|
| `is_superuser`, `is_staff`, `is_active` flags | 5.1, 6.1, 6.6, 14.2, 17.5 | spatie roles `coordinator`, `admin_staff`, `trainer`, `applicant`; `users.status` enum (`active`, `inactive`, `suspended`) | Coordinator-only routes remain Coordinator-only; trainer routes remain program-scoped; inactive accounts are denied | Pest role and portal tests; negative test per route |
| `AdminPermission` one-to-one record | 6.4, 8.19, 13.12 | Five spatie permissions with the same names: `approve_applicants`, `manage_programs`, `manage_documents`, `manage_trainors`, `manage_enrollments` | The five toggles and their explicit “does not grant” boundaries remain unchanged | Permission matrix test; `Permission::findByName()` assertions |
| `ModelBackend` username/password authentication | 14.1 | `Auth::attempt()` with the `eloquent` provider; `App\Models\User` implements `Authenticatable`; `Hash::check()` | Same credential rules, portal separation, and generic invalid-credential message | Login feature tests for all four portals |
| django-allauth Google provider | 8.2, 14.1, 14.7 | Laravel Socialite `Socialite::driver('google')` with `state`, PKCE, and verified-email check | Applicants only; staff roles are never auto-assigned; local duplicate email prompts linking | OAuth callback feature test with a fake provider |
| Django session middleware and session table | 14.6, 17.3 | Redis session driver (`SESSION_DRIVER=redis`); Sanctum stateful SPA cookie | Per-role idle and absolute timeouts, concurrent-session limits, fixation rotation, and logout flush remain identical | Session timeout tests with a frozen clock |
| CSRF middleware and `X-CSRFToken` | 10.3, 14.6, 14.10, 18.4 | `VerifyCsrfToken`, Sanctum `/sanctum/csrf-cookie`, `X-XSRF-TOKEN`; `X-CSRFToken` accepted during transition | Every state-changing browser request requires a valid token; stale token returns 419 and one refresh retry | Playwright login and write test; 419 retry test |
| `validate_password` and Django validators | 13.15, 14.4, 21.3 | Laravel `Password::min(8)->uncompromised()` plus custom `NotSimilarToIdentity`, `NotNumeric`, and `NotReused` rules | Minimum 8 characters; reject common, numeric-only, identity-similar, and last three reused passwords | Unit test per rule; registration and reset tests |
| `make_password` / PBKDF2 hashes | 14.4, 24.12 | `Hash::make()` with Argon2id; `LegacyDjangoHasher` verifies `pbkdf2_sha256$` and `argon2$` on first login, then rehashes | Existing users keep their passwords; no forced reset solely because of the migration | Migration test with fixture hashes; rehash assertion |
| `get_or_create` | 13.11, 16.11 | `firstOrCreate()` or `updateOrCreate()` inside a transaction, backed by a unique index | Passer, attendance, competency, and saved-job records remain unique per documented key | Concurrency test with two parallel requests |
| `transaction.atomic` | 8.6, 8.15, 16.11 | `DB::transaction()` with `lockForUpdate()` on the rows being decided | Approval, batch end, passer creation, and attendance upsert remain all-or-nothing | Failure-injection test; no orphan rows |
| `select_related` / `prefetch_related` | 17.2 | Eloquent `with()` eager loading; `Model::preventLazyLoading()` in non-production | No N+1 queries; list endpoints stay within the query budget | Query-count assertion; lazy-loading exception in tests |
| Django migrations | 17.11 | Laravel migrations with `up()` and `down()`; `php artisan migrate --force` on the direct Neon connection | Every schema change is reversible or has a documented forward fix | Migration test on a Neon branch |
| Django admin | 14.1 | No separate admin panel; Coordinator and Admin Staff operations use the SPA and Laravel policies; break-glass uses an Artisan command | No business operation depends on a framework admin surface | Route inventory; break-glass drill |
| `createsuperuser` / management commands | 6.9, 14.1 | `php artisan app:create-coordinator` and `php artisan app:verify-integrity` | Break-glass account creation is audited; last-Coordinator guard remains | Artisan command test; audit assertion |
| Django URLconf and template views | 7.4, 18.4 | `routes/api.php`, `routes/web.php` (health only), Vue Router route table | Page IDs, access rules, and deep links remain traceable to P-IDs | Route table review; Playwright route smoke test |
| Django forms and form errors | 9.1, 13.22 | Laravel Form Requests plus Zod schemas in the SPA | Inline errors, summary errors, and server revalidation remain mandatory | Contract test for each Form Request |
| Django signals | 11.2, 18.1 | Laravel events, listeners, and queued jobs | Notifications, audit, and cache invalidation remain decoupled from the request transaction | Event fake test; queue assertion |
| Django decorators and middleware | 6.5, 6.8 | `auth:sanctum`, `role:`, `permission:`, `verified.stepup` middleware plus Policies | Three-layer authority rule remains: route, action, record scope | Negative authorization test for every object route |
| `get_object_or_404` | 6.8 | Route model binding with a scoped query; return 404 when the record is outside scope | Cross-tenant and cross-owner requests return 404, not 403, where enumeration is a risk | Scope test per entity |
| `FileField` and storage backend | 15.3, 18.2 | `Storage::disk('s3')->putFileAs()` with private visibility and 5-minute presigned URLs | Files are private, validated, audited, and never served from the application disk | Upload, download, and expiry tests |
| Django settings and environment variables | 1.4, 17.5 | `config/` files plus `.env`; `APP_KEY`, `APP_ENV`, `APP_URL`; config cache in production | Secrets stay server-side; environment parity remains | `php artisan config:cache` test; secret scan |
| `SECRET_KEY`, `ALLOWED_HOSTS`, secure-cookie settings | 14.10 | `APP_KEY`, `TrustHosts`, `SESSION_SECURE_COOKIE`, `SESSION_SAME_SITE=lax`, `SANCTUM_STATEFUL_DOMAINS` | TLS, HSTS, secure HttpOnly cookies, and host allowlisting remain | Header scan; cookie inspection |
| Django cache framework | 17.3, 27.3 | Laravel cache with Redis (`CACHE_STORE=redis`); tagged cache for catalog and dashboard keys | Cache TTLs and invalidation rules in 27 are authoritative | Cache hit and invalidation tests |

### 25.2 Stack Decisions

| Layer | Decision | Version and pin | Rationale | Constraint | Verification |
|---|---|---|---|---|---|
| SPA framework | Vue | 3.5.x, pinned in `pnpm-lock.yaml` | Single-file component model, Composition API, accessibility tooling, and route-level code splitting | No server-rendered templates | Build and Playwright smoke |
| Build tool | Vite | 7.x | Sub-second HMR and deterministic production bundles | Build must stay ≤120 s | CI build timing |
| Language | TypeScript | 5.9.x, `strict: true` | Compile-time contract with generated API types | No `any` in application code | `pnpm typecheck` |
| Routing | Vue Router | 4.x | Role-guarded routes via navigation guards, with nested layouts | Route table must map every P-ID | Route table test |
| Server state | TanStack Query (`@tanstack/vue-query`) | 5.x | Deduplication, stale times, abort support, and cache control | No global mutable store for server data | Query behavior tests |
| Validation | Zod | 4.x | One schema per VR group, shared by forms and API contracts | Server remains authoritative | Schema unit tests |
| Styling | CSS Modules with design tokens | No runtime CSS-in-JS | Zero runtime cost and predictable bundle size | Tokens in `packages/ui/tokens.css` | Visual regression |
| API framework | Laravel | 13.x | Mature REST, queue, scheduler, policies, and testing | PHP 8.4 only | `php artisan about` in CI |
| API auth | Laravel Sanctum | 4.x | HttpOnly cookie SPA auth with CSRF; no token in browser storage | One registrable domain | Playwright login and CSRF test |
| RBAC | spatie/laravel-permission | 6.x | Roles, permissions, and cache reset with a small surface | Five toggles keep their names | Permission matrix test |
| Database | PostgreSQL on Neon | 17.x | Serverless Postgres, branching, PITR, and pooled connections | Pooled runtime, direct migrations | Connection and restore drills |
| Cache, session, queue | Redis | 7.4 | Sub-millisecond cache, shared sessions, and queue durability | TLS; separate logical databases | Redis health and queue tests |
| Object storage | S3-compatible private bucket | API 2006-03-01 | Private objects, versioning, SSE, and presigned URLs | No public objects; 5-minute URL expiry | Upload and expiry test |
| Image processing | Intervention Image | 3.x | Server re-encode, EXIF strip, and WebP variants | Max input 10 MB; output budgets in 27 | Image fixture test |
| PDF generation | Dompdf | 3.x | Certificate and profile PDFs from HTML templates | Text selectable; embedded fonts | PDF inspection |
| Excel export | Laravel Excel (maatwebsite/excel) | 3.1.x | Queued XLSX exports with streaming | 10,000-row synchronous limit | Export row-count test |
| Backend tests | Pest | 3.x | Expressive feature and unit tests on PHPUnit | ≥80% line coverage on critical modules | CI coverage report |
| Frontend tests | Vitest + Vue Testing Library | 3.x | Fast component tests in the Vite pipeline | No snapshot-only assertions for behavior | CI test report |
| End-to-end tests | Playwright | 1.5x | Real browser, role flows, accessibility, and reduced motion | Chromium, Firefox, WebKit projects | CI E2E report |
| Package managers | pnpm and Composer | pnpm 10.18.0; Composer 2.8 | One JS lockfile and one PHP lockfile; reproducible installs | npm and yarn prohibited | `pnpm install --frozen-lockfile`; `composer install --no-dev` |

### 25.3 ADR-01: SPA + Sanctum Chosen over Inertia

| Attribute | Decision |
|---|---|
| ADR ID | ADR-01 |
| Status | Accepted |
| Date | 25 November 2026 |
| Deciders | Product owner, technical owner, DPO |
| Supersedes | The server-rendered Django delivery model recorded in PRD v1.0 |

**Context.** The product needs role-specific dashboards, a mobile-first applicant journey, independent frontend delivery, and a REST contract that can serve future channels. The previous server-rendered model coupled page rendering, authorization, and deployment in one process. The fixed stack requires Vue, a Laravel REST API, Sanctum cookie auth, and a stateless runtime.

**Decision.** Build the client as a Vue SPA and the server as a Laravel JSON API. Authenticate browser requests with Sanctum’s stateful SPA cookie, CSRF protection, and the same registrable domain. Enforce authorization in Laravel policies and scoped queries. Serve uploaded files from private S3-compatible storage through short-lived presigned URLs.

**Consequences.**

| Type | Consequence | Mitigation |
|---|---|---|
| Positive | The SPA can be cached as static assets and deployed independently of the API | Immutable hashed assets with a one-year cache header |
| Positive | One JSON contract serves the SPA, exports, and future integrations | API-001 to API-059 are versioned under `/api/v1/` |
| Positive | Authorization is centralized in Laravel policies and scoped queries | Negative test per object route |
| Negative | Two deploy artifacts and two toolchains | One CI pipeline builds and verifies both |
| Negative | Cookie and CSRF misconfiguration can break login | Exact stateful domains; Playwright login test on every deploy; RK-24 |
| Negative | Initial JS payload is larger than server-rendered HTML | Route-level splitting; 200 KB gzipped budget per route; Section 27 |

**Rejected options.** Inertia was rejected because it couples page rendering to Laravel responses and reduces independent static delivery. Blade server rendering was rejected because it does not provide the required SPA boundary or a stable JSON contract for future clients. Both remain outside the fixed stack.

```mermaid
flowchart TB
    subgraph Browser["Registrable domain"]
        SPA["Vue 3.5 SPA<br/>Vite + TypeScript"]
        Cookie["Sanctum session cookie<br/>HttpOnly; Secure; SameSite=Lax"]
    end
    subgraph API["Laravel 13 API"]
        Routes["routes/api.php<br/>auth:sanctum + role + permission"]
        Policies["Policies + scoped queries"]
        Jobs["Queued jobs + scheduler"]
    end
    subgraph Data["Managed services"]
        Neon[("Neon PostgreSQL<br/>pooled runtime / direct migrations")]
        Redis[("Redis 7.4<br/>sessions, cache, queues")]
        S3[("Private S3-compatible bucket<br/>5-minute presigned URLs")]
    end
    SPA -->|"JSON + X-XSRF-TOKEN"| Routes
    Routes --> Policies
    Policies --> Neon
    Routes --> Redis
    Jobs --> Neon
    Jobs --> S3
    Routes -->|"presigned URL"| S3
    Cookie --- SPA
```

The complete SPA → API → Neon connection contract, including the login sequence, environment wiring, health checks, and acceptance criteria, is defined in §25.14.

### 25.4 Repository Layout and pnpm Rules

#### 25.4.1 Repository Layout

```text
dll-lmstc/
├── apps/
│   ├── web/                      # Vue 3.5 + Vite + TypeScript SPA
│   │   ├── src/
│   │   │   ├── app/              # router, plugins, error handling
│   │   │   ├── features/         # auth, applications, dms, training, admin
│   │   │   ├── routes/           # route modules mapped to P-IDs
│   │   │   └── lib/              # API client, query keys, formatters
│   │   └── e2e/                  # Playwright specs
│   └── api/                      # Laravel 13 REST API
│       ├── app/
│       │   ├── Http/Controllers/Api/V1/
│       │   ├── Http/Requests/
│       │   ├── Http/Resources/
│       │   ├── Models/
│       │   ├── Policies/
│       │   ├── Services/
│       │   └── Jobs/
│       ├── database/migrations/
│       ├── routes/api.php
│       └── tests/
├── packages/
│   ├── ui/                       # shared accessible components and tokens
│   ├── api-types/                # generated TypeScript types from OpenAPI
│   └── config/                   # shared ESLint, Prettier, and tsconfig
├── docs/
│   └── adr/ADR-01-spa-sanctum.md
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── package.json                  # packageManager + workspace scripts
├── .nvmrc                        # 24
└── .github/workflows/ci.yml
```

| Package | Name | Owns | May depend on |
|---|---|---|---|
| `apps/web` | `@dll/web` | Vue routes, screens, forms, query composables | `@dll/ui`, `@dll/api-types`, `@dll/config` |
| `apps/api` | `@dll/api` (Composer `dll/lmstc-api`) | Laravel API, policies, jobs, migrations | No JavaScript workspace package |
| `packages/ui` | `@dll/ui` | Buttons, dialogs, tables, badges, form fields, skeletons | `@dll/config` only |
| `packages/api-types` | `@dll/api-types` | Generated request and response types | `@dll/config` only |
| `packages/config` | `@dll/config` | ESLint, Prettier, and TypeScript presets | Nothing |

#### 25.4.2 pnpm Rules

| Rule | Requirement | Enforcement |
|---|---|---|
| One lockfile | Exactly one committed `pnpm-lock.yaml` at the repository root; no package-level lockfiles | CI fails if a nested lockfile exists |
| Pinned package manager | Root `package.json` sets `"packageManager": "pnpm@10.18.0"` | `corepack enable` and `corepack prepare pnpm@10.18.0 --activate` |
| Node version | `.nvmrc` contains `24`; `engines.node` is `>=24 <25` | CI setup-node reads `.nvmrc` |
| Frozen install | CI runs `pnpm install --frozen-lockfile`; local installs use `pnpm install` | Pipeline gate |
| No npm or yarn | No `npm`, `npx`, or `yarn` command appears in scripts, docs, or CI | Repository grep gate |
| Advisory audit | `pnpm audit --audit-level high` and `composer audit` run on every pull request and nightly | CI security stage |
| Workspace scripts | Root scripts delegate with `pnpm --filter`; no script changes into another package with `cd` | Script review |
| Dependency additions | `pnpm add` inside the owning workspace; `pnpm add -D` for build-only tools; PHP packages with `composer require` | Pull request checklist |
| Lockfile review | Lockfile diff reviewed with the dependency diff; no unreviewed transitive major upgrade | CODEOWNERS review |

| Script | Command | Purpose | Runs in CI |
|---|---|---|---|
| `pnpm dev` | `pnpm --parallel --filter @dll/web --filter @dll/ui dev` | Start the Vite dev server and UI watch build | No |
| `pnpm build` | `pnpm --filter @dll/web build` | Production SPA build with budget check | Yes |
| `pnpm lint` | `pnpm -r lint` | ESLint across workspaces | Yes |
| `pnpm format:check` | `pnpm -r format:check` | Prettier check | Yes |
| `pnpm typecheck` | `pnpm -r typecheck` | `tsc --noEmit` across workspaces | Yes |
| `pnpm test` | `pnpm --filter @dll/web test` | Vitest component and unit tests | Yes |
| `pnpm test:e2e` | `pnpm --filter @dll/web test:e2e` | Playwright role flows and accessibility | Yes |
| `pnpm audit` | `pnpm audit --audit-level high` | JavaScript advisory scan | Yes |
| `pnpm api:types` | `pnpm --filter @dll/api-types generate` | Regenerate types from the Laravel OpenAPI export | Yes, diff must be empty |
| `composer test` | `composer --working-dir=apps/api test` | Pest suite | Yes |
| `composer audit` | `composer --working-dir=apps/api audit` | PHP advisory scan | Yes |
| `composer lint` | `composer --working-dir=apps/api lint` | Pint and PHPStan | Yes |

### 25.5 Frontend Specification

#### 25.5.1 Route Table by Role

**Public routes.**

| Route | P-ID | Page | Guard | Layout |
|---|---|---|---|---|
| `/` | P-01 | Home | Public; authenticated users see “Go to Dashboard” | Public |
| `/about` | P-02 | About | Public | Public |
| `/programs` | P-03 | Programs | Public | Public |
| `/programs/:programId` | P-04 | Program Information (public) | Public | Public |
| `/contact` | P-05 | Contact | Public | Public |
| `/login` | P-06 | Login Selector | Redirect authenticated users to their landing | Auth |
| `/login/applicant` | P-07 | Applicant Login | Public | Auth |
| `/register` | P-08 | Registration | Public | Auth |
| `/login/coordinator` | P-09 | Coordinator Login | Public | Auth |
| `/login/trainer` | P-10 | Trainer Login | Public | Auth |
| `/forgot-password` | P-11 | Forgot Password | Public | Auth |
| `/reset-password` | P-12 | Reset Password | Public with valid reset token | Auth |

**Applicant, learner, and passer routes.**

| Route | P-ID | Page | Guard | Layout |
|---|---|---|---|---|
| `/app/home` | P-13 | Applicant Home | `applicant` role; no active approved program | Applicant |
| `/app/dashboard` | P-14 | Applicant Dashboard | `applicant` role; learner and passer states allowed | Applicant |
| `/app/profile` | P-15 | Learner Profile Form | `applicant` role; owner only | Applicant |
| `/app/applications/:applicationId/voter-id` | P-16 | Voter ID Verification | `applicant` role; application owner | Applicant |
| `/app/programs/:programId` | P-17 | Program Information (applicant) | `applicant` role | Applicant |
| `/app/certificate` | P-18 | Certification | Derived `passer` state | Applicant |

**Trainer routes.**

| Route | P-ID | Page | Guard | Layout |
|---|---|---|---|---|
| `/trainer` | P-19 | Trainer Overview | `trainer` role | Trainer |
| `/trainer/masterlist` | P-20 | Trainer Master List | `trainer` role; assigned programs only | Trainer |
| `/trainer/reports` | P-21 | Trainer Reports | `trainer` role; assigned programs only | Trainer |
| `/trainer/schedule` | P-22 | Trainer Schedule and Sessions | `trainer` role | Trainer |
| `/trainer/competencies` | P-23 | Trainer Program Competencies | `trainer` role; assigned learners only | Trainer |
| `/trainer/semester` | P-24 | Trainer Batch and Semester | `trainer` role; assigned programs only | Trainer |
| `/trainer/documents` | P-25 | Trainer Documents | `trainer` role; assigned programs only | Trainer |
| `/trainer/tickets` | P-26 | Trainer Support Tickets | `trainer` role; addressed or forwarded tickets | Trainer |

**Admin and Coordinator routes.**

| Route | P-ID | Page | Guard | Layout |
|---|---|---|---|---|
| `/admin` | P-27 | Admin Dashboard and Analytics | `admin_staff` or `coordinator` | Admin |
| `/admin/applicants` | P-28 | Applicant List | `approve_applicants` or `coordinator` | Admin |
| `/admin/approved` | P-29 | Approved Applicants | `admin_staff` or `coordinator` | Admin |
| `/admin/applicants/:applicationId/dms` | P-30 | DMS Review Workspace | `approve_applicants` or `coordinator` | Admin |
| `/admin/programs` | P-31 | Program Management | `manage_programs` or `coordinator` | Admin |
| `/admin/jobs` | P-32 | Job Posting Management | `manage_programs` or `coordinator` | Admin |
| `/admin/documents` | P-33 | Document Management | `manage_documents` or `coordinator` | Admin |
| `/admin/reports` | P-34 | Reports and Exports | `admin_staff` or `coordinator` | Admin |
| `/admin/tickets` | P-35 | Ticket Management | `admin_staff` or `coordinator` | Admin |
| `/admin/trainers` | P-36 | Trainer Management | `manage_trainors` or `coordinator` | Admin |
| `/admin/enrollment` | P-37 | Enrollment and Batch Management | `manage_enrollments` or `coordinator` | Admin |
| `/admin/accounts` | P-38 | Admin Accounts | `coordinator` only | Admin |
| `/admin/audit` | P-39 | Activity and Audit Log | `coordinator`; `manage_documents` for document logs | Admin |

#### 25.5.2 Route Guards

| Guard | Condition | On failure | API behavior |
|---|---|---|---|
| `RequireGuest` | No active session | Redirect to the role landing | `GET /api/v1/auth/me` returns 401 |
| `RequireAuth` | Valid Sanctum session | Redirect to the correct login with `next` preserved | 401 `AUTH_SESSION_EXPIRED` |
| `RequireRole` | Role in the allowed set | Redirect to the role landing, not a generic 403 | 403 `FORBIDDEN` |
| `RequirePermission` | Permission present in the bootstrap payload | Render the 403 page; do not render the module shell | 403 `FORBIDDEN` |
| `RequireScope` | Record is inside the actor’s query scope | Render 404 | 404 `NOT_FOUND` |
| `RequireStepUp` | `auth.confirmed_at` is within 10 minutes | Open M-21 and preserve the pending action | 403 `REAUTH_REQUIRED` |
| `RequireVerified` | Account status is `active` | Show the inactive-account message | 403 `AUTH_INACTIVE` |

#### 25.5.3 Shared Components

| Component | Responsibility | Accessibility contract |
|---|---|---|
| `AppShell` | Header, sidebar, main region, toast region | Landmarks; skip link; current-route announcement |
| `RoleLanding` | Resolves the post-login route from role and learner state | No flash of the wrong dashboard |
| `DataTable` | Sorting, pagination, row actions, empty state | `<table>` semantics; `aria-sort`; keyboard row actions |
| `Pagination` | Page size 20, maximum 100 | Previous and next labels; disabled state announced |
| `StatusBadge` | Status token from 24.8 | Text plus icon; never color alone |
| `ConfirmDialog` | M-01 to M-21 shell | `role="dialog"`, focus trap, Escape rules from 10.1 |
| `PasswordConfirmDialog` | M-21 | Password field, inline error, 10-minute success state |
| `PermissionGate` | Hides or disables a control by permission | Disabled reason exposed with `aria-describedby` |
| `FileUpload` | Type, size, progress, retry, compression | Progress announced; errors tied to input |
| `SearchInput` | 300 ms debounce, 2-character minimum | `role="searchbox"`; result count announced |
| `EmptyState` | Copy, icon, next action | Heading plus action; no dead end |
| `ErrorState` | Message, request ID, retry | `role="alert"`; retry is keyboard reachable |
| `Skeleton` | Layout-matched placeholder | `aria-busy="true"`; appears after 200 ms |
| `ToastRegion` | Success, error, and info toasts | `aria-live` per 11.4; maximum three |
| `DateDisplay` | UTC to Asia/Manila | `<time datetime>`; 12-hour display |

#### 25.5.4 API Client Rules

1. Use one `fetch` wrapper in `apps/web/src/lib/api-client.ts`; do not call `fetch` directly from components.
2. Send `credentials: "include"`, `Accept: application/json`, and `X-Requested-With: XMLHttpRequest` on every request.
3. Read the `XSRF-TOKEN` cookie and send `X-XSRF-TOKEN` on POST, PUT, PATCH, and DELETE. Send `X-CSRFToken` with the same value during the transition described in CF-04.
4. Call `GET /sanctum/csrf-cookie` once before the first state-changing request, including login, and after any 419 response.
5. On 419, refresh the CSRF cookie and retry the original request once. A second 419 returns the user to login with a non-destructive message.
6. On 401, clear the in-memory query cache and redirect to the correct portal with `next`.
7. On 403 with `REAUTH_REQUIRED`, open M-21 and preserve the pending mutation in memory; re-issue it once after success.
8. On 422, map `errors` to field-level messages and focus the first invalid field.
9. On 429, read `Retry-After` and disable the action until the window expires.
10. Generate an `Idempotency-Key` with `crypto.randomUUID()` for every create or state-changing POST; reuse the same key on retry.
11. Send `X-Request-ID` from `crypto.randomUUID()` and display it in the error state for support.
12. Abort in-flight requests with `AbortController` when the route unmounts or the query key changes.
13. Never store access tokens, passwords, OTPs, or full learner records in `localStorage` or `sessionStorage`.
14. Cache only private data in memory through TanStack Query; set `gcTime` to 5 minutes and clear on logout.
15. Timeout every request at 15 seconds; show the retry state at 15 seconds, not a spinner beyond 20 seconds.

#### 25.5.5 Zod Schemas Mirroring the VR Rules

| Schema | File | VR coverage | Key refinements |
|---|---|---|---|
| `authSchema` | `features/auth/schemas.ts` | VR-IAM-001 to VR-IAM-005 | Username regex, email normalization, password policy, confirm match, six-digit OTP |
| `learnerProfileSchema` | `features/profile/schemas.ts` | VR-LPF-001 to VR-LPF-018 | Name characters, PSGC codes, PH phone, age ≥18, conditional employment, file limits |
| `applicationSchema` | `features/applications/schemas.ts` | VR-APP-001 to VR-APP-003 | Active program, decline reason ≥20 characters for Other, notes ≤1,000 |
| `eventSchema` | `features/admin/enrollment/schemas.ts` | VR-ENR-001 to VR-ENR-005 | Title ≤255, end ≥ start, end time > start time, batch and semester in 1–3 |
| `sessionSchema` | `features/trainer/schedule/schemas.ts` | VR-TRN-001 to VR-TRN-005 | Assigned program, date order, time order, room ≤100, category enum |
| `documentSchema` | `features/documents/schemas.ts` | VR-DOC-001 to VR-DOC-004 | Title ≤255, 10 MB, MIME allowlist, `major.minor`, expiry ≥ effective |
| `ticketSchema` | `features/tickets/schemas.ts` | VR-TKT-001 to VR-TKT-003 | Subject 5–255, description 20–5,000, attachment 10 MB |
| `jobSchema` | `features/admin/jobs/schemas.ts` | VR-JOB-001 to VR-JOB-003 | Length limits, email or URL, skill list ≤100 characters per item |
| `programSchema` | `features/admin/programs/schemas.ts` | VR-PRG-001 to VR-PRG-002 | Required name, detail, schedule; competency object with four allowed keys |
| `adminAccountSchema` | `features/admin/accounts/schemas.ts` | VR-ADM-001 to VR-ADM-003 | Unique username, policy password, at least one permission |

Zod is a client convenience only. Every Form Request repeats the rule server-side; a client that bypasses Zod still receives `VALIDATION_ERROR` with the same messages.

### 25.6 Backend Specification

#### 25.6.1 Modules Mapped to FR Groups

| Module namespace | FR group | Primary classes | Policy | Queued work |
|---|---|---|---|---|
| `Auth` | FR-IAM-001 to FR-IAM-010 | `AuthController`, `PasswordResetController`, `ConfirmPasswordController`, `SocialiteController` | `UserPolicy` | Welcome, reset, and security mail |
| `PublicCatalog` | FR-PUB-001 to FR-PUB-004 | `ProgramController`, `EventController`, `ContactController` | None; public read | None |
| `Application` | FR-APP-001 to FR-APP-020 | `ApplicationController`, `WalkInController`, `ApplicationReviewController` | `ProgramApplicationPolicy` | Admin notification, applicant email |
| `LearnerProfile` | FR-LPF-001 to FR-LPF-010 | `LearnerProfileController`, `ProfileCompletenessService` | `LearnerProfilePolicy` | File derivative generation |
| `DMS` | FR-DMS-001 to FR-DMS-008 | `DmsReviewController`, `DmsChecklistService`, `DmsApprovalService` | `DmsReviewPolicy` | Approval email, audit export |
| `Enrollment` | FR-ENR-001 to FR-ENR-012 | `EventController`, `BatchCycleController`, `SemesterController`, `BatchActivationService` | `BatchCyclePolicy`, `EventPolicy` | Batch activation, reminders |
| `Program` | FR-PRG-001 to FR-PRG-006 | `ProgramAdminController`, `ProgramImageController`, `CompetencyDefinitionController` | `ProgramPolicy` | Image variants, cache warm |
| `Training` | FR-TRN-001 to FR-TRN-012 | `SessionController`, `AttendanceController`, `TaskController`, `MasterlistController` | `TrainingPolicy`, `AttendancePolicy` | Report export, reminder |
| `Competency` | FR-CMP-001 to FR-CMP-006 | `CompetencyController`, `CompetencyCalculator` | `CompetencyPolicy` | Dashboard cache invalidation |
| `Document` | FR-DOC-001 to FR-DOC-010 | `DocumentController`, `DocumentAuditController`, `BulkDocumentService` | `DocumentPolicy` | Virus scan, thumbnail, audit export |
| `Ticket` | FR-TKT-001 to FR-TKT-008 | `TicketController`, `TicketResponseController`, `TicketForwardController` | `SupportTicketPolicy` | Recipient notification |
| `Job` | FR-JOB-001 to FR-JOB-007 | `JobPostController`, `JobRecommendationController`, `PhilJobNetClient`, `MatchScorer` | `JobPostPolicy`, `SavedJobPolicy` | External sync, match refresh |
| `Certificate` | FR-CERT-001 to FR-CERT-004 | `CertificateController`, `PasserService` | `CertificatePolicy` | PDF generation |
| `Administration` | FR-ADM-001 to FR-ADM-008 | `AdminAccountController`, `AdminPermissionController`, `AuditController` | `AdminAccountPolicy` | Permission-cache flush, notice |
| `Report` | FR-REP-001 to FR-REP-004 | `ReportController`, `ExportRequestController` | `ReportPolicy` | XLSX and PDF export |
| `Notification` | FR-NTF-001 to FR-NTF-005 | `NotificationController`, `NotificationDispatcher` | `NotificationPolicy` | Email and in-app delivery |

#### 25.6.2 Form Requests, Policies, and API Resources

| Concern | Rule |
|---|---|
| Form Requests | One class per write endpoint; `authorize()` delegates to the policy; `rules()` mirrors the VR group; `messages()` returns the exact copy from 24.7 |
| Policies | One policy per aggregate root: `ProgramApplicationPolicy`, `LearnerProfilePolicy`, `DmsReviewPolicy`, `TrainingPolicy`, `DocumentPolicy`, `SupportTicketPolicy`, `AdminAccountPolicy`, `BatchCyclePolicy` |
| Policy methods | `viewAny`, `view`, `create`, `update`, `delete`, `approve`, `decline`, `archive`, `restore`, `finish`, `endSemester`, `endBatch`, `reopenBatch`, `managePermissions` |
| Scoped queries | Every list query starts from a `scopeForUser()` method or an explicit `whereIn` on assigned program IDs; no controller returns an unscoped `Model::all()` |
| API Resources | `UserResource`, `ProgramResource`, `ApplicationResource`, `DmsReviewResource`, `SessionResource`, `AttendanceResource`, `DocumentResource`, `TicketResource`, `NotificationResource`, `AuditResource` |
| Resource rule | Resources expose only the fields the current policy allows; `whenLoaded()` and `when()` prevent accidental PII leakage |
| Error shape | 16.10 envelope plus stable code from 18.12; validation errors use `errors.<field>` arrays |
| Pagination | `page` and `page_size`; default 20, maximum 100; response includes `count`, `next`, `previous`, `results` |

#### 25.6.3 Transactions and Locking

| Operation | Transaction boundary | Lock | Invariant |
|---|---|---|---|
| Approve application | Read application, revalidate DMS, create `ApprovedApplicant`, write audit, mark application converted | `lockForUpdate()` on the application and applicant row | One approved record per applicant and program |
| End batch | Recompute every program’s semester matrix, update `BatchCycle`, reset semester settings, write audit | `lockForUpdate()` on the active cycle and all program semester rows | No batch end with an incomplete or unassigned program |
| Reopen Batch 1 | Lock the blocked cycle, create the new cycle, write audit | `lockForUpdate()` on the blocked cycle | One active cycle at a time |
| Finish learner | Verify competencies and semester, create passer, update approved record, write audit | `lockForUpdate()` on the approved record and competency row | One passer per applicant and program |
| Attendance upsert | Upsert one row per learner and date, recalculate totals, write audit | `lockForUpdate()` on the training row | One attendance row per training, learner, and date |
| Permission change | Update role or permission, flush cache, write audit | `lockForUpdate()` on the target user | Last Coordinator cannot lose Coordinator access |

**Audit inside the transaction.** The `audit_logs` insert uses the same database transaction as the state change. If the audit insert fails, the state change rolls back. The table has no `updated_at`, no delete grant for the application role, and a trigger that rejects `UPDATE` and `DELETE`.

#### 25.6.4 Idempotency

| Endpoint | Key scope | Storage | TTL | Replay behavior |
|---|---|---|---|---|
| `POST /api/v1/applications` | `user_id` + `Idempotency-Key` | `idempotency_keys` table | 24 hours | Return the original `201` body and status |
| `POST /api/v1/admin/walk-ins` | `user_id` + key | `idempotency_keys` | 24 hours | Return the original credentials payload once, then a redacted replay |
| `POST /api/v1/trainer/sessions/{id}/attendance` | `user_id` + key | `idempotency_keys` | 24 hours | Return the original counts; no duplicate rows |
| `POST /api/v1/reports/export` | `user_id` + key | `idempotency_keys` | 1 hour | Return the same job ID |
| `POST /api/v1/auth/confirm-password` | `user_id` + key | Redis | 10 minutes | Return the same `confirmed_until` |

A request with the same key and a different body returns `409 IDEMPOTENCY_CONFLICT` (registered as a `VALIDATION_ERROR` variant in the endpoint contract) and does not execute. Keys are scoped to the authenticated user; anonymous endpoints do not accept them.

#### 25.6.5 Scheduler

| Command | Production frequency | Neon Free / staging frequency | Purpose |
|---|---|---|---|
| `enrollment:activate-ended-events` | Every minute | Every 5 minutes | Activate a batch exactly once after an event ends |
| `events:send-reminders` | Hourly | Every 6 hours | N-38 and N-39, deduplicated |
| `jobs:sync-philjobnet` | Every 6 hours | Daily at 02:00 | Refresh external job cache |
| `jobs:refresh-matches` | Every 12 hours | Daily at 03:00 | Recompute passer match scores |
| `documents:scan-uploads` | Every 15 minutes | Hourly | MIME and malware scan, thumbnail generation |
| `notifications:purge` | Daily at 02:00 | Weekly, Sunday 02:00 | Remove notifications older than 24 months |
| `exports:prune` | Daily at 03:00 | Weekly, Sunday 03:00 | Delete export artifacts older than 7 days |
| `sessions:prune` | Daily at 04:00 | Weekly, Sunday 04:00 | Remove expired Redis session keys |
| `audit:verify-append-only` | Daily at 05:00 | Weekly, Sunday 05:00 | Confirm no audit row was updated or deleted |
| `backup:pg-dump` | Daily at 01:00 | Daily at 01:00 on staging only | Write encrypted dump to S3-compatible storage |

`withoutOverlapping()` and `onOneServer()` guard every command. Free-plan schedules use fewer runs to avoid unnecessary database wakes; no command runs more often than every 5 minutes on Free.

### 25.7 RBAC Implementation

#### 25.7.1 Roles and Permissions

| Role | spatie role | Base access | Explicit permissions |
|---|---|---|---|
| Coordinator | `coordinator` | All modules in the single-center tenant | Five toggles plus `admin.accounts.manage`, `audit.view.all`, `batch.reopen`, `permissions.manage` |
| Admin Staff | `admin_staff` | Admin shell; only modules granted by toggles | Any subset of the five toggles |
| Trainer | `trainer` | Trainer shell; assigned programs only | `sessions.manage`, `attendance.record`, `competencies.update`, `learners.finish`, `documents.upload`, `tickets.respond`, `reports.view.assigned` |
| Applicant | `applicant` | Applicant shell; own records | `applications.create`, `profile.update`, `tickets.create`, `notifications.read` |

#### 25.7.2 The Five Toggles as Permissions

| Permission | Grants | Explicitly does not grant |
|---|---|---|
| `approve_applicants` | Applicant queue, DMS view, mark incomplete, approve, decline, reject, bulk review | Program, trainer, enrollment, or admin-account management |
| `manage_programs` | Create, edit, delete programs; images; competencies; job posts; program analytics | Applicant approval, trainer management, enrollment cycle |
| `manage_documents` | Upload, search, download, bulk upload, archive, restore, delete, document audit | Applicant approval, program management, trainer accounts |
| `manage_trainors` | Create trainer accounts, assign and unassign programs, remove trainers, view trainer load | Applicant approval, documents, admin accounts |
| `manage_enrollments` | Create and edit events, archive events, complete semesters, progress or end batch, reopen Batch 1, view batch status | Applicant approval, programs, documents, admin accounts |

**Coordinator-only permissions.** `admin.accounts.manage`, `audit.view.all`, `batch.reopen`, `permissions.manage`, and `settings.manage` are never assigned to `admin_staff`. Reopen Batch 1 requires both `batch.reopen` and the L3 step-up from 25.9.

#### 25.7.3 Derived Learner and Passer States

Learner and passer are not roles. They are derived states on the applicant account:

| State | Derivation | Effect |
|---|---|---|
| Applicant | No `ApprovedApplicant` or `ApprovedWalkIn` with status `active`, and no passer record | Applicant Home and application actions |
| Learner | At least one approved record with status `active` | Learner dashboard, schedule, competencies, documents, tickets |
| Passer | At least one `ApplicantPasser` or `WalkInPasser` record | Certificate and job recommendations; may still apply to a second program |

The `/api/v1/bootstrap` response includes `states: ["applicant", "learner"]` or `["passer"]`; the SPA uses the state to choose navigation, never to grant permissions.

#### 25.7.4 Query Scoping and Permission Cache

| Scope | Implementation | Negative test |
|---|---|---|
| Applicant | `where('applicant_id', auth()->id())` on applications, profile, tickets, and notifications | Request another applicant’s ID returns 404 |
| Trainer | `whereIn('program_id', auth()->user()->assignedProgramIds())` on masterlist, sessions, documents, reports | Request an unassigned program returns 404 |
| Admin Staff | Module permission plus `whereIn` on the module’s allowed records; no global scope | Disabled module returns 403 before any query |
| Coordinator | No additional filter inside the single-center tenant | Cross-tenant ID returns 404 |

**Permission-cache flush.** spatie caches permissions for 24 hours. Every role assignment, permission assignment, account deactivation, or toggle change calls `app(PermissionRegistrar::class)->forgetCachedPermissions()` inside the same transaction and increments `permissions_version` in the bootstrap cache key. The SPA refetches `/api/v1/bootstrap` when it receives `X-Permissions-Version` different from its cached value.

### 25.8 Authentication Implementation

#### 25.8.1 Session Timeouts

| Attribute | Applicant / Learner / Passer | Trainer | Admin Staff / Coordinator |
|---|---|---|---|
| Idle timeout | 2 hours | 60 minutes | 30 minutes |
| Absolute timeout | 12 hours | 12 hours | 8 hours |
| Remember me | 14 days, optional | Not offered | Not offered |
| Concurrent sessions | 3 | 3 | 2 |
| Cookie | `HttpOnly`, `Secure`, `SameSite=Lax` | Same | Same |
| CSRF | Required on all state-changing requests | Same | Same |
| Fixation | Session ID rotated on login and privilege change | Same | Same |
| Logout | Server-side session flush | Same | Same |
| Expiry notice | N-36 and redirect to the correct portal | Same | Same |

These values are identical to 14.6. Redis stores `user:{id}:sessions` as a sorted set scored by last activity; the oldest session is revoked when the limit is reached, and the evicted device receives N-36 on its next request. No new error code is required.

#### 25.8.2 OTP and Socialite Rules

| Control | Rule |
|---|---|
| OTP format | Six digits, cryptographically random, hashed at rest, single use |
| OTP expiry | 10 minutes |
| OTP request limit | 3 per 15 minutes per account and IP |
| OTP verify limit | 5 failures per OTP; the OTP is invalidated on the fifth failure |
| Reset token | Single use, 15-minute expiry, bound to the user and session |
| Session invalidation | All other sessions are revoked after a password reset; the current session may be preserved |
| Google provider | Socialite Google driver, scopes `openid`, `email`, `profile`; state and PKCE enabled |
| Google email | Must be verified by Google; staff roles are never auto-assigned |
| Duplicate email | Require local login and an explicit link action; never auto-link by email alone |
| Failure copy | “Google sign-in is temporarily unavailable. Please use your username and password.” |

#### 25.8.3 Cookie and Domain Configuration

| Setting | Value | Reason |
|---|---|---|
| `SESSION_DOMAIN` | `.<center-domain>` | One registrable domain; both `app.` and `api.` receive the cookie |
| `SANCTUM_STATEFUL_DOMAINS` | `app.<center-domain>` and `localhost:5173` in local only | Exact allowlist; no wildcard |
| `SESSION_SECURE_COOKIE` | `true` in staging and production | TLS only |
| `SESSION_SAME_SITE` | `lax` | Blocks cross-site POST while preserving top-level navigation |
| `SESSION_HTTP_ONLY` | `true` | JavaScript cannot read the session cookie |
| `SESSION_ENCRYPT` | `true` | Cookie contents encrypted at rest in the browser |
| CORS | `supports_credentials=true`; exact SPA origin; no `*` | Sanctum requires credentialed requests |
| CSP | `default-src 'self'`; API and storage origins allowlisted | No inline scripts; no third-party trackers |

### 25.9 Verification Levels L0 to L3

| Level | Evidence required | Actions | Window | Failure code |
|---|---|---|---|---|
| L0 | None | Read-only pages, list views, exports already permitted by scope | Not applicable | Not applicable |
| L1 | Confirmation modal | Apply, cancel application, submit profile, submit attendance, archive session, update ticket status | Modal lifetime | `APPLICATION_STATE_CONFLICT` or the endpoint’s state code |
| L2 | Confirmation plus a reason of at least 20 characters | Decline application, delete document, DMS override, drop learner | Modal lifetime | `VALIDATION_ERROR` |
| L3 | Confirmation plus current password | End batch, reopen Batch 1, remove trainer, remove admin, change permissions | 10 minutes | `REAUTH_REQUIRED` / `REAUTH_INVALID` |

**L3 flow.** The user opens the action, confirms the consequence modal, and then sees M-21. `POST /api/v1/auth/confirm-password` verifies the password and writes `auth.confirmed_at` to the server-side session. The original request is re-issued once with the same `Idempotency-Key`. The window is server-side, not a client timestamp; changing the system clock does not extend it. The five L3 actions are marked as proposed in OQ-26.

**Acceptance criteria.**

| ID | Given | When | Then |
|---|---|---|---|
| REAUTH-AC-01 | A Coordinator has not confirmed a password in the last 10 minutes | The Coordinator confirms End Batch | M-21 opens; no batch state changes until the password is confirmed |
| REAUTH-AC-02 | A Coordinator enters the wrong password in M-21 | The form is submitted | The API returns `422 REAUTH_INVALID`; the modal stays open; the batch is unchanged |
| REAUTH-AC-03 | A Coordinator confirmed the password 9 minutes ago | The Coordinator removes a trainer | The action proceeds without a second M-21 |
| REAUTH-AC-04 | A Coordinator confirmed the password 11 minutes ago | The Coordinator reopens Batch 1 | The API returns `403 REAUTH_REQUIRED`; M-21 opens and preserves the pending action |
| REAUTH-AC-05 | An Admin Staff account holds `manage_trainors` | The account removes a trainer | M-21 is required; the removal is audited with the step-up timestamp |

### 25.10 Notifications

| Concern | Implementation |
|---|---|
| Channels | Database notification, mail, and in-app toast; SMS remains out of scope |
| Dispatch | Laravel notifications queued on Redis; `ShouldQueue` with 3 retries and 30 s, 2 min, 10 min backoff |
| Registry | One enum per canonical type in 11.2; unknown types throw before dispatch |
| Deduplication | Unique `(recipient_id, type, dedupe_key)` index; reminders use event ID plus date window |
| Deep links | Every notification stores `target_route` and `target_id`; the SPA validates the route against the role guard |
| Read state | `read_at` timestamp; unread count cached in Redis for 60 seconds and invalidated on write |
| Retention | 24 months; nightly purge; audit-linked notifications are retained with the audit record |
| Failure | Email failure does not roll back the business transaction; the in-app notification remains and the queue retries |
| Copy | Exact strings from 24.7; no internal codes or stack traces |

### 25.11 Files and Exports

| Asset | Upload limit | Processing | Delivery | Retention |
|---|---|---|---|---|
| Voter ID | 10 MB; JPG, PNG, PDF | Strip EXIF, auto-orient, max 4096 px long edge, WebP preview | 5-minute presigned URL after policy check | 7 years |
| ID picture | 5 MB; JPG, PNG | Square crop, 1024 px, WebP quality 82, target ≤500 KB | Presigned URL | 7 years after last enrollment |
| Signature | 2 MB; JPG, PNG | Trim whitespace, 1600 px wide, PNG or WebP, target ≤200 KB | Presigned URL | 7 years |
| Program image | 10 MB; JPG, PNG, WebP | 480/960/1440 px WebP variants; 120/240/400 KB budgets | `srcset`; public derivative, private original | With program |
| Document (PDF/DOC/DOCX) | 10 MB | MIME and signature check; first-page thumbnail 480 px WebP ≤80 KB | Presigned URL; download audit | 7 years |
| Ticket attachment | 10 MB | MIME check; no transform; malware scan | Presigned URL | 3 years after closure |
| Certificate PDF | Generated | ≤500 KB; embedded fonts; text selectable | Presigned URL; download audit | Permanent |
| Export XLSX/PDF | Generated | Queued above 10,000 rows; chunked query | 15-minute presigned URL | 7 days |

**Storage rules.** Bucket is private; public access is blocked; SSE is enabled; versioning is enabled for 35 days. Object keys follow `{env}/{domain}/{yyyy}/{mm}/{uuid}.{ext}` and never contain a learner name, email, or ID number. Uploads write the object first, then commit metadata in a transaction; if the transaction fails, a lifecycle rule deletes the unreferenced object within 24 hours. Downloads call the policy before signing. The application never proxies file bytes through PHP.

### 25.12 Testing

| Layer | Tool | Scope | Gate |
|---|---|---|---|
| API unit | Pest | Services, calculators, policies, password migration | ≥80% line coverage on `app/Services` and `app/Policies` |
| API feature | Pest | Every API-001 to API-059, every RBAC-AC, every REAUTH-AC | 100% of documented endpoints have a happy path and one failure path |
| Frontend unit | Vitest + Vue Testing Library | Zod schemas, formatters, query keys, guards | ≥70% line coverage on `apps/web/src/lib` and `features/*/schemas.ts` |
| Component | Vitest + Vue Testing Library | Dialog focus, table sorting, empty and error states | Every shared component in 25.5.3 |
| End-to-end | Playwright | UF-01 to UF-20, M-01 to M-21, P-01 to P-39 smoke | Chromium, Firefox, WebKit; zero console errors |
| Accessibility | axe-core in Playwright | Every P-ID at 360 px and 1280 px | No critical or serious violation |
| Performance | Lighthouse CI | P-01, P-03, P-14, P-20, P-28 | Budgets in Section 27 |
| Contract | OpenAPI diff + generated types | API-001 to API-059 | `pnpm api:types` produces no diff |
| Migration | Pest on a Neon branch | Empty database, legacy fixture, rollback | Up and down pass; no orphan rows |
| Security | Pest + OWASP ZAP baseline | Auth, IDOR, CSRF, file upload | No high finding |

Test data is synthetic. CI uses a dedicated Neon Free project or a schema-only branch, never a production branch.

### 25.13 CI/CD and Local Setup

#### 25.13.1 Pipeline

| Stage | Command or action | Failure rule |
|---|---|---|
| 1. Checkout | Fetch the exact commit SHA | Block on missing SHA |
| 2. Toolchain | `corepack enable`; `corepack prepare pnpm@10.18.0 --activate`; read `.nvmrc`; PHP 8.4; Composer 2.8 | Block on version mismatch |
| 3. Install JS | `pnpm install --frozen-lockfile` | Block on lockfile drift |
| 4. Install PHP | `composer install --no-interaction --prefer-dist --no-progress` in `apps/api` | Block on `composer.lock` drift |
| 5. Static analysis | `pnpm lint`, `pnpm format:check`, `pnpm typecheck`, `composer lint` | Block on any error |
| 6. Unit and feature | `pnpm test`, `composer test` | Block on failure or coverage below target |
| 7. Build | `pnpm build`; bundle budget check | Block if any route JS >200 KB gzipped |
| 8. Database | `php artisan migrate --force` against a Neon branch using `DB_DIRECT_URL` | Block on migration failure |
| 9. E2E | `pnpm test:e2e` against the built SPA and a disposable API | Block on failure |
| 10. Security | `pnpm audit --audit-level high`; `composer audit`; secret scan | Block on high or critical |
| 11. Artifact | SPA static bundle and API container image tagged with the commit SHA | Immutable artifact required |
| 12. Deploy staging | Apply migrations, deploy API, deploy SPA, run smoke | Block on smoke failure |
| 13. Deploy production | Release gate from 20.12; backup verified; canary 10% for 15 minutes | Roll back on error rate >1% |

#### 25.13.2 Local Setup Commands

```bash
# 1. Toolchain
corepack enable
corepack prepare pnpm@10.18.0 --activate
node --version        # v24.x
php --version         # 8.4.x
composer --version    # 2.8.x

# 2. JavaScript dependencies
pnpm install

# 3. API configuration
cp apps/api/.env.example apps/api/.env
composer --working-dir=apps/api install
php apps/api/artisan key:generate

# 4. Database and seed data
php apps/api/artisan migrate --force
php apps/api/artisan db:seed

# 5. Run the stack (three terminals)
pnpm --filter @dll/web dev
php apps/api/artisan serve --host=127.0.0.1 --port=8000
php apps/api/artisan queue:work --tries=3 --timeout=90

# 6. Scheduler and tests
php apps/api/artisan schedule:work
pnpm test
composer --working-dir=apps/api test
pnpm --filter @dll/web test:e2e

# 7. Production build
pnpm build
```

Local defaults: SPA at `http://localhost:5173`, API at `http://localhost:8000`, `SANCTUM_STATEFUL_DOMAINS=localhost:5173`, `SESSION_DOMAIN=localhost`, `DB_URL` pointing to a development Neon branch with `sslmode=require`, `REDIS_URL` pointing to a local Redis 7.4 container or a development instance. No command uses npm, npx, or yarn.

### 25.14 Frontend–Backend–Database Connection Contract

This section is the single reference for how the Vue SPA, the Laravel API, and Neon PostgreSQL are connected at build time, request time, and deployment time. It supplements §25.3 (ADR-01), §25.5.4 (API client rules), §25.6 (backend), and §26.3 (database connections); where those sections are silent, this section governs.

#### 25.14.1 Connection Topology

```mermaid
flowchart LR
    subgraph Browser["Browser: one registrable domain"]
        SPA["Vue 3.5 SPA<br/>app.&lt;center-domain&gt;"]
        Cookie["Sanctum session cookie<br/>HttpOnly; Secure; SameSite=Lax"]
    end
    subgraph Host["Application host"]
        Web["Static SPA assets<br/>TLS 443"]
        API["Laravel 13 API<br/>api.&lt;center-domain&gt;"]
        Worker["Queue worker and scheduler"]
        Deploy["Deploy job<br/>migrate and pg_dump"]
    end
    subgraph Data["Managed data services"]
        Pool[("Neon PostgreSQL<br/>pooled runtime host")]
        Direct[("Neon PostgreSQL<br/>direct migration host")]
        Redis[("Redis 7.4<br/>sessions, cache, queues")]
        S3[("Private S3-compatible bucket<br/>presigned URLs")]
    end
    Web -->|"HTTPS static assets"| SPA
    SPA -->|"HTTPS JSON + X-XSRF-TOKEN"| API
    SPA --- Cookie
    API -->|"PDO pgsql; sslmode=require"| Pool
    Worker --> Pool
    API --> Redis
    Worker --> Redis
    API -->|"put and sign"| S3
    Worker --> S3
    Deploy -.->|"direct connection; migrations and dumps only"| Direct
```

**Connection rules.**

1. The browser loads the SPA from the static host and calls the API for data and presigned URLs for private files; it never opens a database connection.
2. The SPA and API share one registrable domain (`app.` and `api.` subdomains, OQ-25 default) so the Sanctum session cookie is first-party.
3. The Laravel runtime (API, worker, and scheduler) is the only component that holds database, Redis, and storage credentials.
4. Pooled Neon connections serve API requests, workers, and the scheduler; direct connections serve migrations, dumps, and non-request-bound lock-sensitive maintenance.
5. All hops use TLS. No plaintext database, Redis, or object-storage traffic is permitted outside local development.

#### 25.14.2 Connection Matrix

| Hop | Source → target | Protocol and port | Authentication | Configuration keys | Proof |
|---|---|---|---|---|---|
| Static delivery | Browser → SPA host | HTTPS 443 | None; public assets | `SPA_URL`; host TLS certificate | `GET /` returns the built SPA with hashed assets |
| API calls | SPA → Laravel API | HTTPS 443 (local `http://localhost:8000`) | Sanctum session cookie plus CSRF token | `VITE_API_URL`; `SANCTUM_STATEFUL_DOMAINS`; CORS | Playwright login and write |
| CSRF bootstrap | SPA → Laravel API | HTTPS | None | `/sanctum/csrf-cookie`; `SESSION_DOMAIN` | `XSRF-TOKEN` cookie is readable and `X-XSRF-TOKEN` is accepted |
| Runtime database | API, worker, scheduler → Neon pooled | PostgreSQL over TLS, 5432 | Database role and password in `DB_URL` | `DB_URL`; `DB_CONNECT_TIMEOUT=10` | `select 1` passes; pooled host contains `-pooler` |
| Migration database | Deploy job → Neon direct | PostgreSQL over TLS, 5432 | Database role in `DB_DIRECT_URL` | `DB_DIRECT_URL` | `php artisan migrate --force` exits 0 |
| Sessions | API → Redis DB 0 | Redis over TLS, 6379 | ACL user in `REDIS_URL` | `REDIS_URL`; `SESSION_DRIVER=redis` | Session survives an API restart and the cookie remains valid |
| Cache | API → Redis DB 1 | Redis over TLS, 6379 | ACL user in `REDIS_URL` | `CACHE_STORE=redis` | Catalog cache hit; invalidation on program update |
| Queues | API and worker → Redis DB 2 | Redis over TLS, 6379 | ACL user in `REDIS_URL` | `QUEUE_CONNECTION=redis` | Job dispatches after commit and processes exactly once |
| Files | API and worker → S3 | HTTPS 443 | Server-side least-privilege credentials | `AWS_*` | Private put; policy check; 5-minute presigned GET |
| Health | Monitor → API | HTTPS | Public liveness; internal readiness | `/healthz`; `/readyz` | Readiness reports database, Redis, and storage status |

#### 25.14.3 Authenticated Request Lifecycle

Every authenticated write follows this path. Reads follow steps 1–7 and 11–12, then return the cached or database result.

1. The SPA route guard checks the in-memory bootstrap state; this is navigation only and never replaces server authorization.
2. `api-client.ts` sends `credentials: "include"`, `Accept: application/json`, `X-Requested-With: XMLHttpRequest`, `X-XSRF-TOKEN`, `Idempotency-Key` on writes, and `X-Request-ID`.
3. The request reaches the API origin. CORS must allow the exact SPA origin with credentials, and Sanctum must list the SPA host in `SANCTUM_STATEFUL_DOMAINS`.
4. Laravel runs `TrustHosts`, CORS, `VerifyCsrfToken`, `StartSession` (Redis), `auth:sanctum`, role or permission middleware, and `verified.stepup` when the action is L3.
5. Route model binding resolves the record through a scope-aware query. A record outside the actor’s scope returns `404 NOT_FOUND`.
6. The Form Request validates the payload and returns `422 VALIDATION_ERROR` with `field_errors` when invalid.
7. The controller delegates to a service. Concurrency-sensitive operations open `DB::transaction()` and use `lockForUpdate()` as defined in §25.6.3.
8. Eloquent uses the `pgsql` connection backed by `DB_URL`. Queries are parameterized, timestamps are UTC, and no session-level state is set on a pooled connection.
9. The business change and its `audit_logs` insert commit in the same transaction. If the audit insert fails, the change rolls back.
10. Notifications and other side effects dispatch after commit through the Redis queue. Email, PDF, and export failures never roll back a committed business decision.
11. An API Resource returns only policy-allowed fields. The response carries `X-Request-ID`, the standard error envelope when applicable, and `X-Permissions-Version` when permissions changed.
12. The SPA maps the status: `2xx` updates or invalidates the TanStack Query cache; `401` clears cache and redirects to the correct portal; `403` renders the permission page or opens M-21 for `REAUTH_REQUIRED`; `419` refreshes CSRF and retries once; `422` focuses the first invalid field; `429` honors `Retry-After`; `503` shows the service-waking or unavailable state with one retry.

#### 25.14.4 Login and Bootstrap Sequence

| Step | Call | Expected result | Failure handling |
|---|---|---|---|
| 1 | `GET /sanctum/csrf-cookie` | `XSRF-TOKEN` cookie set for the shared domain | Retry once; then show “We could not start a secure session.” |
| 2 | `POST /api/v1/auth/login` | Session cookie set; user summary and redirect target returned | Map `AUTH_*` codes; stay on the correct portal |
| 3 | `GET /api/v1/bootstrap` | User, role, permissions, derived states, unread count, active cycle, profile state, and step-up expiry | `401` returns to login; `503` shows retry |
| 4 | `GET /api/v1/auth/me` | Revalidation of the session after refresh or tab restore | Clear cache and redirect |
| 5 | Render role shell | Applicant, trainer, or admin routes enabled from bootstrap | No flash of an unauthorized shell |

The session cookie is `HttpOnly`, so the SPA cannot read it. The CSRF cookie is intentionally readable by JavaScript. The SPA stores no token, password, or learner record in `localStorage` or `sessionStorage`.

#### 25.14.5 Data Contract and Type Safety

| Concern | Rule |
|---|---|
| Contract source | Laravel exports OpenAPI 3.1 to `apps/api/storage/api/openapi.json`; `packages/api-types` generates TypeScript from it |
| Drift control | CI runs `pnpm api:types`; a non-empty diff fails the build |
| Request and response types | The SPA imports generated types; hand-written duplicates are prohibited |
| IDs | Public UUIDs where enumeration is a risk; internal `bigint` keys never leave the API |
| Timestamps | ISO 8601 UTC in JSON; rendered in Asia/Manila by `DateDisplay` |
| Decimals | `numeric` values such as percentages and money serialize as strings to avoid floating-point loss; the SPA formats them without floating-point arithmetic |
| Errors | §16.10 envelope and §18.12 stable codes on every non-2xx response |
| Pagination | `page`, `page_size`, `count`, `next`, `previous`, and `results`; default 20, maximum 100 |
| Privacy | Resources exclude hidden columns and relationship data that the policy does not allow |

#### 25.14.6 Environment Wiring

| Environment | SPA origin | API origin | `VITE_API_URL` | Cookie and CORS settings | Database and Redis |
|---|---|---|---|---|---|
| Local | `http://localhost:5173` | `http://localhost:8000` | `http://localhost:8000/api/v1` | `SANCTUM_STATEFUL_DOMAINS=localhost:5173`; `SESSION_DOMAIN=localhost`; secure cookie off | Development Neon branch; local Redis 7.4 |
| Staging | `https://app.staging.<center-domain>` | `https://api.staging.<center-domain>` | `https://api.staging.<center-domain>/api/v1` | Exact staging origins; secure cookies; no wildcard | Neon Free staging branch; managed Redis |
| Production | `https://app.<center-domain>` | `https://api.<center-domain>` | `https://api.<center-domain>/api/v1` | Exact production origins; secure cookies; HSTS | Neon paid, warm during training hours; managed Redis |

**Configuration rules.**

1. Only `VITE_*` values are embedded in the browser bundle; they must never contain a secret.
2. `DB_URL`, `DB_DIRECT_URL`, `REDIS_URL`, `AWS_SECRET_ACCESS_KEY`, `MAIL_PASSWORD`, and `GOOGLE_CLIENT_SECRET` exist only in the server environment.
3. `APP_URL` identifies the API origin and `SPA_URL` identifies the SPA origin; both must match the deployed hosts exactly.
4. Although `app.` and `api.` are different origins, they share a registrable domain. CORS allows only the exact SPA origin with `supports_credentials=true`; a wildcard is invalid because credentialed requests are required.
5. `php artisan config:cache` must pass in every environment before the API starts.
6. No environment-specific value is committed to the repository; `.env.example` documents every key with a placeholder.

#### 25.14.7 Connection Health and Failure Behavior

| Component | Liveness or readiness check | Failure behavior | Recovery |
|---|---|---|---|
| API | `GET /healthz` returns `200` without touching dependencies | Host restarts the process | Automatic |
| Database | `/readyz` runs `select 1` on `DB_URL` | One 300 ms retry, then `503 SERVICE_UNAVAILABLE`; wake toast after 2.5 s | Neon wakes; pooled connection recovers |
| Redis | `/readyz` pings Redis | Sessions fail closed; cache may bypass to PostgreSQL; queue retries | Redis reconnects and persistence replays |
| Object storage | `/readyz` checks bucket access | Upload or download returns a specific error; no metadata commit | Retry queue; lifecycle cleanup |
| CSRF or session | Login and write tests | `419` refreshes once; `401` re-authenticates | User signs in again |
| Migration | Deploy job runs against `DB_DIRECT_URL` | Deployment stops before the API switch | Fix the migration or restore the branch |
| Queue | Depth and failed-job metrics | Business action stays committed; notification retries | Replay after the fix |

Readiness must be green before traffic is shifted in staging or production. A read-only or partially connected API is not considered ready.

#### 25.14.8 Connection Acceptance Criteria

| ID | Given | When | Then |
|---|---|---|---|
| CONN-AC-01 | A production-like SPA build runs | The bundle is inspected | `VITE_API_URL` resolves to the API origin and no server secret appears in the bundle |
| CONN-AC-02 | The SPA is on `app.<center-domain>` | A credentialed preflight request is sent to `api.<center-domain>` | The exact SPA origin is allowed; a wildcard or mismatched origin is rejected |
| CONN-AC-03 | A user signs in through the SPA | The login sequence completes | The session cookie is `HttpOnly`, `Secure`, and `SameSite=Lax`; `/api/v1/bootstrap` returns role, permissions, and derived states |
| CONN-AC-04 | An authenticated applicant creates an application | The request is processed | The application, audit row, and response commit atomically; the response carries a request ID |
| CONN-AC-05 | The API is configured for runtime traffic | It connects to Neon | The connection uses the pooled host, `sslmode=require`, and a 10 s timeout; no direct host is used |
| CONN-AC-06 | A migration or backup runs | It connects to Neon | It uses `DB_DIRECT_URL`, not the pooled host |
| CONN-AC-07 | A pooled connection is used | A request attempts session-level `SET`, a temporary table, or an advisory lock | The request fails in review or test; transaction pooling remains safe |
| CONN-AC-08 | Redis is unavailable | A user requests a protected page | The API does not silently authenticate; it fails closed with a clear `503` or session-expired response |
| CONN-AC-09 | A file is uploaded or downloaded | The API handles the request | Bytes never pass through PHP; a policy-checked 5-minute presigned URL is used and expiry is enforced |
| CONN-AC-10 | The API is deployed with the SPA | The connection smoke suite runs | Login, bootstrap, one read, one write, audit read-back, and logout pass against the deployed pair |
| CONN-AC-11 | A list query exceeds 10,000 rows | The endpoint is measured | `EXPLAIN` shows an index scan and p95 stays within the list budget in §26.6 |
| CONN-AC-12 | An API response fails | The SPA receives it | The error code, message, field errors, and request ID render through the shared error envelope without a raw stack trace |

**Traceability.** CONN-AC-01, CONN-AC-02, CONN-AC-03, CONN-AC-05, CONN-AC-06, CONN-AC-07, CONN-AC-08, CONN-AC-10, and CONN-AC-12 are verified at GATE-02 after the walking skeleton. CONN-AC-10 uses the first authenticated write available in Phase 1. CONN-AC-04 and CONN-AC-09 are verified at GATE-03, when the application and file pipelines exist. CONN-AC-11 is verified at GATE-04 with the performance pass. These criteria do not change any FR, BR, or P-ID.

---

## 26. Database on Neon (PostgreSQL)

### 26.1 Platform Facts

| Fact | Value | Implication |
|---|---|---|
| Engine | PostgreSQL 17-compatible serverless Postgres | Laravel `pgsql` driver; no Supabase-specific extensions required |
| Free plan compute | 100 CU-hours per project per month | Development, CI, and staging only; alert at 70% and 90% |
| Free plan storage | 1 GB per project | Synthetic data only; no production copies |
| Scale-to-zero | Compute suspends after 5 minutes idle and wakes in a few hundred milliseconds | First request after idle may add latency; see 26.4 |
| File storage | Neon stores no files | All files use private S3-compatible object storage |
| Connection model | Pooled and direct connection strings | Pooled for the app, direct for migrations, dumps, and lock-sensitive jobs |
| Restore | Point-in-time restore within the plan window; branch restore | Supplemented by a 35-day daily `pg_dump` |
| Branching | Copy-on-write branches from a parent | Schema-only branches for CI; no production data in non-production branches |
| Encryption | TLS in transit; AES-256 at rest | `sslmode=require` on every connection |

*Source: Neon documentation, checked 25 November 2026. Plan limits and restore windows are re-checked at each quarterly governance review and before contract renewal.*

### 26.2 Environments and Plans

| Environment | Neon plan | Data | Branch policy | Scale-to-zero | Purpose |
|---|---|---|---|---|---|
| Local | Free | Synthetic only | Personal branch from `main` schema | Yes, 5 minutes | Development |
| CI | Free | Synthetic fixtures | Ephemeral branch per pipeline; deleted after 24 hours | Yes | Tests and migration checks |
| Staging | Free | Masked or synthetic | `staging` branch; schema-only refresh weekly | Yes | UAT, accessibility, migration rehearsal |
| Production | Paid | Real learner data | `main`; no direct developer access | No; minimum 0.25 CU warm | Live service |

Production runs on a paid plan to avoid scale-to-zero during enrollment hours and to obtain the longer restore window. Development, CI, and staging use Free projects or branches. A production branch is never used as a test target.

### 26.3 Connections

| Consumer | Connection string | Pooling | Timeout | Retry | Notes |
|---|---|---|---|---|---|
| Laravel API | `DB_URL` with `-pooler` host | PgBouncer transaction pooling | 10 s connect; 30 s statement | One retry after 300 ms | `PDO::ATTR_EMULATE_PREPARES=false`; no session-level `SET` |
| Queue worker | `DB_URL` pooled | Transaction pooling | 10 s connect | One retry | Long jobs use chunked queries; no idle transaction |
| Scheduler | `DB_URL` pooled | Transaction pooling | 10 s connect | One retry | `withoutOverlapping()` uses Redis, not PostgreSQL advisory locks |
| Migrations | `DB_DIRECT_URL` | Direct | 30 s | No retry | `php artisan migrate --force` |
| `pg_dump` | `DB_DIRECT_URL` | Direct | 60 s | One retry | Runs from a dedicated backup job, not the API |
| Lock-sensitive maintenance | `DB_DIRECT_URL` | Direct | 30 s | No retry | Explicit `lockForUpdate()` transactions use the direct connection only when the job is not request-bound |

Every DSN includes `sslmode=require`. Pool size is 10 connections per API instance and 5 per worker; alert when pool wait exceeds 100 ms for 5 minutes. The application never uses `SET search_path`, temporary tables, or session-level advisory locks on a pooled connection. The complete SPA → API → Neon connection matrix and its CONN-AC tests are defined in §25.14.

### 26.4 Scale-to-Zero Rules

| Rule | Requirement | Reason |
|---|---|---|
| Sessions | Redis, never PostgreSQL | A database wake must not log users out or add 500–800 ms to every request |
| Cache | Redis | Avoid a database round trip for catalog and dashboard reads |
| Queues | Redis | Workers must not hold a pooled database connection while idle |
| Keep-alive | No synthetic ping or cron whose only purpose is to keep Neon awake | Wastes CU-hours and defeats scale-to-zero |
| Scheduler on Free | Minimum 5-minute interval; batch non-urgent jobs | Each wake consumes compute |
| Production | Paid plan with a warm minimum during 08:00–18:00 Asia/Manila on training days | Enrollment and attendance cannot absorb a cold start |
| Wake UX | If a request exceeds 2.5 s because of a cold start, show the “service is waking” toast after 2.5 s and retry once at 3 s | Prevents a dead spinner |
| Connection retry | One retry after 300 ms on connection failure; then 503 `SERVICE_UNAVAILABLE` | Bounded recovery without a retry storm |

### 26.5 Schema Conventions

| Convention | Rule | Example |
|---|---|---|
| Primary keys | `bigint` identity internally; `uuid` public identifier where enumeration is a risk | `applications.public_id uuid unique` |
| Timestamps | `timestamptz` in UTC; `created_at`, `updated_at`; no `timestamp without time zone` | `applied_at timestamptz not null` |
| Flexible payloads | `jsonb` with a `CHECK` constraint on shape and size | `marked_fields jsonb not null default '{}'::jsonb` |
| Enumerations | PostgreSQL `CHECK` constraint or lookup table; no free-text status | `status in ('pending','queued','approved','declined')` |
| Case-insensitive uniqueness | Unique index on `lower(column)` | `create unique index users_email_lower_unique on users (lower(email))` |
| Search | `pg_trgm` extension; GIN index on the searchable column | `create index programs_name_trgm on programs using gin (program_name gin_trgm_ops)` |
| Percentages | `numeric(5,2)` with `CHECK (value between 0 and 100)` | `overall_percentage numeric(5,2)` |
| Money | `numeric(12,2)`; Philippine peso; no floating point | `monthly_income numeric(12,2)` |
| Audit | Append-only table; `REVOKE UPDATE, DELETE`; trigger rejects mutation | `audit_logs` |
| Soft delete | Only where policy allows restore; `deleted_at timestamptz`; partial unique indexes exclude deleted rows | Documents and programs |
| Foreign keys | `ON DELETE RESTRICT` for learner records; `ON DELETE CASCADE` only for owned child rows | `ticket_responses.ticket_id` cascade |
| Naming | `snake_case`, plural tables, `{table}_{columns}_{type}` index names | `attendance_training_student_date_unique` |

### 26.6 Index Plan

Every entity in 15.3 has at least one access-path index. Indexes are created concurrently in production where PostgreSQL allows it; each index is justified by a named query.

| Entity / table | Index | Type | Query that justifies it |
|---|---|---|---|
| `Applicant` / `users` | `users_email_lower_unique` | Unique B-tree on `lower(email)` | Login and duplicate-email check |
| `Applicant` / `users` | `users_username_lower_unique` | Unique B-tree on `lower(username)` | Login and registration duplicate check |
| `Applicant` / `users` | `users_role_status_idx` | B-tree `(role, status)` | Admin account list and inactive-account guard |
| `Learner_Profile` / `learner_profiles` | `learner_profiles_user_id_unique` | Unique B-tree | One profile per user; dashboard lookup |
| `Learner_Profile` | `learner_profiles_name_trgm` | GIN trigram `(last_name \|\| ' ' \|\| first_name)` | Applicant and DMS name search |
| `Programs` / `programs` | `programs_active_name_idx` | B-tree `(is_active, program_name)` | Public catalog ordered by name |
| `Programs` | `programs_name_trgm` | GIN trigram `(program_name)` | Catalog search |
| `ProgramImage` / `program_images` | `program_images_program_sort_idx` | B-tree `(program_id, sort_order)` | Program gallery order |
| `ProgramApplication` / `program_applications` | `program_applications_applicant_program_unique` | Unique B-tree `(applicant_id, program_id)` | Duplicate application and slot count |
| `ProgramApplication` | `program_applications_status_applied_idx` | B-tree `(status, applied_at desc)` | Applicant queue default sort |
| `ProgramApplication` | `program_applications_program_status_idx` | B-tree `(program_id, status)` | Program-scoped review counts |
| `ApprovedApplicant` / `approved_applicants` | `approved_applicants_applicant_program_unique` | Unique B-tree | One enrollment per applicant and program |
| `ApprovedApplicant` | `approved_applicants_program_batch_status_idx` | B-tree `(program_id, batch_number, status)` | Trainer masterlist |
| `ApplicantPasser` / `applicant_passers` | `applicant_passers_applicant_program_unique` | Unique B-tree | One passer record per pair |
| `ApplicantPasser` | `applicant_passers_completion_date_idx` | B-tree `(completion_date desc)` | Passer and employment reports |
| `WalkInApplication` / `walkin_applications` | `walkin_applications_applicant_program_unique` | Unique B-tree | Duplicate walk-in check |
| `WalkInApplication` | `walkin_applications_queue_number_idx` | B-tree `(queue_number)` | Queue lookup and print slip |
| `ApprovedWalkIn` / `approved_walkins` | `approved_walkins_applicant_program_unique` | Unique B-tree | One approved walk-in per pair |
| `ApprovedWalkIn` | `approved_walkins_program_batch_status_idx` | B-tree `(program_id, batch_number, status)` | Masterlist union query |
| `WalkInPasser` / `walkin_passers` | `walkin_passers_applicant_program_unique` | Unique B-tree | One walk-in passer per pair |
| `WalkInPasser` | `walkin_passers_completion_date_idx` | B-tree `(completion_date desc)` | Completion reports |
| `Training` / `trainings` | `trainings_trainer_start_idx` | B-tree `(trainer_id, start_date desc)` | Trainer schedule |
| `Training` | `trainings_program_batch_semester_start_idx` | B-tree `(program_id, batch_number, semester, start_date)` | Learner schedule and report range |
| `Attendance` / `attendance` | `attendance_training_student_date_unique` | Unique B-tree `(training_id, student_id, attendance_date)` | Idempotent attendance upsert |
| `Attendance` | `attendance_student_date_idx` | B-tree `(student_id, attendance_date desc)` | Learner attendance history and totals |
| `Task` / `tasks` | `tasks_task_id_unique` | Unique B-tree | Task lookup |
| `Task` | `tasks_created_by_created_at_idx` | B-tree `(created_by, created_at desc)` | Trainer task list |
| `TaskCompletion` / `task_completions` | `task_completions_task_student_unique` | Unique B-tree | One completion per task and learner |
| `TaskCompletion` | `task_completions_student_completed_idx` | B-tree `(student_id, is_completed)` | Learner progress |
| `Notification` / `notifications` | `notifications_recipient_read_created_idx` | B-tree `(recipient_id, read_at, created_at desc)` | Notification center and unread count |
| `Notification` | `notifications_dedupe_unique` | Unique B-tree `(recipient_id, type, dedupe_key)` | Reminder deduplication |
| `SavedJobMatch` / `saved_job_matches` | `saved_job_matches_user_url_unique` | Unique B-tree `(user_id, job_url_hash)` | Save once per user and URL |
| `SavedJobMatch` | `saved_job_matches_user_saved_idx` | B-tree `(user_id, saved_at desc)` | Saved jobs list |
| `DMSReview` / `dms_reviews` | `dms_reviews_application_unique` | Unique B-tree `(application_type, application_id)` | One review per application |
| `DMSReview` | `dms_reviews_status_reviewed_idx` | B-tree `(status, reviewed_at desc)` | DMS queue |
| `DMSApproval` / `dms_approvals` | `dms_approvals_review_unique` | Unique B-tree `(dms_review_id)` | One approval per review |
| `DMSApproval` | `dms_approvals_approved_at_idx` | B-tree `(approved_at desc)` | Approval audit and reports |
| `DocumentCategory` / `document_categories` | `document_categories_name_type_unique` | Unique B-tree `(name, category_type)` | Category picker |
| `ManualDocument` / `manual_documents` | `manual_documents_program_status_idx` | B-tree `(program_id, status)` | Learner and trainer document list |
| `ManualDocument` | `manual_documents_title_trgm` | GIN trigram `(title)` | Document search |
| `PolicyDocument` / `policy_documents` | `policy_documents_program_status_idx` | B-tree `(program_id, status)` | Policy list |
| `PolicyDocument` | `policy_documents_effective_expiry_idx` | B-tree `(effective_date, expiry_date)` | Expiry reminders and archive candidates |
| `LMSTC_Documents` / `lmstc_documents` | `lmstc_documents_program_status_idx` | B-tree `(program_id, status)` | Repository list |
| `LMSTC_Documents` | `lmstc_documents_document_type_idx` | B-tree `(document_type)` | Type filter |
| `LMSTC_Documents` | `lmstc_documents_title_trgm` | GIN trigram `(document_name)` | Repository search |
| `DocumentAuditLog` / `document_audit_logs` | `document_audit_logs_document_idx` | B-tree `(document_type, document_id, performed_at desc)` | Document history |
| `DocumentAuditLog` | `document_audit_logs_actor_performed_idx` | B-tree `(performed_by, performed_at desc)` | Actor audit |
| `ApplicantCompetencies` / `applicant_competencies` | `applicant_competencies_applicant_program_unique` | Unique B-tree | One competency record per pair |
| `ApplicantCompetencies` | `applicant_competencies_updated_at_idx` | B-tree `(updated_at desc)` | Stale-competency report |
| `SupportTicket` / `support_tickets` | `support_tickets_ticket_id_unique` | Unique B-tree | Ticket lookup by public ID |
| `SupportTicket` | `support_tickets_status_priority_created_idx` | B-tree `(status, priority, created_at desc)` | Ticket queue |
| `SupportTicket` | `support_tickets_requester_created_idx` | B-tree `(created_by, created_at desc)` | Requester ticket list |
| `TicketResponse` / `ticket_responses` | `ticket_responses_ticket_created_idx` | B-tree `(ticket_id, created_at)` | Conversation order |
| `AdminPermission` / `admin_permissions` | `admin_permissions_user_unique` | Unique B-tree `(user_id)` | One permission record per admin |
| `AdminActivity` / `admin_activities` | `admin_activities_user_created_idx` | B-tree `(user_id, created_at desc)` | Activity log |
| `AdminActivity` | `admin_activities_action_created_idx` | B-tree `(action, created_at desc)` | Security review |
| `BatchCycle` / `batch_cycles` | `batch_cycles_active_unique` | Partial unique B-tree `(is_active) where is_active` | One active cycle |
| `BatchCycle` | `batch_cycles_state_idx` | B-tree `(cycle_state, current_batch)` | Dashboard and enrollment guard |
| `Event` / `events` | `events_category_status_start_idx` | B-tree `(category, status, start_date)` | Public event list and open-window check |
| `Event` | `events_batch_semester_idx` | B-tree `(batch_number, trimester)` | Batch and semester filters |
| `Event` | `events_batch_activated_idx` | Partial B-tree `(batch_activated) where batch_activated = false` | Activation scan |
| `ActiveSemesterSettings` / `active_semester_settings` | `active_semester_settings_trainer_unique` | Unique B-tree `(trainer_id)` | Legacy one-per-trainer lookup |
| `TrainerProgramSemesterSetting` / `trainer_program_semester_settings` | `trainer_program_semester_unique` | Unique B-tree `(trainer_id, program_id)` | One setting per trainer and program |
| `TrainerProgramSemesterSetting` | `trainer_program_semester_status_idx` | B-tree `(status, active_semester)` | Batch completion matrix |
| `TrainerProfile` / `trainer_profiles` | `trainer_profiles_user_unique` | Unique B-tree `(user_id)` | One profile per trainer |
| `StaffMember` / `staff_members` | `staff_members_published_sort_idx` | B-tree `(is_published, sort_order)` | Public staff display |
| `JobPost` / `job_posts` | `job_posts_status_posted_idx` | B-tree `(status, posted_at desc)` | Internal job list |
| `JobPost` | `job_posts_program_status_idx` | B-tree `(program_id, status)` | Program-scoped job matching |
| `JobPost` | `job_posts_title_trgm` | GIN trigram `(job_title)` | Job search |
| `EmployerProfile` / `employer_profiles` | `employer_profiles_user_unique` | Unique B-tree `(user_id)` | Phase 2 account lookup |
| `roles`, `permissions`, `model_has_roles`, `model_has_permissions` | spatie default indexes plus `model_has_roles_model_type_model_id_index` | B-tree | Authorization checks and permission-cache rebuild |
| `audit_logs` | `audit_logs_actor_created_idx` | B-tree `(actor_id, created_at desc)` | Actor audit |
| `audit_logs` | `audit_logs_target_idx` | B-tree `(target_type, target_id, created_at desc)` | Record history |
| `audit_logs` | `audit_logs_created_brin` | BRIN `(created_at)` | Retention scan and date-range export |
| `idempotency_keys` | `idempotency_keys_user_key_unique` | Unique B-tree `(user_id, key)` | Duplicate write suppression |
| `idempotency_keys` | `idempotency_keys_expires_at_idx` | B-tree `(expires_at)` | Daily purge |

### 26.7 Migration from Supabase and Django

| Step | Activity | Owner | Validation |
|---|---|---|---|
| 1 | Freeze legacy writes; put Django into read-only mode; record freeze timestamp | Coordinator | Freeze notice sent; write failures zero |
| 2 | Export the Supabase schema and data with `pg_dump --format=custom --no-owner --no-acl` | Technical owner | Dump checksum recorded |
| 3 | Restore the dump into a Neon migration branch | Technical owner | Row counts per table match the source |
| 4 | Run Laravel migrations in order; map legacy table and column names to the 15.3 entities | Technical owner | `php artisan migrate --force` exits 0; schema diff reviewed |
| 5 | Normalize statuses, timestamps to `timestamptz`, JSON strings to `jsonb`, and boolean flags to `CHECK` constraints | Technical owner | Exception report has zero unhandled rows |
| 6 | Copy files from Supabase Storage to the private S3 bucket with SHA-256 checksum verification; rewrite stored paths | Technical owner | 100% checksum match; zero missing objects |
| 7 | Migrate passwords: keep the legacy hash in `password_legacy`; `LegacyDjangoHasher` verifies on first login, then writes an Argon2id hash and clears the legacy column | Technical owner | 20 fixture hashes verify; rehash count equals login count |
| 8 | Reconcile counts: applicants, applications, approved records, passers, attendance, documents, and audit rows | Data owner | 100% count match; 5% sample review |
| 9 | Run parallel read-only verification against Django for 14 days | Technical owner | Zero unexplained differences |
| 10 | Cut over: point the SPA and API to Neon production; keep Django read-only for 14 days | Technical owner | Smoke test passes; rollback window open |
| 11 | Decommission Django and Supabase only after the rollback window and DPO approval | Coordinator and DPO | Decommission record signed |

**Rollback.** While Django remains read-only, rollback is a DNS and configuration switch back to Django plus restoration of any records created in Laravel through a documented export. After the read-only window closes, rollback uses Neon point-in-time restore plus the daily `pg_dump`. The legacy password column is retained until 100% of active users have logged in or 90 days have passed, whichever is later.

### 26.8 Branching

| Branch type | Parent | Data | Lifetime | Use |
|---|---|---|---|---|
| `main` | None | Production | Permanent | Production only |
| `staging` | `main` | Schema-only, then masked synthetic seed | Permanent | UAT and rehearsals |
| `ci/<pipeline-id>` | `main` | Schema-only plus fixtures | 24 hours | Automated tests |
| `dev/<name>` | `main` | Schema-only plus fixtures | 30 days | Developer work |
| `restore/<timestamp>` | Backup or PITR | Production copy | 7 days | Restore drill and incident recovery |

No development, staging, or CI branch contains production personal data. A schema-only branch copies the schema, not the rows. A restore branch is access-controlled to the technical owner and DPO delegate and is deleted after the drill.

### 26.9 Backup and Restore

| Control | Requirement | Verification |
|---|---|---|
| Daily logical backup | `pg_dump --format=custom` at 01:00 Asia/Manila; encrypted with AES-256; stored in S3 with 35-day retention | Backup report; restore test |
| Point-in-time restore | Neon PITR within the plan window; documented RPO ≤15 minutes on the paid plan | Quarterly restore drill |
| Restore target | Isolated Neon branch; never overwrite production during a drill | Drill record |
| Restore test | Quarterly restore of the previous day’s dump and a 1-hour PITR window | Row-count and checksum match |
| RPO | ≤15 minutes with PITR; ≤24 hours with `pg_dump` only | Backup report |
| RTO | ≤4 business hours for a full restore; ≤1 hour for a single-record repair | Drill timing |
| Access | Technical owner and DPO delegate only; MFA on the Neon account | Access review |
| Audit | Record who restored, when, why, source timestamp, and verification result | Restore log |

### 26.10 Environment Variables

| Variable | Scope | Secret | Example / rule |
|---|---|---|---|
| `APP_ENV` | API | No | `production`, `staging`, `local` |
| `APP_KEY` | API | Yes | 32-byte base64; rotated only with re-encryption plan |
| `APP_URL` | API | No | `https://api.<center-domain>` |
| `SPA_URL` | API | No | `https://app.<center-domain>` |
| `SANCTUM_STATEFUL_DOMAINS` | API | No | `app.<center-domain>`; `localhost:5173` local only |
| `SESSION_DOMAIN` | API | No | `.<center-domain>` |
| `SESSION_DRIVER` | API | No | `redis` |
| `SESSION_SECURE_COOKIE` | API | No | `true` outside local |
| `DB_URL` | API, worker | Yes | Pooled Neon DSN with `sslmode=require` |
| `DB_DIRECT_URL` | Migrations, backup | Yes | Direct Neon DSN with `sslmode=require` |
| `DB_CONNECT_TIMEOUT` | API | No | `10` seconds |
| `REDIS_URL` | API, worker | Yes | `rediss://` with TLS |
| `CACHE_STORE` | API | No | `redis` |
| `QUEUE_CONNECTION` | API, worker | No | `redis` |
| `AWS_ACCESS_KEY_ID` | API, worker | Yes | Least-privilege bucket user |
| `AWS_SECRET_ACCESS_KEY` | API, worker | Yes | Least-privilege bucket user |
| `AWS_BUCKET` | API, worker | No | Private bucket name |
| `AWS_ENDPOINT` | API, worker | No | S3-compatible endpoint |
| `AWS_REGION` | API, worker | No | `ap-southeast-1` |
| `AWS_USE_PATH_STYLE_ENDPOINT` | API, worker | No | `true` only if the provider requires it |
| `MAIL_MAILER` | API, worker | No | `smtp` |
| `MAIL_HOST` | API, worker | No | `smtp.gmail.com` |
| `MAIL_USERNAME` | API, worker | Yes | Center Gmail account |
| `MAIL_PASSWORD` | API, worker | Yes | Gmail app password |
| `GOOGLE_CLIENT_ID` | API | No | OAuth client |
| `GOOGLE_CLIENT_SECRET` | API | Yes | OAuth client secret |
| `GOOGLE_REDIRECT_URI` | API | No | `https://api.<center-domain>/api/v1/auth/google/callback` |
| `PHILJOBNET_BASE_URL` | API, worker | No | Public base URL |
| `VITE_API_URL` | SPA build | No | `https://api.<center-domain>/api/v1` |
| `VITE_APP_ENV` | SPA build | No | `production`, `staging`, `local` |

No secret is prefixed with `VITE_`; Vite embeds those values in the public bundle.

### 26.11 Neon Acceptance Criteria

| ID | Given | When | Then |
|---|---|---|---|
| NEON-AC-01 | A production-like environment has been idle for 6 minutes | The first API request arrives | The request completes within 2.5 s; if it exceeds 2.5 s, the wake toast appears and one retry runs at 3 s |
| NEON-AC-02 | The API is configured with `DB_URL` | It opens a connection | The connection uses the pooled host, `sslmode=require`, and a 10 s connect timeout |
| NEON-AC-03 | A migration is ready | `php artisan migrate --force` runs | It uses `DB_DIRECT_URL`, not the pooled host, and exits 0 |
| NEON-AC-04 | A CI pipeline starts | The test database is provisioned | It uses a schema-only Neon branch with synthetic fixtures; no production row is present |
| NEON-AC-05 | A backup is 24 hours old | A restore drill runs | The dump restores to an isolated branch; row counts and checksums match |
| NEON-AC-06 | A user has a legacy Django password hash | The user logs in for the first time | The hash verifies, an Argon2id hash replaces it, and the legacy column is cleared |
| NEON-AC-07 | A table exceeds 10,000 rows | A user-facing list query runs | `EXPLAIN` shows an index scan, not a sequential scan |

**Document status:** Draft 1.1.1 complete for stakeholder review, including the §25.14 connection contract. The next action is to resolve OQ-01, OQ-02, OQ-05, OQ-17, OQ-18, OQ-24, and OQ-25 before the Phase 1 security gate, and to record the v1.1 conflict decisions in Section 22.6.

---

*End of PRD-DLL-LMSTC-001.*
