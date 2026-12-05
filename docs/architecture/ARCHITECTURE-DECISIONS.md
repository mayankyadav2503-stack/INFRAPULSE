# InfraPulse: Architecture Decision Register

| Field | Value |
|---|---|
| Document | Architecture Decision Register (ADR register) |
| Version | 0.5.1 (Final Baseline Candidate), aligned with [SRS v0.5.1](../SRS.md) |
| Date | 2026-12-04 |
| Status | **Selected direction, awaiting formal project-owner sign-off.** Nothing described here has been implemented, installed or scaffolded. |
| Decision source | In the SRS v0.5 review the project owner delegated the remaining project-start decisions to the assistant and listed the selected direction in the instruction. Most decisions here were specified in that instruction (owner-directed); mechanisms it did not specify were selected by the assistant under the delegation and are listed under *Decision attribution* below. Delegation is not formal approval: neither this register nor any SRS version has been formally approved. Product decisions stay in SRS Appendix B (`DEC-nn`); this register holds architecture decisions (`ADR-nnn`) and their validation items (`V-nn`). |
| Related | [SRS.md](../SRS.md) · [TRACEABILITY.md](../TRACEABILITY.md) · [SRS-REVISION-CHANGELOG.md](../reviews/SRS-REVISION-CHANGELOG.md) |

## How to read this register

- **IDs are stable.** `ADR-001` is the modular-monolith decision, cited by TRACEABILITY concepts M17-01 and M17-17. IDs do not follow section order; use the index.
- **Status values:**
  - **Selected:** the chosen direction, awaiting baseline sign-off.
  - **Selected, validation pending:** chosen, but a validation item (`V-nn`) must pass before implementation relies on it.
  - **Deferred:** intentionally postponed, with a trigger.
- **Versions.** Exact patch versions are **not** invented. Where official release information was checked (2026-12-04), the source is cited. Every pin is re-verified on the day it is installed (V-02).
- **Environment changes.** Anything that installs software follows the per-step approval rule in `CLAUDE.md`. A selection here is not installation approval.
- **Decision attribution.** Three distinctions are used, as in SRS Appendix B:
  - **Owner-directed:** specified by the project owner, in the v0.5 instruction or in an earlier owner-directed `DEC-nn`. Unless listed below, an ADR's decision is owner-directed.
  - **Assistant-selected:** a mechanism the assistant selected under the owner's delegation because the instruction did not specify it. These remain open to correction at sign-off:
    - ADR-011: packs as embedded resources in Infrastructure; idempotency recorded as an AuditLogs entry checked under an application lock; imported accounts without a usable password; no Administrator accounts or secrets in packs; actor `System-DemoImport`.
    - ADR-014: rejection of AutoMapper and other mapping libraries (explicit DTO mapping itself is owner-directed).
    - ADR-015: the Swagger UI hosting package, left to V-06.
    - ADR-017: "RxJS 7.4" read as RxJS 7 with a minimum of 7.4.0; patch pins deferred to install day (V-02).
    - ADR-019: Bootstrap, Leaflet and Chart.js used without wrapper libraries.
    - ADR-026: `IMemoryCache` as the in-memory security-stamp cache (the in-memory cache and the 60 s window are owner-directed).
    - ADR-033: the end-to-end workflow tested as an API-level acceptance test plus a manual UI walkthrough; browser automation deferred.
  - **Formal baseline approval:** the owner's explicit approval of a complete SRS version together with this register. It has not been given for any version.

## Index

| ID | Title | Section | Status |
|---|---|---|---|
| ADR-006 | Single municipality, single tenant | 1 | Selected |
| ADR-007 | Four strictly separated roles | 1 | Selected |
| ADR-008 | Manual officer-controlled assignment | 1 | Selected |
| ADR-009 | No AI decision-making | 1 | Selected |
| ADR-010 | v1 is a capstone/demonstration release | 1 | Selected |
| ADR-011 | Demonstration data from curated fixture packs | 1 | Selected, validation pending (V-10) |
| ADR-012 | Excluded capabilities | 1 | Selected |
| ADR-001 | Modular layered monolith | 2 | Selected |
| ADR-002 | Project structure and dependency direction | 2 | Selected |
| ADR-003 | Core owns business rules and state machines | 2 | Selected |
| ADR-004 | Web API and MVC Portal share Core | 2 | Selected |
| ADR-005 | No mediator/CQRS framework and no generic repository | 2 | Selected |
| ADR-013 | .NET 10 LTS, C# 14, ASP.NET Core 10 controllers | 3 | Selected, validation pending (V-02, V-03) |
| ADR-014 | API conventions and explicit DTO mapping | 3 | Selected |
| ADR-015 | Serilog and OpenAPI | 3 | Selected, validation pending (V-06) |
| ADR-016 | Time handling | 3 | Selected |
| ADR-017 | Angular 22 toolchain versions | 4 | Selected, validation pending (V-02, V-03) |
| ADR-018 | Angular application architecture and state management | 4 | Selected |
| ADR-019 | UI libraries without wrapper packages | 4 | Selected, validation pending (V-09) |
| ADR-020 | Frontend guards are UX only | 4 | Selected |
| ADR-021 | SQL Server 2025 and EF Core 10 migrations | 5 | Selected |
| ADR-022 | Persistence conventions | 5 | Selected |
| ADR-023 | Identity, JWT and refresh-token model | 6 | Selected |
| ADR-024 | Portal authentication and CSRF | 6 | Selected |
| ADR-025 | Password, lockout, temporary-password and rate-limit settings | 6 | Selected |
| ADR-026 | Token revocation through security-stamp validation | 6 | Selected, validation pending (V-07) |
| ADR-027 | Administrator bootstrap and recovery | 6 | Selected |
| ADR-028 | Security and accessibility targets | 6 | Selected |
| ADR-029 | Local file storage behind `IFileStorage` | 7 | Selected |
| ADR-030 | Image processing and library selection by proof of concept | 7 | Selected, validation pending (V-01) |
| ADR-031 | Backend test stack | 8 | Selected, validation pending (V-05, V-08) |
| ADR-032 | Frontend tests with Jasmine and Karma | 8 | Selected, validation pending (V-04) |
| ADR-033 | Test strategy and coverage targets | 8 | Selected |
| ADR-034 | HCL traceability and evidence rules | 9 | Selected |
| ADR-035 | Native local development; containers later | 10 | Selected |
| ADR-036 | No paid cloud and no production deployment | 10 | Selected |
| ADR-037 | Milestones and sprint cadence | 10 | Selected |
| ADR-038 | Git remote ownership restriction | 10 | Selected (external dependency EXT-02) |
| ADR-039 | Production-readiness work deferred | 11 | Deferred |
| ADR-040 | Distributed cache for multi-instance hosting | 11 | Deferred |

---

## 1. Product and scope

### ADR-006: Single municipality, single tenant

