# InfraPulse: Software Requirements Specification

| Field | Value |
|---|---|
| Document | Software Requirements Specification (SRS) |
| Product | InfraPulse: Civic Infrastructure Management System |
| Version | **0.5.1 — Final Baseline Candidate. Awaiting formal project-owner sign-off.** |
| Date | 2026-12-04 |
| Status | **Final baseline candidate.** Not formally approved; sign-off must come from the project owner. No earlier SRS version has been formally approved either (Appendix B, *Attribution*). Nothing described here has been implemented, installed or scaffolded. |
| Revision record | [reviews/SRS-REVISION-CHANGELOG.md](reviews/SRS-REVISION-CHANGELOG.md) |
| Decision status | Every question in [Appendix A](#appendix-a-open-questions-register) is **Resolved** or recorded as an **External dependency** (section 2.7). No design question is left open. |
| Architecture decisions | [architecture/ARCHITECTURE-DECISIONS.md](architecture/ARCHITECTURE-DECISIONS.md) (`ADR-nnn`, validation items `V-nn`) |
| Structure | Loosely follows ISO/IEC/IEEE 29148 |
| Context | HCL .NET Full Stack training capstone (solo project) |

> **Reading note.** This document says what the system *shall* do. It does not describe implemented functionality. Implementation status is tracked separately in [TRACEABILITY.md](TRACEABILITY.md).

---

## Table of contents

1. [Introduction](#1-introduction)
2. [Overall description](#2-overall-description)
3. [Functional requirements](#3-functional-requirements)
4. [Lifecycle specification](#4-lifecycle-specification)
5. [Business rules catalogue](#5-business-rules-catalogue)
6. [Authorization matrix](#6-authorization-matrix)
7. [Data requirements](#7-data-requirements)
8. [External interfaces](#8-external-interfaces)
9. [Non-functional requirements](#9-non-functional-requirements)
10. [Out of scope and future extensions](#10-out-of-scope-and-future-extensions)
11. [Traceability](#11-traceability)
12. [Appendices](#12-appendices): open questions, decision register, change history

---

## 1. Introduction

### 1.1 Purpose

This SRS defines the functional and non-functional requirements of InfraPulse. It is the baseline for architecture, database design, API contracts, test design and acceptance. It also anchors the traceability between product requirements and the 22 HCL training modules.

### 1.2 Scope

InfraPulse is a web platform where **citizens** report public infrastructure problems (potholes, broken streetlights, drainage blockages and so on) and municipal **officers** verify, prioritise, assign, track and close them. **Field workers** carry out the work and record it, and **administrators** manage master data and user accounts.

The release in scope (v1) consists of:

- An ASP.NET Core Web API (the system of record).
- An Angular single-page application for all four roles.
- An ASP.NET Core MVC/Razor **Operations Portal** (`backend/InfraPulse.Portal`) for officers and administrators: a real v1 product component that reuses the same Core services (ADR-004).
- A SQL Server database.
- Supporting syllabus projects (console demos, JavaScript labs, architecture labs). These are outside the product's functional scope but inside the repository scope.

**Release boundary (DEC-60, NFR-DEP-006).** v1 is a **capstone and demonstration release, not a production municipal service**, and must not be presented as production-ready. It serves a single municipality (single tenant). The **whole v1 capstone environment** holds only synthetic or fabricated test data, whatever its source: fixture-pack imports, manually registered citizen accounts, manually created staff accounts, issue descriptions, addresses and coordinates, and uploaded photographs and evidence. There is no real citizen onboarding, no real citizen photographs or precise personal locations, no public deployment and no production data-retention claim. **Production is not a supported v1 deployment target:** the Production environment name and configuration (NFR-DEP-001) are illustrative and reserved for future evolution, and Production-specific safeguards (for example the fixture-pack import refusal, BR-40) are defence in depth, not evidence of a production deployment. Preconditions for any future real deployment are listed in NFR-DEP-007 (ADR-039).

### 1.3 Definitions, acronyms and abbreviations

| Term | Meaning |
|---|---|
| Issue | A complaint about public infrastructure, submitted by a citizen. Also called a *complaint*. |
| Complaint number | Human-readable unique identifier in the format `IP-YYYY-NNNNNN`, e.g. `IP-2026-000123` |
| Work assignment | One attempt to have a specific field worker resolve an issue. One issue can have many assignments over its lifetime. |
| Active assignment | An assignment in state Pending, Accepted, InProgress, SubmittedForReview or CompletionRejected |
| Evidence | A photograph attached to an issue: citizen report photo, before-photo or after-photo |
| Issue history | The ordered lifecycle events of an issue, each flagged *public* (citizen-visible) or *internal* |
| Audit log | An accountability record of who changed what, when and why, for administrative and data changes |
| IST calendar date | A date-only value (no time) on the Asia/Kolkata calendar (UTC+05:30, no daylight saving). The IST day runs 00:00:00 to 23:59:59.999 IST. |
| Deadline base date | The IST calendar date the deadline is counted from: the verification date, or the reopen date after a reopen from Resolved (OQ-04 resolved, DEC-44). |
| Target resolution date | A **date-only** IST calendar date by which an issue should be resolved. The issue is due by the **end** of that IST day (BR-15 to BR-17). |
| Overdue | An open issue whose target resolution date is earlier than the current IST calendar date (BR-17) |
| Resolved late | A resolved issue whose final resolution happened on an IST date later than its target resolution date (reporting only) |
| Reopen request | A citizen's request, with a reason, asking an officer to reopen a Resolved or Rejected issue |
| Public event DTO | The citizen-facing projection of an issue history event, containing only allow-listed fields (BR-32) |
| Temporary password | A server-generated one-time credential issued by an administrator, delivered offline, that must be changed at first login (BR-33) |
| Pre-assignment status | The persisted issue status (`Verified` or `Reopened`) that an issue had immediately before the **first** assignment of its current assignment cycle. It is restored if a worker declines (BR-36). |
| Assignment cycle | The period from an issue leaving Verified or Reopened (first assignment) until it is Resolved or returns to Verified or Reopened through a decline. Reassignments stay inside the same cycle. |
| Bootstrap administrator | The first Administrator account, created once from protected configuration when the system has never been provisioned (BR-38) |
| Administrative issue reference | The de-identified issue fields an Administrator may see: complaint number, category, ward, department, status, priority, key dates, overdue flag and the state and staff name of the active assignment. It contains no citizen identity, contact data, free text, address, coordinates or photos (BR-37). |
| Fixture pack | A curated, version-controlled JSON file of fabricated demonstration data shipped with the application; the only source of demo data (BR-40) |
| External dependency | A fact or action outside the project's control that a milestone depends on (section 2.7, `EXT-NN`) |
| Decoded pixel count | Image width × height in pixels after decoding, which determines the memory needed to process it (BR-39) |
| Ward | An administrative area of the municipality |
| PII | Personally identifiable information |
| JWT | JSON Web Token |
| RBAC | Role-based access control |
| SPA | Single-page application |
| UTC / IST | Coordinated Universal Time / Indian Standard Time (Asia/Kolkata) |

### 1.4 Requirement identifier conventions

| Prefix | Meaning |
|---|---|
| `FR-<AREA>-NNN` | Functional requirement. Areas: AUTH, ISS, VER, WRK, LIF, MAP, DSH, ADM, EVD, MVC |
| `NFR-<AREA>-NNN` | Non-functional requirement. Areas: SEC, PRV, PERF, ACC, REL, LOG, MNT, TST, DEP, CMP |
| `BR-NN` | Business rule |
| `IT-NN` / `AT-NN` | Issue transition / assignment transition |
| `DEC-NN` | Agreed decision (Appendix B) |
| `OQ-NN` | Question register entry (Appendix A); all are Resolved or External dependency in v0.5 |
| `EXT-NN` | External dependency (section 2.7) |
| `ADR-NNN` / `V-NN` | Architecture decision / validation item ([ARCHITECTURE-DECISIONS.md](architecture/ARCHITECTURE-DECISIONS.md)) |

**Priority (MoSCoW):** **M** = Must, **S** = Should, **C** = Could. "Won't (v1)" items are listed in section 10.

Acceptance criteria use **Given / When / Then**. Each criterion is labelled `AC-n` within its requirement.

### 1.5 References

- HCL .NET Full Stack training syllabus (22 modules), as captured in the project master brief.
- OWASP Top 10:2025 (product threat-assessment target). OWASP Top 10 (2021) is retained only because HCL Module 20 concepts are named after its categories.
- RFC 7807 / RFC 9457: Problem Details for HTTP APIs.
- WCAG 2.2, Level AA (target; no conformance is claimed without an assessment).
- OpenStreetMap Tile Usage Policy.

---

## 2. Overall description

### 2.1 Product perspective

InfraPulse is a self-contained system built as a **modular layered monolith** (DEC-17).

```mermaid
flowchart LR
    C[Citizen] -->|browser| SPA[Angular SPA]
    O[Officer] -->|browser| SPA
    W[Field Worker] -->|browser| SPA
    A[Administrator] -->|browser| SPA
    O -->|browser| MVC[MVC Operations Portal]
    A -->|browser| MVC
    SPA -->|HTTPS / JSON + JWT| API[InfraPulse Web API]
    MVC -->|in-process Core services| DB
    API --> DB[(SQL Server)]
    API --> FS[(File storage - local disk v1)]
    SPA -->|map tiles| OSM[OpenStreetMap tile servers]
```

The MVC portal reuses the same Core business services and database through the Infrastructure layer. It does not duplicate business rules. Architecture decisions are recorded in [ARCHITECTURE-DECISIONS.md](architecture/ARCHITECTURE-DECISIONS.md) (ADR-001 to ADR-040).

### 2.2 Product functions (summary)

| Module | Summary |
|---|---|
| F1 Identity and access | Registration (citizens), login, JWT and refresh tokens, roles, policies, profile |
| F2 Issue reporting | Complaint submission with category, description, address, ward, optional GPS, photos; citizen history; reopen requests |
| F3 Verification and assignment | Officer review, verify or reject, priority, department, deadline, assign, reassign, reopen |
| F4 Field operations | Worker accepts or declines, starts, logs progress, uploads before/after photos, submits completion; officer approves or rejects |
| F5 Lifecycle and audit | Issue history (public and internal), assignment history, audit logs |
| F6 Location and map | Leaflet/OpenStreetMap location picker and officer issue map |
| F7 Dashboards | Operational KPIs, breakdowns and workload |
| F8 Administration | Categories, departments, wards, users, roles, worker–department links, resolution policies |
| F9 Evidence and export | Authorised photo retrieval, CSV/JSON export, synthetic fixture-pack import, printable summaries |
| F10 MVC portal | Officer search, details and printable report; administrator master-data, account-management and audit pages |
| F11 Engineering | Tests, logging, CI, containers, documentation (mostly NFRs, section 9) |

### 2.3 User classes and characteristics

| Role | Description | How the account is created | Expected technical skill |
|---|---|---|---|
| Citizen | A member of the public reporting problems | Self-registration (BR-22) | Low; mobile browser likely |
| Municipal Officer | Municipal staff who triage and supervise | Created by an administrator | Moderate; desktop |
| Field Worker | Municipal or contracted staff doing the physical work | Created by an administrator | Low to moderate; mobile browser in the field |
| Administrator | System, account and master-data owner. **Not** an operational issue handler, and has no routine access to citizen personal data, precise locations or photos (BR-37). | First account bootstrapped once from protected configuration (BR-38); further admins created by an admin | High |

**Each user holds exactly one role** (BR-21).

### 2.4 Operating environment

- **Server:** ASP.NET Core 10 on .NET 10 (LTS, C# 14) and SQL Server 2025 (Developer Edition locally, native install). Docker Desktop and Testcontainers arrive in M8, Docker Compose in M9 (ADR-035).
- **Client build:** Angular 22, TypeScript 6.0, RxJS 7 (≥ 7.4.0), Node.js 26 LTS, npm. Exact patch versions are pinned on install day from official sources (ADR-017, V-02).
- **Client:** current versions of Chrome, Edge and Firefox, desktop and mobile (NFR-CMP-001).
- **Map tiles:** the public OpenStreetMap tile service, for development and demonstration volumes only.

### 2.5 Design and implementation constraints

| ID | Constraint |
|---|---|
| CON-01 | Technology stack is fixed by the project brief: C#, ASP.NET Core Web API, Identity, JWT, EF Core, SQL Server, Angular, Bootstrap 5, RxJS, xUnit, Moq, Jasmine/Karma, Serilog, Leaflet/OSM, Docker, GitHub Actions, SonarQube. Versions and library choices are recorded in the ADR register (ADR-013 to ADR-033). |
| CON-02 | Architecture is a modular layered monolith: Core, Infrastructure, API, Portal, Tests (ADR-001, ADR-002). No separate Application project, no microservices, no mediator/CQRS framework and no generic repository over EF Core in v1 (ADR-005). |
| CON-03 | All business rules are enforced in the backend Core layer. The frontend may duplicate validation only for user experience. |
| CON-04 | Every concept of the 22 HCL modules must be traceable to code, tests, exercises or documents ([TRACEABILITY.md](TRACEABILITY.md)). |
| CON-05 | Explanatory code comments are written in Hinglish (Roman script). Documentation is in English. |
| CON-06 | Solo developer, two-week sprints, milestone-based delivery M0–M9 (ADR-037). The HCL submission date is an external dependency (EXT-01); no date is invented. |
| CON-07 | The repository stays private and local. No pushes, remote changes or repository-settings changes until ownership is verified (EXT-02, DEC-42, ADR-038). |

### 2.6 Assumptions and dependencies

| ID | Assumption / dependency |
|---|---|
| ASM-01 | The municipality operates in a single time zone, IST (Asia/Kolkata), configured once for the whole system. Instants (timestamps) are stored in UTC. Business dates (target resolution date, deadline base date, report date filters, complaint-number year) are IST calendar dates (section 7.2, DR-03; OQ-10). |
| ASM-07 | In the **controlled capstone environment only**, all records are retained **indefinitely**. No archival, anonymisation or deletion process exists in v1. Because v1 holds only synthetic or fabricated data (NFR-DEP-006), this is not a retention policy for real personal data and makes no production retention claim (section 7.4, NFR-DEP-007). |
| ASM-02 | Wards are a flat list. No polygon boundaries in v1, and citizens choose their ward from a list. |
| ASM-03 | No email or SMS service is available in v1 (DEC-13). Password reset is therefore admin-initiated with offline delivery (DEC-25, BR-33). |
| ASM-04 | Photos are JPEG or PNG taken by phone cameras in their default mode (typically 12 MP, 4000 × 3000 px). No video. Very high-resolution captures above the configured limits (BR-39) are rejected with a message asking the user to use the default camera mode. |
| ASM-05 | Demonstration volume is at most about 10,000 issues, 100 staff users and 5,000 citizens. |
| ASM-06 | OpenStreetMap's public tile service is acceptable at demo volume, with attribution shown. |

### 2.7 External dependencies

These are facts or actions outside the project's control. They are **not** design questions and are not marked complete until they actually happen.

| ID | Dependency | Owner | Target milestone | Effect while pending | Status |
|---|---|---|---|---|---|
| EXT-01 | The HCL final submission date | Project owner (from HCL) | Before M0 sprint planning | Plan by milestones and two-week sprints only; no date is invented (DEC-41) | Pending |
| EXT-02 | Ownership or admin access of the Git remote `origin` | Project owner, with the current repository creator | Before any push or CI run (blocking from M0) | No push, remote or settings change; GitHub Actions, PRs and the project board stay blocked (DEC-42) | Pending |
| EXT-03 | Identity of the human peer reviewer (mentor or fellow trainee) | Project owner | Named by M3; reviews completed by M9 | Peer-review evidence (M22-11) cannot advance; AI and self-review never substitute (DEC-57) | Pending |
| EXT-04 | Visual Studio Community installation, after an environment check and explicit approval | Project owner | By M3 | Visual Studio–specific evidence (M04-04) cannot advance (DEC-58) | Pending |
| EXT-05 | Per-step approval of each tool installation (.NET 10 SDK, dotnet-ef, SQL Server 2025, SSMS, Node.js 26, Angular CLI; see V-03) | Project owner | M0 | No installation, scaffolding or build can happen | Pending |

---

## 3. Functional requirements

Each requirement lists: priority · actor(s) · description · related rules · acceptance criteria.

### 3.1 F1: Identity, authentication and role management (FR-AUTH)

#### FR-AUTH-001: Citizen self-registration · M · Anonymous user
The system shall let an anonymous user register with full name, email, optional mobile number and password. The account always gets the **Citizen** role. Related: BR-22, NFR-SEC-001.
- **AC-1:** **Given** an anonymous user with a unique email and a policy-compliant password, **when** they submit the registration form, **then** a Citizen account is created, the response is `201 Created`, and the user can log in.
- **AC-2:** **Given** an email that already exists, **when** registration is submitted, **then** the response is `409 Conflict` with a ProblemDetails body. The message must not reveal anything beyond "email already registered".
- **AC-3:** **Given** a request body that tries to set a role (e.g. `"role":"Admin"`), **when** it is submitted, **then** the extra field is ignored and the account is still a Citizen.
- **AC-4:** **Given** a password that breaks the policy (NFR-SEC-002), **when** it is submitted, **then** the response is `400 Bad Request` with field-level errors, and the Angular form shows the same rules before submission.

#### FR-AUTH-002: Login · M · All roles
The system shall authenticate with email and password and issue a short-lived JWT access token plus a refresh token. Related: NFR-SEC-003, NFR-SEC-004.
- **AC-1:** **Given** valid credentials for an active user, **when** they log in, **then** the response contains an access token (15-minute lifetime) carrying user id, role and token id claims, and a refresh token is set as an `HttpOnly`, `Secure`, `SameSite=Strict` cookie.
- **AC-2:** **Given** invalid credentials, **when** login is attempted, **then** the response is `401` with a generic message that does not say whether the email or the password was wrong.
- **AC-3:** **Given** a deactivated user (FR-ADM-004), **when** they log in with correct credentials, **then** login is refused with `401` and a security event is logged (NFR-LOG-004).

#### FR-AUTH-003: Refresh-token rotation · M · All roles
The system shall exchange a valid refresh token for a new access token **and** a new refresh token. The old refresh token is revoked.
- **AC-1:** **Given** a valid, unexpired, unrevoked refresh token, **when** `/auth/refresh` is called, **then** a new token pair is issued and the old refresh token is marked revoked and replaced.
- **AC-2:** **Given** a refresh token that has **already been used** (rotated), **when** it is presented again, **then** every refresh token in that token family is revoked, the response is `401`, and a security warning is logged (reuse detection).
- **AC-3:** **Given** an expired refresh token (7-day lifetime), **when** it is presented, **then** the response is `401` and the client is sent to login.

#### FR-AUTH-004: Logout · M · All roles
- **AC-1:** **Given** a logged-in user, **when** they log out, **then** the current refresh token is revoked server-side, the cookie is cleared, and the SPA drops the in-memory access token and goes to the login page.

#### FR-AUTH-005: Account lockout · M · All roles
- **AC-1:** **Given** 5 consecutive failed logins for one account, **when** a 6th attempt is made within 15 minutes, **then** it is refused even with the correct password, and a security event is logged.
- **AC-2:** **Given** a locked account, **when** 15 minutes have passed, **then** login works again.

#### FR-AUTH-006: Role- and policy-based authorization · M · System
Every API endpoint shall require authentication unless explicitly anonymous (register, login, refresh, health). Access is decided by named policies (e.g. `CanVerifyIssues`, `IsAssignedWorker`, `IsIssueOwner`) that combine role and resource ownership. Related: section 6, BR-28.
- **AC-1:** **Given** a request without a valid token, **when** a protected endpoint is called, **then** the response is `401`.
- **AC-2:** **Given** an authenticated user whose role does not allow the action, **when** they call it, **then** the response is `403`.
- **AC-3:** **Given** a citizen asking for **another citizen's** issue, **when** they call `GET /issues/{id}`, **then** the response is `404` (not `403`), so the issue's existence is not revealed.

#### FR-AUTH-007: Profile management · M · All roles
- **AC-1:** **Given** a logged-in user, **when** they update full name or (citizens only) mobile number, **then** the change is saved and returned. Email and role cannot be changed here.
- **AC-2:** **Given** an Officer, Field Worker or Administrator, **when** they view or edit their profile, **then** no phone-number field is offered or accepted. Staff personal phone numbers are not collected in v1 (BR-41).

#### FR-AUTH-008: Change password · M · All roles
- **AC-1:** **Given** the correct current password and a compliant new one, **when** they submit, **then** the password changes and all of the user's refresh tokens are revoked except the current session's.
- **AC-2:** **Given** a user flagged "must change password" (FR-ADM-004, FR-ADM-008), **when** they log in with the temporary password, **then** the issued access token is **restricted**: only `GET /me`, `POST /me/password` and `POST /auth/logout` succeed, every other API call returns `403` with type `password-change-required`, and the SPA sends them to the change-password page.
- **AC-3:** **Given** a restricted session, **when** the user sets a new compliant password that differs from the temporary one, **then** the flag is cleared, **all** existing refresh tokens (including the restricted session's) are revoked, the security stamp is rotated (BR-33), and the user must log in again with the new password.
- **AC-4:** **Given** a temporary password older than its validity period (72 hours; OQ-16 resolved, DEC-54), **when** it is used to log in, **then** login fails with `401` and the user must ask an administrator for a new reset.

#### FR-AUTH-009: SPA authentication behaviour · M · All roles
The Angular app shall attach the access token via an HTTP interceptor, refresh it transparently once on `401`, protect routes with role-aware guards, and keep the access token in memory only.
- **AC-1:** **Given** an expired access token and a valid refresh cookie, **when** an API call returns `401`, **then** the interceptor refreshes once, retries the original request, and the user notices nothing.
- **AC-2:** **Given** simultaneous `401` responses, **when** a refresh is in flight, **then** only **one** refresh call is made and the other requests wait for it.
- **AC-3:** **Given** a Citizen user, **when** they navigate to `/officer/...`, **then** the guard redirects them to their own home page. (The backend still enforces this independently.)

#### FR-AUTH-010: Initial administrator bootstrap · M · System
The system shall create the first Administrator account **exactly once**, from credentials held in protected configuration, and shall never contain a default or hard-coded administrator credential. Related: BR-38, NFR-SEC-012, NFR-SEC-018, DR-11.
- **AC-1:** **Given** a database with **no** `SystemBootstrap` record and **no** user in the Administrator role, **and** the bootstrap settings `Bootstrap:AdminEmail`, `Bootstrap:AdminFullName` and `Bootstrap:AdminInitialPassword` supplied from user-secrets (Development) or environment variables / a secret store (Staging, Production), **when** the application starts, **then** in **one transaction** it creates one active Administrator with that email and name, hashes the password, sets *must change password*, sets `TemporaryPasswordExpiresAt` to now + the temporary-password validity (OQ-16), inserts the single `SystemBootstrap` record (DR-11), writes an AuditLog entry (actor `System`, action `InitialAdministratorProvisioned`, no credential values), and logs an Information event containing only the new user id.
- **AC-2:** **Given** a `SystemBootstrap` record already exists, **when** the application starts (any number of times, with or without bootstrap settings present), **then** no account is created, no password is changed and no token is revoked. Provisioning is skipped.
- **AC-3:** **Given** a `SystemBootstrap` record exists **and** `Bootstrap:AdminInitialPassword` is still configured, **when** the application starts, **then** it logs a Warning "Bootstrap credential is still configured and is ignored; remove it from the secret store", **without** the value, and continues.
- **AC-4:** **Given** no `SystemBootstrap` record but **at least one** Administrator already exists (e.g. created by FR-AUTH-011 recovery), **when** the application starts, **then** it inserts the `SystemBootstrap` record referencing the earliest-created Administrator and creates nothing else.
- **AC-5:** **Given** provisioning is required (AC-1 conditions) but any bootstrap setting is missing, **or** the email is invalid, **or** the password breaks the policy (NFR-SEC-002) or is shorter than 16 characters, **when** the application starts, **then** startup **fails** with an error naming the missing or invalid **setting key**. The value is never printed, and nothing is written to the database.
- **AC-6:** **Given** two application instances starting at the same time against an unprovisioned database, **when** both attempt provisioning, **then** exactly one succeeds. The other's insert of the single-row `SystemBootstrap` record fails on its primary key, its transaction rolls back (no second admin), and it continues as in AC-2.
- **AC-7:** **Given** the bootstrap administrator logs in for the first time with the bootstrap password, **when** the session is issued, **then** it is a restricted session per FR-AUTH-008 AC-2 to AC-4. The bootstrap password cannot be used for anything except changing it. If it expires unused (OQ-16), it is **not** renewed by restarting the application (AC-2); the only path is FR-AUTH-011.
- **AC-8:** **Given** the source tree, **when** inspected (code review and an automated test scanning `appsettings*.json` and source files), **then** no `Bootstrap:AdminInitialPassword` value and no default administrator credential exists anywhere in the repository.

#### FR-AUTH-011: Administrator recovery · M · Operator (outside the application)
For the situation where **no** Administrator can log in (all admin credentials lost or expired), the system shall provide an explicit, offline recovery command and **no** HTTP endpoint, default credential or automatic reset. Related: BR-38, NFR-SEC-018. While at least one Administrator can log in, admin password problems are handled through FR-ADM-008 instead.
- **AC-1:** **Given** an operator with deployment access to the server and its secret store, **when** they run the recovery command (e.g. `InfraPulse.API --recover-admin --email <address> --confirm`) with a **new** one-time password supplied through an environment variable or secret store entry for that run only, **then** the command, in one transaction: resets the password of the named existing Administrator (or, if no Administrator account exists, creates one with that email), sets *must change password* and the temporary-password expiry, revokes all of that account's refresh tokens, rotates its security stamp, and writes an AuditLog entry (actor `System-Recovery`, action `AdministratorRecovered`, operator-supplied reason, no credential value).
- **AC-2:** **Given** the recovery command is run without `--confirm`, without a reason, or without the one-time password source, **when** it executes, **then** it exits with a non-zero code and changes nothing.
- **AC-3:** **Given** the email names an account that exists but is **not** an Administrator, **when** recovery runs, **then** it refuses, changing nothing. Recovery never elevates a non-admin account.
- **AC-4:** **Given** any recovery run, **when** it completes or fails, **then** a security log event is written (outcome, target user id, operator machine name) and the password value appears in no output, log or audit record.
- **AC-5:** **Given** the running web application, **when** any HTTP route is probed, **then** no recovery or bootstrap functionality is reachable over HTTP.

---

### 3.2 F2: Civic issue reporting (FR-ISS)

#### FR-ISS-001: Submit complaint · M · Citizen
The citizen submits category, title (5–120 characters), description (20–2000), address text (5–300), ward, optional latitude/longitude, and 0–5 photos. Related: BR-01, BR-26, FR-ISS-002 to 004.
- **AC-1:** **Given** a logged-in citizen and valid input, **when** they submit, **then** the issue is created in status **Submitted** with `SubmittedAt` (UTC) and a complaint number, the response is `201 Created` with a `Location` header, and a public history event `IssueSubmitted` is recorded.
- **AC-2:** **Given** a request body containing `reporterId`, `status` or `priority`, **when** it is submitted, **then** those fields are ignored. The reporter is always taken from the token, the status is always Submitted, and the priority is empty.
- **AC-3:** **Given** an inactive category or ward, **when** it is submitted, **then** the response is `400` with a field error.
- **AC-4:** **Given** an Officer, Worker or Admin token, **when** `POST /issues` is called, **then** the response is `403`.

#### FR-ISS-002: Complaint number · M · System
- **AC-1:** **Given** any successful submission, **when** the issue is saved, **then** it gets a number `IP-{year of SubmittedAt in IST}-{6-digit zero-padded value from a SQL Server SEQUENCE}` that is unique (enforced by a unique constraint).
- **AC-2:** **Given** two concurrent submissions, **when** both commit, **then** their complaint numbers differ. Gaps in the sequence are acceptable.

#### FR-ISS-003: Report photos · M · Citizen
- **AC-1:** **Given** up to 5 JPEG/PNG files of at most 5 MB each, **when** they are submitted with the complaint, **then** each is validated (NFR-SEC-009) within the image-processing limits (BR-39), **re-encoded with all metadata including EXIF GPS removed** (BR-35, NFR-PRV-004), stored under a server-generated name, and recorded as evidence of type `CitizenReport`.
- **AC-2:** **Given** a file renamed from `.exe` to `.jpg`, **when** it is uploaded, **then** it is rejected because its signature does not match, and nothing is stored.
- **AC-3:** **Given** an issue in **Submitted** status owned by the citizen, **when** they add photos later (total still ≤ 5), **then** the photos are accepted. In any other status the response is `409` (BR-26).

#### FR-ISS-004: Location capture · M · Citizen
- **AC-1:** **Given** a report form, **when** the citizen picks a point on the map (FR-MAP-001) or uses the browser's geolocation, **then** latitude and longitude are filled in. Both are optional, but if one is given the other must be too.
- **AC-2:** **Given** coordinates outside −90..90 / −180..180, or outside the configured municipal bounding box, **when** they are submitted, **then** the response is `400`.

#### FR-ISS-005: My complaints · M · Citizen
- **AC-1:** **Given** a citizen, **when** they open "My complaints", **then** only their own issues are listed, newest first, paged (default 10, maximum 100), filterable by status, showing complaint number, title, category, status and submitted date.

#### FR-ISS-006: Complaint detail (citizen view) · M · Citizen
- **AC-1:** **Given** a citizen's own issue, **when** they open it, **then** they see its details, location, their own report photos and current status. Department and target date are shown once verified (OQ-06 resolved, DEC-46). They **do not** see the worker's identity, work logs, internal remarks, before-photos or completion-rejection details.
- **AC-2:** **Given** an issue whose completion has been **approved by an officer** (assignment Approved), **when** the citizen opens it, **then** the After photos of that approved assignment are visible (BR-10, DEC-24).
- **AC-3:** **Given** After photos on an assignment that is **not** Approved (SubmittedForReview, CompletionRejected, Reassigned, or the issue reopened before approval), **when** the citizen requests the issue or any evidence URL, **then** those photos are neither listed nor downloadable (`404`).

#### FR-ISS-007: Public status timeline · M · Citizen
- **AC-1:** **Given** a citizen's own issue, **when** they view its history, **then** only events whose type is on the public allow-list (section 4.4) are returned, in chronological order, as **public event DTOs** (BR-32): `eventType`, `occurredAt`, a server-generated `message`, and only the parameters allow-listed for that event type.
- **AC-2:** **Given** any public event, **when** its DTO is serialised, **then** it contains no actor id, name or role, no worker identity, no internal remark, no internal reason and **no raw `Details` JSON**. An automated test asserts that the serialised JSON contains only allow-listed property names.
- **AC-3:** **Given** a new event type added to the system without a public mapping, **when** a citizen reads the timeline, **then** that event is excluded (deny by default).

#### FR-ISS-008: Request reopening · M · Citizen
Related: BR-14, DEC-03.
- **AC-1:** **Given** the citizen's own issue in status **Resolved** or **Rejected**, within the reopen window (30 calendar days after it last entered that status, configurable; OQ-03 resolved, DEC-43), with no pending request, **when** they submit a reason (20–1000 characters), **then** a Pending reopen request is created, the public event `ReopenRequested` is recorded, and the issue status **does not change**.
- **AC-2:** **Given** an issue that already has a Pending request, **when** another request is made, **then** the response is `409`. The rule is checked in Core **and** guaranteed by a filtered unique index (one Pending request per issue, DR-08), so two simultaneous requests cannot both succeed: the second insert violates the index and is translated to `409`, not `500`.
- **AC-3:** **Given** an issue in any other status, or outside the window, **when** a request is made, **then** the response is `409` with a ProblemDetails message that explains why.
- **AC-4:** **Given** a citizen creating a request **at the same moment** an officer reopens the issue directly, **when** both commit, **then** they are serialised on the issue (BR-31): either the request commits first (and is then handled by FR-VER-012 AC-3), or the reopen commits first and the request fails with `409` because the issue is no longer Resolved or Rejected. A Pending request can never remain attached to an issue that is no longer Resolved or Rejected.

#### FR-ISS-009: Validation parity · M · System
- **AC-1:** **Given** any field rule in this section, **when** it is broken via the API directly (bypassing Angular), **then** the backend rejects it with `400` and the same rule is present in the Angular form validators.

---

### 3.3 F3: Verification, prioritisation and assignment (FR-VER)

#### FR-VER-001: Officer work queues · M · Officer
- **AC-1:** **Given** an officer, **when** they open the issue list, **then** they can search by complaint number, title or address text, filter by status, category, ward, department, priority, overdue flag and date range, and sort by submitted date, priority or target date. The list is paged.
- **AC-2:** The officer home page shows these queue counts: *Pending verification*, *Needs assignment* (Verified or Reopened, no active assignment), *Needs reassignment* (latest assignment Declined), *Awaiting completion review*, *Pending reopen requests*, *Overdue*.

#### FR-VER-002: Verify issue · M · Officer
Related: IT-02, BR-02, BR-15.
- **AC-1:** **Given** a **Submitted** issue, **when** the officer verifies it with a priority (Low, Medium, High or Critical) and an active department, **then** the status becomes **Verified**, `VerifiedAt` (UTC instant) is set, `DeadlineBaseDate` = the IST calendar date of `VerifiedAt`, `TargetResolutionDate` = `DeadlineBaseDate + ResolutionPeriodDays(priority)` calendar days (BR-15), and the events `IssueVerified` (public) and `PriorityChanged`/`DepartmentChanged` (internal) are recorded.
- **AC-2:** **Given** an issue in any status other than Submitted, **when** verify is called, **then** the response is `409` with type `invalid-transition`.
- **AC-3:** **Given** a High-priority policy of 7 days and verification at **2026-03-10 23:30 IST** (= 18:00 UTC), **when** the target is calculated, **then** `DeadlineBaseDate` = 2026-03-10 and `TargetResolutionDate` = **2026-03-17**. The issue becomes overdue from **2026-03-18 00:00 IST**. (A worked example to be used as a unit test.)

#### FR-VER-003: Reject issue · M · Officer
Related: IT-03, BR-03, DEC-12.
- **AC-1:** **Given** a **Submitted** issue, **when** the officer rejects it with a reason of 10–1000 characters, **then** the status becomes **Rejected** and the public event `IssueRejected` (including the reason) is recorded.
- **AC-2:** **Given** rejection category "Duplicate", **when** the referenced complaint number does not exist or is the same issue, **then** the response is `400`. With a valid reference, the citizen-visible reason includes "Duplicate of IP-…".
- **AC-3:** **Given** an empty or whitespace reason, **when** reject is called, **then** the response is `400`.

#### FR-VER-004: Change priority · M · Officer
Related: BR-16.
- **AC-1:** **Given** an issue in Verified, Reopened, Assigned, InProgress or SubmittedForCompletion, **when** the officer changes its priority with a reason, **then** the priority is updated, `TargetResolutionDate` is recalculated as `DeadlineBaseDate + ResolutionPeriodDays(new priority)` using the **currently active** policy (BR-16), any earlier manual override is replaced (OQ-04), and the internal event `PriorityChanged` (old → new priority, old → new target date, reason) is recorded.
- **AC-2:** **Given** an issue verified on 2026-03-01 as Low (30 days → target 2026-03-31), **when** on 2026-03-20 it is raised to Critical (2 days), **then** the new target is **2026-03-03**, which is already in the past, so the issue is **immediately overdue**. This is the intended consequence of keeping the verification-date baseline (DEC-23).
- **AC-3:** **Given** a priority change whose recalculated target is earlier than today (IST), **when** the officer submits it, **then** the SPA first shows a confirmation ("This change makes the issue overdue immediately: new target {date}"). The API accepts the change without the confirmation step, because the rule is a business consequence, not a validation error, and the response includes `isOverdue = true`.
- **AC-4:** **Given** a priority change, **when** it is saved, **then** issues that were already Resolved or Rejected are not affected (priority changes are not allowed in those states).

#### FR-VER-005: Change department · M · Officer
Related: BR-18.
- **AC-1:** **Given** an issue in Verified or Reopened with **no active assignment**, **when** the department is changed, **then** it is updated and `DepartmentChanged` is recorded.
- **AC-2:** **Given** an issue with an active assignment, **when** a department change is attempted, **then** the response is `409` ("Reassign or wait for the assignment to close first").

#### FR-VER-006: Override target date · S · Officer
Related: BR-15, OQ-08.
- **AC-1:** **Given** a verified, non-closed issue, **when** the officer sets a target date (date-only, IST) no earlier than today's IST date with a reason, **then** it is saved, `IsTargetDateOverridden` is set, and the internal event `TargetDateChanged` is recorded.
- **AC-2:** **Given** a target date earlier than today's IST date, **when** it is submitted, **then** the response is `400`. Officers cannot backdate a deadline, but a priority change can still produce a past date (FR-VER-004 AC-2).

#### FR-VER-007: Assign worker · M · Officer
Related: IT-04, IT-05, AT-01, BR-04 to BR-06, BR-36.
- **AC-1:** **Given** a **Verified** or **Reopened** issue with no active assignment, **when** the officer assigns an active Field Worker who belongs to the issue's department, **then** a WorkAssignment in **Pending** is created, the issue's `PreAssignmentStatus` is set to the status it had (Verified or Reopened) (BR-36), the issue becomes **Assigned**, and `WorkerAssigned` (internal, with worker) plus public "Assigned to field team" are recorded, all in one transaction.
- **AC-2:** **Given** a worker who is not in the issue's department, or is inactive, or is not a Field Worker, **when** assignment is attempted, **then** the response is `400`.
- **AC-3:** **Given** two officers assigning the same issue at the same moment, **when** both submit, **then** exactly one succeeds and the other gets `409` concurrency-conflict (BR-20). The filtered unique index guarantees at most one active assignment (BR-06).
- **AC-4:** **Given** an issue in **Reopened** whose `ReopenCount` > 0, **when** it is assigned, **then** `PreAssignmentStatus` = **Reopened**. **Given** an issue that was reopened from Rejected (Rejected → Submitted, BR-13) and later verified, **when** it is assigned, **then** `PreAssignmentStatus` = **Verified**, even though `ReopenCount` > 0. The value is always the issue's actual status at assignment time, never derived from counters.

#### FR-VER-008: Reassign worker · M · Officer
Related: IT-08, AT-09, BR-09, BR-36, DEC-15.
- **AC-1:** **Given** an issue whose active assignment is Pending, Accepted, InProgress or CompletionRejected, **when** the officer reassigns to another eligible worker with a reason, **then** the old assignment becomes **Reassigned** (end state, kept with all its work logs and evidence), a new **Pending** assignment is created, the issue becomes **Assigned**, `PreAssignmentStatus` is **left unchanged** (BR-36), and `WorkerReassigned` is recorded.
- **AC-2:** **Given** an active assignment in **SubmittedForReview**, **when** reassignment is attempted, **then** the response is `409` (the officer must approve or reject the completion first).
- **AC-3:** **Given** any reassigned issue, **when** its assignment history is viewed, **then** all previous assignments appear with their final state, worker, dates and reasons (BR-29).
- **AC-4:** **Given** an issue Verified → Assigned (worker A) → InProgress, then reassigned to worker B, then reassigned again to worker C, **when** worker C declines the Pending assignment, **then** the issue returns to **Verified** (its `PreAssignmentStatus`), not to InProgress or Assigned, and `PreAssignmentStatus` is cleared (worked example for a unit test, BR-36).

#### FR-VER-009: Needs-reassignment queue · M · Officer
Related: BR-08, DEC-16.
- **AC-1:** **Given** a worker declines an assignment, **when** an officer opens the queue, **then** the issue is listed with the decline reason, worker and date until a new assignment is created.

#### FR-VER-010: Concurrency conflict UX · M · Officer
- **AC-1:** **Given** a stale `rowVersion` on any officer update, **when** it is submitted, **then** the API returns `409` with type `concurrency-conflict`, and the SPA shows "This issue was changed by someone else" with a reload option. No data is silently overwritten.

#### FR-VER-011: Review reopen requests · M · Officer
Related: BR-13, BR-14.
- **AC-1:** **Given** a Pending reopen request, **when** the officer approves it, **then** the request becomes Approved and the issue is reopened per BR-13 (Resolved → Reopened, Rejected → Submitted), recording `ReopenRequestApproved` (public) and `IssueReopened` (public).
- **AC-2:** **Given** a Pending reopen request, **when** the officer declines it with a note (10–1000 characters), **then** the request becomes Declined, the issue status is unchanged, and `ReopenRequestDeclined` (public, with the note) is recorded. The officer UI states that the note is visible to the citizen.
- **AC-3:** **Given** a request that has **already** been approved, declined or superseded, **when** any officer tries to approve or decline it again, **then** the response is `409` (type `invalid-transition`) and nothing changes. Only Pending requests can be reviewed.
- **AC-4:** **Given** two officers reviewing the **same** Pending request at once (one approves, one declines, or both approve), **when** both submit, **then** exactly one succeeds. The other gets `409` (type `concurrency-conflict`) through the request's `RowVersion` (BR-20).
- **AC-5:** **Given** an approval, **when** it is processed, **then** the request update, the issue reopen (with the issue's own `RowVersion` check), `ReopenCount`, and all history events are committed in **one transaction**. If any part fails, none of it is saved (BR-31).

#### FR-VER-012: Reopen directly · M · Officer
- **AC-1:** **Given** an issue in **Resolved** or **Rejected** with **no** Pending reopen request, **when** an officer reopens it with a reason, **then** BR-13 applies, `ReopenCount` increases, and all earlier history, assignments and evidence remain visible.
- **AC-2:** **Given** an issue in any other status, **when** reopen is called, **then** the response is `409`.
- **AC-3:** **Given** an issue in Resolved or Rejected **with** a Pending reopen request, **when** an officer reopens it directly, **then** (OQ-15 resolved, DEC-53) the reopen succeeds and in the **same transaction** the Pending request is closed as **Superseded**, with the public event `ReopenRequestSuperseded` ("Your request was closed because the complaint has been reopened"). No Pending request is left behind.

---

### 3.4 F4: Work assignment and field operations (FR-WRK)

#### FR-WRK-001: Worker dashboard · M · Field Worker
- **AC-1:** **Given** a worker, **when** they open their dashboard, **then** they see **only their own** active assignments grouped by state (New/Pending, Accepted, In progress, Returned/CompletionRejected, Under review), each showing complaint number, category, priority, target date and an overdue badge.

#### FR-WRK-002: Assignment detail · M · Field Worker
- **AC-1:** **Given** the worker's own **active** assignment, **when** they open it, **then** they see the issue description, address, ward, coordinates on a map, citizen report photos, and the work logs and evidence **of that assignment**. They **do not** see the citizen's name, email or phone (OQ-12).
- **AC-2:** **Given** an assignment belonging to another worker, **when** it is requested, **then** the response is `404`.
- **AC-3:** **Given** an issue that had a **previous** assignment held by another worker (reassigned or declined), **when** the current worker views their own assignment, **then** they **do not** see the earlier worker's work logs, before/after photos, remarks or identity (BR-34). Officers can pass on relevant information through their own remarks.

#### FR-WRK-003: Accept assignment · M · Field Worker
Related: AT-02.
- **AC-1:** **Given** the worker's own **Pending** assignment, **when** they accept it, **then** it becomes **Accepted**, `AcceptedAt` is set, the internal event `AssignmentAccepted` is recorded, and the issue stays **Assigned** (DEC-02).

#### FR-WRK-004: Decline assignment · M · Field Worker
Related: AT-03, IT-07, BR-08.
- **AC-1:** **Given** the worker's own **Pending** assignment, **when** they decline with a reason (10–1000 characters), **then** in one transaction the assignment becomes **Declined**, the issue status is set to its persisted `PreAssignmentStatus` (Verified or Reopened) and `PreAssignmentStatus` is cleared (BR-36), the issue appears in the Needs-reassignment queue (FR-VER-009), and `AssignmentDeclined` (internal) is recorded.
- **AC-2:** **Given** an Accepted or later assignment, **when** decline is attempted, **then** the response is `409`. After accepting, only an officer can reassign.
- **AC-3:** **Given** a **Reopened** issue that is assigned, declined, assigned again and declined again, **when** each decline commits, **then** the issue returns to **Reopened** each time.
- **AC-4:** **Given** an issue in Assigned whose `PreAssignmentStatus` is null (data-integrity fault), **when** a decline is attempted, **then** the transaction rolls back, the response is `500` with a correlation id, and an Error is logged. The status is never guessed (the DR-10 CHECK constraint is designed to make this state impossible).

#### FR-WRK-005: Start work · M · Field Worker
Related: AT-04, IT-06.
- **AC-1:** **Given** the worker's own **Accepted** assignment, **when** they start work, **then** the assignment becomes **InProgress**, the **issue becomes InProgress**, and `WorkStarted` (public) is recorded.
- **AC-2:** **Given** a **Pending** assignment, **when** start is attempted, **then** the response is `409` (accept first).

#### FR-WRK-006: Progress update · M · Field Worker
- **AC-1:** **Given** the worker's own **InProgress** assignment, **when** they submit a progress percentage (0–100, not lower than the previous value) and a remark (5–1000 characters), **then** a WorkLog is created, the assignment's `ProgressPercent` is updated, and `ProgressUpdated` (internal) is recorded.

#### FR-WRK-007: Work logs · M · Field Worker
- **AC-1:** **Given** an InProgress assignment, **when** the worker adds a work-log entry (remark, optional hours spent 0.25–24), **then** it is stored with a UTC timestamp and shown in reverse chronological order. Work logs are append-only and cannot be edited or deleted (NFR-REL-003).

#### FR-WRK-008: Before/after photos · M · Field Worker
Related: BR-10.
- **AC-1:** **Given** the worker's own assignment in **Accepted** or **InProgress**, **when** they upload photos tagged **Before** (JPEG/PNG, ≤ 5 MB each), **then** each is validated, metadata-stripped (BR-35) and stored as evidence linked to the issue **and** the assignment, and `EvidenceUploaded` (internal) is recorded.
- **AC-2:** **Given** the worker's own assignment in **InProgress** only, **when** they upload photos tagged **After**, **then** they are accepted as in AC-1.
- **AC-3:** **Given** an **After** upload while the assignment is Accepted (work not started), CompletionRejected (not yet resumed), SubmittedForReview, or any final state, **when** it is attempted, **then** the response is `409` (type `invalid-transition`) and nothing is stored.
- **AC-4:** **Given** a **Before** upload in any state other than Accepted or InProgress, **when** it is attempted, **then** the response is `409`.
- **AC-5:** **Given** an assignment that already holds 10 photos (before + after combined), **when** another upload is attempted, **then** the response is `409`.
- **AC-6:** **Given** stored evidence, **when** any user (worker, officer, admin) tries to delete or replace it, **then** no such operation exists in v1. Evidence is append-only (DR-04).

#### FR-WRK-009: Submit for completion review · M · Field Worker
Related: AT-05, IT-09, BR-10.
- **AC-1:** **Given** the worker's own **InProgress** assignment with **at least one After photo**, **when** they submit with a completion remark, **then** the assignment becomes **SubmittedForReview**, the issue becomes **SubmittedForCompletion**, and `CompletionSubmitted` (public: "Work completed, under review") is recorded.
- **AC-2:** **Given** no After photo on that assignment, **when** submit is attempted, **then** the response is `409` with type `evidence-required`.
- **AC-3:** **Given** an assignment that was **CompletionRejected** and then resumed, **when** the worker resubmits, **then** (OQ-14 resolved, DEC-52) at least one **new** After photo uploaded **after the latest completion rejection** is required. Otherwise the response is `409 evidence-required`.

#### FR-WRK-010: Resume after completion rejection · M · Field Worker
Related: AT-08.
- **AC-1:** **Given** the worker's own **CompletionRejected** assignment, **when** they resume, **then** it returns to **InProgress** and `WorkResumed` (internal) is recorded. The issue is already InProgress (IT-11).

#### FR-WRK-011: Worker assignment history · M · Field Worker
- **AC-1:** **Given** a worker, **when** they open their history, **then** all of their past assignments (Approved, Declined, Reassigned) are listed, paged and read-only.
- **AC-2:** **Given** one of their **own historical** assignments, **when** the worker opens it, **then** they see that assignment's own records: its state timeline, their own work logs, the evidence **they** uploaded, closing reason, and completion-rejection reasons addressed to them. Issue context is limited per OQ-18 (resolved, DEC-56) to complaint number, title, category, ward and address. They never see precise coordinates, citizen report photos, other workers' information or issue progress after their assignment closed.
- **AC-3:** **Given** a historical assignment, **when** the former worker tries any write action (log, upload, submit), **then** the response is `409`. History is read-only.
- **AC-4:** **Given** another worker's assignment on the **same** issue (before or after theirs), **when** the former worker requests its work logs or evidence (by assignment id or evidence id), **then** the response is `404` (BR-34).

#### FR-WRK-012: Approve completion · M · Officer
Related: AT-06, IT-10, BR-11, BR-27.
- **AC-1:** **Given** an assignment in **SubmittedForReview**, **when** an officer approves it, **then** the assignment becomes **Approved**, the issue becomes **Resolved** with `ResolvedAt` set, and `CompletionApproved` (internal) and `IssueResolved` (public) are recorded.
- **AC-2:** **Given** a Field Worker token, **when** approve is called on any assignment, including their own, **then** the response is `403` (BR-11).

#### FR-WRK-013: Reject completion · M · Officer
Related: AT-07, IT-11, BR-12.
- **AC-1:** **Given** an assignment in **SubmittedForReview**, **when** an officer rejects completion with a reason (10–1000 characters), **then** the assignment becomes **CompletionRejected**, the issue returns to **InProgress**, and `CompletionRejected` (internal, with reason) is recorded. The worker sees the reason on their dashboard.

---

### 3.5 F5: Lifecycle and audit history (FR-LIF)

#### FR-LIF-001: Lifecycle events · M · System
- **AC-1:** **Given** any transition in section 4, or any action in the event catalogue (section 4.4), **when** it succeeds, **then** exactly one IssueHistory row per event is written **in the same database transaction** as the state change. If the history write fails, the whole operation rolls back.

#### FR-LIF-002: Public vs internal visibility · M · System
- **AC-1:** **Given** a history query by a Citizen, **when** it executes, **then** only public events are selected **on the server**, and each is converted to a public event DTO by an explicit per-event-type mapper (BR-32). The `IsPublic` flag decides *whether* an event appears. It never decides *which fields* appear, and internal `Details` is never serialised to citizens.
- **AC-2:** **Given** officer and citizen endpoints, **when** they are implemented, **then** they use **different DTO types** (`PublicIssueEventDto` vs `InternalIssueEventDto`). No shared DTO is filtered by role at serialisation time.

#### FR-LIF-003: Full internal timeline · M · Officer
- **AC-1:** **Given** an officer, **when** they view an issue's history, **then** all events (public and internal) are shown with actor name, role, timestamp, old and new values, and reason.

#### FR-LIF-004: Assignment history on the issue · M · Officer
- **AC-1:** **Given** an issue with several assignments, **when** an officer views it, **then** every assignment (current and previous) is listed with worker, state, created, accepted, started, submitted and closed timestamps, closing reason, and links to its work logs and evidence.
- **AC-2:** **Given** an Administrator token, **when** issue history or assignment history is requested, **then** the response is `403` (BR-37).

#### FR-LIF-005: Audit logs · M · System
- **AC-1:** **Given** any administrative change (user create/activate/deactivate, role change, password reset, master-data create/update/deactivate, resolution-policy change, worker–department change, demo import), **when** it succeeds, **then** an AuditLog row records the actor, action, entity type, entity id, changed fields with old and new values (secrets and password hashes **excluded**), reason (if any), UTC timestamp and correlation id.
- **AC-2:** **Given** an administrator, **when** they query audit logs filtered by date range, actor, entity type or action, **then** results are paged.

#### FR-LIF-006: Immutability · M · System
- **AC-1:** **Given** any API or portal user, **when** they try to change or delete IssueHistory, AuditLogs or WorkLogs, **then** no endpoint allows it. The application data layer exposes insert-only operations for these tables.

#### FR-LIF-007: Overdue flag · M · System
Related: BR-17.
- **AC-1:** **Given** an issue in any open status (not Resolved, not Rejected) whose `TargetResolutionDate` is **earlier than the current IST calendar date**, **when** any list, dashboard or detail is produced, **then** it is flagged overdue. The flag is computed at query time from the injected clock, never stored as stale data.
- **AC-2:** **Given** an open issue with target date 2026-03-17, **when** evaluated at 2026-03-17 23:59 IST, **then** it is **not** overdue. **When** evaluated at 2026-03-18 00:00 IST (= 2026-03-17 18:30 UTC), **then** it **is** overdue.
- **AC-3:** **Given** a Submitted issue (no target date yet), **when** evaluated, **then** it is never overdue. Pending verification is reported separately.
- **AC-4:** **Given** a Resolved issue whose final resolution IST date is later than its target date, **when** reports run, **then** it is counted as **resolved late** but not as overdue.

---

### 3.6 F6: Location and map (FR-MAP)

#### FR-MAP-001: Location picker · M · Citizen
- **AC-1:** **Given** the report form, **when** the citizen clicks the map, **then** a single draggable marker is placed and the coordinate fields update. "Use my location" asks for browser permission, and if it is denied the form still works without coordinates.

#### FR-MAP-002: Officer issue map · M · Officer
- **AC-1:** **Given** an officer, **when** they open the map, **then** issues that have coordinates are shown as markers coloured by status, with OpenStreetMap attribution. Issues without coordinates are counted in a note ("N issues without coordinates").

#### FR-MAP-003: Map filters · M · Officer
- **AC-1:** **Given** the issue map, **when** the officer filters by ward, category, status, priority or overdue, **then** the markers update without a full page reload. The filtering happens on the server, and the endpoint returns at most 1000 markers with a "refine filters" note beyond that.

#### FR-MAP-004: Marker details · M · Officer
- **AC-1:** **Given** a marker, **when** it is clicked, **then** a popup shows complaint number, title, status and priority with a link to the issue detail page.
- **AC-2:** **Given** an Administrator token, **when** `GET analytics/map` is called, **then** the response is `403`. Coordinates are never returned to administrators (BR-37).

#### FR-MAP-005: Location on detail pages · M · Citizen (own), Worker (assigned), Officer
- **AC-1:** **Given** a detail page the user is authorised for (section 6), **when** it loads, **then** a read-only map shows the issue location. Unauthorised users never receive coordinates in any API response.

---

### 3.7 F7: Dashboards and analytics (FR-DSH)

#### FR-DSH-001: KPI tiles · M · Officer, Admin
- **AC-1:** **Given** the dashboard, **when** it loads, **then** it shows: total issues, pending verification, rejected, assigned, in progress (InProgress + SubmittedForCompletion), resolved, overdue and average resolution time, all for the selected filters.
- **AC-2:** **Given** an Administrator, **when** they use FR-DSH-001 to 005, **then** they see aggregates only: tiles and charts have no drill-down to issue lists or details, and no dashboard response contains citizen data, issue titles, descriptions, addresses, coordinates or photos (BR-37). Officers may drill down to the issue list.

#### FR-DSH-002: Breakdowns · M · Officer, Admin
- **AC-1:** **Given** the dashboard, **when** it loads, **then** it shows issues by category and issues by ward (counts per status), as charts and as accessible tables.

#### FR-DSH-003: Worker workload · M · Officer, Admin
- **AC-1:** **Given** the dashboard, **when** it loads, **then** it lists each active worker with active-assignment count, overdue active count, and assignments approved in the period.

#### FR-DSH-004: Average resolution time · M · Officer, Admin
- **AC-1:** **Given** resolved issues in the filter period, **when** the average is calculated, **then** it equals the mean of `(final ResolvedAt − SubmittedAt)` in hours, shown in days and hours. A reopened issue counts only once it is resolved again.

#### FR-DSH-005: Dashboard filters · M · Officer, Admin
- **AC-1:** **Given** the filter bar (date range on SubmittedAt, ward, category, status, department), **when** filters change, **then** every tile and chart is recalculated consistently, and the filter state is kept in the URL query string.
- **AC-2:** **Given** a date range `from`–`to` (both IST calendar dates, inclusive), **when** it is applied, **then** the server converts it to the UTC half-open interval `[from 00:00 IST, (to + 1 day) 00:00 IST)`. An issue submitted at 2026-03-31 23:45 IST is included in a range ending 2026-03-31.

#### FR-DSH-006: Admin system dashboard · S · Admin
- **AC-1:** **Given** an admin, **when** they open the system dashboard, **then** they see user counts by role and active status, master-data counts, and the 20 most recent audit entries.

---

### 3.8 F8: Administration and master data (FR-ADM)

#### FR-ADM-001 / 002 / 003: Manage categories / departments / wards · M · Admin
Each record has a name (unique, 2–100 characters), an optional description (categories, departments) or code (wards, unique), an active flag and a row version.
- **AC-1:** **Given** an admin, **when** they create or edit a record with a unique name, **then** it is saved and audited (FR-LIF-005).
- **AC-2:** **Given** a record referenced by any issue, **when** delete is attempted, **then** it is refused with `409`. The admin can **deactivate** it instead, after which it cannot be chosen for new issues or assignments (BR-23). The refusal reports only the **number** of referencing issues, never their details (BR-37).

#### FR-ADM-004: Manage users · M · Admin
- **AC-1:** **Given** an admin, **when** they create an Officer, Field Worker or Administrator, **then** the **server generates** a temporary password per BR-33 (the admin cannot choose it), the account is created with "must change password" set, and the temporary password is returned **once** in that response only (FR-AUTH-008 AC-2).
- **AC-2:** **Given** a user, **when** the admin deactivates them, **then** all their refresh tokens are revoked and their security stamp is rotated. Refresh tokens stop working **immediately**, and existing access tokens are rejected within **60 seconds** through per-request security-stamp validation with an in-memory cache (OQ-17 resolved, DEC-55, ADR-026), rather than only at expiry (≤ 15 minutes).
- **AC-3:** **Given** a worker with active assignments, **when** deactivation is attempted, **then** it is refused with `409` and lists the assignments that must be reassigned first (BR-24), each identified by an **administrative issue reference** only (BR-37).
- **AC-4:** **Given** an admin deactivating **themself** or the **last active admin**, **when** it is submitted, **then** it is refused with `409` (BR-25).
- **AC-5:** **Given** the user list or a user's detail page, **when** an admin views a **Citizen** account, **then** only the account ID, full name, email address (shown as the login identifier), role, account status, creation date and minimum account-management fields (last login, must-change-password flag, lockout state) are shown (BR-37, OQ-24 resolved).
- **AC-6:** **Given** any admin user-management response for a Citizen account, **when** it is serialised, **then** it contains **no** phone number or other contact channel, and no issue descriptions, photographs, addresses, coordinates, history, complaint records, reopen requests or evidence. A contract test asserts the admin user DTO's property list (NFR-PRV-006).
- **AC-7:** **Given** an admin who knows a citizen's login email, **when** they call any issue, assignment, evidence, map, export or print endpoint (with or without that email as a filter), **then** the response is `403`. Email visibility never grants access to operational records. Where an account-management task must refer to an issue, only an administrative issue reference is returned.
- **AC-8:** **Given** an admin creating or editing an Officer, Field Worker or Administrator account, **when** the form is shown or submitted, **then** no phone-number field exists and any phone value in the request is ignored (BR-41).

#### FR-ADM-005: Assign role · M · Admin
- **AC-1:** **Given** a user, **when** the admin changes their role, **then** the user holds exactly the new role (BR-21), their refresh tokens are revoked so the new role takes effect at next login, and the change is audited.
- **AC-2:** **Given** a Field Worker with active assignments, **when** a role change is attempted, **then** it is refused with `409`.

#### FR-ADM-006: Worker–department membership · M · Admin
- **AC-1:** **Given** a Field Worker, **when** the admin adds or removes department memberships, **then** WorkerDepartments is updated and audited. A worker can belong to several departments.
- **AC-2:** **Given** an active assignment for an issue in department D, **when** the worker's membership in D is removed, **then** the response is `409` (BR-24).

#### FR-ADM-007: Resolution policies · M · Admin
- **AC-1:** **Given** the four fixed priorities, **when** the admin sets a resolution period in whole calendar days (1–365) per priority, **then** the policy is saved and audited, and applies to issues verified **after** the change. Existing target dates are not recalculated (BR-15).

#### FR-ADM-008: Admin password reset · M · Admin
Related: BR-33, DEC-25, OQ-16, OQ-17.
- **AC-1:** **Given** a user, **when** the admin triggers a password reset with a reason, **then** the server generates a temporary password per BR-33, replaces the user's password hash, sets "must change password" and the temporary-password expiry (OQ-16), revokes all the user's refresh tokens, and rotates their security stamp.
- **AC-2:** **Given** a successful reset, **when** the response is returned, **then** it contains the temporary password **exactly once** with `Cache-Control: no-store`. The password is never stored in plain text, logged, written to AuditLogs, included in exports, or retrievable again. If it is lost, the admin must perform another reset.
- **AC-3:** **Given** the admin UI after a reset, **when** the password is displayed, **then** it appears in a one-time dialog with "copy" and the instruction to deliver it **offline** (in person or by phone, never through InfraPulse, email or chat). Closing the dialog removes it from the page and client state.
- **AC-4:** **Given** the audit trail, **when** a reset happens, **then** AuditLogs records the actor, target user, reason, timestamp and "temporary password issued", **never** the value.
- **AC-5:** **Given** an admin resetting **their own** password through this function, **when** it is submitted, **then** it is refused. Admins change their own password via FR-AUTH-008.

#### FR-ADM-009: Configuration view · C · Admin
- **AC-1:** **Given** an admin, **when** they open the configuration page (MVC portal), **then** non-secret effective settings are shown read-only (environment name, upload limits, token lifetimes, reopen window). Secrets are never displayed.

#### FR-ADM-010: Exceptional issue access · Won't (v1) · Admin
**Not in v1 (OQ-22 resolved: no; DEC-37).** It is **not built**: an administrator who needs information about a specific issue beyond the administrative issue references of BR-37 asks an officer, and the admin has no technical path to issue details or PII. The ID is kept, so that the design is not lost. Only AC-4 is a v1 acceptance criterion. AC-1 to AC-3 are a **reference design** for a possible future version; they are not implemented or tested in v1, and adopting them needs a new owner decision. Related: BR-37, NFR-PRV-006.
- **AC-1 (reference design, not v1):** **Given** the feature were approved and an admin, **when** they request access to **one** issue by complaint number with a justification of at least 20 characters and a reason category (e.g. complaint escalation, legal request, data-integrity investigation), **then** a read-only grant for that issue alone is created, valid for 60 minutes (configurable), and recorded in AuditLogs (actor, issue id, reason category, justification, start and expiry) and as a security log event.
- **AC-2 (reference design, not v1):** **Given** an active grant, **when** the admin reads that issue, **then** each read is audited, the view is read-only (no lifecycle, export or print actions), and every other issue still returns `403`.
- **AC-3 (reference design, not v1):** **Given** an expired grant or no justification, **when** access is attempted, **then** the response is `403` and the attempt is logged.
- **AC-4 (v1):** **Given** the v1 application, **when** it is inspected and every admin-accessible route is probed, **then** no exceptional-access endpoint, page or grant mechanism exists, and every issue, assignment, evidence, map, export and print endpoint returns `403` to administrators.

---

### 3.9 F9: Evidence, documents and data export (FR-EVD)

#### FR-EVD-001: Authorised evidence retrieval · M · All roles (scoped)
- **AC-1:** **Given** an evidence id, **when** a user requests the file, **then** it is streamed through an authorised API endpoint **only if** section 6.3 allows that user that specific evidence item, judged by issue ownership, assignment ownership, evidence type **and** approval state. Otherwise the response is `404`.
- **AC-2:** **Given** the file storage location, **when** any URL under the web root is requested, **then** no evidence file can be reached directly (it is stored outside the web root).
- **AC-3:** **Given** a stored photo, **when** it is downloaded by anyone, **then** it is the metadata-stripped version. The original upload bytes are never persisted (BR-35).

#### FR-EVD-002: Upload validation · M · System
See NFR-SEC-009 (extension allow-list, MIME type, magic-byte signature, size, count, server-generated name, path containment) and the image-processing limits of BR-39 and NFR-SEC-019 (section 9.1.1). The examples below use the accepted defaults (OQ-23 resolved, DEC-38).
- **AC-1:** **Given** a 4000 × 3000 JPEG of 4 MB with EXIF GPS, **when** it is uploaded by an authorised user, **then** it is accepted, re-encoded without any metadata (BR-35) and stored.
- **AC-2:** **Given** a PNG of 300 KB whose header declares 20000 × 20000 px (a decompression bomb), **when** it is uploaded, **then** it is rejected from the header **before full decoding** with `422` type `image-dimensions-exceeded` (or `image-pixel-count-exceeded` when only the pixel product breaks the limit), no full-size pixel buffer is allocated, and nothing is stored.
- **AC-3:** **Given** an animated PNG, a multi-frame image or a truncated or corrupt JPEG, **when** it is uploaded, **then** the response is `422` with type `image-multiframe-not-allowed` or `image-malformed`.
- **AC-4:** **Given** decoding that exceeds the processing timeout, **when** it is cancelled, **then** the response is `422` type `image-processing-timeout`, resources are released, and nothing is stored.
- **AC-5:** **Given** all decode slots on the instance are busy for longer than the queue wait, **when** another upload arrives, **then** the response is `503` type `image-processing-busy` with a `Retry-After` header.
- **AC-6:** **Given** a request with three photos where the second breaks a limit, **when** it is processed, **then** no photo from that request is stored, no evidence row is created, and the ProblemDetails identifies file position 2 and the limit broken.
- **AC-7:** **Given** any rejection, **when** it is logged, **then** a Warning records the problem type, measured size, dimensions and user id, but not the file contents, the original filename or any metadata (NFR-LOG-003).
- **AC-8:** **Given** invalid image-processing configuration (e.g. a value outside its allowed range), **when** the application starts, **then** startup fails with a message naming the setting.
- **AC-9:** **Given** a JPEG of 5 MB + 1 byte, **when** it is uploaded, **then** it is rejected with `413` type `image-too-large-bytes` (incoming limit) **before** any header parsing or decoding, and nothing is stored. The 10 MB processed limit does not make it acceptable.
- **AC-10:** **Given** a valid incoming file of at most 5 MB whose re-encoded output exceeds `MaxOutputBytes` (10 MB), **when** it is processed, **then** it is rejected **after** re-encoding with `422` type `image-output-too-large`, it is not downscaled, and nothing is stored.

#### FR-EVD-003: CSV export · M · Officer
- **AC-1:** **Given** the current issue-list filters, **when** the officer exports CSV, **then** a UTF-8 CSV with a header row is downloaded containing complaint number, title, category, ward, department, status, priority, submitted, verified, target and resolved dates, and overdue flag. **No citizen contact details** are included.
- **AC-2:** **Given** a title starting with `=`, `+`, `-` or `@`, **when** it is exported, **then** the cell is escaped to prevent spreadsheet formula injection.

#### FR-EVD-004: JSON export · M · Officer
- **AC-1:** **Given** the same filters, **when** JSON export is requested, **then** an array of the same DTO fields is downloaded, serialised with System.Text.Json using camelCase and ISO-8601 dates.

#### FR-EVD-005: Import demo fixture packs · S · Admin
Administrators own demonstration data as a system-management function (section 6.5 area 1). Demo data comes **only** from curated, version-controlled **fixture packs** shipped with the application; there is no upload of arbitrary datasets (BR-40, NFR-PRV-007, DEC-59, ADR-011). The `IsSynthetic` flag classifies records; it is not proof that their content is fictional. The approved-pack restriction is the primary control.
- **AC-1:** **Given** environment Development or Staging, **when** an admin lists demo data, **then** only the approved fixture packs compiled into the application are shown (pack id, version, description, record counts). No endpoint or page accepts an uploaded dataset or file.
- **AC-2:** **Given** environment Production, **when** the list or import endpoint is called, **then** the response is `404` (feature disabled).
- **AC-3:** **Given** any environment, **when** the import service itself runs (not only the route), **then** it re-checks the host environment and refuses to execute in Production, writing nothing. No Production configuration can enable it.
- **AC-4:** **Given** a selected pack, **when** the import starts, **then** the **whole pack is validated before any database change**: `"synthetic": true` declaration; every email on the reserved `.test` domain; every phone field empty; no image, file or binary field; no password, token or secret; no Administrator account; fabricated addresses; coordinates inside the configured municipal bounding box; and every field rule that applies to API input. Any failure rejects the whole import with `400`, naming the record position and rule (never echoing personal field values).
- **AC-5:** **Given** a valid pack, **when** it is imported, **then** all records are created in **one transaction**; any failure rolls back everything.
- **AC-6:** **Given** a pack whose id, version and content hash were already imported into this database, **when** it is selected again, **then** nothing is written and the response reports "already imported" (idempotent). Two concurrent imports of any pack cannot both write (ADR-011, V-10).
- **AC-7:** **Given** an imported pack, **when** records are created, **then** every user account and issue carries `IsSynthetic = true`. Imported accounts (Citizen, Officer or Field Worker only) have no usable password; an admin issues a temporary password through FR-ADM-008 if a demo needs to log in.
- **AC-8:** **Given** imported records, **when** they are created, **then** they pass through the same Core validation, master-data checks, state-machine rules (BR-19, attributed to actor `System-DemoImport`) and database constraints (including DR-10) as API-created records. The import only **creates new** synthetic records; it never reads, changes or transitions an existing issue. The endpoint requires the Administrator policy and the import is audited (FR-LIF-005) with pack id, version and content hash. Imported issues remain invisible to administrators (BR-37).
- **AC-9:** **Given** the import result, **when** it is returned, **then** it contains counts and validation errors by record position only, never names, emails, descriptions or addresses.

#### FR-EVD-006: Printable issue summary · M · Officer
- **AC-1:** **Given** an issue, **when** "Print" is chosen, **then** a print-optimised view (print CSS, no navigation chrome) shows issue details, current status, assignment summary and public timeline. Citizen phone number and email are never printed (BR-41). Available in the SPA and the MVC portal (FR-MVC-005).
- **AC-2:** **Given** an Administrator token or portal session, **when** export (FR-EVD-003/004) or print is requested, **then** the response is `403` (BR-37).

---

### 3.10 F10: Operations Review Portal, MVC/Razor (FR-MVC)

The Operations Portal (`backend/InfraPulse.Portal`) is a real v1 product component for officers and administrators, not a disposable demo. It reuses the same Core services and authorization policies as the API, contains no business rules of its own, and never gives administrators access to individual issue details; administrators see only administrative issue references (FR-MVC-007 AC-2) (ADR-004, ADR-007, BR-37).

#### FR-MVC-001: Portal login · M · Officer, Admin
- **AC-1:** **Given** an officer or admin, **when** they sign in through the portal form, **then** a secure authentication cookie is issued (ASP.NET Core Identity cookie scheme). Citizens and workers are refused.
- **AC-2:** **Given** any portal form POST without a valid anti-forgery token, **when** it is submitted, **then** the response is `400` (CSRF protection).
- **AC-3:** **Given** an admin portal session, **when** the navigation renders or any issue search, details or report URL is requested, **then** only master-data, configuration and summary pages are offered, and issue pages return `403` (BR-37).

#### FR-MVC-002: Issue search page · M · Officer
- **AC-1:** **Given** the search page, **when** filters (complaint number, status, ward, category, date range) are submitted via GET, **then** a server-rendered, paged results table is shown and the filters persist in the query string.

#### FR-MVC-003: Strongly typed issue details · M · Officer
- **AC-1:** **Given** a result row, **when** it is opened, **then** a Razor view bound to a strongly typed view model shows issue details, assignment history and the full timeline, using shared partial views for status badges and the timeline.

#### FR-MVC-004: Master-data edit form · M · Admin
- **AC-1:** **Given** the category edit form, **when** an admin submits invalid data, **then** server-side model validation shows field errors via tag helpers. A valid submit saves through the **same Core service** as the API, sets a TempData success message, and redirects (Post/Redirect/Get).

#### FR-MVC-005: Printable report · M · Officer
- **AC-1:** **Given** an issue, **when** the printable report is opened, **then** a print-styled page renders using a dedicated print layout.

#### FR-MVC-006: Shared layout · M · System
- **AC-1:** All portal pages use one `_Layout.cshtml` with navigation partials. ViewData sets page titles.

#### FR-MVC-007: Server-rendered summary · M · Officer, Admin
- **AC-1:** **Given** the portal home, **when** it loads, **then** status counts and the top 10 overdue issues are rendered on the server.
- **AC-2:** **Given** an admin, **when** the portal home loads, **then** the overdue list contains administrative issue references only (no title, description, address, citizen data or link to issue details) (BR-37).

#### FR-MVC-008: Account-management pages · S · Admin
- **AC-1:** **Given** an admin portal session, **when** they list, create, activate, deactivate or change the role of an account, or reset a password, **then** the same Core services as FR-ADM-004, FR-ADM-005 and FR-ADM-008 are used, with the same rules (BR-24, BR-25, BR-33), the same one-time temporary-password display, the same audit, and the same citizen field restrictions (BR-37, BR-41).

#### FR-MVC-009: Administrative audit view · S · Admin
- **AC-1:** **Given** an admin portal session, **when** they open the audit view with filters (date range, actor, entity type, action), **then** a paged, read-only, server-rendered list of AuditLogs entries is shown (FR-LIF-005). It contains no issue history and no citizen contact data.

---

## 4. Lifecycle specification

The issue lifecycle and the assignment lifecycle are **separate state machines** (DEC-01, DEC-02). An issue's status during field work is **derived from its active assignment's transitions**. Both machines are implemented and enforced only in the backend Core layer (CON-03).

### 4.1 Issue state diagram

```mermaid
stateDiagram-v2
    [*] --> Submitted : IT-01 citizen submits
    Submitted --> Verified : IT-02 officer verifies
    Submitted --> Rejected : IT-03 officer rejects (reason)
    Verified --> Assigned : IT-04 officer assigns worker
    Reopened --> Assigned : IT-05 officer assigns worker
    Assigned --> InProgress : IT-06 worker starts work
    Assigned --> Verified : IT-07a worker declines (PreAssignmentStatus = Verified)
    Assigned --> Reopened : IT-07b worker declines (PreAssignmentStatus = Reopened)
    Assigned --> Assigned : IT-08a officer reassigns
    InProgress --> Assigned : IT-08b officer reassigns
    InProgress --> SubmittedForCompletion : IT-09 worker submits (after-photo)
    SubmittedForCompletion --> Resolved : IT-10 officer approves
    SubmittedForCompletion --> InProgress : IT-11 officer rejects completion
    Resolved --> Reopened : IT-12 officer reopens
    Rejected --> Submitted : IT-13 officer reopens (re-review)
```

`Resolved` and `Rejected` are *closed* states but **not final**: both can be reopened. There is no `Cancelled` state in v1 (DEC-11).

### 4.2 Issue transition table

| ID | From | To | Trigger | Actor | Preconditions / guards | History events (visibility) |
|---|---|---|---|---|---|---|
| IT-01 | — | Submitted | Submit complaint | Citizen | BR-01; valid input | IssueSubmitted (public) |
| IT-02 | Submitted | Verified | Verify | Officer | Priority and active department given | IssueVerified (public); PriorityChanged, DepartmentChanged (internal) |
| IT-03 | Submitted | Rejected | Reject | Officer | Reason required; duplicate reference valid | IssueRejected (public, with reason) |
| IT-04 | Verified | Assigned | Assign | Officer | BR-04, BR-05, BR-06; sets `PreAssignmentStatus` = Verified (BR-36) | WorkerAssigned (internal), AssignedToFieldTeam (public) |
| IT-05 | Reopened | Assigned | Assign | Officer | As IT-04; sets `PreAssignmentStatus` = Reopened (BR-36) | As IT-04 |
| IT-06 | Assigned | InProgress | Start work (AT-04) | Worker (assignee) | Assignment Accepted | WorkStarted (public) |
| IT-07 | Assigned | Value of `PreAssignmentStatus` (Verified / Reopened) | Decline (AT-03) | Worker (assignee) | Assignment Pending; reason; `PreAssignmentStatus` not null; clears it (BR-36) | AssignmentDeclined (internal) |
| IT-08 | Assigned / InProgress | Assigned | Reassign (AT-09) | Officer | Active assignment not SubmittedForReview; reason; `PreAssignmentStatus` unchanged (BR-36) | WorkerReassigned (internal) |
| IT-09 | InProgress | SubmittedForCompletion | Submit completion (AT-05) | Worker (assignee) | ≥ 1 After photo (BR-10) | CompletionSubmitted (public) |
| IT-10 | SubmittedForCompletion | Resolved | Approve (AT-06) | Officer | Clears `PreAssignmentStatus` (BR-36) | CompletionApproved (internal), IssueResolved (public) |
| IT-11 | SubmittedForCompletion | InProgress | Reject completion (AT-07) | Officer | Reason required | CompletionRejected (internal) |
| IT-12 | Resolved | Reopened | Reopen / approve reopen request | Officer | Reason required (BR-13) | IssueReopened (public) |
| IT-13 | Rejected | Submitted | Reopen / approve reopen request | Officer | Reason required (BR-13) | IssueReopened (public) |

**Any (status, action) pair not in this table is invalid.** The API answers `409 Conflict` with ProblemDetails type `invalid-transition`, naming the current status and the attempted action (BR-19).

**Pre-assignment status (BR-36, DR-10).** The issue carries one persisted field, `PreAssignmentStatus`, for the whole *assignment cycle* (from the first assignment out of Verified or Reopened until the issue is resolved or the cycle ends with a decline):

| Transition | Effect on `PreAssignmentStatus` |
|---|---|
| IT-04 / IT-05 (first assignment of a cycle) | Set to the from-status (Verified / Reopened) |
| IT-06, IT-09, IT-11 | Unchanged |
| IT-08 (reassign, any number of times) | Unchanged: it keeps the status from **before the first** assignment of the cycle |
| IT-07 (decline) | Issue status := `PreAssignmentStatus`; then cleared to null |
| IT-10 (resolve) | Cleared to null |
| IT-01 to IT-03, IT-12, IT-13 | Not touched (always null in these statuses) |

Invariant: `PreAssignmentStatus` is non-null **if and only if** the issue status is Assigned, InProgress or SubmittedForCompletion. Worked example: Verified → (IT-04) Assigned → (IT-06) InProgress → (IT-08) Assigned → (IT-08) Assigned → (IT-07) **Verified**.

### 4.3 WorkAssignment state diagram

```mermaid
stateDiagram-v2
    [*] --> Pending : AT-01 officer assigns / reassigns
    Pending --> Accepted : AT-02 worker accepts
    Pending --> Declined : AT-03 worker declines (reason)
    Accepted --> InProgress : AT-04 worker starts
    InProgress --> SubmittedForReview : AT-05 worker submits (after-photo)
    SubmittedForReview --> Approved : AT-06 officer approves
    SubmittedForReview --> CompletionRejected : AT-07 officer rejects (reason)
    CompletionRejected --> InProgress : AT-08 worker resumes
    Pending --> Reassigned : AT-09 officer reassigns
    Accepted --> Reassigned : AT-09
    InProgress --> Reassigned : AT-09
    CompletionRejected --> Reassigned : AT-09
    Approved --> [*]
    Declined --> [*]
    Reassigned --> [*]
```

| ID | From | To | Actor | Guards | Effect on issue |
|---|---|---|---|---|---|
| AT-01 | — | Pending | Officer | BR-04 to BR-06 | IT-04 / IT-05 / IT-08 |
| AT-02 | Pending | Accepted | Assignee | — | None (stays Assigned) |
| AT-03 | Pending | Declined | Assignee | Reason | IT-07 (restores `PreAssignmentStatus`, BR-36) |
| AT-04 | Accepted | InProgress | Assignee | — | IT-06 |
| AT-05 | InProgress | SubmittedForReview | Assignee | ≥ 1 After photo on this assignment | IT-09 |
| AT-06 | SubmittedForReview | Approved | Officer | Actor ≠ assignee (BR-11) | IT-10 |
| AT-07 | SubmittedForReview | CompletionRejected | Officer | Reason | IT-11 |
| AT-08 | CompletionRejected | InProgress | Assignee | — | None (already InProgress) |
| AT-09 | Pending, Accepted, InProgress, CompletionRejected | Reassigned | Officer | Reason; new eligible worker | IT-08 (new AT-01 created atomically) |

**Final states:** Approved, Declined, Reassigned. Assignments are never deleted (BR-09, BR-29).

### 4.4 Issue history event catalogue and public allow-list

**Public projection rule (BR-32).** A citizen receives a `PublicIssueEventDto` with exactly these properties: `eventType`, `occurredAt` (ISO-8601, UTC offset), `message` (server-rendered from the template below), and `parameters`, an object containing **only** the keys listed in the *Allowed public parameters* column for that event type. Anything else stored for the event (actor, worker, internal reason, old/new values, `Details` JSON) is never part of the public DTO. Event types not listed as Public are excluded (deny by default).

| Event | Visibility | Citizen-facing message (if public) | Allowed public parameters |
|---|---|---|---|
| IssueSubmitted | Public | "Complaint {complaintNumber} submitted" | `complaintNumber` |
| EvidenceAdded (citizen) | Public | "{photoCount} photo(s) added" | `photoCount` |
| IssueVerified | Public | "Complaint verified and forwarded to {departmentName}" | `departmentName`; `targetResolutionDate` (OQ-06 resolved, DEC-46) |
| IssueRejected | Public | "Complaint rejected: {publicReason}" | `publicReason`; `duplicateOfComplaintNumber` (only for duplicates) |
| PriorityChanged | Internal | — | — |
| DepartmentChanged | Internal | — | — |
| TargetDateChanged | Internal record, plus a public variant (OQ-06 resolved, DEC-46) | "Expected resolution date updated to {targetResolutionDate}" | `targetResolutionDate` |
| WorkerAssigned | Internal | — | — |
| AssignedToFieldTeam | Public | "Assigned to field team" | *(none)* |
| AssignmentAccepted | Internal | — | — |
| AssignmentDeclined | Internal | — | — |
| WorkerReassigned | Internal | — | — |
| WorkStarted | Public | "Work started" | *(none)* |
| ProgressUpdated | Internal | — | — |
| EvidenceUploaded (worker) | Internal | — | — |
| CompletionSubmitted | Public | "Work completed, awaiting inspection" | *(none)* |
| CompletionApproved | Internal | — | — |
| CompletionRejected | Internal | — | — |
| WorkResumed | Internal | — | — |
| IssueResolved | Public | "Complaint resolved" | *(none)*; approved After photos are exposed through the evidence endpoint, not the event |
| ReopenRequested | Public | "You requested reopening" | *(none)*; the citizen's own reason is shown from their request record |
| ReopenRequestApproved | Public | "Reopen request approved" | *(none)* |
| ReopenRequestDeclined | Public | "Reopen request declined: {publicNote}" | `publicNote` |
| ReopenRequestSuperseded | Public (OQ-15 resolved, DEC-53) | "Your reopen request was closed because the complaint has been reopened" | *(none)* |
| IssueReopened | Public | "Complaint reopened" | *(none)* |

**Officer-entered text that becomes public** (rejection reason, reopen-decline note) is captured in a field explicitly labelled *"Visible to the citizen"* in the UI. Internal reasons (completion rejection, reassignment, decline, priority change) are stored separately and never mapped to public parameters.

---

## 5. Business rules catalogue

| ID | Rule |
|---|---|
| BR-01 | Only users in the **Citizen** role can submit complaints, and only on their own behalf. The reporter is always the authenticated user from the token, never a request field. |
| BR-02 | **Officer-only lifecycle (OQ-19 resolved, DEC-36).** Only **Officers** can verify or reject complaints. Administrators **cannot** perform any operational issue lifecycle action: they cannot verify or reject submitted issues; set or change an issue's priority, department or target date; assign or reassign field workers; approve or reject completion submissions; resolve issues; reopen issues or review reopen requests; or perform any other officer-only transition in sections 4.2 and 4.3. These responsibilities belong exclusively to Municipal Officers. (Maintaining the *resolution-period policy* per priority, FR-ADM-007, is master-data configuration, not an issue action.) Administrators also have no read access to operational issue records (BR-37). |
| BR-03 | Rejection requires a reason (10–1000 characters). A rejection marked "Duplicate" must reference an existing, different complaint number. |
| BR-04 | Only issues in **Verified** or **Reopened** status can receive a new assignment. |
| BR-05 | An assignee must be an **active** user in the **Field Worker** role **and** a member of the issue's department (WorkerDepartments). |
| BR-06 | An issue has **at most one active assignment** at any time. Enforced in Core and by a filtered unique index in the database. |
| BR-07 | A Field Worker can act only on assignments where they are the assignee, and only through the transitions allowed for that assignment's current state. |
| BR-08 | A worker can **decline** only a **Pending** assignment, and must give a reason. The issue returns to its persisted pre-assignment status (`PreAssignmentStatus`: Verified or Reopened, BR-36) and appears in the officer's *Needs reassignment* queue until reassigned (DEC-16). |
| BR-09 | **Reassignment** closes the current active assignment as **Reassigned** and creates a new **Pending** assignment in the same transaction. A reason is required. Previous assignments, their work logs and evidence are never deleted or edited (DEC-15). |
| BR-10 | **Evidence rules (DEC-08, DEC-24).** (a) **Before** photos may be uploaded only while the assignment is **Accepted** or **InProgress**, and are optional. (b) **After** photos may be uploaded only while the assignment is **InProgress**. (c) Submitting for completion requires **at least one After photo** on that assignment. After a completion rejection, a new After photo is required (OQ-14 resolved, DEC-52). (d) Citizens can see After photos **only once an officer has approved** the completion (assignment Approved). They never see Before photos or After photos of unapproved, rejected or reassigned attempts. (e) Max 10 photos per assignment. Evidence is never deleted or replaced in v1. |
| BR-11 | Only **Officers** can approve or reject completion. A user can never approve or reject an assignment where they are the assignee. Role exclusivity (BR-21) already prevents this, and the check is also coded explicitly as defence in depth. |
| BR-12 | Rejecting a completion requires a reason. The assignment becomes **CompletionRejected** and the issue returns to **InProgress**. The worker must **resume** before logging more progress. |
| BR-13 | **Reopening** is done only by an **Officer**, with a reason. Resolved → **Reopened** (priority and department kept; awaiting a new assignment). Rejected → **Submitted** (back to verification). `ReopenCount` increases, and all previous history, assignments and evidence are kept (DEC-03). A Pending citizen request on the same issue is handled per FR-VER-012 AC-3 (OQ-15). |
| BR-14 | A **Citizen** can submit a **reopen request** only for their own issue in Resolved or Rejected status, within the reopen window (30 calendar days from the latest entry into that status, configurable; OQ-03 resolved), with a reason (20–1000 characters). **At most one Pending request per issue**, enforced in Core **and** by a filtered unique index (DR-08). A request never changes the issue status. Request states: **Pending → Approved \| Declined \| Superseded** (Superseded per OQ-15, resolved). Only Pending requests can be reviewed; approving or declining an already-reviewed request returns `409`. Approval applies BR-13. A decline requires a citizen-visible note. |
| BR-15 | **Deadline calculation (DEC-14, DEC-23).** (a) Deadlines are **IST calendar dates** (date-only). (b) On verification, `DeadlineBaseDate = IST date of VerifiedAt` and `TargetResolutionDate = DeadlineBaseDate + ResolutionPeriodDays(priority)` **calendar days** (OQ-05), using the policy active at that moment. (c) The issue is due by the **end** of the target date (23:59:59.999 IST). (d) Later changes to PriorityResolutionPolicies do **not** alter existing target dates. (e) An officer may override the target date with a reason; the new date may not be earlier than today's IST date (OQ-08). (f) The calculation sits behind a deadline-policy abstraction so that working-day calendars can be added later without changing callers. |
| BR-16 | **Recalculation.** (a) **Priority change (decided, DEC-23):** `TargetResolutionDate = DeadlineBaseDate + ResolutionPeriodDays(new priority)` using the **currently active** policy. The baseline stays the verification date even if this produces a date in the past. **Consequence:** a reprioritised issue (e.g. Low → Critical late in its life) can become **overdue immediately**. The officer is warned before confirming (FR-VER-004 AC-3) and the history records old and new target dates. (b) A priority change **clears any manual override** (`IsTargetDateOverridden` = false), and both dates are recorded in history (OQ-04 resolved, DEC-44). (c) **Reopen from Resolved** establishes a new baseline: `DeadlineBaseDate` becomes the IST date of the reopen and the target is recalculated with the current priority and the currently active policy (OQ-04 resolved, DEC-44). (d) **Reopen from Rejected** returns to Submitted, so the next verification sets a fresh baseline under (b) of BR-15. (e) Default periods: Critical 2, High 7, Medium 15, Low 30 days (OQ-09). |
| BR-17 | **Overdue rule.** An issue is **overdue** when its status is one of Verified, Reopened, Assigned, InProgress or SubmittedForCompletion **and** `TargetResolutionDate < today's IST date` (from the injected clock). Submitted issues have no target and are never overdue. Resolved and Rejected issues are never overdue; a resolved issue whose final `ResolvedAt` IST date is after its target is **resolved late** (reporting only). Time spent in SubmittedForCompletion or waiting for reassignment **counts** toward the deadline (the clock does not pause). Overdue is always computed at query time, never stored. |
| BR-18 | An issue's **department** can be changed only while it is Verified or Reopened with no active assignment. |
| BR-19 | Every state change is validated by the Core state machine. Invalid transitions produce a domain exception, which becomes `409` with ProblemDetails type `invalid-transition`. The state change and its history event(s) are saved in **one transaction**. |
| BR-20 | **Optimistic concurrency:** Issues, WorkAssignments, ReopenRequests and all master-data records carry a `RowVersion`. Updates with a stale version are refused with `409 concurrency-conflict`. No silent last-write-wins. |
| BR-21 | Each user holds **exactly one** role: Citizen, Officer, Field Worker or Administrator. The four roles are fixed. Permissions are authorization policies defined in code (DEC-06). |
| BR-22 | Self-registration always creates a **Citizen**. Staff and admin accounts are created only by administrators. |
| BR-23 | Master data (category, department, ward) referenced by any issue or membership cannot be deleted, only **deactivated**. Inactive items cannot be chosen for new issues, verifications or assignments but stay visible on historical records. |
| BR-24 | A worker with active assignments cannot be deactivated, have their role changed, or be removed from a department that any of their active assignments depends on. |
| BR-25 | An administrator cannot deactivate or demote themself, and the last active administrator cannot be deactivated or demoted. |
| BR-26 | A citizen may add report photos only while their issue is **Submitted**, up to 5 photos in total. |
| BR-27 | Approving a completion sets the issue to **Resolved** and records `ResolvedAt`. When a reopened issue is resolved again, `ResolvedAt` is updated, and every resolution remains in the history. |
| BR-28 | **Data protection:** citizen identity and contact details, precise coordinates and photographs are returned **only** to the roles and relationships allowed in section 6. Enforcement is in the backend (query filters and policy checks), never only in Angular. Unauthorised access returns `404` for resource-scoped requests. |
| BR-29 | All previous assignments of an issue remain available for historical review by officers, and by the respective worker for their own assignments. Administrators do not review assignments (BR-37). |
| BR-30 | Every important lifecycle transition is validated **and** recorded by the backend (FR-LIF-001). The frontend never decides whether a transition is valid; it only reflects the actions the API allows. |
| BR-31 | **Reopen concurrency and atomicity.** Creating a reopen request, approving or declining a request, and directly reopening an issue are **serialised on the issue**: each operation re-checks the issue status and updates the issue's concurrency token inside its own transaction, so of two conflicting operations the later one fails with `409` and must re-evaluate. Each operation (request state change + issue state change + ReopenCount + history events) commits atomically. Whether this uses an optimistic token touch or a short pessimistic lock (`UPDLOCK`) is an architecture decision; the observable behaviour above is the requirement. |
| BR-32 | **Public history projection.** Citizens receive history only as public event DTOs built by explicit per-event-type mappers from the allow-list in section 4.4. Being marked public allows an event to appear; it never exposes its stored internal details. Unknown or unmapped event types are excluded. Citizen and internal history use separate DTO types. |
| BR-33 | **Temporary passwords.** (a) Generated only by the server with a cryptographically secure RNG (`RandomNumberGenerator`), length 16, meeting the password policy, avoiding ambiguous characters (0/O, 1/l/I). Admins can never choose them. (b) Returned exactly once in the creating or resetting response (`Cache-Control: no-store`); never stored in plain text, logged, audited by value or retrievable. (c) Delivered **offline** by the administrator (in person or by phone), never through InfraPulse, email or chat. (d) The account is flagged *must change password*. The temporary password expires after the validity period (OQ-16) and the first login yields a restricted session (FR-AUTH-008). (e) Issuing one revokes all the user's refresh tokens and rotates the security stamp. Changing it revokes all tokens again and requires a fresh login. |
| BR-34 | **Assignment-scoped worker access.** Work logs, Before and After photos and assignment remarks belong to **one assignment**. A Field Worker can read them only for assignments where **they** are the assignee, whether active or historical. A worker never sees another worker's work logs, evidence, remarks or identity, even on the same issue. Historical assignments are read-only. Officers can see all assignments; administrators cannot (BR-37). |
| BR-35 | **Photo metadata stripping (mandatory).** Every uploaded photo (citizen and worker) is decoded and **re-encoded** server-side with all EXIF, XMP and IPTC metadata removed, **including embedded GPS coordinates**, after applying the EXIF orientation so the image displays correctly. Only the stripped re-encoded image is stored. The original bytes are never persisted. Files that cannot be decoded as a valid image are rejected. Decoding is bounded by the resource limits of BR-39, and the stored re-encoded file must not exceed the processed-output limit (BR-39); it is never downscaled to fit. |
| BR-36 | **Pre-assignment status.** When an issue in Verified or Reopened receives its first assignment of an assignment cycle (IT-04, IT-05), its current status is stored in `PreAssignmentStatus` in the same transaction. Reassignment (IT-08), start, submission and completion rejection never change it, however many times they occur. When a worker declines a Pending assignment (IT-07), the issue status is set to `PreAssignmentStatus` and the field is cleared, in the same transaction. Resolution (IT-10) clears it. The value is always the persisted field, never inferred from `ReopenCount`, history or assignments (an issue reopened from Rejected and re-verified has `ReopenCount` > 0 but must return to Verified). A missing value where one is required is a data-integrity fault: the operation fails and nothing is guessed. Enforced in Core and by DR-10. |
| BR-37 | **Administrator least privilege.** Administrator access is separated into five areas (section 6.5): (1) system administration (configuration view, audit log, system dashboard, synthetic demo import per BR-40); (2) user and role management; (3) master data and resolution policies; (4) operational issue management; (5) access to citizen personal data. Administrators hold areas 1–3 only. They do **not** list, open, search, map, print or export issues, assignments, work logs, history or evidence, and they never receive citizen contact details, precise coordinates or photos through any API, portal page, dashboard drill-down or export. Where an admin task must refer to issues (e.g. assignments blocking a deactivation, FR-ADM-004 AC-3), only **administrative issue references** (section 1.3) or counts are returned. **Citizen account data (OQ-24 resolved, DEC-39):** in user management an admin may see only a citizen account's ID, full name, email address **strictly as the account's login identifier**, role, account status, creation date and other minimum account-management fields (last login, must-change-password flag, lockout state). An admin may **not** see the citizen's phone number or any other contact channel, issue descriptions, citizen-submitted photographs, precise issue addresses or coordinates, operational issue history, or the citizen's complaint records and evidence. Seeing the login email never grants access to operational records. Aggregate analytics (FR-DSH) contain no PII and remain available. Officers keep full operational access (section 6). There is **no** exceptional admin access to individual issues in v1 (OQ-22 resolved, DEC-37; FR-ADM-010 is Won't-have): an officer acts instead. Enforced in the backend by role policies and role-shaped DTOs; an admin calling an issue, assignment, evidence, map or export endpoint receives `403`. |
| BR-38 | **Administrator bootstrap and recovery.** (a) The repository, images and default configuration contain **no** administrator credential. (b) The first Administrator is created exactly once, at startup, only when no `SystemBootstrap` record and no Administrator exist, from `Bootstrap:*` settings held in user-secrets (Development) or environment variables / a secret store (other environments) (FR-AUTH-010). (c) The bootstrap password must satisfy NFR-SEC-002 and be at least 16 characters; the account is flagged *must change password* with the temporary-password expiry (OQ-16), so the first login yields a restricted session. (d) The `SystemBootstrap` record (DR-11) is the single, persisted check that provisioning has happened; once it exists, restarts never create, reset or unlock an administrator, regardless of configuration. (e) Credential values are never logged, audited, echoed in errors or returned. (f) When no administrator can log in, the only recovery path is the explicit offline operator command of FR-AUTH-011, which takes a new one-time secret, forces a password change, revokes tokens, rotates the security stamp and is audited; there is no HTTP endpoint and no default credential. |
| BR-39 | **Image-processing limits.** Every uploaded image is processed within configurable limits (`ImageProcessingOptions`, section 9.1.1) in this order: (1) **incoming** byte size, per file (`MaxFileBytes`, never more than 5 MB) and per request, checked on the received bytes **before any decoding**; (2) extension, declared MIME type and signature (NFR-SEC-009); (3) dimensions, decoded pixel count and frame count read **from the image header before full decoding**; (4) full decode with a processing timeout and a per-instance concurrency limit; (5) EXIF orientation applied, all metadata removed (BR-35), re-encoded in the same format; (6) **processed** output size checked after re-encoding (`MaxOutputBytes`, never more than 10 MB); (7) stored; (8) evidence row saved. Only JPEG and PNG decoders are enabled. Images that are malformed, truncated, multi-frame or animated, or that exceed any limit, are rejected with a specific ProblemDetails type (section 9.1.1) and nothing is stored. A request with several photos is all-or-nothing, and the error identifies the failing file by position. Images are never downscaled in v1. **The two size limits are separate and cumulative:** the incoming limit (5 MB) applies to the uploaded bytes and the processed limit (10 MB) applies to the stored re-encoded output; the larger processed limit never permits an incoming file above 5 MB. An incoming file over its limit is rejected before decoding with `413` `image-too-large-bytes`; an output over its limit is rejected after re-encoding with `422` `image-output-too-large`, and nothing is stored. Default values were accepted by the owner (OQ-23 resolved, DEC-38). |
| BR-40 | **Synthetic demonstration data from approved fixture packs only (DEC-59, supersedes the upload design of DEC-40).** The demo import (FR-EVD-005) remains an administrator system-management function, available only in Development and Staging and refused by the import service itself in Production. Demo data comes only from **curated, version-controlled fixture packs** compiled into the application and approved through code review; arbitrary uploaded datasets are not accepted. Packs contain only fabricated identities and issue descriptions, emails on the reserved `.test` domain, empty phone fields, fabricated addresses and coordinates, and no photographs, binary files, passwords, secrets or Administrator accounts. A pack is validated completely before any database change and imported in one idempotent transaction, through normal validation, authorization and audit. Every created account and issue is flagged `IsSynthetic = true`. The flag is a classification marker, **not** proof that content is fictional; the approved-pack restriction is the primary control. |
| BR-41 | **Contact-information boundaries (DEC-61).** (a) **Administrators:** citizen account ID, full name, email as login identifier, role, account status and necessary account-management fields only; never citizen phone numbers or operational issue records (BR-37). (b) **Officers:** may see a citizen's phone number and email when operationally necessary, on the officer issue-detail view (SPA and Portal) under the Officer policy; contact data never appears in lists, maps, dashboards, exports or print summaries. (c) **Field Workers:** never see citizen phone numbers or other contact data; officers mediate coordination (OQ-12 resolved, DEC-51). (d) **Staff phone numbers** (Officer, Field Worker, Administrator) are **not collected** in v1: no staff phone field exists in registration, profile or account management, and `PhoneNumber` is stored only for Citizens. |

---

## 6. Authorization matrix

Legend: **✓** allowed · **Own** only the user's own resource · **Act** only where the user is the assignee of the issue's **active** assignment · **Hist** only the user's **own closed** assignment, read-only (BR-34, OQ-18) · **R** read-only · **Ref** administrative issue references or counts only, no PII (section 1.3, BR-37) · **✗** denied (`403`, or `404` for resource-scoped reads per BR-28).

The Admin column for lifecycle actions (✗) follows BR-02 (separation of duties; OQ-19 resolved, DEC-36). The Admin column for issue, assignment, evidence, map, print and export **reads** (✗) follows BR-37 (least privilege). There is no exceptional admin access to issues in v1 (OQ-22 resolved, DEC-37). These denials apply equally to the REST API, the MVC portal, dashboard drill-downs, exports, print views and evidence endpoints.

### 6.1 Issues and lifecycle

| Action | Citizen | Officer | Field Worker | Admin |
|---|---|---|---|---|
| Submit complaint | ✓ | ✗ | ✗ | ✗ |
| Add report photo (Submitted only) | Own | ✗ | ✗ | ✗ |
| List issues | Own | ✓ all | Act (via assignments) | ✗ (BR-37) |
| View issue details | Own | ✓ | Act; Hist = summary only (OQ-18) | ✗ (BR-37; no exceptional access in v1, OQ-22 resolved) |
| View citizen name / contact details | Own | ✓ on issue detail only, when operationally necessary (BR-41) | ✗ (OQ-12 resolved, BR-41) | ✗ (BR-37). In user management only: account ID, full name and email as login identifier; never phone or other contact channels (OQ-24 resolved) |
| View precise coordinates | Own | ✓ | Act; Hist ✗ (OQ-18) | ✗ (BR-37) |
| View citizen report photos | Own | ✓ | Act; Hist ✗ (OQ-18) | ✗ (BR-37) |
| View public history (public DTOs) | Own | ✓ | ✗ | ✗ (BR-37) |
| View internal history and audit fields | ✗ | ✓ | Events of their own assignments only | ✗ (BR-37) |
| Verify / reject | ✗ | ✓ | ✗ | ✗ (BR-02) |
| Change priority / department / target date | ✗ | ✓ | ✗ | ✗ (BR-02) |
| Assign / reassign worker | ✗ | ✓ | ✗ | ✗ (BR-02) |
| Request reopen | Own | ✗ | ✗ | ✗ |
| Approve / decline reopen request | ✗ | ✓ | ✗ | ✗ (BR-02) |
| Reopen directly | ✗ | ✓ | ✗ | ✗ (BR-02) |
| Export CSV / JSON, print summary | ✗ | ✓ | ✗ | ✗ (BR-37) |

### 6.2 Assignments and field work

| Action | Citizen | Officer | Field Worker | Admin |
|---|---|---|---|---|
| View an assignment, its work logs and remarks | ✗ | ✓ all | Act or Hist (**own assignment only**) | ✗ (BR-37) |
| View **another worker's** assignment, logs or evidence (same issue or not) | ✗ | ✓ | ✗ (`404`, BR-34) | ✗ (BR-37) |
| Accept / decline (Pending) | ✗ | ✗ | Act | ✗ |
| Start / progress / work log / resume | ✗ | ✗ | Act | ✗ |
| Upload Before photos (Accepted, InProgress) | ✗ | ✗ | Act | ✗ |
| Upload After photos (InProgress only) | ✗ | ✗ | Act | ✗ |
| Submit for completion (≥ 1 After photo) | ✗ | ✗ | Act | ✗ |
| Approve / reject completion | ✗ | ✓ (not if assignee; BR-11) | ✗ | ✗ (BR-02) |
| View own assignment history list | ✗ | — | ✓ | — |

### 6.3 Evidence files

| Evidence type | Citizen | Officer | Field Worker | Admin |
|---|---|---|---|---|
| CitizenReport photos | Own issue | ✓ | Act (Hist per OQ-18) | ✗ (BR-37) |
| Before photos | ✗ | ✓ | Own assignment only (Act or Hist) | ✗ (BR-37) |
| After photos of an **Approved** assignment | Own issue ✓ (BR-10 d) | ✓ | Own assignment only | ✗ (BR-37) |
| After photos of any **non-approved** assignment | ✗ | ✓ | Own assignment only | ✗ (BR-37) |

### 6.4 Administration, analytics and portal

| Action | Citizen | Officer | Field Worker | Admin |
|---|---|---|---|---|
| Analytics dashboard (aggregate KPIs, breakdowns, workload; FR-DSH-001 to 005) | ✗ | ✓ | ✗ | ✓ (aggregates only, no drill-down to issues) |
| Issue map (markers, popups; FR-MAP-002 to 004) | ✗ | ✓ | ✗ | ✗ (BR-37) |
| Administrative issue references in admin tasks (deactivation blocks, master-data usage counts, portal summary) | ✗ | — | ✗ | Ref |
| Admin system dashboard | ✗ | ✗ | ✗ | ✓ |
| Manage categories / departments / wards | ✗ | R (lookups) | R (lookups) | ✓ |
| Manage users / roles / password reset | ✗ | ✗ | ✗ | ✓ (citizen accounts: account identity fields only, BR-37) |
| Worker–department membership | ✗ | R | R (own) | ✓ |
| Resolution policies | ✗ | R | ✗ | ✓ |
| Audit log query | ✗ | ✗ | ✗ | ✓ |
| Demo import from approved fixture packs (synthetic only, never Production; BR-40) | ✗ | ✗ | ✗ | ✓ |
| MVC portal sign-in | ✗ | ✓ | ✗ | ✓ (master data, configuration, account management, audit and summary pages only) |
| Exceptional access to one issue (FR-ADM-010) | ✗ | — | ✗ | ✗ (not in v1; OQ-22 resolved, DEC-37) |
| Administrator recovery (FR-AUTH-011) | ✗ | ✗ | ✗ | ✗ (operator command outside the application) |
| Profile, change password, logout | ✓ | ✓ | ✓ | ✓ |

### 6.5 Administrator privilege areas (BR-37)

| Area | Administrator | Officer | Requirements |
|---|---|---|---|
| 1. System administration | ✓ configuration view (non-secret), audit log, system dashboard and aggregate-only analytics, synthetic fixture-pack import (Development / Staging only, BR-40) | ✗ | FR-ADM-009, FR-LIF-005, FR-DSH-001 to 006, FR-EVD-005, FR-MVC-009 |
| 2. User and role management | ✓ create, activate, deactivate, role, password reset, worker–department membership. For citizen accounts: account ID, full name, email (login identifier only), role, status, creation date and minimum account fields; **no** phone, other contact channels, issues or evidence (OQ-24 resolved) | ✗ | FR-ADM-004 to 006, FR-ADM-008, FR-MVC-008 |
| 3. Master data and configuration | ✓ categories, departments, wards, resolution policies | R (lookups) | FR-ADM-001 to 003, FR-ADM-007, FR-MVC-004 |
| 4. Operational issue management | ✗ no lifecycle actions of any kind (BR-02, DEC-36) and no issue, assignment, history, map, print or export access; aggregate dashboards and administrative issue references only | ✓ | FR-VER, FR-WRK-012/013, FR-LIF-003/004, FR-MAP-002 to 005, FR-EVD-003/004/006, FR-MVC-002/003/005 |
| 5. Citizen personal data (contact details, coordinates, photos) | ✗ (no exceptional access in v1; OQ-22 resolved). Login email visible only as an account identifier in area 2 | ✓ (section 6.1) | BR-28, BR-37, NFR-PRV-006 |

---

## 7. Data requirements

### 7.1 Logical entities

Physical design, including types, indexes and constraints, will be detailed in DATABASE.md after approval. This list is the agreed **logical** scope, including the four entities added during assessment (DEC-20).

| Entity | Purpose | Key attributes (logical) | Key relationships |
|---|---|---|---|
| Users (Identity) | All accounts | Id, Email (unique), FullName, PhoneNumber? (Citizens only; never collected for staff, BR-41), IsActive, IsSynthetic (BR-40), MustChangePassword, TemporaryPasswordExpiresAt?, SecurityStamp (Identity), CreatedAt | 1 role (via Identity UserRoles) |
| Roles (Identity) | The 4 fixed roles | Id, Name | Seeded, not editable |
| **RefreshTokens** | Rotation and revocation | Id, UserId, TokenHash (unique), FamilyId, CreatedAt, ExpiresAt, RevokedAt?, ReplacedByTokenId?, RevokedReason? | User 1–* RefreshTokens |
| IssueCategories | Master data | Id, Name (unique), Description?, IsActive, RowVersion | 1–* Issues |
| Departments | Master data | Id, Name (unique), Description?, IsActive, RowVersion | 1–* Issues; *–* Workers |
| Wards | Master data | Id, Code (unique), Name (unique), IsActive, RowVersion | 1–* Issues |
| **WorkerDepartments** | Worker ↔ department membership | WorkerId, DepartmentId (composite PK), AddedAt | Join table |
| **PriorityResolutionPolicies** | Configurable deadline per priority | Priority (PK, one of 4), ResolutionPeriodDays (1–365), UpdatedAt, RowVersion | Used by deadline calculation |
| Issues | Complaints | Id, ComplaintNumber (unique), ReporterId, CategoryId, WardId, DepartmentId?, Title, Description, AddressText, Latitude?, Longitude?, Status, Priority?, SubmittedAt, VerifiedAt?, DeadlineBaseDate? (**date**), TargetResolutionDate? (**date**), IsTargetDateOverridden, ResolvedAt?, LastClosedAt? (entry into Resolved/Rejected, for the reopen window), ReopenCount, PreAssignmentStatus? (Verified / Reopened; BR-36, DR-10), IsSynthetic (BR-40), RowVersion | Reporter 1–* Issues; 1–* Evidence, Assignments, History, ReopenRequests |
| WorkAssignments | One attempt by one worker | Id, IssueId, WorkerId, AssignedById, Status, ProgressPercent, AssignedAt, AcceptedAt?, StartedAt?, SubmittedAt?, ClosedAt?, ClosingReason?, CompletionRemark?, RowVersion | Issue 1–* Assignments; Worker 1–* Assignments; 1–* WorkLogs |
| WorkLogs | Append-only work diary | Id, AssignmentId, AuthorId, Remark, ProgressPercent?, HoursSpent?, CreatedAt | Assignment 1–* WorkLogs |
| IssueEvidence | Photo metadata (stripped file on storage) | Id, IssueId, AssignmentId?, Type (CitizenReport / Before / After), StorageKey, OriginalFileName (sanitised, display only), ContentType (of stored re-encoded file), SizeBytes (of stored file, ≤ `MaxOutputBytes`), Sha256 (of stored file), WidthPx, HeightPx, UploadedById, UploadedAt | Issue 1–* Evidence; Assignment 0..1–* Evidence |
| **IssueHistory** | Lifecycle timeline | Id, IssueId, AssignmentId?, EventType, IsPublic, ActorId, ActorRole, FromStatus?, ToStatus?, InternalDetails (JSON: old/new values, internal reasons; **never serialised to citizens**), PublicText? (citizen-visible reason or note, only for events whose allow-list includes it), OccurredAt | Issue 1–* History; public projection per BR-32 |
| **ReopenRequests** | Citizen reopen requests (DEC-03) | Id, IssueId, RequestedById, Reason, Status (Pending / Approved / Declined / Superseded†), ReviewedById?, ReviewNote? (citizen-visible), CreatedAt, ReviewedAt?, RowVersion | Issue 1–* ReopenRequests; **filtered unique index: one Pending per issue** (DR-08) |
| AuditLogs | Admin and data-change accountability | Id, ActorId? (null only for `System` / `System-Recovery` actions, BR-38), ActorRole (or `System`), Action, EntityType, EntityId, Changes (JSON old/new; no secrets), Reason?, CorrelationId, OccurredAt | None enforced (append-only log) |
| **SystemBootstrap** | Persisted proof that the initial administrator was provisioned (BR-38) | Id (PK, always 1), InitialAdminProvisionedAt, InitialAdminUserId | Single row (DR-11); references Users |

> *ReopenRequests* is a fifth new entity, beyond the four identified in the assessment. It is required by DEC-03 (citizen reopening requests must be reviewed by an officer and kept in history).
>
> † The `Superseded` status implements OQ-15 (resolved, DEC-53).
>
> *SystemBootstrap* is a sixth new entity, added in v0.3 for BR-38. `PreAssignmentStatus` on Issues was added in v0.3 for BR-36. `IsSynthetic` on Users and Issues was added in v0.4 for BR-40 (false for every record not created by a fixture-pack import). No entity was added in v0.5: fixture-pack idempotency uses the import's AuditLogs entry (ADR-011).

### 7.2 Data rules

| ID | Rule |
|---|---|
| DR-01 | Relational data is never stored as comma-separated values. Many-to-many relationships use join tables. |
| DR-02 | Enumerations (Status, Priority, EvidenceType, EventType) are stored as short strings or integers with **CHECK constraints** restricting the allowed values. |
| DR-03 | **Two kinds of time value.** (a) **Instants** (SubmittedAt, VerifiedAt, ResolvedAt, OccurredAt, etc.) are stored in UTC (`datetimeoffset` or UTC `datetime2`) and shown in IST. (b) **Business dates** (`DeadlineBaseDate`, `TargetResolutionDate`) are stored as SQL `date` / C# `DateOnly` and always mean an **IST calendar date**. Converting an instant to a business date always goes through one configured time-zone service (Asia/Kolkata) and the injected clock (`TimeProvider`); never `DateTime.Now`, the server's local time zone or the browser's time zone. (c) Date-range filters use IST calendar dates converted to UTC half-open intervals (FR-DSH-005 AC-2). (d) The complaint-number year is the IST year of `SubmittedAt`. |
| DR-04 | Issues, WorkAssignments, WorkLogs, IssueEvidence, IssueHistory, ReopenRequests and AuditLogs are **never hard-deleted** in v1. |
| DR-05 | Foreign keys use `NO ACTION` or `RESTRICT` on delete for business data. `CASCADE` is limited to pure child rows where the parent can never be deleted in practice (documented in DATABASE.md). |
| DR-06 | Filtered unique index: one active assignment per issue (BR-06). Composite indexes support the officer queues and dashboard filters. |
| DR-07 | Database objects created for Module 5 evidence: SEQUENCE (complaint numbers), at least one view (issue summary), one scalar or inline table-valued function (overdue / age), one stored procedure (dashboard aggregates). Triggers are documented for awareness only and not used for business logic. |
| DR-08 | **Filtered unique index** on ReopenRequests(IssueId) where `Status = 'Pending'` guarantees at most one Pending request per issue. A violation caused by a race is translated to `409 Conflict`, never `500`. |
| DR-09 | Historical, Before/After and citizen photos are linked to their owning assignment or issue so that access checks (BR-34, section 6.3) can be enforced in the query, not after loading. |
| DR-10 | **CHECK constraints on Issues for BR-36:** `PreAssignmentStatus` is NULL or one of `Verified`, `Reopened`; and `PreAssignmentStatus IS NOT NULL` **if and only if** `Status IN ('Assigned', 'InProgress', 'SubmittedForCompletion')`. Every transition updates both columns in the same statement, so the database rejects any state where the restore target is missing. |
| DR-11 | **SystemBootstrap** holds at most one row: primary key `Id` with `CHECK (Id = 1)`. The row is inserted in the same transaction as the bootstrap administrator (or by the backfill of FR-AUTH-010 AC-4) and is never updated or deleted by the application. A concurrent second insert fails on the primary key, which makes provisioning safe across instances. |

### 7.3 Data classification

| Class | Examples | Handling |
|---|---|---|
| Secret | Password hashes, **temporary passwords** (exist in plain text only in the single response that delivers them), **bootstrap and recovery passwords** (exist only in the secret store for the provisioning or recovery run, BR-38), refresh-token hashes, security stamps, JWT signing key, connection strings | Never logged, never returned by any API, never in source control |
| Personal (PII) | Citizen name, email, phone (staff phones are not collected, BR-41); precise coordinates linked to a citizen; photos | Role-restricted (section 6). Administrators see only a citizen's account ID, full name and email **as login identifier** in user management, never phone, other contact channels, coordinates, photos or issue data (BR-37, OQ-24 resolved). Excluded from logs (NFR-LOG-003) and exports |
| Operational | Issue text, status, priority, department, work logs | Role-restricted per section 6 |
| Reference | Categories, departments, wards, policies | Readable by all authenticated users |
| Synthetic (demo) | Records created from an approved fixture pack (`IsSynthetic = true`) | Fabricated content only, from code-reviewed packs (BR-40); no photographs, real addresses or contact details; Development / Staging only; otherwise handled like the class it imitates |

> **Capstone data rule (NFR-DEP-006).** `IsSynthetic` marks fixture-pack records only. Records created manually in the capstone environment (registered citizen accounts, staff accounts, issues, addresses, coordinates, photographs and evidence) carry `IsSynthetic = false` but must still be fabricated: the synthetic-data restriction covers the whole v1 environment, not only fixture-pack imports. The Personal (PII) class above defines how such fields are protected; it does not permit real personal data in v1.

### 7.4 Retention (v1 assumption and future policy requirements)

**v1 assumption (ASM-07), limited to the controlled capstone environment:** every record is kept **indefinitely**: issues, assignments, work logs, evidence files, history, audit logs, reopen requests, deactivated user accounts and citizen personal data. Nothing is archived, anonymised or deleted, and no citizen self-service account deletion exists in v1. This keeps the capstone scope manageable and preserves complete accountability. Because v1 holds only synthetic or fabricated data (NFR-DEP-006), this is **not** a retention policy for real personal data, and no production retention claim is made. It is **not** an acceptable policy for a real municipality. Before any production use (NFR-DEP-007), the policies below must be defined, with privacy-law obligations (e.g. India's Digital Personal Data Protection Act, 2023) reviewed by the data owner.

| ID | Future policy requirement (not in v1) | Notes |
|---|---|---|
| FUT-RET-01 | **Retention schedule:** how long each record class (section 7.3) is kept after an issue closes | Needs the municipality's records-management rules |
| FUT-RET-02 | **Archival:** move closed issues older than N years and their evidence to cheaper archive storage, still queryable for audits | Fits the storage adapter (DEC-18) |
| FUT-RET-03 | **Anonymisation / pseudonymisation:** on account deletion or after retention expiry, replace citizen identity and contact data and blur or remove photos while keeping operational statistics | Must keep dashboards and audit integrity valid |
| FUT-RET-04 | **Deletion:** a process for lawful erasure requests, including evidence files and backups, with an audit record of the deletion itself | Conflicts with the append-only rules (DR-04) need an explicit exception design |
| FUT-RET-05 | **Citizen account closure** self-service | Depends on FUT-RET-03 |
| FUT-RET-06 | **Log retention:** maximum retention for application logs (Serilog files / log platform) | Application logs must already contain no PII (NFR-LOG-003) |

---

## 8. External interfaces

### 8.1 User interfaces (Angular SPA)

| Area | Screens |
|---|---|
| Public | Login, Register |
| Citizen | Home, Report issue (form + map picker + photo upload), My complaints, Complaint detail and timeline, Reopen request, Profile |
| Officer | Dashboard (KPIs, charts), Queues, Issue list (filters), Issue detail (verify, reject, priority, department, target, assign, reassign, reopen, completion review, full timeline, assignments), Issue map, Reopen requests, Exports |
| Field Worker | My assignments, Assignment detail (map, photos, accept, decline, start, progress, work logs, evidence upload, submit, resume), History |
| Admin | System dashboard, Users, Roles, Categories, Departments, Wards, Worker departments, Resolution policies, Audit log, Demo fixture packs |
| Shared | Profile, Change password, Not found, Access denied, Error page, Print view |

UI conventions: English only, Bootstrap 5.3, responsive from 360 px wide upward, WCAG 2.2 AA target (NFR-ACC), role-specific navigation and dashboards, shared UI components (ADR-018, ADR-019). No business logic in Angular. Maps (Leaflet/OpenStreetMap) appear only in authorised views, never for administrators and never publicly; analytics use Chart.js.

### 8.2 MVC portal UI

Sign-in, Home (summary), **Officer:** Issue search, Issue details, Printable report. **Administrator:** Category list/edit (and optionally department and ward), Account management (FR-MVC-008), Audit log (FR-MVC-009), Configuration (read-only). Administrators never see issue pages (BR-37).

### 8.3 REST API (summary)

The full contract goes in API.md after approval. Base path `/api/v1`. JSON (camelCase) request and response bodies; multipart/form-data for uploads.

| Resource group | Representative endpoints |
|---|---|
| Auth | `POST auth/register`, `POST auth/login`, `POST auth/refresh`, `POST auth/logout`, `GET/PUT me`, `POST me/password` |
| Issues | `GET/POST issues`, `GET issues/{id}`, `POST issues/{id}/photos`, `GET issues/{id}/history`, `GET issues/{id}/assignments` |
| Issue actions | `POST issues/{id}/verify`, `/reject`, `/assign`, `/reassign`, `/reopen`; `PUT issues/{id}/priority`, `/department`, `/target-date` |
| Reopen requests | `POST issues/{id}/reopen-requests`, `GET reopen-requests`, `POST reopen-requests/{id}/approve`, `/decline` |
| Assignments | `GET assignments` (worker: own), `GET assignments/{id}`, `POST assignments/{id}/accept`, `/decline`, `/start`, `/progress`, `/resume`, `/complete`, `/approve`, `/reject-completion`; `GET/POST assignments/{id}/work-logs`, `POST assignments/{id}/photos` |
| Evidence | `GET evidence/{id}/content` |
| Analytics | `GET analytics/dashboard`, `GET analytics/workload`, `GET analytics/map` |
| Exports | `GET exports/issues.csv`, `GET exports/issues.json` |
| Lookups (minimal API) | `GET lookups/categories`, `/departments`, `/wards`, `/priorities` |
| Admin | `admin/users`, `admin/users/{id}/role`, `/activate`, `/deactivate`, `/reset-password`, `/departments`; `admin/categories`, `admin/departments`, `admin/wards`, `admin/resolution-policies`, `admin/audit-logs`, `GET admin/demo-fixtures`, `POST admin/demo-fixtures/{packId}/import` (no upload endpoint) |
| Health | `GET /health` (anonymous) |

Administrators receive `403` from every Issues, Issue actions, Assignments, Evidence, `analytics/map` and Exports endpoint (BR-37). No bootstrap or recovery endpoint exists (BR-38).

**Lifecycle actions are modelled as action sub-resources (`POST .../verify`), not generic `PATCH status`**, so each transition has its own validation, authorization policy and audit event.

Status code conventions: `200`, `201` + `Location`, `204`; `400` validation (ProblemDetails with `errors`); `401`; `403`; `404` (including concealed resources); `409` (`invalid-transition`, `concurrency-conflict`, `evidence-required`, `conflict`); `413` incoming payload too large (`image-too-large-bytes` per file, `upload-request-too-large` per request; checked before decoding); `415` unsupported media type; `422` image could not be processed within limits (`image-dimensions-exceeded`, `image-pixel-count-exceeded`, `image-multiframe-not-allowed`, `image-malformed`, `image-processing-timeout`, and `image-output-too-large` for the processed-output limit after re-encoding; BR-39); `429` rate limited; `503` image processing busy (`image-processing-busy`, with `Retry-After`); `500` (generic message + `traceId`, no stack trace outside Development).

### 8.4 Map tiles

OpenStreetMap standard tiles, requested by the browser directly. Visible attribution "© OpenStreetMap contributors" is required. The Content Security Policy must allow the tile host. No server-side calls to OpenStreetMap services in v1.

### 8.5 File storage interface

A storage abstraction (save, open read stream, delete-not-exposed) with a local-disk implementation in v1. A cloud object-storage adapter is a documented extension point (DEC-18).

---

## 9. Non-functional requirements

Each NFR has a verification method: **T** automated test · **I** inspection or review · **D** demonstration · **A** analysis or measurement.

### 9.1 Security (NFR-SEC)

| ID | Requirement | Verify |
|---|---|---|
| NFR-SEC-001 | Passwords are hashed by ASP.NET Core Identity's password hasher. Plain-text passwords are never stored or logged. | I, T |
| NFR-SEC-002 | Password policy: ≥ **12** characters, upper, lower, digit and non-alphanumeric characters (ADR-025). Lockout after 5 failures for 15 minutes. | T |
| NFR-SEC-003 | JWT: HMAC-SHA256 signing key ≥ 256 bits from secrets configuration; validates issuer, audience, lifetime and signing key, with clock skew ≤ 30 s; 15-minute lifetime. | T, I |
| NFR-SEC-004 | Refresh tokens: cryptographically random, stored **hashed**, 7-day lifetime, one-time use with rotation, family revocation on reuse; delivered in an HttpOnly, Secure, SameSite=Strict cookie scoped to the auth path. | T |
| NFR-SEC-005 | CSRF: SPA state-changing calls use bearer tokens (not cookie-authenticated). The refresh endpoint (cookie-based) requires a custom header and SameSite=Strict. All MVC portal POSTs require anti-forgery tokens. | T, I |
| NFR-SEC-006 | CORS allows only the configured SPA origin(s) per environment. Never `*` with credentials. | T, I |
| NFR-SEC-007 | All data access goes through EF Core parameterised queries. Raw SQL is used only through parameterised APIs. No string-concatenated SQL. | I (Sonar), T |
| NFR-SEC-008 | Every resource-scoped endpoint performs an **ownership or assignment check** in addition to the role check (BR-28). Covered by automated negative tests for each role. | T |
| NFR-SEC-009 | Uploads: extension allow-list (.jpg, .jpeg, .png), declared MIME type check, **magic-byte signature check**, incoming size limit (5 MB per file, request limit enforced at server; separate from the 10 MB processed-output limit of BR-39), count limits, server-generated storage name (GUID), storage root outside the web root, path-traversal-safe resolution, client filename used for display only after sanitising. Decoding and re-encoding are additionally bounded by NFR-SEC-019. | T |
| NFR-SEC-010 | Security headers: HSTS (non-development), `X-Content-Type-Options: nosniff`, `Referrer-Policy`, a Content Security Policy for the SPA and portal, `X-Frame-Options: DENY`. | I, T |
| NFR-SEC-011 | Rate limiting on login, register and refresh (e.g. 10 requests per minute per IP) returning `429`. | T |
| NFR-SEC-012 | Secrets (JWT key, connection strings, bootstrap administrator password, BR-38) come from user-secrets (Development) or environment variables or a secret store (other environments). Never committed. CI fails on detected secrets where tooling allows. | I |
| NFR-SEC-013 | Dependencies are scanned for known vulnerabilities in CI (`dotnet list package --vulnerable`, `npm audit`). High or critical findings block release or are documented with justification. | A |
| NFR-SEC-014 | Error responses never expose stack traces, SQL or internal paths outside Development. | T |
| NFR-SEC-015 | An **OWASP Top 10:2025** threat assessment covering all ten categories, with InfraPulse-specific scenarios, mitigations and linked tests, is maintained in SECURITY.md. SSRF (part of A01:2025) is analysed even though v1 makes no server-side outbound URL requests. SECURITY.md also maps each 2021 category to its 2025 counterpart, because HCL Module 20 concepts use the 2021 names (ADR-028). No compliance is claimed without an actual assessment. | I |
| NFR-SEC-016 | Temporary passwords follow BR-33: CSPRNG generation, one-time display, `no-store`, never logged or audited by value, offline delivery, expiry (OQ-16), forced change via a restricted session, token revocation and security-stamp rotation on issue and on change. | T, I |
| NFR-SEC-017 | Security-sensitive account changes (deactivation, role change, password reset or change) revoke refresh tokens **immediately**, and existing access tokens are rejected within **60 s** through per-request security-stamp validation using an in-memory cache, valid for the single-instance v1 deployment (OQ-17 resolved, DEC-55, ADR-026). Multi-instance hosting would need a distributed cache (ADR-040). | T |
| NFR-SEC-018 | **Administrator bootstrap and recovery** follow BR-38, FR-AUTH-010 and FR-AUTH-011: no default or hard-coded credential (automated scan of source and `appsettings*.json`); provisioning at most once, guarded by the `SystemBootstrap` record; restarts never reset an administrator; invalid or missing bootstrap settings fail startup without printing values; forced password change and expiry; recovery only through an audited offline command, never over HTTP. Tests: provisioning on an empty database, restart idempotency, concurrent provisioning, backfill when an admin exists, and a log-capture test proving the password never appears. | T, I |
| NFR-SEC-019 | **Image-processing resource limits** per BR-39 and section 9.1.1: header-first dimension and pixel-count checks, single-frame JPEG/PNG only, processing timeout, bounded concurrent decodes, separate incoming-size (5 MB, before decoding, `413`) and processed-output-size (10 MB, after re-encoding, `422`) limits, all-or-nothing multi-file requests, specific ProblemDetails types, all limits configurable and validated at startup. | T, I |

#### 9.1.1 Image-processing configuration (BR-39, NFR-SEC-019)

All values are bound to `ImageProcessingOptions` from configuration and validated at startup (`ValidateOnStart`); a value outside its allowed range stops startup. The **defaults** were accepted by the owner (**OQ-23 resolved**, DEC-38). The **allowed range** is what configuration may set without an SRS change; ranges may only tighten, never exceed, the 5 MB incoming and 10 MB processed ceilings.

| Setting | Default (accepted, OQ-23) | Allowed range (configuration option) | Failure response |
|---|---|---|---|
| `MaxFileBytes` (incoming, per file) | 5 MB (unchanged from NFR-SEC-009) | 1–5 MB (5 MB is a hard ceiling) | `413` `image-too-large-bytes`, before decoding |
| `MaxRequestBytes` (incoming, per request) | 26 MB (5 × 5 MB + form fields) | ≥ `MaxFilesPerRequest` × `MaxFileBytes` + 1 MB, at most 26 MB | `413` `upload-request-too-large` |
| `MaxFilesPerRequest` | 5 | 1–5 | `400` |
| `AllowedFormats` | JPEG, PNG | Subset of {JPEG, PNG} | `415` `unsupported-image-type` |
| `MaxWidthPx` / `MaxHeightPx` | 8192 / 8192 | 1024–16384 each | `422` `image-dimensions-exceeded` |
| `MaxDecodedPixels` | 40,000,000 (about 160 MB at 4 bytes per pixel) | 1,000,000–100,000,000 | `422` `image-pixel-count-exceeded` |
| `MaxFrames` | 1 (animated or multi-frame images rejected) | 1 (fixed in v1) | `422` `image-multiframe-not-allowed` |
| `ProcessingTimeoutSeconds` | 10 per image | 2–60 | `422` `image-processing-timeout` |
| `MaxConcurrentDecodes` | 2 per application instance | 1–16 | — |
| `DecodeQueueWaitSeconds` | 5 | 0–30 | `503` `image-processing-busy` + `Retry-After` |
| `MaxOutputBytes` (processed, per stored image) | 10 MB per re-encoded image | 1–10 MB (10 MB is a hard ceiling) | `422` `image-output-too-large`, after re-encoding |
| `JpegQuality` | 85 | 70–95 | — |
| Downscaling | Not performed in v1 | Fixed | — |

**Incoming vs processed size.** `MaxFileBytes` limits what the client sends and is enforced on the received bytes before any decoding. `MaxOutputBytes` limits what is stored and is enforced after orientation correction, metadata removal and re-encoding. They are independent checks with different error types; neither relaxes the other. A re-encoded image can occasionally be larger than its input (for example a PNG re-compressed less efficiently), which is why the processed limit exists. Oversized output is rejected, never downscaled.

Undecodable, truncated or structurally invalid files return `422` `image-malformed`. Metadata removal covers EXIF (including GPS), XMP, IPTC, comments and embedded thumbnails; an embedded ICC colour profile is also removed and images are treated as sRGB. PNG stays PNG and JPEG stays JPEG. The timeout is enforced through a `CancellationToken`; architecture must confirm that the chosen imaging library honours cancellation and memory limits (alongside the licence check of NFR-PRV-004), otherwise processing must run where a hard limit can be applied. Effective values appear on the configuration page (FR-ADM-009).

### 9.2 Privacy (NFR-PRV)

| ID | Requirement | Verify |
|---|---|---|
| NFR-PRV-001 | Citizen contact details are never returned to Field Workers or other citizens. Administrator access is limited further by NFR-PRV-006. | T |
| NFR-PRV-002 | Coordinates and photos follow section 6 strictly. API DTOs are role-shaped (no "hidden in UI only" fields). | T, I |
| NFR-PRV-003 | Exports exclude citizen contact details. | T |
| NFR-PRV-004 | **(M, mandatory)** All metadata (EXIF, XMP, IPTC, **including embedded GPS**) is stripped from **every** uploaded photo by server-side re-encoding before storage (BR-35). Automated tests upload fixture images containing GPS EXIF and assert the stored file has no metadata and still decodes. The imaging library is chosen in architecture after a licence check; that choice does not make the requirement optional. | T |
| NFR-PRV-005 | Citizen-facing history is produced only through public DTOs (BR-32). A contract test fails if a public DTO serialises any property outside the allow-list. | T |
| NFR-PRV-006 | **Administrator least privilege (BR-37).** Administrators receive no citizen contact details, precise coordinates, photos, issue text or issue history through any API, portal page, dashboard, export or print view. The only citizen data an administrator receives is the account identity in user management: account ID, full name, email **as login identifier**, role, status, creation date and minimum account fields; never the phone number or other contact channels (OQ-24 resolved). Enforced by backend policies and admin-specific DTOs. Integration tests call every issue, assignment, evidence, map and export endpoint and every Portal issue page with an Administrator token and expect `403`, and a contract test asserts that admin DTOs (user management, deactivation blocks, portal summary, dashboards) contain only allowed fields (in particular, no `phoneNumber` on any admin user DTO). | T |
| NFR-PRV-007 | **Synthetic-only demo data from approved fixture packs (BR-40).** No upload path for datasets exists. Every shipped pack is checked by an automated test (`.test` emails only, empty phones, no binary, image, password or secret fields, no Administrator accounts, coordinates inside the bounding box). Import tests: Production refused by the service with nothing written; whole-pack validation before writes; rollback on failure; idempotent re-import; concurrent imports serialised; `IsSynthetic` set; result contains no personal fields; import audited. | T, I |

### 9.3 Performance (NFR-PERF)

Measured on a developer machine with about 10,000 seeded issues.

| ID | Requirement | Verify |
|---|---|---|
| NFR-PERF-001 | Paged list endpoints: p95 ≤ 500 ms. Detail endpoints: p95 ≤ 300 ms. | A |
| NFR-PERF-002 | Dashboard endpoint: p95 ≤ 1 s for any filter combination. | A |
| NFR-PERF-003 | All list endpoints are paged (max page size 100). No unbounded queries. Read-only queries use no-tracking. | I, T |
| NFR-PERF-004 | Indexes on the main filter columns are justified with execution-plan evidence in `database/reports/`. | A |
| NFR-PERF-005 | The Angular initial bundle stays within the CLI budget. Role areas are lazy-loaded. | A |

### 9.4 Accessibility and usability (NFR-ACC)

| ID | Requirement | Verify |
|---|---|---|
| NFR-ACC-001 | WCAG 2.2 AA target (no conformance claimed without an assessment): semantic HTML, labelled form controls, sufficient contrast, visible focus, full keyboard operation. | I, A (Lighthouse / axe) |
| NFR-ACC-002 | Status is never conveyed by colour alone: badges carry text, and map markers have text popups plus the list alternative. | I |
| NFR-ACC-003 | Charts have an equivalent data table. | I |
| NFR-ACC-004 | Responsive layout from 360 px (mobile workers and citizens) to desktop. | D |
| NFR-ACC-005 | Validation messages appear next to fields and are announced to assistive technology (`aria-describedby`, `aria-live` for summaries). | I |

### 9.5 Reliability and integrity (NFR-REL)

| ID | Requirement | Verify |
|---|---|---|
| NFR-REL-001 | Every lifecycle command (state change + history + related rows) runs in a single database transaction. | T |
| NFR-REL-002 | Optimistic concurrency per BR-20, covered by concurrency tests. | T |
| NFR-REL-003 | IssueHistory, WorkLogs and AuditLogs are append-only (FR-LIF-006). | I, T |
| NFR-REL-004 | A file is written to storage before its evidence row is committed. If the database commit fails, the orphaned file is deleted (best effort) and the failure is logged. | T |
| NFR-REL-005 | `/health` reports application and database connectivity. | T |

### 9.6 Logging and monitoring (NFR-LOG)

| ID | Requirement | Verify |
|---|---|---|
| NFR-LOG-001 | Serilog structured logging with message templates (no string interpolation), enriched with correlation id, environment and user id (not name or email). | I |
| NFR-LOG-002 | Levels: Information for business milestones (submit, verify, reject, assign, reassign, start, complete, approve, reopen); Warning for refused transitions, concurrency conflicts and validation spikes; Error for unhandled exceptions; Debug for diagnostics in Development only. | I |
| NFR-LOG-003 | **Never logged:** passwords, tokens, refresh tokens, authorization headers, connection strings, citizen email, phone, full name, exact coordinates, file contents. | I, T (log-capture test) |
| NFR-LOG-004 | Security events logged: login success/failure, lockout, refresh reuse detection, `403` denials on resource access, role changes, deactivations, administrator bootstrap and recovery (BR-38), and demo imports and refused demo-import attempts (BR-40). | T |
| NFR-LOG-005 | Application logs (Serilog: console and rolling file; container stdout) are kept separate from business audit and history (database) (DEC-10). | I |
| NFR-LOG-006 | Unhandled exceptions are caught by global exception-handling middleware, logged once with a correlation id, and returned as ProblemDetails with the same `traceId`. | T |

### 9.7 Maintainability (NFR-MNT)

| ID | Requirement | Verify |
|---|---|---|
| NFR-MNT-001 | Dependency direction: API and Portal → Infrastructure → Core (API and Portal reference Core directly for contracts); Core references no other project and no infrastructure packages. Checked by an architecture test (ADR-002). | T |
| NFR-MNT-002 | EF Core entities are never returned from the API. DTOs and view models only. | I, T |
| NFR-MNT-003 | Nullable reference types on, analyzers on, warnings tracked. `.editorconfig` enforced. TypeScript `strict` mode on, no unjustified `any`. | I |
| NFR-MNT-004 | Explanatory comments in Hinglish (CON-05). XML documentation on public Core and API contracts. | I |
| NFR-MNT-005 | NuGet versions are centrally managed. SDK pinned via `global.json`. | I |
| NFR-MNT-006 | SonarQube quality gate: no new blocker or critical issues; duplication ≤ 3% on new code. | A |

### 9.8 Testability and quality (NFR-TST)

| ID | Requirement | Verify |
|---|---|---|
| NFR-TST-001 | Backend tests use xUnit v3, Moq and WebApplicationFactory (ADR-031). Line coverage **targets**: ≥ 60% overall and ≥ 80% for the Core state machines and business services. Targets are not achieved metrics; only measured coverage is reported. | A |
| NFR-TST-002 | Frontend tests use **Jasmine with the Karma runner**, configured explicitly instead of the Angular CLI's Vitest default (ADR-032). Line coverage target ≥ 60% (DEC-21). | A, I |
| NFR-TST-003 | Every transition in sections 4.2 and 4.3 has a positive unit test, and representative invalid transitions have negative tests. BR-36 tests cover: decline after the first assignment from Verified and from Reopened; decline after multiple reassignments (FR-VER-008 AC-4); an issue reopened from Rejected and re-verified (returns to Verified although `ReopenCount` > 0); and the DR-10 CHECK constraint rejecting an inconsistent row (against SQL Server). | T |
| NFR-TST-004 | Every row of the authorization matrix (section 6) has at least one integration test (WebApplicationFactory), including cross-citizen and cross-worker access attempts. | T |
| NFR-TST-005 | At least one integration test suite runs against real SQL Server via TestContainers (from M8, needs Docker). | T |
| NFR-TST-006 | Tests are deterministic: time is injected through `TimeProvider`, with no dependence on wall-clock time. | I |
| NFR-TST-007 | Date and time-zone boundary tests cover: verification near IST midnight, overdue flip at 00:00 IST, UTC/IST date-range filters, reprioritisation producing an immediately overdue issue, and the complaint-number year at the IST new-year boundary. Tests pass regardless of the host machine's time zone. | T |
| NFR-TST-008 | Concurrency tests cover: two simultaneous assignments, simultaneous reopen-request creation, double review of one reopen request, and direct reopen racing a request. Run against SQL Server (from M8 via TestContainers) because the in-memory provider does not enforce filtered unique indexes. | T |
| NFR-TST-009 | Image-limit tests use generated fixtures: valid camera-size JPEG and PNG, oversized dimensions, a pixel-count decompression bomb (small file, huge declared size), animated / multi-frame images, truncated and corrupt files, and a polyglot file. They assert the specific ProblemDetails type, that bombs are refused before full decoding, that nothing is stored on any rejection, all-or-nothing multi-file behaviour, and the busy (`503`) path using a test-configured concurrency limit of 1. Size tests: a file of exactly 5 MB passes the incoming check; 5 MB + 1 byte is rejected with `413` `image-too-large-bytes` without decoding (asserted by a decoder spy); an output over `MaxOutputBytes` is rejected with `422` `image-output-too-large` (using a test-configured low limit or a high-entropy PNG fixture) and nothing is stored. Timeouts are tested with an injected slow processor, not real slow images. | T |
| NFR-TST-010 | Required test categories (ADR-033): (1) domain state machines; (2) business rules; (3) role and resource authorization matrix, API and Portal; (4) API integration; (5) SQL Server constraints and concurrency; (6) image-processing security; (7) Angular components, services and interceptors; (8) end-to-end citizen-to-resolution workflow, as an API-level acceptance test plus a documented manual UI walkthrough; (9) security (authentication, CSRF, headers, rate limits, secret and PII log scans); (10) accessibility checks (Lighthouse/axe). No test is reported as passing without execution. | T, A |

### 9.9 Deployment and operations (NFR-DEP)

| ID | Requirement | Verify |
|---|---|---|
| NFR-DEP-001 | Configuration per environment: Development, Staging, Production (`appsettings.{Env}.json`, Angular environment files). In v1, Development and Staging are the configurations used inside the capstone environment. The Production configuration is illustrative and reserved for future evolution; it is not a supported v1 deployment target (NFR-DEP-006). | I |
| NFR-DEP-002 | Multi-stage Dockerfiles for API, SPA (served by a static web server) and MVC portal; Docker Compose for API, SPA, portal and SQL Server locally. | D |
| NFR-DEP-003 | GitHub Actions CI: restore, build, test with coverage, frontend build and test, vulnerability scan, Sonar analysis, image build. Runs blocked until repository ownership is verified (EXT-02). | D |
| NFR-DEP-004 | EF Core migrations are applied explicitly (CLI or idempotent script), never with automatic `EnsureCreated` in Staging or Production. | I |
| NFR-DEP-005 | A cloud reference architecture (Azure, AWS and GCP equivalents) is documented. Actual cloud deployment is optional; no paid cloud hosting (ADR-036). | I |
| NFR-DEP-006 | **Capstone release boundary (DEC-60).** v1 is a capstone/demonstration release, not a production municipal service, and must not be presented as production-ready: (a) the **whole v1 capstone environment** holds only synthetic or fabricated data, whatever its source: fixture-pack imports (BR-40); manually registered citizen accounts; manually created officer, field-worker and administrator accounts; issue descriptions and other free text; addresses and coordinates; uploaded photographs and evidence; and any other record that could represent a real person or a real citizen complaint. Testers use fabricated identities, email addresses on the reserved `.test` domain, fabricated addresses and non-personal test images, and never real citizen data, real citizen photographs, actual personal contact details or precise personal locations. `IsSynthetic = false` on a manually created record does not permit real data (section 7.3); (b) no real citizen onboarding; (c) no real citizen photographs or precise personal locations; (d) no public or production deployment: Production is not a supported v1 deployment target, and every Production configuration or environment reference in v1 (for example NFR-DEP-001, NFR-DEP-004, FR-AUTH-010, BR-40) is illustrative or reserved for future evolution; (e) no production data-retention claim (ASM-07 applies to the capstone environment only); (f) any deployment for a real municipality first requires the production-readiness preconditions of NFR-DEP-007 (ADR-039). | I |
| NFR-DEP-007 | **Production-readiness preconditions (not v1 features).** Before any deployment for a real municipality, the following must be designed, reviewed and approved: (a) data retention and deletion (FUT-RET-01, FUT-RET-04); (b) archival and anonymisation (FUT-RET-02, FUT-RET-03); (c) privacy and legal review, including India's DPDP Act 2023; (d) backup and recovery; (e) an independent security assessment; (f) operational monitoring and alerting; (g) deployment and incident-response procedures. Recorded as deferred decision ADR-039. | I |

### 9.10 Compatibility (NFR-CMP)

| ID | Requirement | Verify |
|---|---|---|
| NFR-CMP-001 | Latest two versions of Chrome, Edge and Firefox, desktop and Android Chrome. | D |
| NFR-CMP-002 | The UI language is English in v1. Dates are shown in IST, format `dd MMM yyyy, HH:mm`. | I |

---

## 10. Out of scope and future extensions

**Won't have in v1** (any of these needs explicit approval before being added):

- Email or SMS notifications, and self-service password reset by email (DEC-13).
- Duplicate-complaint auto-detection (DEC-12).
- A public or anonymous issue map (DEC-04).
- Ward- or department-scoped officer permissions (DEC-05).
- Dynamic, admin-editable permissions (DEC-06).
- Exceptional (break-glass) administrator access to individual issues (FR-ADM-010; OQ-22 resolved, DEC-37).
- Any administrator participation in issue lifecycle actions (BR-02; OQ-19 resolved, DEC-36).
- The `Cancelled` issue state (DEC-11).
- AI image recognition, predictive maintenance, IoT sensors, disaster management, contractor marketplace, financial management.
- AI-based or automated classification, prioritisation or assignment; assignment is always manual and officer-controlled (ADR-008, ADR-009).
- Payments, push notifications, and any production deployment or real citizen onboarding (NFR-DEP-006).
- Arbitrary upload of demonstration datasets (BR-40).
- Microservices, Kubernetes deployment, advanced GIS analytics, ward polygons.
- Hindi or regional-language UI.
- Native mobile apps (responsive web only).
- Data retention schedules, archival, anonymisation, lawful deletion and citizen account closure (future policy requirements FUT-RET-01 to 06, section 7.4).

**Documented future evolution** (ADR material): ward or department scoping; domain events (IssueSubmitted, IssueAssigned, IssueResolved) published to a broker; cloud object storage adapter; notification service; working-day calendars for deadlines.

---

## 11. Traceability

### 11.1 Functional area → milestone

| Area | Requirements | Milestone |
|---|---|---|
| F1 Identity | FR-AUTH-001 … 011 | M1 |
| F2 Reporting | FR-ISS-001 … 007, 009 | M2 |
| F2 Reopen request | FR-ISS-008 | M5 |
| F3 Verification and assignment | FR-VER-001 … 010 | M3 |
| F3 Reopen review and reopen | FR-VER-011, 012 | M5 |
| F4 Field operations | FR-WRK-001 … 013 | M4 |
| F5 Lifecycle and audit | FR-LIF-001 … 004 (built alongside M2–M4), 005 … 007 | M5 |
| F6 Map | FR-MAP-001 (M2), 002 … 005 | M6 |
| F7 Dashboards | FR-DSH-001 … 006 | M6 |
| F8 Administration | FR-ADM-001 … 009 (lookups seeded in M2); FR-ADM-010 is Won't (v1): only its AC-4 negative check is verified | M7 |
| F9 Evidence and export | FR-EVD-001, 002 (M2); 003 … 006 | M7 |
| F10 MVC portal | FR-MVC-001 … 009 | M7 |
| NFRs | Section 9 | Continuous; verified in M8, M9 |

### 11.2 Requirement → HCL module (summary)

The concept-level matrix (every syllabus concept, its planned evidence and status) is in **[TRACEABILITY.md](TRACEABILITY.md)**.

| HCL module | Principal requirements and artifacts |
|---|---|
| 1 C# fundamentals | Core domain (sections 4–5), console-demos/CSharpFundamentals |
| 2 Modern C# / .NET | Async services, LINQ in FR-DSH, options/configuration (NFR-SEC-012, NFR-DEP-001), console-demos/DotNetUtilities |
| 3 Git | Repository workflow (CON-07) |
| 4 Build / IDE / debugging | Solution structure (NFR-MNT-005), docs/debugging |
| 5 SQL | Section 7, DR-01 … 07, NFR-PERF-004, console-demos/InfraPulse.DataTool |
| 6 ASP.NET Core / REST | Section 8.3, FR-MVC, BR-19, BR-20 |
| 7 Security | FR-AUTH, section 6, BR-02, BR-37, BR-38, BR-40, NFR-SEC-001 … 006, NFR-PRV-006, NFR-PRV-007 |
| 8 Testing | NFR-TST |
| 9 Logging | NFR-LOG |
| 10 SOLID / patterns | NFR-MNT-001, storage abstraction (8.5), deadline policy (BR-15) |
| 11 HTML / CSS | Section 8.1, NFR-ACC |
| 12 JavaScript | javascript-labs |
| 13 TypeScript | SPA models and services (NFR-MNT-003) |
| 14 Angular | Section 8.1, FR-AUTH-009, FR-MAP |
| 15 Angular testing | NFR-TST-002 |
| 16 Full-stack integration | FR-ISS-001 end to end, FR-AUTH-009, NFR-DEP-001 |
| 17 Microservices (concepts) | Section 10 future evolution, ADR |
| 18 Docker / CI-CD | NFR-DEP-002, 003 |
| 19 Cloud | NFR-DEP-005 |
| 20 Security practices | NFR-SEC-015, NFR-SEC-018, NFR-SEC-019 |
| 21 AI-augmented development | docs/AI-ASSISTED-DEVELOPMENT.md (created when implementation begins) |
| 22 Agile | AGILE-PLAN.md, CON-06, ADR-037, section 2.7 |

### 11.3 Requirement → test

A requirement-to-test mapping will be added to TESTING.md as tests are written. Test names will carry the requirement id (e.g. `FR_VER_007_AC3_concurrent_assignment_only_one_succeeds`).

---

## 12. Appendices

### Appendix A: Open questions register

Status values: **Resolved** (decided; the decision is recorded in Appendix B), **External dependency** (the design is decided but a fact outside the project is pending; see section 2.7) and **Deferred** (intentionally postponed with a trigger). As of v0.5 no entry is Open. The v0.5 resolutions were directed by the project owner, who delegated the remaining project-start decisions (v0.5 review).

| ID | Question | Final decision | Affects | Status |
|---|---|---|---|---|
| OQ-01 | Final submission deadline? | No date is invented. Two-week sprints and milestone-based delivery M0–M9 (DEC-41, ADR-037). The HCL date is tracked as EXT-01. | AGILE-PLAN, CON-06 | **External dependency** (EXT-01); planning approach Resolved (DEC-41) |
| OQ-02 | Repository ownership and admin access? | Repository remains private and local; no push, remote change or settings change until ownership is verified (DEC-42, ADR-038). | CON-07, NFR-DEP-003, project board, PRs | **External dependency** (EXT-02); policy Resolved (DEC-42) |
| OQ-03 | Reopen-request window? | 30 calendar days from the latest entry into Resolved or Rejected (`LastClosedAt`), configurable (DEC-43). | BR-14, FR-ISS-008 | **Resolved** (DEC-43) |
| OQ-04 | (a) Does a priority change **replace a manual target-date override**? (b) After a **reopen from Resolved**, what is the deadline baseline? | (a) Yes: the deadline is recalculated and the manual override is cleared, with both dates in history. (b) The reopen date becomes the new `DeadlineBaseDate` (DEC-44). | BR-16 (b, c), FR-VER-004 | **Resolved** (DEC-44) |
| OQ-05 | Calendar days or working days? | Calendar days (DEC-45). Working-day calendars remain a future extension behind the deadline policy. | BR-15 | **Resolved** (DEC-45) |
| OQ-06 | May a citizen see the **department** and **target resolution date**? | Yes, after verification. Worker identity stays hidden (DEC-46). | FR-ISS-006, section 4.4 allow-list | **Resolved** (DEC-46) |
| OQ-07 | Password reset without email? | The offline temporary-password reset policy is retained (DEC-25; confirmed in v0.5). | FR-ADM-008 | **Resolved** by DEC-25 |
| OQ-08 | Can officers manually override the computed target date? | Yes, with a mandatory reason; never earlier than today's IST date (DEC-47). | FR-VER-006, BR-15 (e) | **Resolved** (DEC-47) |
| OQ-09 | Default resolution periods? | Critical 2, High 7, Medium 15, Low 30 calendar days (DEC-48). | BR-16 (e), seed data | **Resolved** (DEC-48) |
| OQ-10 | Time-zone model? | Asia/Kolkata for business dates (IST calendar dates); UTC for timestamps; due by end of target day; overdue from 00:00 IST the next day (DEC-49). | Dates throughout | **Resolved** (DEC-49) |
| OQ-11 | Can citizens add photos after submission? | Only while Submitted, ≤ 5 in total (DEC-50). | BR-26 | **Resolved** (DEC-50) |
| OQ-12 | Can field workers see the citizen's phone number to coordinate site access? | No; officers mediate coordination (DEC-51, BR-41). | Section 6.1, NFR-PRV-001, BR-41 | **Resolved** (DEC-51) |
| OQ-13 | Is EXIF/GPS stripping optional? | No: metadata removal is mandatory and original image bytes are never stored (DEC-26; confirmed in v0.5). | BR-35, NFR-PRV-004 | **Resolved** by DEC-26 (mandatory). Library choice → ADR-030 / V-01. |
| OQ-14 | After a **completion rejection**, must the worker upload at least one **new** After photo before resubmitting? | Yes, at least one After photo uploaded after the latest rejection (DEC-52). | FR-WRK-009 AC-3, BR-10 (c) | **Resolved** (DEC-52) |
| OQ-15 | An officer reopens an issue **directly** while a citizen's reopen request is **Pending**: what happens to the request? | The direct reopen supersedes the Pending request in the same transaction, with a public event (DEC-53). | FR-VER-012 AC-3, BR-14, ReopenRequests status set | **Resolved** (DEC-53) |
| OQ-16 | Validity period of a temporary password? | 72 hours; after that an admin must reset again (DEC-54). | BR-33 (d), FR-AUTH-008 AC-4 | **Resolved** (DEC-54) |
| OQ-17 | Must deactivation, role change and password reset invalidate **existing access tokens immediately**? | Refresh tokens are revoked immediately; access tokens become invalid within 60 s through security-stamp validation with an in-memory cache (single instance) (DEC-55, ADR-026). | NFR-SEC-017, FR-ADM-004 AC-2 | **Resolved** (DEC-55) |
| OQ-18 | What **issue context** may a former worker see on their own **historical** assignment? | Complaint number, title, category, ward and address, plus that worker's own assignment history, work logs and evidence. No precise coordinates, citizen photographs, other workers' information or later operational progress (DEC-56). | FR-WRK-011 AC-2, section 6 "Hist" | **Resolved** (DEC-56) |
| OQ-19 | Should **administrators** be barred from officer lifecycle actions? Formerly DEC-19. | Yes: administrators cannot perform any lifecycle action; officer-only (DEC-36; confirmed in v0.5). | BR-02, BR-37, section 6, section 6.5 | **Resolved** by DEC-36 |
| OQ-20 | Who will act as a **human peer reviewer** for Module 22 (and PR reviews)? | A mentor or fellow trainee performs human peer review by M9. AI review and self-review do not qualify (DEC-57). The reviewer's identity is EXT-03. | TRACEABILITY M22-11 | **Resolved** (policy, DEC-57); reviewer identity is an **External dependency** (EXT-03) |
| OQ-21 | Will **Visual Studio Community** (P7) be installed for Module 4 evidence? | Yes: Visual Studio Community is selected for HCL evidence by M3, subject to an environment check and explicit installation approval (DEC-58). | TRACEABILITY M04 | **Resolved** (DEC-58); installation is an **External dependency** (EXT-04) |
| OQ-22 | Should v1 include **exceptional (break-glass) administrator access** to a single issue's details? | No exceptional administrator access in v1; FR-ADM-010 is Won't (v1) (DEC-37; confirmed in v0.5). | FR-ADM-010, BR-37, section 6 | **Resolved** by DEC-37 |
| OQ-23 | Are the proposed **image-processing limits** acceptable? | Yes: the v0.4 defaults are accepted (DEC-38; confirmed in v0.5). | BR-39, NFR-SEC-019, FR-EVD-002, ASM-04, section 9.1.1 | **Resolved** by DEC-38 |
| OQ-24 | May administrators see a **citizen's phone number** in user management? | No; email visible only as the login identifier (DEC-39; confirmed in v0.5). | BR-37, BR-41, FR-ADM-004 AC-5 to AC-7, NFR-PRV-006, section 7.3 | **Resolved** by DEC-39 |

### Appendix B: Decision register

**Attribution.** The *Source* column records where each decision came from. Three distinctions are used:

- **Owner-directed:** a requirement or decision specified or directed by the project owner (assessment answers G1–G14 and Q1–Q4, the additional rules, and the owner's review instructions). In the v0.5 review the owner delegated the remaining project-start decisions to the assistant and listed the selected direction in the instruction; decisions listed there are owner-directed.
- **Assistant-selected** (or assistant-proposed): a technical mechanism or detailed rule chosen by the assistant, either as a proposal in a draft or, in v0.5, under the owner's delegation where the instruction did not specify it. Such parts are marked in the Source column or in the [Architecture Decision Register](architecture/ARCHITECTURE-DECISIONS.md) and stay open to correction at sign-off.
- **Formal baseline approval:** the owner's explicit approval of a complete SRS version. **No SRS version, including v0.4, v0.5 and v0.5.1, has received formal baseline approval.** The owner approved the v0.1 direction *in principle* only, at the v0.2 review. "Confirmed" below means that the owner re-directed a decision in a later review instruction; it is not approval of that SRS version.

| ID | Decision | Source |
|---|---|---|
| DEC-01 | Assignment lifecycle: Pending → Accepted → InProgress → SubmittedForReview → Approved, plus CompletionRejected, Declined, Reassigned. Declining requires a reason. | G1 |
| DEC-02 | Issue status follows its active assignment; the issue becomes InProgress only when the worker starts work. | G2 |
| DEC-03 | Only officers reopen issues. Citizens can submit reopen requests with a reason, which an officer reviews. Full history kept. | G3 |
| DEC-04 | Citizens see only their own issues. Officers and admins see all. No public map in v1. **Amended in v0.3 by DEC-33 and confirmed by owner direction in the v0.4 instruction:** administrators have **no** operational issue access (BR-37); officers see all issues; citizens see only their own. | G4 (owner-directed); amended by v0.3 review (revision 2), confirmed by owner direction in v0.4 |
| DEC-05 | Officers manage all wards in v1. | G5 |
| DEC-06 | Exactly four fixed roles. Admins manage user–role assignment. Policies are defined in code. | G6 |
| DEC-07 | Priorities are fixed (Low, Medium, High, Critical). Resolution periods are configurable via PriorityResolutionPolicies. | G7 |
| DEC-08 | At least one after-photo is mandatory before completion submission. Before-photos are optional. | G8 |
| DEC-09 | Workers can belong to several departments, via WorkerDepartments. | G9 |
| DEC-10 | IssueHistory (lifecycle) and AuditLogs (accountability) are separate. Serilog handles diagnostics. | G10 |
| DEC-11 | No Cancelled state in v1. | G11 |
| DEC-12 | No duplicate detection. Officers reject duplicates with a reference to the existing complaint. | G12 |
| DEC-13 | No email or SMS notifications in v1. Status is tracked in the app. | G13 |
| DEC-14 | Complaint numbers come from a SQL Server SEQUENCE, format `IP-YYYY-NNNNNN`. Deadlines are calculated from the verification date initially, behind an extensible policy. | G14, additional rule 3 |
| DEC-15 | Reassignment never erases previous assignments or their history. | Additional rule 1 |
| DEC-16 | A declined assignment returns the issue to the officer's attention for reassignment. | Additional rule 2 |
| DEC-17 | Modular layered monolith. Microservices are documented as a future evolution only. | Master brief |
| DEC-18 | File storage sits behind an abstraction. Local disk in v1; cloud adapter later. | Master brief |
| DEC-19 | *Withdrawn in v0.2.* Moved to open question **OQ-19**, because it had not been explicitly approved. | v0.2 review, item 9 |
| DEC-20 | Added entities: RefreshTokens, WorkerDepartments, PriorityResolutionPolicies, IssueHistory, ReopenRequests. | Assessment (entities identified by the assistant; inclusion owner-directed at the assessment review) + DEC-03 |
| DEC-21 | Frontend coverage target ≥ 60%. | Assessment (assistant-proposed); re-stated as an owner-directed target in the v0.5 instruction |
| DEC-22 | Solo project, two-week sprints, private repository, `docs/TRACEABILITY.md` is the master matrix. | Q1–Q4 |
| DEC-23 | **Priority changes keep the verification-date baseline** (`DeadlineBaseDate`). A reprioritised issue may become **immediately overdue**; this consequence is accepted and documented, and the officer is warned before confirming. Target dates are IST date-only values; overdue starts at 00:00 IST the day after the target. | v0.2 review, item 1 |
| DEC-24 | **Evidence upload rules:** Before photos while Accepted or InProgress; After photos only while InProgress; at least one After photo for completion; citizens see After photos only after officer approval. | v0.2 review, item 2 |
| DEC-25 | **Temporary passwords:** server-generated with a CSPRNG, displayed once, delivered offline, forced change through a restricted session, refresh-token revocation and security-stamp rotation. Resolves OQ-07. | v0.2 review, item 5 |
| DEC-26 | **EXIF/GPS metadata stripping is mandatory** for every uploaded photo (re-encode; originals never stored). Resolves OQ-13. | v0.2 review, item 6 |
| DEC-27 | **ReopenRequests hardening:** at most one Pending request per issue, enforced by Core and a filtered unique index; no duplicate approval or decline; direct reopen and requests serialised on the issue; related changes transactional. | v0.2 review, item 3 |
| DEC-28 | **Public history** is exposed only through explicit public DTOs with a per-event allow-list; internal details are never serialised to citizens; deny by default. | v0.2 review, item 4 |
| DEC-29 | **Historical assignment access:** a worker keeps read-only access to their own past assignments and their records, never to another worker's work logs or evidence. | v0.2 review, item 7 |
| DEC-30 | **Indefinite retention in v1**, documented as an assumption; archival, anonymisation and deletion recorded as future policy requirements (FUT-RET-01 to 06). | v0.2 review, item 8 |
| DEC-31 | Traceability matrix carries feature mapping, technical implementation, planned source files, planned test/demo evidence and remaining work for every concept. Visual Studio and VS Code evidence are distinguished, and so are human peer review and AI/self-review. | v0.2 review, items 10–11 |
| DEC-32 | **Pre-assignment status is persisted** on the issue, survives any number of reassignments, and is restored when a worker declines a Pending assignment. Mechanism: single `PreAssignmentStatus` column (BR-36, DR-10). **Confirmed by owner direction in the v0.4 instruction** (not a formal approval of v0.4). | v0.3 review, revision 1 (owner-directed requirement; column mechanism assistant-proposed, retained by owner direction in v0.4 and v0.5) |
| DEC-33 | **Administrator least privilege:** admin access is separated into system administration, user/role management, master data/configuration, operational issue management and citizen PII; admins keep the first three; officers keep operational access; admin access to citizen contact details, coordinates and photos is removed. No exceptional access in v1 (DEC-37). Amends DEC-04. Detailed rules: BR-37, section 6.5. **Confirmed by owner direction in the v0.4 instruction** (not a formal approval of v0.4). | v0.3 review, revision 2 (owner-directed requirement; detailed rules assistant-proposed); confirmed by owner direction in v0.4 |
| DEC-34 | **Secure administrator bootstrap:** no hard-coded password; credentials from protected configuration; forced change at first login; never logged; never recreated or reset on restart; persisted provisioning marker; offline recovery without default credentials. Mechanism: BR-38, `SystemBootstrap`, FR-AUTH-010/011. **Confirmed by owner direction in the v0.4 instruction** (not a formal approval of v0.4). | v0.3 review, revision 3 (owner-directed requirement; mechanism assistant-proposed, `SystemBootstrap` listed in the owner's v0.5 instruction); confirmed by owner direction in v0.4 |
| DEC-35 | **Image-processing resource limits** are required, configurable and validated at startup, with header-first checks, timeouts, safe re-encoding and specific errors. Values accepted in DEC-38. **Confirmed by owner direction in the v0.4 instruction** (not a formal approval of v0.4). | v0.3 review, revision 4 (owner-directed requirement; values assistant-proposed in v0.3 and accepted by owner direction as DEC-38); confirmed by owner direction in v0.4 |
| DEC-36 | **Administrators perform no issue lifecycle actions** (verify, reject, priority / department / target date, assign, reassign, approve or reject completion, resolve, reopen, reopen-request review, or any other officer-only transition). These belong exclusively to Municipal Officers. Administrators retain system administration, user and role management, master data and configuration, system-level audit and configuration access, aggregate-only dashboards and synthetic demo import. Resolves OQ-19. | v0.4 review, correction A |
| DEC-37 | **No exceptional administrator access** to individual issues in v1. FR-ADM-010 is Won't (v1). Resolves OQ-22. | v0.4 review |
| DEC-38 | **Image-processing defaults accepted:** incoming file ≤ 5 MB, width or height ≤ 8192 px, decoded pixels ≤ 40 MP, 1 frame, 10 s timeout, 2 concurrent decodes per instance, processed output ≤ 10 MB, no automatic downscaling. Incoming and processed size limits are separate checks with distinct errors. Resolves OQ-23. | v0.4 review, correction B (owner-directed acceptance of the values assistant-proposed in v0.3) |
| DEC-39 | **Citizen account data for administrators:** account ID, full name, email (login identifier only), status, creation date and minimum account-management fields; never phone numbers or other contact channels, issue data, photos, addresses, coordinates, history or evidence. Resolves OQ-24. | v0.4 review, correction D |
| DEC-40 | **Demo import is synthetic-only:** stays an administrator function in Development / Staging, never Production; fabricated data only, no real photographs, addresses, contact details or personal coordinates; clearly marked synthetic; normal validation, authorization and audit. **The v0.4 arbitrary-upload mechanism is superseded by DEC-59 (fixture packs);** the synthetic-only principle stands. | v0.4 review, correction C; mechanism superseded in v0.5 |
| DEC-41 | **Planning without an invented deadline:** two-week sprints and milestone-based delivery M0–M9; the HCL submission date is external dependency EXT-01. Resolves the planning part of OQ-01. | v0.5 review (owner-directed) |
| DEC-42 | **Repository private and local:** no push, remote change or settings change until ownership is verified (EXT-02). Resolves the policy part of OQ-02. | v0.5 review (owner-directed) |
| DEC-43 | **Reopen window:** 30 calendar days from the latest entry into Resolved or Rejected, configurable. Resolves OQ-03. | v0.5 review (owner-directed) |
| DEC-44 | **Deadline recalculation:** a priority change recalculates the deadline and clears any manual override; a reopen from Resolved sets a new deadline baseline (the reopen date). Resolves OQ-04. | v0.5 review (owner-directed) |
| DEC-45 | **Calendar days**, not working days. Resolves OQ-05. | v0.5 review (owner-directed) |
| DEC-46 | **Citizen visibility:** department and target resolution date are shown after verification; worker identity stays hidden. Resolves OQ-06. | v0.5 review (owner-directed) |
| DEC-47 | **Target-date override:** officers may override with a mandatory reason, never earlier than today's IST date. Resolves OQ-08. | v0.5 review (owner-directed) |
| DEC-48 | **Resolution periods:** Critical 2, High 7, Medium 15, Low 30 calendar days. Resolves OQ-09. | v0.5 review (owner-directed) |
| DEC-49 | **Time model:** Asia/Kolkata for business dates; UTC for timestamps. Resolves OQ-10. | v0.5 review (owner-directed) |
| DEC-50 | **Additional citizen photos** only while Submitted, up to five in total. Resolves OQ-11. | v0.5 review (owner-directed) |
| DEC-51 | **No citizen phone for Field Workers;** officers mediate coordination. Resolves OQ-12. | v0.5 review (owner-directed) |
| DEC-52 | **New After photo required** after a completion rejection. Resolves OQ-14. | v0.5 review (owner-directed) |
| DEC-53 | **Direct officer reopen supersedes** a Pending citizen reopen request in the same transaction. Resolves OQ-15. | v0.5 review (owner-directed) |
| DEC-54 | **Temporary-password validity:** 72 hours. Resolves OQ-16. | v0.5 review (owner-directed) |
| DEC-55 | **Token revocation:** refresh tokens revoked immediately; access tokens invalid within 60 s through security-stamp validation (in-memory cache, single instance). Resolves OQ-17. | v0.5 review (owner-directed) |
| DEC-56 | **Historical worker access:** complaint number, title, category, ward, address, and that worker's own assignment history, work logs and evidence only. Resolves OQ-18. | v0.5 review (owner-directed) |
| DEC-57 | **Human peer review** by a mentor or fellow trainee by M9; AI and self-review never qualify. Reviewer identity is EXT-03. Resolves the policy part of OQ-20. | v0.5 review (owner-directed) |
| DEC-58 | **Visual Studio Community** selected for HCL evidence by M3, subject to an environment check and explicit installation approval (EXT-04). Resolves OQ-21. | v0.5 review (owner-directed) |
| DEC-59 | **Demo data from curated, version-controlled fixture packs only;** no arbitrary dataset upload; `.test` emails, empty phones, fabricated addresses and coordinates, no binaries; whole-pack validation, transactional and idempotent import; `IsSynthetic` is a marker, not proof. Supersedes the upload mechanism of DEC-40. | v0.5 review (owner-directed) |
| DEC-60 | **Capstone release boundary:** v1 is a demonstration release with synthetic data only, no real citizen onboarding, no public or production deployment and no production retention claim; production-readiness preconditions recorded (NFR-DEP-006, NFR-DEP-007). | v0.5 review (owner-directed) |
| DEC-61 | **Contact-information boundaries:** admins see citizen account identity only (no phone); officers may see citizen contact data on issue detail when operationally necessary; field workers never; staff phone numbers are not collected (BR-41). | v0.5 review (owner-directed; placing officer access on the issue-detail view only is assistant-selected) |
| DEC-62 | **Architecture Decision Register recorded** as the proposed technical baseline, awaiting formal sign-off with this SRS ([ARCHITECTURE-DECISIONS.md](architecture/ARCHITECTURE-DECISIONS.md), ADR-001 to ADR-040, validation items V-01 to V-10), including password minimum 12 characters, OWASP Top 10:2025 and WCAG 2.2 AA targets, Jasmine/Karma and the Angular 22 / .NET 10 toolchain. | v0.5 review (stack and principal choices owner-directed; mechanisms the instruction did not specify are assistant-selected under delegation, listed in the register's *Decision attribution*) |

### Appendix C: Change history

No version below has received formal baseline approval (see Appendix B, *Attribution*).

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-04 | Initial draft, incorporating the assessment decisions (G1–G14, Q1–Q4, additional rules). |
| 0.2 | 2026-12-04 | Review revisions: deadline, date-only and IST semantics, overdue rule and immediate-overdue consequence (BR-15 to 17, DR-03, FR-VER-002/004/006, FR-LIF-007, FR-DSH-005); evidence upload state rules and citizen visibility after approval (BR-10, FR-WRK-008/009, FR-ISS-006, section 6.3); ReopenRequests hardening (BR-14, BR-31, DR-08, FR-ISS-008, FR-VER-011/012); public history DTO allow-list (BR-32, section 4.4, FR-ISS-007, FR-LIF-002, NFR-PRV-005); temporary passwords (BR-33, FR-AUTH-008, FR-ADM-004/008, NFR-SEC-016/017); mandatory metadata stripping (BR-35, NFR-PRV-004, FR-ISS-003, FR-EVD-001); historical assignment isolation (BR-34, FR-WRK-002/011, section 6); retention assumption and future policies (ASM-07, section 7.4); DEC-19 moved to OQ-19; new OQ-14 to OQ-21; date and concurrency test requirements (NFR-TST-007/008). |
| 0.3 | 2026-12-04 | Targeted revision (details in [reviews/SRS-REVISION-CHANGELOG.md](reviews/SRS-REVISION-CHANGELOG.md)): (1) persisted pre-assignment status (BR-36, DR-10, BR-08, IT-04/05/07/08/10, AT-03, FR-VER-007/008, FR-WRK-004, NFR-TST-003); (2) administrator least privilege (BR-37, section 6 and new 6.5, NFR-PRV-006, FR-ADM-010 conditional on OQ-22, FR-LIF-003/004, FR-MAP-002 to 005, FR-DSH-001, FR-EVD-003/004/006, FR-MVC-001/002/003/005/007, FR-ADM-001 to 004, BR-02/29/34, DEC-04 amended); (3) secure administrator bootstrap and recovery (FR-AUTH-010 rewritten, new FR-AUTH-011, BR-38, DR-11, `SystemBootstrap`, NFR-SEC-012/018, NFR-LOG-004); (4) image-processing limits (BR-39, NFR-SEC-019, section 9.1.1, FR-EVD-002 ACs, FR-ISS-003, NFR-TST-009, `422`/`503` codes, ASM-04). New DEC-32 to DEC-35 and OQ-22 to OQ-24. No requirement removed or renumbered. |
| 0.4 | 2026-12-04 | **Final approval candidate**, not formally approved and superseded by v0.5 (details in [reviews/SRS-REVISION-CHANGELOG.md](reviews/SRS-REVISION-CHANGELOG.md)): (A) OQ-19 resolved, officer-only lifecycle (BR-02, section 6, 6.5, DEC-36); (B) incoming 5 MB vs processed 10 MB image limits separated (BR-35, BR-39, FR-EVD-002 AC-9/10, section 8.3, section 9.1.1, NFR-SEC-009/019, NFR-TST-009, IssueEvidence); (C) synthetic-only demo import (BR-40, NFR-PRV-007, FR-EVD-005 AC-3 to AC-9, `IsSynthetic`, section 7.3, DEC-40); (D) admin citizen-email visibility (BR-37, FR-ADM-004 AC-5 to AC-7, NFR-PRV-001/006, sections 6, 6.5, 7.3, DEC-39). OQ-22 and OQ-23 resolved (DEC-37, DEC-38); FR-ADM-010 moved to Won't (v1); DEC-04 and DEC-32 to DEC-35 confirmed by owner direction. No requirement removed or renumbered. |
| 0.5 | 2026-12-04 | **Project baseline candidate**, not formally approved and superseded by v0.5.1 (details in [reviews/SRS-REVISION-CHANGELOG.md](reviews/SRS-REVISION-CHANGELOG.md)): all remaining OQs resolved or recorded as external dependencies (DEC-41 to DEC-58, new section 2.7 EXT-01 to EXT-05); fixture-pack demo data (FR-EVD-005 rewritten, BR-40, NFR-PRV-007, DEC-59); capstone release boundary and production-readiness preconditions (section 1.2, ASM-07, section 7.4, NFR-DEP-006/007, DEC-60); contact-information boundaries (BR-41, FR-AUTH-007 AC-2, FR-ADM-004 AC-8, DEC-61); Portal as a real component (section 1.2, FR-MVC intro, new FR-MVC-008/009); Architecture Decision Register (DEC-62); password minimum 12 (NFR-SEC-002); OWASP Top 10:2025 and WCAG 2.2 targets; Jasmine/Karma explicit (NFR-TST-002); test categories (NFR-TST-010). No requirement removed or renumbered. |
| 0.5.1 | 2026-12-04 | **Final baseline candidate**, awaiting formal project-owner sign-off (details in [reviews/SRS-REVISION-CHANGELOG.md](reviews/SRS-REVISION-CHANGELOG.md)). Wording corrections only; no product behaviour changed and no ID added, removed or renumbered: (1) administrative issue references reconciled with the Architecture Decision Register (ADR-007; FR-ADM-010 note and FR-MVC introduction aligned with BR-37); (2) decision attribution clarified (Appendix B *Attribution*; sources of DEC-04, DEC-20, DEC-21, DEC-32 to DEC-35, DEC-38, DEC-61, DEC-62; this appendix); (3) capstone and production boundary made explicit (section 1.2, NFR-DEP-001, NFR-DEP-006, section 7.3 note; ADR-010, ADR-039). |