| Field | Content |
|---|---|
| Status | Selected |
| Decision | One deployment serves one municipality. No tenant identifier, tenant isolation or per-tenant configuration. |
| Rationale | Matches the SRS scope (section 1.2) and keeps queries, authorization and testing simple for a solo capstone. |
| Alternatives | Multi-tenant with a `TenantId` on every row (rejected: complexity in every query and test, no requirement). Separate database per tenant (rejected: no requirement). |
| Consequences | Officers see all wards (DEC-05). A future multi-municipality product would need a schema and authorization redesign; this is recorded as future evolution only. |
| HCL mapping | M17 (architecture trade-offs) |
| Related SRS | Section 1.2, DEC-05, NFR-DEP-006 |
| Validation | None |

### ADR-007: Four strictly separated roles

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Exactly four fixed roles: Citizen, Municipal Officer, Field Worker and Administrator, one per user. Administrators manage configuration, users, roles, master data and administrative audit. Officers own all operational lifecycle decisions.<br>**A. Prohibited to administrators (operational issue access):**<br>• full issue details;<br>• citizen identity or contact information (user management shows only the account identity allowed by BR-37 and BR-41);<br>• issue descriptions and other free text;<br>• addresses and precise coordinates;<br>• issue photographs and other evidence;<br>• operational issue history;<br>• assignment details and operational assignment history;<br>• issue maps;<br>• operational exports and printable issue reports;<br>• every issue lifecycle action, including verification, rejection, assignment, reassignment, reopening and resolution (BR-02).<br>**B. Permitted to administrators (administrative issue references only):** the de-identified fields defined in SRS section 1.3 and BR-37: complaint number, category, ward, department, status, priority, key dates, overdue flag, and the state and staff name of the active assignment. They are returned only inside the administrative workflows the SRS defines:<br>• assignments that block a worker's deactivation (FR-ADM-004 AC-3);<br>• the overdue list on the Portal home (FR-MVC-007 AC-2);<br>• master-data deletion blocks, which report a **count** of referencing issues only (FR-ADM-001 / 002 / 003 AC-2).<br>A reference carries no link to issue details and grants no issue access. The SRS is authoritative for the exact fields and workflows. |
| Rationale | Separation of duties and least privilege (BR-02, BR-37), both owner-directed. An administrator still needs to see *why* an account or master-data action is blocked; de-identified references meet that need without exposing citizen data or operational records. |
| Alternatives | Admin as a super-user (rejected: violates least privilege, DEC-33/36). Dynamic permissions (rejected: DEC-06). Break-glass admin access (rejected for v1: DEC-37). |
| Consequences | Every operational endpoint and Portal issue page carries an Officer-only (or narrower) policy, so an administrator receives `403`. References reach administrators only through dedicated admin DTOs limited to the permitted fields, checked by contract tests; there is no reference endpoint of its own. Authorization-matrix tests must include Administrator-denied cases (NFR-PRV-006). An administrator who needs more than a reference asks an officer; there is no exceptional access (DEC-37). |
| HCL mapping | M07 (authorization), M20 (A01 broken access control) |
| Related SRS | BR-02, BR-21, BR-37, BR-41, section 1.3 (administrative issue reference), section 6 (including 6.4 and 6.5), FR-ADM-001 / 002 / 003 AC-2, FR-ADM-004 AC-3, FR-ADM-010, FR-MVC-007 AC-2, NFR-PRV-006, DEC-06, DEC-33, DEC-36, DEC-37 |
| Validation | None |

### ADR-008: Manual officer-controlled assignment

| Field | Content |
|---|---|
| Status | Selected |
| Decision | An officer chooses the field worker for every assignment and reassignment. The system only validates eligibility (BR-05) and shows workload (FR-DSH-003). |
| Rationale | Accountability rests with an identifiable officer, and the rules stay testable and explainable. |
| Alternatives | Automatic round-robin or least-loaded assignment (rejected: hides accountability, no requirement). AI-recommended assignment (rejected: ADR-009). |
| Consequences | No scheduling engine. Workload data supports, but never makes, the decision. |
| HCL mapping | — |
| Related SRS | FR-VER-007, FR-VER-008, BR-04 to BR-06 |
| Validation | None |

### ADR-009: No AI decision-making in the product

| Field | Content |
|---|---|
| Status | Selected |
| Decision | No AI or machine-learning component classifies, prioritises, assigns, verifies or rejects issues, and none analyses images. AI is used only as a **development aid** (Module 21), never at runtime. |
| Rationale | Civic decisions must be explainable and attributable. AI features are out of scope (SRS section 10). |
| Alternatives | AI category suggestion or image recognition (rejected: scope, bias and privacy risk, no requirement). |
| Consequences | Categories and priorities are always human-chosen. AI-assisted development is logged in `docs/AI-ASSISTED-DEVELOPMENT.md` once implementation begins. |
| HCL mapping | M21 (AI-augmented development as process only) |
| Related SRS | Section 10 |
| Validation | None |

### ADR-010: v1 is a capstone and demonstration release

| Field | Content |
|---|---|
| Status | Selected |
| Decision | v1 is not a production municipal service and must not be presented as production-ready. The **whole v1 capstone environment** holds only synthetic or fabricated data, whatever its source: fixture-pack imports, manually registered citizen accounts, manually created staff accounts, issue text, addresses and coordinates, and uploaded photographs and evidence. There is no real citizen onboarding, no real citizen photographs or precise personal locations, no public deployment and no production data-retention claim. **Production is not a supported v1 deployment target:** any Production configuration or environment reference is illustrative or reserved for future evolution. |
| Rationale | Real personal data would require legal, privacy, security and operational work that a training capstone does not include (NFR-DEP-007). |
| Alternatives | Pilot with real citizens (rejected: no privacy or legal review, no operations). |
| Consequences | The indefinite-retention simplification (ASM-07) applies only to the controlled capstone environment and is not a policy for any future production system. Testers use fabricated identities, `.test` email addresses, fabricated addresses and non-personal test images; `IsSynthetic = false` on a manually created record does not permit real data. Production-specific code paths (for example the fixture-pack import refusal, ADR-011) are defence in depth, not a deployment workflow. Production-readiness work is recorded as preconditions (ADR-039). |
| HCL mapping | M19 (cloud documented, not deployed) |
| Related SRS | Section 1.2, NFR-DEP-001, NFR-DEP-006, NFR-DEP-007, ASM-07, section 7.3, section 7.4, DEC-60 |
| Validation | None |

### ADR-011: Demonstration data from curated fixture packs

| Field | Content |
|---|---|
| Status | Selected, validation pending (V-10) |
| Decision | Demo data comes only from **version-controlled JSON fixture packs** shipped with the application (proposed location: `backend/InfraPulse.Infrastructure/DemoData/FixturePacks/`, embedded resources). An administrator lists the approved packs and selects one to import. There is **no** upload endpoint. Pack rules:<br>• fabricated identities and issue text;<br>• emails only on the reserved `.test` domain;<br>• phone fields empty;<br>• fabricated addresses and coordinates inside the configured bounding box;<br>• no images or binary data;<br>• no passwords or secrets;<br>• no Administrator accounts.<br>Import behaviour:<br>• the whole pack is validated before any database change;<br>• the import is one transaction;<br>• it is idempotent per pack id, version and content hash;<br>• every created account and issue gets `IsSynthetic = true`;<br>• imported accounts get no usable password; an admin issues a temporary password through FR-ADM-008 if a demo needs to log in;<br>• the service refuses to run in Production. |
| Rationale | Arbitrary uploads cannot be proven synthetic, and the `IsSynthetic` flag is only a classification marker. Restricting import to code-reviewed packs makes the pack content itself the primary control. |
| Alternatives | v0.4 arbitrary JSON upload with structural checks (rejected: cannot prevent real data). Database seed scripts run outside the app (rejected: bypasses Core validation and audit). A dedicated `DemoFixtureImports` table for idempotency (rejected: adds an entity. The import is instead recorded as an AuditLogs entry carrying the pack id, version and SHA-256, which the service checks under an application lock; see V-10). |
| Consequences | Adding or changing demo data requires a code change, review and an automated pack-validation test. Import creates **new** synthetic records only; it can never read, change or transition existing issues, so it gives administrators no indirect lifecycle access. Imported issues reach their states through the Core state machine, attributed to the actor `System-DemoImport`. Because DR-04 forbids hard deletes, a synthetic dataset is removed by recreating the development database. |
| HCL mapping | M02-14 (System.Text.Json), M05 (transactions) |
| Related SRS | FR-EVD-005, BR-40, NFR-PRV-007, DEC-40, DEC-59 |
| Validation | V-10 |

### ADR-012: Excluded capabilities

| Field | Content |
|---|---|
| Status | Selected |
| Decision | v1 excludes:<br>• native mobile apps;<br>• SMS, email and push notifications;<br>• microservices;<br>• payments and financial management;<br>• a contractor marketplace;<br>• a public issue map;<br>• AI features (ADR-009);<br>• automated assignment (ADR-008). |
| Rationale | Keeps scope achievable and avoids external services that need credentials, cost or data-protection review. |
| Alternatives | Notification service behind an interface (deferred: future evolution, SRS section 10). |
| Consequences | Status is tracked in the app only. Password reset is admin-initiated and offline (DEC-25). |
| HCL mapping | M17 (future microservices documented only) |
| Related SRS | Section 10, DEC-13 |
| Validation | None |

---

## 2. Architecture and project structure

### ADR-001: Modular layered monolith

| Field | Content |
|---|---|
| Status | Selected |
| Decision | One deployable backend solution with layered projects and feature-based modules inside them. No microservices in v1. |
| Rationale | Solo developer, a single database with transactional lifecycle rules (history and state change in one transaction, BR-19), and a limited timeline. A monolith keeps transactions local and debugging simple. |
| Alternatives | Microservices (rejected: distributed transactions, operational overhead; kept as documentation exercises, M17). Single-project application (rejected: no enforceable boundaries for Module 10 evidence). |
| Consequences | Module boundaries are enforced by namespaces and an architecture test (NFR-MNT-001), not by the network. Future extraction paths are documented in the M17 ADR material. |
| HCL mapping | M10 (SOLID, layering), M17 (monolith vs microservices) |
| Related SRS | CON-02, DEC-17, NFR-MNT-001 |
| Validation | None |

### ADR-002: Project structure and dependency direction

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Solution structure:<br>`backend/InfraPulse.sln`, `global.json`, `Directory.Build.props`, `Directory.Packages.props`<br>`InfraPulse.Core`: domain entities, business rules, state machines, application services, contracts.<br>`InfraPulse.Infrastructure`: EF Core and Identity persistence, file storage, infrastructure implementations.<br>`InfraPulse.API`: Web API host.<br>`InfraPulse.Portal`: MVC/Razor host.<br>`InfraPulse.Tests`: unit, integration and acceptance tests.<br>Dependencies: Core references no other project and no infrastructure packages. Infrastructure → Core. API and Portal → Core and Infrastructure (for composition only). Tests → all. **No separate Application project.** |
| Rationale | Five projects give clear, testable boundaries without ceremony. Application services live in Core because there is one domain and one team. |
| Alternatives | Clean Architecture with a separate Application project (rejected: extra project and mapping with no benefit at this size). Vertical-slice projects (rejected: weaker Module 10 layering evidence). |
| Consequences | An architecture test asserts the dependency rules. Central package management (`Directory.Packages.props`) and the SDK pin (`global.json`) are created at M0. |
| HCL mapping | M02 (project structure), M04 (build), M10 (dependency inversion) |
| Related SRS | CON-02, NFR-MNT-001, NFR-MNT-005 |
| Validation | None |

### ADR-003: Core owns business rules and state machines

| Field | Content |
|---|---|
| Status | Selected |
| Decision | All lifecycle transitions (IT-01 to IT-13, AT-01 to AT-09), guards and business rules (BR-01 to BR-41) are enforced in Core services and table-driven state machines. API controllers and Portal controllers only translate HTTP/form input to Core calls. Angular never decides lifecycle validity. |
| Rationale | One enforcement point for two presentation hosts and the SPA; rules become unit-testable without HTTP. |
| Alternatives | Rules in controllers (rejected: duplication across API and Portal). Rules in SQL triggers (rejected: DR-07, hard to test). |
| Consequences | Domain exceptions map to `409 invalid-transition` (BR-19). Core holds 80% coverage (NFR-TST-001). |
| HCL mapping | M01, M10-11 (state machine), M08 |
| Related SRS | CON-03, BR-19, BR-30, section 4 |
| Validation | None |

### ADR-004: Web API and MVC Portal share Core

| Field | Content |
|---|---|
| Status | Selected |
| Decision | `backend/InfraPulse.Portal` is a real v1 product component, not a disposable demo. It covers:<br>• officer issue search and review;<br>• printable summaries;<br>• administrator master-data and account-management pages;<br>• administrative audit views.<br>It calls the **same Core services** in-process and applies the same authorization policies as the API. It contains no business rules and no direct data access that bypasses Core. Administrators never reach individual issues through it. |
| Rationale | Provides Module 6 MVC/Razor evidence on real features while keeping one rule implementation. |
| Alternatives | Portal calling the Web API over HTTP (rejected: duplicate authentication plumbing; in-process Core reuse is simpler and still enforces Core rules). A separate demo MVC app (rejected: the owner selected a real component). |
| Consequences | Authorization policies live in a shared place (Core contracts plus shared policy registration) so both hosts apply identical rules. The Portal uses Identity cookies (ADR-024). Portal pages are included in the authorization-matrix tests. |
| HCL mapping | M06-09 to M06-19 (MVC), M07-12 (CSRF) |
| Related SRS | FR-MVC-001 to FR-MVC-009, BR-37, section 6.4 |
| Validation | None |

### ADR-005: No mediator/CQRS framework and no generic repository

| Field | Content |
|---|---|
| Status | Selected |
| Decision | No MediatR or CQRS framework. No generic `IRepository<T>` over EF Core in the product. `DbContext` is the unit of work. Specific repositories or query services are added only where an aggregate boundary or complex query justifies them. Generic repository patterns are demonstrated separately in HCL console exercises. |
| Rationale | EF Core already implements repository and unit-of-work. Generic wrappers hide `IQueryable` capabilities, complicate no-tracking and projection queries, and add indirection without value. |
| Alternatives | MediatR pipeline (rejected: indirection; its licence also changed for recent versions). Generic repository (rejected for the product; kept as a console demo). |
| Consequences | Core defines narrow interfaces (e.g. issue lifecycle persistence, query services) implemented in Infrastructure. Tests use SQL Server integration tests for queries and Moq for service collaborators. |
| HCL mapping | M10 (repository and unit-of-work patterns, shown in console demos), M02 (LINQ) |
| Related SRS | NFR-MNT-001, NFR-PERF-003 |
| Validation | None |

---

## 3. Backend

### ADR-013: .NET 10 LTS, C# 14, ASP.NET Core 10 controllers

| Field | Content |
|---|---|
| Status | Selected, validation pending (V-02, V-03) |
| Decision | .NET 10 (LTS), C# 14, ASP.NET Core 10 Web API using **controllers** (not minimal APIs, except the lookup endpoints already specified as minimal API in SRS section 8.3), and EF Core 10. |
| Rationale | LTS support until 2028-11-14 per Microsoft's support policy. Controllers give clear Module 6 evidence (attributes, filters, model binding). .NET 11 (released November 2026) is a standard-term release, so .NET 10 LTS remains the better baseline. |
| Alternatives | .NET 11 STS (rejected: shorter support). Minimal APIs throughout (rejected: weaker MVC/controller evidence). |
| Consequences | `global.json` pins the SDK with `rollForward: latestPatch` at M0. Official sources checked on 2026-12-04 list runtime **10.0.15** (released 2026-11-10) and SDK **10.0.404** on the download page; release notes also show SDK 10.0.115 for the 1xx feature band. The exact SDK is re-verified on install day (V-02). No .NET SDK was found on this machine's PATH (V-03). |
| HCL mapping | M01, M02, M06 |
| Related SRS | Section 2.4, CON-01 |
| Validation | V-02, V-03 |

### ADR-014: API conventions and explicit DTO mapping

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Prefix `/api/v1`. Lifecycle actions are action sub-resources (`POST .../verify`). Errors use RFC 9457 ProblemDetails with stable `type` values. **Explicit hand-written mapping** between entities and DTOs, with role-shaped DTOs for privacy-sensitive responses (public vs internal history, admin user DTO). EF entities are never serialised. |
| Rationale | Explicit mapping makes it reviewable that, for example, a phone number never reaches an admin DTO (NFR-PRV-006). Mapping libraries can silently map new properties. |
| Alternatives | AutoMapper or another mapping library (rejected: implicit mapping risk for PII, and recent licence changes). Generic `PATCH status` (rejected: per-transition validation and audit). |
| Consequences | More mapping code, covered by contract tests that assert DTO property lists. |
| HCL mapping | M06 (REST, status codes), M02 |
| Related SRS | Section 8.3, NFR-MNT-002, BR-32, NFR-PRV-005, NFR-PRV-006 |
| Validation | None |

### ADR-015: Serilog and OpenAPI

| Field | Content |
|---|---|
| Status | Selected, validation pending (V-06) |
| Decision | Serilog for structured logging (console and rolling file), with no secrets or PII (NFR-LOG-003). OpenAPI documents are generated by ASP.NET Core's built-in OpenAPI support. An interactive Swagger UI is enabled in Development and Staging only. |
| Rationale | Serilog is in the HCL stack. Built-in OpenAPI generation avoids an extra generator dependency. |
| Alternatives | Built-in `ILogger` providers only (rejected: weaker structured-logging evidence). Swashbuckle for document generation (not needed when the built-in generator suffices). |
| Consequences | The UI package (e.g. a Swagger UI host) is chosen and licence-checked at M1 (V-06). The OpenAPI document is checked in CI (M06-30). |
| HCL mapping | M09 (logging), M06-30 (OpenAPI) |
| Related SRS | NFR-LOG-001 to NFR-LOG-006, section 8.3 |
| Validation | V-06 |

### ADR-016: Time handling

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Inject `TimeProvider` everywhere. Store instants in UTC. Store business dates as `DateOnly` / SQL `date` on the Asia/Kolkata calendar, converted only through one time-zone service. Use calendar days for deadlines. |
| Rationale | Deterministic tests and correct IST date boundaries (DEC-23, DEC-45, DEC-49). |
| Alternatives | `DateTime.Now` and the server's local zone (rejected: non-deterministic, wrong on non-IST hosts). |
| Consequences | Tests pass on any host time zone (NFR-TST-007). |
| HCL mapping | M02 (date/time APIs), M08 |
| Related SRS | DR-03, BR-15 to BR-17, ASM-01 |
| Validation | None |

---

## 4. Frontend

### ADR-017: Angular 22 toolchain versions

| Field | Content |
|---|---|
| Status | Selected, validation pending (V-02, V-03) |
| Decision | **Angular 22** (stable patch), **TypeScript 6.0.x**, **RxJS 7.x at or above 7.4.0**, **Node.js 26 LTS**, **npm** (bundled with Node). |
| Rationale | The official compatibility table (angular.dev/reference/versions, checked 2026-12-04) gives Angular 22.x:<br>• Node.js `^22.22.3 \|\| ^24.15.0 \|\| ^26.0.0`;<br>• TypeScript `>=6.0.0 <6.1.0`;<br>• RxJS `^6.5.3 \|\| ^7.4.0`.<br>The selections satisfy all three. Angular 22 is "Active" until 2027-06 and in LTS until 2028-06 (angular.dev/reference/releases). Node.js 26 entered Active LTS in October 2026 (nodejs.org release schedule). |
| Alternatives | Angular 21 (rejected: already in LTS-only support). TypeScript 6.1+ (rejected: outside Angular 22's supported range). |
| Consequences | **"RxJS 7.4" is interpreted as the RxJS 7 line with a minimum of 7.4.0**, the floor of Angular's peer range; the latest 7.x patch is installed at M0. TypeScript is pinned with a tilde range (`~6.0.x`) so it cannot drift to 6.1. Exact Angular, TypeScript, RxJS and Node patch numbers are **not recorded yet**: the official compatibility page gives ranges, not a latest patch, so they are pinned on install day (V-02). The installed Node.js on this machine is **v22.19.0**, which does **not** satisfy Angular 22's `^22.22.3` floor, so Node.js 26 must be installed, with explicit approval (V-03). |
| HCL mapping | M13 (TypeScript), M14 (Angular), M16 |
| Related SRS | CON-01, section 8.1 |
| Validation | V-02, V-03 |

### ADR-018: Angular application architecture and state management

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Standalone components only, feature-based folders (`auth`, `citizen`, `officer`, `worker`, `admin`, `shared`, `core`), lazy-loaded feature routes per role, **Signals** for local and feature-level UI state, **RxJS** for HTTP and other asynchronous streams. **No NgRx** in v1. Role-specific navigation and dashboards; shared UI components (status badge, timeline, map view, paged table, confirmation dialog). |
| Rationale | Signals plus services cover the state needs of four role areas without store boilerplate. |
| Alternatives | NgRx Store (rejected: boilerplate disproportionate to the state; documented for awareness, M14-44). NgModules (rejected: standalone is the current default). |
| Consequences | State lives in small injectable feature stores using `signal`/`computed`. No business rules live in Angular; the UI reflects actions the API allows (BR-30). English-only UI, responsive from 360 px. |
| HCL mapping | M14 (components, routing, signals, RxJS, NgRx awareness) |
| Related SRS | Section 8.1, BR-30, NFR-ACC-004, NFR-CMP-002 |
| Validation | None |

### ADR-019: UI libraries without wrapper packages

| Field | Content |
|---|---|
| Status | Selected, validation pending (V-09) |
| Decision | Bootstrap 5.3 (CSS and its JS bundle), Leaflet with OpenStreetMap tiles, and Chart.js. All are used **directly** through thin Angular components, with no wrapper libraries. Maps appear only in authorised views (citizen picker and own issue, worker active assignment, officer views); never for administrators and never as a public map. |
| Rationale | Fewer dependencies and no coupling of upgrades to third-party wrappers. |
| Alternatives | ng-bootstrap, ngx-leaflet, ng2-charts (rejected: extra packages and version-lag risk). Angular Material (rejected: Bootstrap is in the HCL stack). |
| Consequences | Small wrapper components must be written and tested. OSM attribution is shown (section 8.4). Charts carry an equivalent data table (NFR-ACC-003). |
| HCL mapping | M11 (HTML/CSS, Bootstrap), M14 |
| Related SRS | FR-MAP-001 to FR-MAP-005, FR-DSH-001 to FR-DSH-005, section 8.4 |
| Validation | V-09 |

### ADR-020: Frontend guards are UX only

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Role-aware route guards and an HTTP interceptor improve UX only. The backend is the sole authorization authority. Access tokens live in memory only; the refresh token is an HttpOnly cookie. |
| Rationale | Client code is under the user's control (OWASP A01). |
| Alternatives | Token in `localStorage` (rejected: XSS exposure). |
| Consequences | Every protected action is also covered by backend integration tests (NFR-TST-004). |
| HCL mapping | M14 (guards, interceptors), M07 |
| Related SRS | FR-AUTH-009, BR-28, BR-30 |
| Validation | None |

---

## 5. Database and persistence

### ADR-021: SQL Server 2025 and EF Core 10 migrations

| Field | Content |
|---|---|
| Status | Selected |
| Decision | SQL Server 2025 Developer Edition, installed natively for local development. EF Core 10 code-first **migrations**, applied explicitly (CLI or idempotent script), never `EnsureCreated` outside tests. |
| Rationale | In the HCL stack. Developer Edition is free for development. Explicit migrations give reviewable schema history. |
| Alternatives | SQL Server in Docker from day one (deferred to M8 with Docker approval). Database-first (rejected: weaker EF Core evidence). |
| Consequences | `dotnet-ef` is needed (prerequisite P2, per-step approval). `sqlcmd` was not found on PATH; whether SQL Server is installed is unverified (V-03). |
| HCL mapping | M05 (SQL), M02/M06 (EF Core) |
| Related SRS | Section 7, NFR-DEP-004 |
| Validation | V-03 |

### ADR-022: Persistence conventions

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Keep the logical entity model of SRS section 7.1:<br>• Users (Identity), Roles, RefreshTokens, Issues, IssueCategories, Departments, Wards, WorkerDepartments;<br>• PriorityResolutionPolicies, WorkAssignments, WorkLogs, IssueEvidence, IssueHistory;<br>• ReopenRequests, AuditLogs, SystemBootstrap.<br>Conventions:<br>• SQL Server `rowversion` for optimistic concurrency;<br>• a SQL SEQUENCE for complaint numbers;<br>• filtered unique indexes for one active assignment per issue and one Pending reopen request per issue;<br>• CHECK constraints for enumerations, DR-10 and DR-11;<br>• `DateOnly` for IST business dates and UTC for instants;<br>• `NO ACTION`/`RESTRICT` foreign keys for business data;<br>• no business logic in triggers;<br>• `Issues.PreAssignmentStatus` persisted, never derived from `ReopenCount`;<br>• IssueHistory and AuditLogs kept separate.<br>Module 5 evidence objects: the sequence, at least one view, one function and one stored procedure (DR-07). |
| Rationale | Database constraints back the Core rules for race conditions (BR-06, DR-08, DR-10). |
| Alternatives | Application-only uniqueness checks (rejected: races). GUID complaint numbers (rejected: not human-friendly). |
| Consequences | Constraint and concurrency tests must run against SQL Server, not an in-memory provider (NFR-TST-008). No schema or migration is created in this phase. |
| HCL mapping | M05 (indexes, constraints, sequence, view, function, procedure, transactions) |
| Related SRS | Section 7, DR-01 to DR-11, BR-20, BR-36 |
| Validation | None |

---

## 6. Authentication and security

### ADR-023: Identity, JWT and refresh-token model

| Field | Content |
|---|---|
| Status | Selected |
| Decision | ASP.NET Core Identity for users, roles, password hashing and lockout. Tokens and storage:<br>• **JWT access token**, 15 minutes, HMAC-SHA256;<br>• **opaque refresh token**, 7 days, stored **hashed**;<br>• one-time **rotation** with family revocation on reuse;<br>• refresh cookie HttpOnly, Secure, SameSite=Strict, scoped to the auth path;<br>• the SPA keeps the access token **in memory only**. |
| Rationale | Short-lived stateless access tokens plus revocable refresh tokens balance security and simplicity. |
| Alternatives | Cookie authentication for the SPA (rejected: Module 7 requires JWT evidence). Long-lived JWT (rejected: revocation). |
| Consequences | Refresh needs a custom header for CSRF defence (ADR-024). |
| HCL mapping | M07 (Identity, JWT, refresh tokens) |
| Related SRS | FR-AUTH-002 to FR-AUTH-005, NFR-SEC-003, NFR-SEC-004 |
| Validation | None |

### ADR-024: Portal authentication and CSRF

| Field | Content |
|---|---|
| Status | Selected |
| Decision | The Portal uses the Identity cookie scheme. All Portal form POSTs require anti-forgery tokens. The SPA refresh endpoint requires a custom request header in addition to SameSite=Strict. |
| Rationale | Cookie-authenticated endpoints need CSRF protection; bearer-authenticated SPA calls do not. |
| Alternatives | Sharing JWTs with the Portal (rejected: unnatural for server-rendered forms). |
| Consequences | Tests: missing anti-forgery token → `400`; missing refresh header → rejected. |
| HCL mapping | M07-12 (CSRF), M06 (MVC) |
| Related SRS | FR-MVC-001, NFR-SEC-005 |
| Validation | None |

### ADR-025: Password, lockout, temporary-password and rate-limit settings

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Settings:<br>• password minimum **12** characters with upper, lower, digit and non-alphanumeric characters;<br>• lockout after **5** failures for **15 minutes**;<br>• temporary passwords of **16** CSPRNG characters, valid **72 hours**;<br>• bootstrap password of at least 16 characters (BR-38);<br>• rate limiting on login, registration and refresh. |
| Rationale | Owner-selected values. 12 characters strengthens the v0.4 policy of 8. |
| Alternatives | 8-character minimum (superseded). |
| Consequences | NFR-SEC-002 is updated to 12 characters. Seeded test users must comply. |
| HCL mapping | M07, M20 (A07 authentication failures) |
| Related SRS | NFR-SEC-002, NFR-SEC-011, BR-33, BR-38, DEC-54 |
| Validation | None |

### ADR-026: Token revocation through security-stamp validation

| Field | Content |
|---|---|
| Status | Selected, validation pending (V-07) |
| Decision | Deactivation, role change and password reset or change revoke refresh tokens **immediately** and rotate the security stamp. Access tokens carry the stamp. A per-request check compares it with the current stamp through an **in-memory cache** (`IMemoryCache`) with at most **60 s** staleness. |
| Rationale | Bounds the access-token exposure window to 60 s instead of 15 minutes, with a small database cost. |
| Alternatives | Accept the 15-minute window (rejected: owner selection, DEC-55). Distributed cache (deferred: v1 is single-instance, ADR-040). |
| Consequences | Valid only for a **single application instance**. Running several instances requires a distributed cache or a shorter token lifetime (ADR-040). |
| HCL mapping | M07-09 (stateless authentication trade-offs) |
| Related SRS | NFR-SEC-017, FR-ADM-004 AC-2, DEC-55 |
| Validation | V-07 |

### ADR-027: Administrator bootstrap and recovery

| Field | Content |
|---|---|
| Status | Selected |
| Decision | One-time bootstrap from protected configuration, guarded by the `SystemBootstrap` record. A forced password change. Offline, audited recovery command only, with no HTTP endpoint and no default credentials. |
| Rationale | Owner decision DEC-34. |
| Alternatives | Seeded default admin (rejected: default credentials). |
| Consequences | Secret scanning of source and `appsettings*.json` in CI. |
| HCL mapping | M02-18/19 (options, user secrets), M20 |
| Related SRS | FR-AUTH-010, FR-AUTH-011, BR-38, NFR-SEC-018, DR-11 |
| Validation | None |

### ADR-028: Security and accessibility targets

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Threat assessment against **OWASP Top 10:2025**. Accessibility target **WCAG 2.2 Level AA**. Passwords, tokens, secrets and citizen PII are never logged. These are **targets**: no certification or complete compliance is claimed without an actual assessment. |
| Rationale | Current editions of both standards. OWASP 2025 merges SSRF into A01 and adds A03 Software Supply Chain Failures and A10 Mishandling of Exceptional Conditions. |
| Alternatives | OWASP 2021 / WCAG 2.1 (superseded as product targets). |
| Consequences | The **HCL Module 20 concepts are named after the OWASP 2021 categories** and keep their names (M20-01 to M20-10). SECURITY.md maps each 2021 category to its 2025 counterpart, so the HCL evidence and the product target both stay traceable. Accessibility is checked with Lighthouse/axe; only measured results are reported. |
| HCL mapping | M20 (OWASP), M11 (accessibility) |
| Related SRS | NFR-SEC-015, NFR-ACC-001, NFR-LOG-003, section 1.5 |
| Validation | None |

---

## 7. File storage

### ADR-029: Local file storage behind `IFileStorage`

| Field | Content |
|---|---|
| Status | Selected |
| Decision | `IFileStorage` (save, open read stream; no delete exposed to users), with a local-disk implementation in v1. The storage root is outside the web root. Files are stored under **server-generated keys**, never user-provided paths. Files are served only through authorised endpoints. |
| Rationale | Simple for v1, swappable for cloud object storage later (DEC-18). |
| Alternatives | Database BLOBs (rejected: database growth, streaming complexity). Cloud storage now (rejected: no paid cloud, ADR-036). |
| Consequences | Path-containment tests. Orphan-file cleanup on failed commits (NFR-REL-004). |
| HCL mapping | M02-13 (file I/O and streams), M10 (abstraction) |
| Related SRS | Section 8.5, NFR-SEC-009, FR-EVD-001, NFR-REL-004 |
| Validation | None |

### ADR-030: Image processing and library selection by proof of concept

| Field | Content |
|---|---|
| Status | Selected, validation pending (V-01) |
| Decision | Image policy (accepted, DEC-38):<br>• JPEG and PNG only;<br>• **5 MB incoming** maximum, checked before decoding;<br>• **10 MB processed-output** maximum, checked after re-encoding;<br>• 8192 px maximum width or height;<br>• 40 MP decoded maximum;<br>• single frame only;<br>• 10 s processing timeout;<br>• 2 concurrent decodes per instance;<br>• no automatic downscaling;<br>• mandatory metadata removal;<br>• only processed images are stored.<br>**No imaging library is selected yet.** A short proof of concept (V-01) evaluates candidates before M2 image work starts. If no library meets every item, image processing runs behind a **hard-limited processing boundary**: a separate process with memory and time limits enforced by the operating system, which the API kills on timeout. |
| Rationale | Library behaviour (header-only reads, cancellation, memory caps) and licences differ and must be verified, not assumed. |
| Alternatives | Picking a popular library without testing (rejected: risk of licence or limit-enforcement surprises). Client-side processing only (rejected: untrusted). |
| Consequences | FR-ISS-003, FR-WRK-008 and FR-EVD-002 depend on V-01. The choice is recorded as an addendum to this ADR. |
| HCL mapping | M02-13, M20-08 |
| Related SRS | BR-35, BR-39, NFR-SEC-019, NFR-PRV-004, section 9.1.1 |
| Validation | V-01 |

---

## 8. Testing and quality

### ADR-031: Backend test stack

| Field | Content |
|---|---|
| Status | Selected, validation pending (V-05, V-08) |
| Decision | **xUnit v3**, **Moq**, **WebApplicationFactory** for API integration tests, **SQL Server integration tests** against the local Developer instance from M2, and **Testcontainers** for SQL Server in M8 after Docker approval. |
| Rationale | In the HCL stack. Constraint and concurrency tests need real SQL Server (filtered unique indexes, CHECKs, `rowversion`). |
| Alternatives | NUnit or MSTest (rejected: HCL stack names xUnit). EF Core in-memory provider for integration (rejected: does not enforce constraints). |
| Consequences | Until M8, SQL Server tests use a dedicated local test database, reset per run. Moq's version is chosen after a licence and telemetry check (V-05). |
| HCL mapping | M08 (xUnit, Moq, integration testing) |
| Related SRS | NFR-TST-001, NFR-TST-004, NFR-TST-005, NFR-TST-008 |
| Validation | V-05, V-08 |

### ADR-032: Frontend tests with Jasmine and Karma

| Field | Content |
|---|---|
| Status | Selected, validation pending (V-04) |
| Decision | Use **Jasmine with the Karma runner**, configured explicitly. Angular CLI's default for new projects is Vitest. Per the official Angular testing guide (checked 2026-12-04), Karma is "still a supported" runner. A new workspace is created with `ng new <name> --test-runner=karma`, and an existing one uses the `@angular/build:unit-test` builder with `"runner": "karma"`. |
| Rationale | HCL Module 15 traceability requires Jasmine/Karma evidence. |
| Alternatives | Vitest (Angular default; rejected for the HCL requirement). Jest (rejected: not in the stack). |
| Consequences | Karma is not the Angular default, so its support in future Angular majors must be watched. This is acceptable for the Angular 22 lifetime (LTS to 2028-06). CI uses headless Chrome (`ng test --no-watch --no-progress --browsers=ChromeHeadless`). |
| HCL mapping | M15 (Jasmine, Karma, TestBed, HttpTestingController) |
| Related SRS | NFR-TST-002 |
| Validation | V-04 |

### ADR-033: Test strategy and coverage targets

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Required test categories (NFR-TST-010):<br>1. domain state machines;<br>2. business rules;<br>3. the role and resource authorization matrix;<br>4. API integration;<br>5. SQL Server constraints and concurrency;<br>6. image-processing security;<br>7. Angular components, services and interceptors;<br>8. an end-to-end citizen-to-resolution workflow;<br>9. security;<br>10. accessibility checks.<br>Coverage **targets**: Core ≥ 80%, backend overall ≥ 60%, frontend ≥ 60%.<br>The end-to-end workflow is an **API-level acceptance test** (WebApplicationFactory and SQL Server) plus a documented manual UI walkthrough. |
| Rationale | Proves the lifecycle across all four roles without a new browser-automation dependency. |
| Alternatives | Browser end-to-end tooling such as Playwright (deferred: a new dependency needing approval; may be proposed in M8). |
| Consequences | Coverage figures are **targets, not achieved metrics**; only measured results are reported. No test is reported as passing without execution. |
| HCL mapping | M08, M15, M16 |
| Related SRS | NFR-TST-001 to NFR-TST-010, NFR-ACC-001 |
| Validation | None |

---

## 9. HCL traceability

### ADR-034: HCL traceability and evidence rules

| Field | Content |
|---|---|
| Status | Selected |
| Decision | `docs/TRACEABILITY.md` remains the master matrix: 22 modules, **434 concept IDs**, never renumbered.<br>• A concept advances past PLANNED only with real evidence.<br>• JavaScript fundamentals are shown in **plain JavaScript labs** (`javascript-labs/`), not only through Angular/TypeScript.<br>• Microservices are documentation and architecture exercises only.<br>• Cloud deployment is optional; the cloud architecture is documented.<br>• Generic repository and other patterns not used in the product are shown in console demos.<br>• AI-assisted work is logged separately in `docs/AI-ASSISTED-DEVELOPMENT.md`, which is created when implementation begins, and **never counts as human peer review**.<br>• Visual Studio evidence is labelled separately from VS Code evidence.<br>• Explanatory code comments are written in Hinglish (Roman script), formal documents in professional English. |
| Rationale | The capstone is assessed on syllabus coverage as well as features. |
| Alternatives | Counting framework usage as evidence (rejected). |
| Consequences | Some concepts depend on external dependencies:<br>• EXT-02: Git push and PRs;<br>• EXT-03: human reviewer;<br>• EXT-04: Visual Studio. |
| HCL mapping | All modules |
| Related SRS | CON-04, CON-05, section 11 |
| Validation | None |

---

## 10. Deployment and delivery

### ADR-035: Native local development; containers later

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Native local development first (.NET SDK, Node.js, SQL Server Developer). Docker Desktop and Testcontainers come in **M8**, Docker Compose (API, SPA, Portal, SQL Server) in **M9**. WSL2 and Docker are installed only with per-step approval. |
| Rationale | Fewer environment changes early; the HCL Docker module is delivered later. |
| Alternatives | Containers from M0 (rejected: early WSL2/Hyper-V changes on Windows 11 Home). |
| Consequences | Until M8, integration tests use the native SQL Server instance (ADR-031). |
| HCL mapping | M18 (Docker, CI/CD) |
| Related SRS | NFR-DEP-002, NFR-TST-005 |
| Validation | None |

### ADR-036: No paid cloud and no production deployment

| Field | Content |
|---|---|
| Status | Selected |
| Decision | No paid cloud hosting and no production deployment in v1. Cloud reference architectures for Azure, AWS and GCP are documented. Any cloud trial deployment is optional and needs separate approval. |
| Rationale | Capstone boundary (ADR-010); avoids cost and real-data exposure. |
| Alternatives | Free-tier hosting (not selected: public exposure conflicts with NFR-DEP-006). |
| Consequences | Module 19 evidence is documentation plus optional local demos. |
| HCL mapping | M19 (cloud) |
| Related SRS | NFR-DEP-005, NFR-DEP-006 |
| Validation | None |

### ADR-037: Milestones and sprint cadence

| Field | Content |
|---|---|
| Status | Selected |
| Decision | Two-week sprints, milestone-based delivery. **No completion date is invented.** The HCL submission date is external dependency EXT-01.<br>• **M0:** foundation, conventions, CI skeleton<br>• **M1:** identity and access<br>• **M2:** issue reporting and evidence<br>• **M3:** verification, priorities, deadlines, assignment<br>• **M4:** field-worker operations<br>• **M5:** lifecycle, audit, reopening<br>• **M6:** maps and analytics<br>• **M7:** administration, exports, MVC Portal<br>• **M8:** testing, security hardening, quality<br>• **M9:** Docker, CI/CD, cloud documentation, HCL delivery |
| Rationale | Owner-selected plan. |
| Alternatives | Date-driven plan (rejected: the date is unknown). |
| Consequences | Sprint planning is re-baselined once EXT-01 is known. M0 starts only after formal sign-off of SRS v0.5.1 and this register. |
| HCL mapping | M22 (Agile) |
| Related SRS | Section 11.1, CON-06, DEC-41 |
| Validation | None |

### ADR-038: Git remote ownership restriction

| Field | Content |
|---|---|
| Status | Selected (external dependency EXT-02) |
| Decision | The repository stays **private and local**. No push, no remote URL change, no repository-settings change and no destructive Git operation until the owner verifies ownership or admin access of `origin`. Local commits are made only when asked. |
| Rationale | The remote belongs to another account (owner instruction). |
| Alternatives | Create a new remote under the owner's account (possible later; the owner's decision). |
| Consequences | GitHub Actions runs, pull requests and the project board stay blocked. The CI workflow file can be written at M0 but cannot run remotely. |
| HCL mapping | M03 (Git), M18 (CI), M22 |
| Related SRS | CON-07, NFR-DEP-003, DEC-42 |
| Validation | None |

---

## 11. Deferred production-readiness decisions

### ADR-039: Production-readiness work deferred

| Field | Content |
|---|---|
| Status | Deferred (trigger: any proposal to deploy for a real municipality) |
| Decision | Production is not a supported v1 deployment target (ADR-010). Before any real deployment, the following must be designed, reviewed and approved:<br>• data retention and deletion;<br>• archival and anonymisation;<br>• privacy and legal review (e.g. India's DPDP Act 2023);<br>• backup and recovery;<br>• an independent security assessment;<br>• operational monitoring and alerting;<br>• deployment and incident-response procedures.<br>None of these is a capstone feature. |
| Rationale | v1 is a capstone release (ADR-010). Its indefinite retention (ASM-07) is a capstone-environment simplification only and is not carried over to any production system; production retention, archival, deletion and anonymisation are decided here. |
| Alternatives | Building them now (rejected: scope). |
| Consequences | NFR-DEP-007 lists them as preconditions. FUT-RET-01 to 06 remain future policy requirements. v1 has no production deployment workflow, and its Production configuration stays illustrative until these preconditions are met. |
| HCL mapping | M19, M20 (documentation) |
| Related SRS | Section 1.2, NFR-DEP-001, NFR-DEP-006, NFR-DEP-007, ASM-07, section 7.4 |
| Validation | None |

### ADR-040: Distributed cache for multi-instance hosting

| Field | Content |
|---|---|
| Status | Deferred (trigger: running more than one API instance) |
| Decision | v1 uses in-memory caches (security stamp, ADR-026; image-decode concurrency limit per instance, BR-39). Multi-instance hosting would require a distributed cache (e.g. Redis) or other redesign. |
| Rationale | Single instance in v1. |
| Alternatives | Distributed cache now (rejected: new infrastructure without a need). |
| Consequences | Documented in the cloud reference architecture. |
| HCL mapping | M17, M19 |
| Related SRS | NFR-SEC-017, BR-39 |
| Validation | None |

---

## Validation items

| ID | What must be validated | Why | Target | Owner | Status |
|---|---|---|---|---|---|
| V-01 | Imaging-library proof of concept:<br>• header-first inspection (dimensions, pixel count) without full decode;<br>• frame and animation detection;<br>• complete EXIF/XMP/IPTC/GPS/ICC/comment/thumbnail removal;<br>• enforceable memory limits;<br>• honouring cancellation within the 10 s timeout;<br>• licence compatible with the project;<br>• output-size enforcement.<br>If no candidate passes, design the hard-limited processing boundary (ADR-030). | ADR-030 | Before M2 image work | Developer; owner approves the choice and any new package | Open |
| V-02 | Pin exact versions from official sources on install day:<br>• .NET SDK in `global.json`;<br>• Angular 22.x, TypeScript 6.0.x, RxJS 7.x (≥ 7.4.0) and Node.js 26.x in package manifests and `.nvmrc`/`engines`;<br>• record the values in this register.<br>Facts checked on 2026-12-04:<br>• .NET runtime 10.0.15 / SDK 10.0.404;<br>• Angular 22 peer ranges as in ADR-017;<br>• Node.js 26 in Active LTS. | ADR-013, ADR-017 | M0 | Developer | Open |
| V-03 | Local environment check, read-only on 2026-12-04:<br>• Node.js **v22.19.0** with npm 10.9.3, which does **not** meet Angular 22's Node floor (`^22.22.3`);<br>• `dotnet` not found on PATH;<br>• `ng` not found;<br>• `sqlcmd` not found on PATH (SQL Server installation unverified).<br>Each install (Node.js 26, .NET 10 SDK, dotnet-ef, SQL Server 2025, SSMS, Angular CLI) needs per-step approval. | ADR-013, ADR-017, ADR-021 | M0 | Owner approves each step | Open |
| V-04 | Create the workspace with `--test-runner=karma` and run one Jasmine spec headless through Karma. Confirm coverage output works. | ADR-032 | M0 | Developer | Open |
| V-05 | Choose a Moq version after reviewing its licence and confirming it contains no bundled telemetry (some 4.20.x builds had a sponsorship-check component that was later removed). | ADR-031 | M1 | Developer | Open |
| V-06 | Choose and licence-check the Swagger UI hosting package for Development and Staging. | ADR-015 | M1 | Developer | Open |
| V-07 | Prove the 60 s revocation bound: a test with an injected clock shows a deactivated user's access token rejected within the cache window. | ADR-026 | M1 | Developer | Open |
| V-08 | Confirm Testcontainers with the SQL Server image works on Windows 11 Home with Docker Desktop and WSL2, including image size and licence terms for development use. | ADR-031 | M8 | Owner approves Docker/WSL2 | Open |
| V-09 | Confirm the licences (Leaflet, Chart.js, Bootstrap) and the OSM tile usage policy at demo volume. | ADR-019 | M2 | Developer | Open |
| V-10 | Prove fixture-pack import idempotency and concurrency:<br>• importing the same pack twice is a no-op;<br>• two concurrent imports cannot both write (application lock);<br>• a failing record rolls back everything;<br>• a pack-validation test fails on a non-`.test` email, a non-empty phone or any binary field. | ADR-011 | M7 | Developer | Open |

## External dependencies (mirrors SRS section 2.7)

| ID | Dependency | Owner | Target | Status |
|---|---|---|---|---|
| EXT-01 | HCL final submission date | Project owner (from HCL) | Before M0 sprint planning; re-plan on receipt | Pending |
| EXT-02 | Repository ownership or admin access to `origin` | Project owner with the current repository creator | Before any push or CI run (planned M0, blocking from M0) | Pending |
| EXT-03 | Identity of the human peer reviewer (mentor or fellow trainee) | Project owner | Named by M3; reviews completed by M9 | Pending |
| EXT-04 | Visual Studio Community installation (environment check and explicit approval) | Project owner | By M3 | Pending |
| EXT-05 | Per-step approval of tool installations (V-03) | Project owner | M0 | Pending |

## Sources checked (2026-12-04)

- Angular version compatibility: https://angular.dev/reference/versions
- Angular releases and support: https://angular.dev/reference/releases
- Angular testing guide and Karma guide: https://angular.dev/guide/testing, https://angular.dev/guide/testing/karma
- Node.js release schedule: https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule, https://nodejs.org/about/releases/
- .NET support policy and downloads: https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core, https://dotnet.microsoft.com/en-us/download
- OWASP Top 10:2025: https://owasp.org/Top10/2025/
