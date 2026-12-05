# HCL Syllabus → InfraPulse Traceability Matrix

| Field | Value |
|---|---|
| Purpose | Shows where and how every concept of the 22 HCL training modules will be demonstrated, and what evidence will prove it |
| Baseline | [SRS.md](SRS.md) v0.5 (project baseline candidate, awaiting formal project-owner sign-off) and [ARCHITECTURE-DECISIONS.md](architecture/ARCHITECTURE-DECISIONS.md) |
| Last updated | 2026-12-04 |
| Overall state | **Planning only. No concept is implemented yet. All 434 concepts are PLANNED.** |

## How to read this matrix

### Columns

| Column | Meaning |
|---|---|
| **ID** | Stable concept identifier `Mxx-nn` (never renumbered) |
| **Concept** | The syllabus concept, as listed in the HCL brief |
| **Feature mapping** | The product requirement (SRS ID) or supporting project the concept is tied to |
| **Technical implementation** | *How* the concept will be shown, in one line |
| **Planned source files** | Intended locations (path roots below). Planned, not existing; may be refined in architecture. |
| **Planned test / demo evidence** | What will **prove** the concept: automated test, demo, screenshot, document |
| **MS** | Target milestone M0–M9 |
| **Status** | Current status (see below) |
| **Remaining work** | Codes for what is still needed (see below) |
| **Verified evidence** | Real files, tests or commits. Filled **only** when status advances. `—` means none yet. |

### Status values

`NOT STARTED` → `PLANNED` → `IN PROGRESS` → `IMPLEMENTED` → `TESTED` → `DEMONSTRATED` → `DOCUMENTED`

- **PLANNED** means a location and approach have been chosen. It does **not** mean any work exists.
- A concept may move past PLANNED only when **Verified evidence** names real files, tests, recordings or documents.
- Using a framework is never evidence by itself.

### Remaining-work codes

| Code | Meaning |
|---|---|
| **B** | Build / implement the code or artifact |
| **T** | Write and pass an automated test |
| **D** | Capture demonstration evidence (screenshot, recording, walkthrough notes) |
| **W** | Write or update documentation |
| **H** | Needs a **human** other than the developer (peer review, sign-off) |
| **X** | Blocked by an external dependency (reason in brackets) |

### Path roots

| Root | Path |
|---|---|
| `API/` | `backend/InfraPulse.API/` |
| `CORE/` | `backend/InfraPulse.Core/` |
| `INFRA/` | `backend/InfraPulse.Infrastructure/` |
| `TST/` | `backend/InfraPulse.Tests/` |
| `UI/` | `frontend/infrapulse-ui/src/app/` |
| `MVC/` | `backend/InfraPulse.Portal/` (MVC Operations Portal, ADR-004) |
| `CSF/` | `console-demos/CSharpFundamentals/` |
| `DNU/` | `console-demos/DotNetUtilities/` |
| `DT/` | `console-demos/InfraPulse.DataTool/` |
| `JSL/` | `javascript-labs/` |
| `DB/` | `database/` |
| `DOC/` | `docs/` |
| `DEP/` | `deployment/` |
| `GH/` | `.github/` |

### Evidence-integrity rules

1. **Visual Studio vs VS Code (Module 4).** Evidence is labelled with the IDE it was captured in. VS Code evidence is **not** counted as Visual Studio evidence and vice versa. Visual Studio Community is selected for HCL evidence by M3 (DEC-58), subject to an environment check and explicit installation approval (EXT-04). Until it is installed, the Visual Studio–specific concept M04-04 stays at PLANNED. The shared debugging concepts (M04-06 to M04-13) need VS Code evidence; Visual Studio captures are extra.
2. **Peer review vs AI and self-review (Modules 3, 21, 22).** **Peer review** (M22-11) means review by **another human** (fellow trainee or mentor, by M9; DEC-57; reviewer identity EXT-03). AI review (Claude Code, Copilot) is tracked under M21-12 and self-review under the Definition of Done. Neither counts as peer review.
3. **Blocked items (X)** cannot advance until the blocker is removed: repository access (EXT-02), Docker/WSL2 (deferred to M8), Visual Studio installation (EXT-04), human reviewer (EXT-03). External dependencies are listed in SRS section 2.7.

## Summary

| # | Module | Concepts | PLANNED | Beyond PLANNED | Blocked items |
|---|---|---|---|---|---|
| 1 | C# Fundamentals | 28 | 28 | 0 | |
| 2 | Modern C# and .NET | 22 | 22 | 0 | |
| 3 | Git | 13 | 13 | 0 | push, PRs, tags (repo access) |
| 4 | Build Tools, IDE, Debugging | 15 | 15 | 0 | Visual Studio installation (EXT-04) |
| 5 | SQL and Database | 33 | 33 | 0 | |
| 6 | ASP.NET Core and REST | 40 | 40 | 0 | |
| 7 | ASP.NET Core Security | 13 | 13 | 0 | |
| 8 | Backend Testing and Quality | 26 | 26 | 0 | TestContainers, Sonar (Docker / repo access) |
| 9 | Logging | 14 | 14 | 0 | |
| 10 | Design Patterns and SOLID | 12 | 12 | 0 | |
| 11 | HTML5 and CSS3 | 20 | 20 | 0 | |
| 12 | JavaScript Fundamentals | 26 | 26 | 0 | |
| 13 | TypeScript | 18 | 18 | 0 | |
| 14 | Angular | 46 | 46 | 0 | |
| 15 | Angular Testing | 10 | 10 | 0 | |
| 16 | Full-Stack Integration | 15 | 15 | 0 | |
| 17 | Microservices Concepts | 17 | 17 | 0 | Documentation only, by design |
| 18 | Docker and CI/CD | 14 | 14 | 0 | Docker (M8), Actions (repo access) |
| 19 | Cloud Awareness | 12 | 12 | 0 | |
| 20 | Security Practices | 12 | 12 | 0 | |
| 21 | AI-Augmented Development | 13 | 13 | 0 | |
| 22 | Agile and Project Readiness | 15 | 15 | 0 | PRs, board (repo access, EXT-02); peer review (EXT-03) |
| | **Total** | **434** | **434** | **0** | |

---

## Module 1: C# Fundamentals

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M01-01 | Variables, data types, constants, operators | Supporting: CSF; FR-ISS-002 | Typed demos; `const` complaint-number prefix | `CSF/01-Basics/`; `CORE/Issues/ComplaintNumber.cs` | Console output capture; unit test of formatting | M1 | PLANNED | B T D | — |
| M01-02 | Type casting (implicit / explicit, `as`, `is`) | Supporting: CSF | Numeric/explicit casts, pattern `is`/`as` demo; enum mapping | `CSF/02-Casting/`; `INFRA/Persistence/Configurations/` | Console output; mapping unit test | M1 | PLANNED | B T D | — |
| M01-03 | Value vs reference types | Supporting: CSF | struct vs class copy semantics demo | `CSF/03-ValueReference/` | Console output with explanation | M1 | PLANNED | B D | — |
| M01-04 | if / else | BR-01 to BR-30 guards | Guard clauses in domain methods | `CORE/Issues/Issue.cs` | Unit tests of guards | M2 | PLANNED | B T | — |
| M01-05 | switch statement and switch expressions | SRS 4.2/4.3 | Switch expression over (status, action) | `CORE/Lifecycle/IssueStateMachine.cs`, `AssignmentStateMachine.cs` | Theory tests for every IT/AT | M3 | PLANNED | B T | — |
| M01-06 | while, for, foreach, break, continue | Supporting: CSF, DT | Loop demos; seed generator | `CSF/04-Loops/`; `DT/Seeding/` | Console output | M1 | PLANNED | B D | — |
| M01-07 | Methods and signatures | Core services | Explicit, intention-revealing service methods | `CORE/Services/` | Service unit tests | M2 | PLANNED | B T | — |
| M01-08 | ref, out, in parameters | FR-ISS-002 | `TryParse(string, out ComplaintNumber)`; `in` struct demo | `CORE/Issues/ComplaintNumber.cs`; `CSF/05-Parameters/` | Unit tests; console output | M2 | PLANNED | B T D | — |
| M01-09 | Method overloading | Core results | Overloaded factory / result helpers | `CORE/Common/Result.cs`; `CSF/06-Overloading/` | Unit tests | M2 | PLANNED | B T | — |
| M01-10 | Classes, fields, properties, constructors | SRS 7.1 | Entities with guarded constructors, private setters | `CORE/Issues/Issue.cs`, `CORE/Assignments/WorkAssignment.cs` | Unit tests on invariants | M2 | PLANNED | B T | — |
| M01-11 | Access modifiers and namespaces | Architecture | `private`/`internal`/`protected` usage; file-scoped namespaces | `CORE/**` | Code walkthrough notes | M2 | PLANNED | B W | — |
| M01-12 | Interfaces and abstract classes | DEC-18, BR-15 (f) | `IFileStorage`, `IDeadlinePolicy`; abstract `BaseEntity` | `CORE/Abstractions/`; `CORE/Common/BaseEntity.cs` | Unit tests with fakes | M2 | PLANNED | B T | — |
| M01-13 | Inheritance and polymorphism | Errors | `DomainException` hierarchy → ProblemDetails mapping | `CORE/Exceptions/` | Unit test of mapping | M2 | PLANNED | B T | — |
| M01-14 | Method overriding | Errors | Overridden members on exception types; `ToString` | `CORE/Exceptions/`; `CSF/07-Overriding/` | Unit test; console output | M2 | PLANNED | B T D | — |
| M01-15 | Early vs late binding | Supporting: CSF | Virtual vs non-virtual vs `dynamic`/reflection | `CSF/08-Binding/` | Console output with explanation | M1 | PLANNED | B D | — |
| M01-16 | Records | SRS 8.3 DTOs | Request/response DTOs as records | `CORE/Contracts/` | Serialization tests | M2 | PLANNED | B T | — |
| M01-17 | Structs | FR-ISS-004 | `GeoPoint` readonly record struct with validation | `CORE/Issues/GeoPoint.cs`; `CSF/09-Structs/` | Unit tests | M2 | PLANNED | B T | — |
| M01-18 | Tuples | FR-DSH | Tuple returns in aggregation helpers | `CORE/Analytics/`; `CSF/10-Tuples/` | Unit tests | M6 | PLANNED | B T | — |
| M01-19 | Exception handling (try/catch/finally, filters) | NFR-LOG-006, NFR-REL-004 | Global handler; storage rollback with `finally`; exception filters | `API/Middleware/ExceptionHandlingMiddleware.cs`; `INFRA/Storage/` | Integration test (500 → ProblemDetails) | M2 | PLANNED | B T | — |
| M01-20 | Custom exceptions | BR-19 | `InvalidStateTransitionException`, `NotFoundException`, `ConcurrencyConflictException` | `CORE/Exceptions/` | Unit + integration tests (409) | M3 | PLANNED | B T | — |
| M01-21 | List, Dictionary, HashSet, Queue, Stack | BR-19, NFR-SEC-009 | Transition table as Dictionary; allowed extensions as HashSet; Queue/Stack demo | `CORE/Lifecycle/`; `INFRA/Storage/`; `CSF/11-Collections/` | Unit tests; console output | M1 | PLANNED | B T D | — |
| M01-22 | IEnumerable (and `yield`) | Supporting: CSF | Iterator with `yield return` | `CSF/12-Iterators/` | Console output | M1 | PLANNED | B D | — |
| M01-23 | Generics and constraints | NFR-PERF-003 | `PagedResult<T>`; `IRepository<T> where T : BaseEntity` | `CORE/Common/PagedResult.cs`; `CORE/Abstractions/` | Unit tests | M2 | PLANNED | B T | — |
| M01-24 | Covariance and contravariance awareness | Supporting: CSF | `IEnumerable<out T>`, `Action<in T>` demo | `CSF/13-Variance/` | Console output with explanation | M1 | PLANNED | B D | — |
| M01-25 | Delegates, lambdas, Action, Func, Predicate | FR-VER-001 filters | Delegate demo; predicate-based filters | `CSF/14-Delegates/`; `CORE/Issues/IssueFilters.cs` | Console output; unit tests | M1 | PLANNED | B T D | — |
| M01-26 | Events and event handlers | Supporting: CSF | `IssueTracker` with `event EventHandler<IssueEventArgs>` | `CSF/15-Events/` | Console output | M1 | PLANNED | B D | — |
| M01-27 | Garbage collection; IDisposable and `using` | NFR-SEC-009 | GC demo; `using`/`await using` on streams | `CSF/16-Memory/`; `INFRA/Storage/LocalFileStorage.cs` | Console output; storage tests | M2 | PLANNED | B T D | — |
| M01-28 | AI-assisted code generation and critical review | Module 21 log | Logged AI suggestions for C# with accept/reject reasoning | `DOC/AI-ASSISTED-DEVELOPMENT.md` | Log entries | M1 | PLANNED | W | — |

## Module 2: Modern C# and .NET

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M02-01 | LINQ query syntax | FR-DSH-002 | One aggregation written in query syntax (+ method-syntax twin) | `DNU/Linq/`; `INFRA/Analytics/` | Unit test comparing both | M6 | PLANNED | B T | — |
| M02-02 | LINQ method syntax | FR-VER-001 | Filtered, sorted, paged issue queries | `INFRA/Queries/IssueQueries.cs` | Integration tests | M2 | PLANNED | B T | — |
| M02-03 | Filtering, projection, aggregation | FR-DSH-001 to 004 | `Where` / `Select` into DTO / `GroupBy`/`Average` | `INFRA/Analytics/DashboardQueries.cs` | Integration tests with seeded data | M6 | PLANNED | B T | — |
| M02-04 | Deferred execution | Supporting: DNU | Demo of multiple enumeration; `IQueryable` composition note | `DNU/Linq/DeferredExecution.cs` | Console output | M2 | PLANNED | B D | — |
| M02-05 | async / await | All I/O | Async controllers, services, EF calls | `API/Controllers/`; `CORE/Services/` | Integration tests | M1 | PLANNED | B T | — |
| M02-06 | Task and Task&lt;T&gt; | All I/O | `Task<T>` signatures; `Task.WhenAll` demo | `CORE/Services/`; `DNU/Async/` | Unit tests; console output | M1 | PLANNED | B T D | — |
| M02-07 | Deadlock and fire-and-forget pitfalls | Supporting: DNU | Reproduce `.Result` deadlock pattern + safe alternative; fire-and-forget exception loss | `DNU/Async/Pitfalls.cs` | Console output + write-up | M1 | PLANNED | B D W | — |
| M02-08 | Cancellation (CancellationToken) | NFR-PERF | Token flows controller → service → EF | `API/Controllers/`; `CORE/Services/` | Unit test with cancelled token | M2 | PLANNED | B T | — |
| M02-09 | Extension methods | Architecture | DI registration extensions; `IQueryable` filter extensions | `API/Extensions/`; `INFRA/Queries/QueryableExtensions.cs` | Unit tests | M1 | PLANNED | B T | — |
| M02-10 | .NET runtime, SDK, CLR | Supporting doc | Explanation of SDK vs runtime vs CLR, JIT, GC; `global.json` pin | `DOC/architecture-labs/dotnet-runtime.md`; `global.json` | Document | M0 | PLANNED | B W | — |
| M02-11 | Project structure and dotnet CLI | M0 scaffold | Scaffold via `dotnet new`/`sln add` commands, recorded | `backend/`; `README.md` | README command log | M0 | PLANNED | B W | — |
| M02-12 | NuGet, csproj, assemblies | NFR-MNT-005 | Central package management; project references | `Directory.Packages.props`; `*.csproj` | Build output | M0 | PLANNED | B W | — |
| M02-13 | File I/O and streams | FR-ISS-003, BR-35, BR-39 | Stream-based upload, header-first limit checks, bounded re-encode, save | `INFRA/Storage/LocalFileStorage.cs`; `DNU/Files/` | Storage integration tests | M2 | PLANNED | B T | — |
| M02-14 | System.Text.Json | FR-EVD-004/005, BR-40 | JSON export; fixture-pack deserialisation and validation (ADR-011); DNU serialization demo | `API/Exports/`; `DNU/Json/` | Tests on export shape; fixture-pack validation tests | M7 | PLANNED | B T | — |
| M02-15 | XML awareness | Supporting: DNU | LINQ-to-XML read/write of an issue summary | `DNU/Xml/` | Console output | M1 | PLANNED | B D | — |
| M02-16 | appsettings.json | NFR-DEP-001 | Typed config sections | `API/appsettings.json` | Startup test | M0 | PLANNED | B T | — |
| M02-17 | Environment-specific configuration | NFR-DEP-001 | `appsettings.{Development,Staging,Production}.json` | `API/appsettings.*.json` | Test per environment (WebApplicationFactory) | M0 | PLANNED | B T | — |
| M02-18 | Options pattern (with validation) | NFR-SEC-003, NFR-SEC-009, NFR-SEC-019, BR-38 | `JwtOptions`, `FileStorageOptions`, `TimeZoneOptions`, `ImageProcessingOptions`, `BootstrapOptions` with `ValidateOnStart` | `API/Options/`; `CORE/Options/` | Startup fails-fast test | M1 | PLANNED | B T | — |
| M02-19 | User secrets | NFR-SEC-012, BR-38 | Connection string, JWT key, bootstrap admin credentials (`Bootstrap:*`) in user-secrets | `API/*.csproj` (UserSecretsId) | README setup + no-secrets scan | M0 | PLANNED | B W | — |
| M02-20 | Dependency injection lifetimes (supporting) | Architecture | Scoped/Singleton/Transient choices with reasons | `API/Program.cs`; `API/Extensions/` | DI validation on build (`ValidateScopes`) | M0 | PLANNED | B T | — |
| M02-21 | `TimeProvider` / testable time (supporting) | BR-15 to BR-17, NFR-TST-006/007 | Injected clock + IST conversion service | `CORE/Time/BusinessCalendar.cs` | Boundary tests (IST midnight) | M3 | PLANNED | B T | — |
| M02-22 | AI-generated LINQ and async code review | Module 21 log | Logged review of AI LINQ/async suggestions | `DOC/AI-ASSISTED-DEVELOPMENT.md` | Log entries | M6 | PLANNED | W | — |

## Module 3: Git

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M03-01 | init, clone | CON-07 | Existing init; clone demonstrated into a scratch folder | `README.md` (Git section) | Terminal transcript | M0 | PLANNED | D W | — |
| M03-02 | add, commit | All work | Small, focused commits | Git history | `git log` excerpt | M0 | PLANNED | B D | — |
| M03-03 | push, pull | CON-07 | Push/pull to `origin` after access confirmed | Git remote | Remote history | M0 | PLANNED | B D X (repo access, EXT-02) | — |
| M03-04 | .gitignore | NFR-SEC-012 | dotnet + node + secrets + uploads ignored | `.gitignore` | `git status` clean after build | M0 | PLANNED | B D | — |
| M03-05 | SSH authentication | P6 | ed25519 key, `ssh -T git@github.com` | `README.md` | Terminal transcript (no key material) | M0 | PLANNED | B D X (repo access) | — |
| M03-06 | Branching | Workflow | `feature/M1-auth-jwt` style branches | Git history | `git log --graph` | M1 | PLANNED | B D | — |
| M03-07 | Merging | Workflow | Merges of feature branches | Git history | `git log --graph` | M1 | PLANNED | B D | — |
| M03-08 | Rebasing | Workflow | Rebase of a feature branch on `main` | Git history; `DOC/AGILE-PLAN.md` note | Before/after graph | M2 | PLANNED | B D W | — |
| M03-09 | Conflict resolution | Workflow | A real (or deliberately staged and labelled) conflict resolved | `DOC/AGILE-PLAN.md` note | Transcript + resulting commit | M2 | PLANNED | B D W | — |
| M03-10 | Pull requests | Workflow | PRs with template | `GH/pull_request_template.md` | PR links | M1 | PLANNED | B D X (repo access) | — |
| M03-11 | Meaningful commit history | Workflow | Conventional Commits | `README.md` (conventions) | `git log` excerpt | M0 | PLANNED | B W | — |
| M03-12 | .gitattributes / line endings (supporting) | Windows dev | `* text=auto`, eol rules | `.gitattributes` | Clean diff check | M0 | PLANNED | B | — |
| M03-13 | Tags / releases (supporting) | M-milestones | Milestone tags `v0.x` | Git tags | `git tag` output | M9 | PLANNED | B D X (repo access for remote tags) | — |

## Module 4: Build Tools, IDE and Debugging

IDE labels: **[VSC]** = evidence captured in VS Code · **[VS]** = evidence captured in Visual Studio (selected by M3, DEC-58; installation pending EXT-04). Each concept states which IDE evidence is required.

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M04-01 | dotnet new, build, run, publish | M0 scaffold, NFR-DEP-002 | CLI commands; `publish` used in Dockerfile | `README.md`; `DEP/Dockerfiles/api.Dockerfile` | Command transcripts | M0 | PLANNED | B D W | — |
| M04-02 | Solution and project structure | CON-02 | 4-project solution + references | `backend/InfraPulse.sln` | `dotnet build` output | M0 | PLANNED | B D | — |
| M04-03 | NuGet package management | NFR-MNT-005 | CPM, `dotnet add package`, `list package --outdated/--vulnerable` | `Directory.Packages.props` | Command transcripts | M0 | PLANNED | B D | — |
| M04-04 | Visual Studio | Supporting: debugging docs | **[VS] only:** VS debugger session, Diagnostic Tools window, VS Hot Reload. VS Code evidence does **not** satisfy this row. | `DOC/debugging/vs-session.md` | [VS] screenshots | M4 | PLANNED | B D W X (VS not installed, EXT-04) | — |
| M04-05 | VS Code | Supporting: debugging docs | **[VSC]:** C# Dev Kit, `launch.json` for API + Angular, compound launch | `.vscode/launch.json`, `.vscode/tasks.json` | [VSC] screenshots | M1 | PLANNED | B D W | — |
| M04-06 | Breakpoints | Real defect (M04-15) | Line breakpoints in a lifecycle service | `DOC/debugging/` | [VSC] required; [VS] optional | M3 | PLANNED | D W | — |
| M04-07 | Conditional breakpoints | FR-VER-007 | Break when `issue.Status == Assigned` | `DOC/debugging/` | [VSC] required; [VS] optional | M3 | PLANNED | D W | — |
| M04-08 | Logpoints | FR-WRK | Logpoint printing assignment id/state | `DOC/debugging/` | [VSC] required; [VS] optional ("tracepoints") | M3 | PLANNED | D W | — |
| M04-09 | Step in / out / over | BR-19 path | Step through state-machine transition | `DOC/debugging/` | [VSC] required; [VS] optional | M3 | PLANNED | D W | — |
| M04-10 | Watch variables | BR-15 | Watch deadline calculation values | `DOC/debugging/` | [VSC] required; [VS] optional | M3 | PLANNED | D W | — |
| M04-11 | Call stack | Middleware → service | Inspect stack from controller to repository | `DOC/debugging/` | [VSC] required; [VS] optional | M3 | PLANNED | D W | — |
| M04-12 | Hot Reload | Dev workflow | [VSC]/CLI: `dotnet watch`; [VS]: Hot Reload button (separate evidence) | `DOC/debugging/hot-reload.md` | [VSC] transcript required; [VS] optional | M2 | PLANNED | D W | — |
| M04-13 | Diagnostic tools (memory / CPU / dotnet-counters) | NFR-PERF | [VSC]/CLI: `dotnet-counters`, `dotnet-trace`; [VS]: Diagnostic Tools window (separate) | `DOC/debugging/diagnostics.md` | CLI output required; [VS] optional | M8 | PLANNED | B D W | — |
| M04-14 | AI-assisted debugging | Module 21 log | AI used to form hypotheses; human verifies in debugger | `DOC/AI-ASSISTED-DEVELOPMENT.md` | Log entry linked to M04-15 | M3 | PLANNED | W | — |
| M04-15 | Genuine debugging investigation (at least one) | Any real defect | Symptom → hypothesis → debugger evidence → fix → regression test | `DOC/debugging/001-*.md` | Write-up + regression test (written only when a real defect occurs) | M3 | PLANNED | D T W | — |

## Module 5: SQL and Database

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M05-01 | Relational database concepts | SRS 7 | Entity/relationship narrative + ERD | `DOC/DATABASE.md` | Document | M0 | PLANNED | W | — |
| M05-02 | 1NF | DR-01 | Atomic columns; no CSV lists | `DOC/DATABASE.md` | Document with counter-example | M0 | PLANNED | W | — |
| M05-03 | 2NF | WorkerDepartments | Composite-key table with no partial dependencies | `DOC/DATABASE.md` | Document | M0 | PLANNED | W | — |
| M05-04 | 3NF | Master data | No transitive dependencies (dept name not copied into Issues) | `DOC/DATABASE.md` | Document | M0 | PLANNED | W | — |
| M05-05 | CRUD | FR-ADM-001 to 003 | API CRUD + ADO.NET CRUD in DataTool | `API/Controllers/Admin/`; `DT/Crud/` | Integration tests; DataTool output | M2 | PLANNED | B T D | — |
| M05-06 | WHERE | FR-VER-001 | Filter queries | `DB/scripts/queries/01-filtering.sql`; `DT/Reports/` | Script output | M6 | PLANNED | B D | — |
| M05-07 | IN | FR-DSH-005 | Status IN (...) filters | `DB/scripts/queries/01-filtering.sql` | Script output | M6 | PLANNED | B D | — |
| M05-08 | BETWEEN | FR-DSH-005 | Date-range (UTC half-open vs BETWEEN pitfall noted) | `DB/scripts/queries/01-filtering.sql` | Script output + note | M6 | PLANNED | B D W | — |
| M05-09 | LIKE | FR-VER-001 | Address/title search; sargability note | `DB/scripts/queries/02-search.sql` | Execution plan comparison | M6 | PLANNED | B D W | — |
| M05-10 | INNER JOIN | FR-DSH-002 | Issues × categories × wards | `DB/scripts/queries/03-joins.sql` | Script output | M6 | PLANNED | B D | — |
| M05-11 | LEFT JOIN | FR-VER-001 queue | Issues without active assignment | `DB/scripts/queries/03-joins.sql` | Script output | M6 | PLANNED | B D | — |
| M05-12 | RIGHT JOIN | FR-DSH-002 | Categories with zero issues | `DB/scripts/queries/03-joins.sql` | Script output | M6 | PLANNED | B D | — |
| M05-13 | FULL JOIN | Data quality | Reconcile workers vs department memberships | `DB/scripts/queries/03-joins.sql` | Script output | M6 | PLANNED | B D | — |
| M05-14 | GROUP BY | FR-DSH-002 | Counts per ward/category/status | `DB/scripts/queries/04-aggregates.sql` | Script output | M6 | PLANNED | B D | — |
| M05-15 | HAVING | FR-DSH | Wards with > N overdue issues | `DB/scripts/queries/04-aggregates.sql` | Script output | M6 | PLANNED | B D | — |
| M05-16 | COUNT, SUM, AVG | FR-DSH-001/004 | KPI aggregates; average resolution hours | `DB/scripts/procedures/usp_DashboardSummary.sql` | Integration test vs SP | M6 | PLANNED | B T | — |
| M05-17 | Index types (clustered, non-clustered, unique, filtered, covering) | BR-06, DR-06, DR-08, DR-11 | Filtered unique (active assignment, pending reopen); covering queue index | `INFRA/Persistence/Configurations/`; migrations | Migration script + index list query | M3 | PLANNED | B T D | — |
| M05-18 | Execution plans | NFR-PERF-004 | Actual plans before/after indexes | `DB/reports/execution-plans/` | SSMS plan screenshots + analysis | M6 | PLANNED | D W | — |
| M05-19 | Query performance | NFR-PERF-001/002 | Measure with 10k seeded issues | `DB/reports/performance.md` | Timings table | M6 | PLANNED | B D W | — |
| M05-20 | Transactions | NFR-REL-001, BR-31 | EF transaction per lifecycle command; explicit ADO.NET transaction | `INFRA/Persistence/`; `DT/Transactions/` | Rollback integration test | M3 | PLANNED | B T | — |
| M05-21 | COMMIT and ROLLBACK | BR-31 | DataTool demo committing / rolling back reopen flow | `DT/Transactions/` | Console output | M5 | PLANNED | B D | — |
| M05-22 | ACID | NFR-REL | Each property illustrated with an InfraPulse case | `DOC/DATABASE.md` | Document | M5 | PLANNED | W | — |
| M05-23 | Isolation levels | BR-31 | READ COMMITTED vs SNAPSHOT vs SERIALIZABLE anomalies demo | `DT/Isolation/` | Two-session console output | M5 | PLANNED | B D W | — |
| M05-24 | Views | FR-MVC-007 | `vw_IssueSummary` via migration SQL | `DB/scripts/views/vw_IssueSummary.sql` | Query output; MVC uses it | M6 | PLANNED | B T | — |
| M05-25 | Foreign keys | SRS 7.1 | FK per relationship | `INFRA/Persistence/Configurations/` | Migration script | M2 | PLANNED | B T | — |
| M05-26 | Unique constraints | FR-ISS-002, FR-ADM | Complaint number, names, codes | `INFRA/Persistence/Configurations/` | Integration test: duplicate → 409 | M2 | PLANNED | B T | — |
| M05-27 | Check constraints | DR-02, DR-10, DR-11 | Status/priority/progress/period ranges; `PreAssignmentStatus` ↔ status consistency; single-row `SystemBootstrap` | `INFRA/Persistence/Configurations/` | Integration test: invalid insert fails | M2 | PLANNED | B T | — |
| M05-28 | Cascading rules | DR-05 | Documented NO ACTION vs CASCADE choices | `INFRA/Persistence/Configurations/`; `DOC/DATABASE.md` | Document + migration | M2 | PLANNED | B W | — |
| M05-29 | Trigger awareness | DR-07 | Demo-only audit trigger in a scratch schema; why not used | `DB/scripts/demos/trigger-demo.sql`; `DOC/DATABASE.md` | Script output + note | M6 | PLANNED | B D W | — |
| M05-30 | Stored procedures | FR-DSH | `usp_DashboardSummary` called from API and DataTool | `DB/scripts/procedures/`; `INFRA/Analytics/` | Integration test | M6 | PLANNED | B T | — |
| M05-31 | User-defined functions | BR-17 | `fn_IsOverdue(@target date, @todayIst date, @status)` | `DB/scripts/functions/` | Query output + test | M6 | PLANNED | B T | — |
| M05-32 | SEQUENCE (supporting) | FR-ISS-002 | `seq_ComplaintNumber` | Migration; `INFRA/Persistence/` | Concurrent submit test | M2 | PLANNED | B T | — |
| M05-33 | SQL validation with AI | Module 21 log | AI review of queries/plans, human-verified | `DOC/AI-ASSISTED-DEVELOPMENT.md` | Log entry | M6 | PLANNED | W | — |

## Module 6: ASP.NET Core and REST API Development

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M06-01 | ASP.NET Core fundamentals | CON-01 | Web API host | `API/` | Smoke integration test | M0 | PLANNED | B T | — |
| M06-02 | Startup lifecycle | Architecture | Builder → services → build → pipeline → run, explained | `API/Program.cs`; `DOC/ARCHITECTURE.md` | Document | M0 | PLANNED | B W | — |
| M06-03 | Middleware (custom) | NFR-LOG-001/006 | Correlation-id + exception middleware; ordering explained | `API/Middleware/` | Integration tests (header, ProblemDetails) | M1 | PLANNED | B T | — |
| M06-04 | Routing | SRS 8.3 | Attribute routes with constraints | `API/Controllers/` | Integration tests | M1 | PLANNED | B T | — |
| M06-05 | Program.cs (minimal hosting) | Architecture | Top-level statements composition root | `API/Program.cs` | Code walkthrough | M0 | PLANNED | B | — |
| M06-06 | Dependency injection | Architecture | Constructor injection; extension-method registration | `API/Extensions/ServiceCollectionExtensions.cs` | DI validation test | M0 | PLANNED | B T | — |
| M06-07 | Configuration | NFR-DEP-001 | Layered config sources | `API/appsettings*.json` | Startup tests | M0 | PLANNED | B T | — |
| M06-08 | Minimal APIs | SRS 8.3 lookups | `MapGroup("/api/v1/lookups")`; `/health` | `API/Endpoints/LookupEndpoints.cs` | Integration tests | M2 | PLANNED | B T | — |
| M06-09 | MVC pattern | F10 | Controllers + views + view models | `MVC/` | Portal demo | M7 | PLANNED | B D | — |
| M06-10 | Controllers and actions | SRS 8.3, F10 | `[ApiController]` controllers; MVC controllers | `API/Controllers/`; `MVC/Controllers/` | Integration tests | M1 | PLANNED | B T | — |
| M06-11 | Razor syntax | FR-MVC-002 to 005 | `@model`, loops, conditionals | `MVC/Views/` | Portal demo screenshots | M7 | PLANNED | B D | — |
| M06-12 | Models and view models | FR-MVC-003 | Strongly typed view models | `MVC/Models/` | Controller tests | M7 | PLANNED | B T | — |
| M06-13 | Layouts and partial views | FR-MVC-006 | `_Layout`, `_StatusBadge`, `_Timeline` partials | `MVC/Views/Shared/` | Demo screenshots | M7 | PLANNED | B D | — |
| M06-14 | HTML helpers | F10 | One deliberate `@Html.DisplayFor`/`Html.Raw` caution example | `MVC/Views/` | Demo + note | M7 | PLANNED | B D W | — |
| M06-15 | Tag helpers | FR-MVC-004 | `asp-for`, `asp-validation-for`, `asp-action` | `MVC/Views/Categories/Edit.cshtml` | Demo | M7 | PLANNED | B D | — |
| M06-16 | Model binding | FR-ISS-001, FR-MVC-004 | `[FromBody]`, `[FromForm]`, `[FromQuery]` | `API/Controllers/`; `MVC/Controllers/` | Integration tests | M2 | PLANNED | B T | — |
| M06-17 | Model validation | FR-ISS-009 | DataAnnotations + `IValidatableObject`; 400 ProblemDetails | `CORE/Contracts/`; `API/` | Integration tests | M2 | PLANNED | B T | — |
| M06-18 | TempData | FR-MVC-004 | PRG success message | `MVC/Controllers/CategoriesController.cs` | MVC test / demo | M7 | PLANNED | B T D | — |
| M06-19 | ViewData / ViewBag | FR-MVC-006 | Page titles | `MVC/Views/` | Demo | M7 | PLANNED | B D | — |
| M06-20 | HTTP methods | SRS 8.3 | GET/POST/PUT/DELETE semantics | `API/Controllers/`; `DOC/API.md` | Integration tests | M1 | PLANNED | B T W | — |
| M06-21 | HTTP status codes | SRS 8.3 | 200/201/204/400/401/403/404/409/413/415/422/429/503 | `API/`; `DOC/API.md` | Integration tests per code | M1 | PLANNED | B T W | — |
| M06-22 | REST principles | SRS 8.3 | Resource naming, action sub-resources rationale | `DOC/API.md` | Document | M1 | PLANNED | W | — |
| M06-23 | Idempotency | FR-VER, FR-WRK | PUT idempotent; repeated action → 409 not duplicate effect | `API/`; `DOC/API.md` | Integration test (repeat call) | M3 | PLANNED | B T W | — |
| M06-24 | HATEOAS awareness | FR-VER | `allowedActions` list on issue DTO + `Location` headers | `CORE/Contracts/IssueDetailDto.cs`; `DOC/API.md` | Integration test | M3 | PLANNED | B T W | — |
| M06-25 | DTOs | NFR-MNT-002 | Request/response DTOs; role-shaped DTOs (BR-32) | `CORE/Contracts/` | Architecture test: no entity in API | M2 | PLANNED | B T | — |
| M06-26 | Content negotiation | FR-EVD-003/004 | JSON default; CSV via `Accept: text/csv` output formatter | `API/Formatters/CsvOutputFormatter.cs` | Integration test | M7 | PLANNED | B T | — |
| M06-27 | API versioning | SRS 8.3 | URL segment `v1` with Asp.Versioning | `API/Program.cs` | Integration test | M1 | PLANNED | B T | — |
| M06-28 | ProblemDetails | SRS 8.3 | `AddProblemDetails` + exception mapping | `API/Middleware/` | Integration tests | M1 | PLANNED | B T | — |
| M06-29 | RFC 7807 | BR-19, BR-20 | Problem `type` URIs: invalid-transition, concurrency-conflict, evidence-required, password-change-required | `API/Problems/ProblemTypes.cs` | Integration tests assert `type` | M3 | PLANNED | B T | — |
| M06-30 | Swagger / OpenAPI 3.0 | SRS 8.3 | OpenAPI doc pinned to 3.0 + Swagger UI (Dev/Staging) | `API/Program.cs` | Generated `openapi.json` check | M1 | PLANNED | B T | — |
| M06-31 | EF Core | SRS 7 | `InfraPulseDbContext` with Identity | `INFRA/Persistence/InfraPulseDbContext.cs` | Integration tests | M0 | PLANNED | B T | — |
| M06-32 | Migrations | NFR-DEP-004 | Code-first migrations + idempotent scripts | `INFRA/Persistence/Migrations/`; `DB/migrations/` | Script generation transcript | M0 | PLANNED | B D | — |
| M06-33 | Change tracking | NFR-PERF-003 | Tracked updates vs `AsNoTracking` reads | `INFRA/Queries/` | Test + note | M3 | PLANNED | B T W | — |
| M06-34 | Authentication and authorization | F1 | See Module 7 | `API/` | Module 7 evidence | M1 | PLANNED | B T | — |
| M06-35 | Optimistic concurrency | BR-20 | `RowVersion` concurrency tokens → 409 | `INFRA/Persistence/Configurations/` | Concurrency integration tests (NFR-TST-008) | M3 | PLANNED | B T | — |
| M06-36 | Pessimistic locking awareness | BR-31 | `UPDLOCK, ROWLOCK` demo; comparison note | `DT/Locking/`; `DOC/DATABASE.md` | Two-session console output | M5 | PLANNED | B D W | — |
| M06-37 | Filters (action / exception) (supporting) | NFR-LOG | Action filter for must-change-password restriction (FR-AUTH-008) | `API/Filters/` | Integration test | M3 | PLANNED | B T | — |
| M06-38 | Health checks (supporting) | NFR-REL-005 | `/health` with DB check | `API/Program.cs` | Integration test | M0 | PLANNED | B T | — |
| M06-39 | File uploads (multipart) (supporting) | FR-ISS-003, FR-WRK-008, FR-EVD-002, NFR-SEC-019 | `IFormFile` streaming with limits | `API/Controllers/` | Integration tests (413/415/422/503) | M2 | PLANNED | B T | — |
| M06-40 | AI-assisted controller and DTO review | Module 21 log | Logged AI review with corrections | `DOC/AI-ASSISTED-DEVELOPMENT.md` | Log entries | M3 | PLANNED | W | — |

## Module 7: ASP.NET Core Security

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M07-01 | Authentication | FR-AUTH-002 | Identity password check + JWT issue | `API/Controllers/AuthController.cs`; `INFRA/Identity/` | Integration tests | M1 | PLANNED | B T | — |
| M07-02 | Authorization | FR-AUTH-006, SRS 6 | `[Authorize]` + policies everywhere by default | `API/Authorization/` | Matrix tests (NFR-TST-004) | M1 | PLANNED | B T | — |
| M07-03 | ASP.NET Core Identity | FR-AUTH | Identity stores, hasher, lockout, security stamp | `INFRA/Identity/` | Integration tests | M1 | PLANNED | B T | — |
| M07-04 | Role-based authorization | BR-21 | Role policies for 4 fixed roles | `API/Authorization/Policies.cs` | 403 tests per role | M1 | PLANNED | B T | — |
| M07-05 | Policy-based authorization (incl. resource-based handlers) | BR-28, BR-34, BR-37 | `IsIssueOwner`, `IsActiveAssignee`, `IsOwnAssignment` handlers | `API/Authorization/Handlers/` | Cross-user 404 tests; admin-denied 403 tests (NFR-PRV-006) | M3 | PLANNED | B T | — |
| M07-06 | JWT structure | NFR-SEC-003 | Header.payload.signature walkthrough with claims used | `DOC/SECURITY.md` | Document (decoded sample, no real secret) | M1 | PLANNED | W | — |
| M07-07 | Login flow | FR-AUTH-002 | Sequence diagram login → refresh → logout | `DOC/SECURITY.md` | Document + integration tests | M1 | PLANNED | B T W | — |
| M07-08 | Token validation | NFR-SEC-003 | `TokenValidationParameters` strict settings | `API/Extensions/AuthExtensions.cs` | Tests: expired/tampered/wrong-audience → 401 | M1 | PLANNED | B T | — |
| M07-09 | Stateless authentication | NFR-SEC-017 | Stateless JWT vs security-stamp trade-off (OQ-17 resolved: 60 s validation, ADR-026) | `DOC/SECURITY.md` | Document | M1 | PLANNED | W | — |
| M07-10 | Refresh tokens (rotation, revocation, reuse detection) | FR-AUTH-003/004, BR-33 | Hashed tokens, family revocation | `INFRA/Identity/RefreshTokenService.cs` | Reuse-detection tests | M1 | PLANNED | B T | — |
| M07-11 | CORS | NFR-SEC-006 | Named policy per environment | `API/Program.cs` | Preflight integration test | M1 | PLANNED | B T | — |
| M07-12 | CSRF | NFR-SEC-005, FR-MVC-001 | Refresh endpoint header + SameSite; MVC anti-forgery | `API/Controllers/AuthController.cs`; `MVC/` | Tests: missing token → 400 | M7 | PLANNED | B T | — |
| M07-13 | AI-generated security configuration review | Module 21 log | AI review of auth config, human-verified | `DOC/AI-ASSISTED-DEVELOPMENT.md` | Log entry | M1 | PLANNED | W | — |

## Module 8: Backend Testing and Code Quality

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M08-01 | xUnit | NFR-TST | xUnit test project | `TST/` | `dotnet test` output | M0 | PLANNED | B T | — |
| M08-02 | Assertions | NFR-TST | Assert patterns incl. exceptions | `TST/Unit/` | Test run | M1 | PLANNED | B T | — |
| M08-03 | Test lifecycle (constructor / IDisposable / IAsyncLifetime) | NFR-TST | Per-test setup/teardown | `TST/` | Test run | M1 | PLANNED | B T | — |
| M08-04 | IClassFixture | NFR-TST-004 | Shared `WebApplicationFactory` per class | `TST/Integration/Fixtures/` | Test run | M1 | PLANNED | B T | — |
| M08-05 | ICollectionFixture | NFR-TST-008 | Shared DB fixture across classes | `TST/Integration/Fixtures/` | Test run | M3 | PLANNED | B T | — |
| M08-06 | [Theory] | SRS 4.2/4.3 | Transition matrix theories | `TST/Unit/Lifecycle/` | Test run | M3 | PLANNED | B T | — |
| M08-07 | [InlineData] / MemberData | SRS 4.2/4.3, BR-17 | Data-driven transition and date cases | `TST/Unit/` | Test run | M3 | PLANNED | B T | — |
| M08-08 | Moq | Core services | Mock repositories, storage, clock | `TST/Unit/Services/` | Test run | M1 | PLANNED | B T | — |
| M08-09 | Moq Setup | Core services | `Setup(...)` on dependencies | `TST/Unit/Services/` | Test run | M1 | PLANNED | B T | — |
| M08-10 | Moq Returns / ReturnsAsync | Core services | Async returns | `TST/Unit/Services/` | Test run | M1 | PLANNED | B T | — |
| M08-11 | Moq Verify | FR-LIF-001 | Verify history writer called once per transition | `TST/Unit/Services/` | Test run | M3 | PLANNED | B T | — |
| M08-12 | Moq Callback | FR-LIF-001 | Capture saved history entity for assertions | `TST/Unit/Services/` | Test run | M3 | PLANNED | B T | — |
| M08-13 | It matchers (`It.IsAny`, `It.Is`) | Core services | Argument matching | `TST/Unit/Services/` | Test run | M3 | PLANNED | B T | — |
| M08-14 | WebApplicationFactory | NFR-TST-004 | In-process API tests with test auth | `TST/Integration/` | Test run | M1 | PLANNED | B T | — |
| M08-15 | TestContainers | NFR-TST-005/008 | SQL Server container for index/concurrency tests | `TST/Containers/` | Test run | M8 | PLANNED | B T X (Docker deferred to M8) | — |
| M08-16 | In-memory database testing | NFR-TST | EF InMemory / SQLite in-memory + documented limits (no filtered index) | `TST/Integration/` | Test run + note | M2 | PLANNED | B T W | — |
| M08-17 | Clean code | NFR-MNT | Review checklist applied | `DOC/TESTING.md` | Checklist in PRs | M8 | PLANNED | W | — |
| M08-18 | Separation of concerns | NFR-MNT-001 | Layering enforced by architecture test | `TST/Architecture/` | Test run | M0 | PLANNED | B T | — |
| M08-19 | Defensive coding | BR rules | Guards, null-safety, validation | `CORE/` | Unit tests | M2 | PLANNED | B T | — |
| M08-20 | Coding standards | NFR-MNT-003 | `.editorconfig`, analyzers, warnings | `.editorconfig`; `Directory.Build.props` | Build output | M0 | PLANNED | B | — |
| M08-21 | Coverage reports | NFR-TST-001 | coverlet + ReportGenerator HTML | `TST/`; CI | Report artifact | M8 | PLANNED | B D | — |
| M08-22 | Coverage > 60% | NFR-TST-001 | Measured, not estimated | CI | Report showing real % | M8 | PLANNED | T D | — |
| M08-23 | SonarQube | NFR-MNT-006 | SonarCloud (private repo plan) or Sonar Community Build (Docker) | `GH/workflows/`; `sonar-project.properties` | Sonar dashboard screenshot | M8 | PLANNED | B D X (repo access / Docker) | — |
| M08-24 | Quality gates | NFR-MNT-006 | Gate configured and enforced | Sonar config | Gate result | M8 | PLANNED | B D X (as M08-23) | — |
| M08-25 | Architecture tests (supporting) | NFR-MNT-001 | Reference-direction checks | `TST/Architecture/` | Test run | M0 | PLANNED | B T | — |
| M08-26 | AI-generated test review | Module 21 log | AI-proposed tests reviewed; weak ones rejected | `DOC/AI-ASSISTED-DEVELOPMENT.md` | Log entry | M3 | PLANNED | W | — |

## Module 9: Logging

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M09-01 | Serilog setup | NFR-LOG-001 | Bootstrap logger + `UseSerilog` + config | `API/Program.cs`; `API/appsettings*.json` | Startup log output | M0 | PLANNED | B D | — |
| M09-02 | Log levels | NFR-LOG-002 | Level policy per event class; overrides per namespace | `API/appsettings*.json`; `DOC/ARCHITECTURE.md` | Config + doc | M1 | PLANNED | B W | — |
| M09-03 | Structured logging (message templates) | NFR-LOG-001 | Templates with named properties | `CORE/Services/` | Log-capture test | M2 | PLANNED | B T | — |
| M09-04 | What to log | NFR-LOG-002 | Logging guide | `DOC/ARCHITECTURE.md` | Document | M2 | PLANNED | W | — |
| M09-05 | What not to log | NFR-LOG-003 | Forbidden-data list + test | `TST/Unit/Logging/` | Log-capture test (no secrets/PII) | M5 | PLANNED | B T W | — |
| M09-06 | Avoiding PII and secrets | NFR-LOG-003, BR-33, BR-38 | Destructuring policy; ids not names; no temp or bootstrap passwords | `API/Logging/` | Log-capture test | M5 | PLANNED | B T | — |
| M09-07 | Issue submission logging | FR-ISS-001 | Information event with issue id | `CORE/Services/IssueReportingService.cs` | Log-capture test | M2 | PLANNED | B T | — |
| M09-08 | Verification logging | FR-VER-002 | Information event | `CORE/Services/VerificationService.cs` | Log-capture test | M3 | PLANNED | B T | — |
| M09-09 | Rejection logging | FR-VER-003 | Information event (reason length, not text) | `CORE/Services/VerificationService.cs` | Log-capture test | M3 | PLANNED | B T | — |
| M09-10 | Assignment and reassignment logging | FR-VER-007/008 | Information events | `CORE/Services/AssignmentService.cs` | Log-capture test | M3 | PLANNED | B T | — |
| M09-11 | Work progress logging | FR-WRK-006 | Information/Debug events | `CORE/Services/FieldOperationsService.cs` | Log-capture test | M4 | PLANNED | B T | — |
| M09-12 | Completion logging | FR-WRK-009/012/013 | Information events | `CORE/Services/FieldOperationsService.cs` | Log-capture test | M4 | PLANNED | B T | — |
| M09-13 | Security events | NFR-LOG-004 | Login failure, lockout, reuse detection, 403s, resets | `API/`; `INFRA/Identity/` | Log-capture tests | M1 | PLANNED | B T | — |
| M09-14 | Error handling and correlation | NFR-LOG-006 | Correlation id in logs + ProblemDetails `traceId` | `API/Middleware/` | Integration test | M1 | PLANNED | B T | — |

## Module 10: Design Patterns and SOLID

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M10-01 | Single Responsibility | F3, F4 | Separate verification / assignment / field-ops / reopen services | `CORE/Services/` | Code walkthrough + unit tests | M3 | PLANNED | B T W | — |
| M10-02 | Open/Closed | BR-15 (f) | `IDeadlinePolicy` swappable (calendar → working days) | `CORE/Deadlines/` | Unit test with alternative policy | M3 | PLANNED | B T | — |
| M10-03 | Liskov Substitution | DEC-18 | `IFileStorage` implementations interchangeable | `INFRA/Storage/`; `TST/` | Shared contract test for all implementations | M2 | PLANNED | B T | — |
| M10-04 | Interface Segregation | Architecture | Separate read/query and write interfaces | `CORE/Abstractions/` | Code walkthrough | M2 | PLANNED | B W | — |
| M10-05 | Dependency Inversion | CON-02 | Core owns interfaces; Infrastructure implements | `CORE/Abstractions/`; `INFRA/` | Architecture test | M0 | PLANNED | B T | — |
| M10-06 | Repository | Persistence, ADR-005 | No generic repository in the product; specific repositories only where justified; generic repository shown in a console demo | `INFRA/Repositories/`; `DNU/Patterns/`; `DOC/architecture/ARCHITECTURE-DECISIONS.md` | Unit tests with mocks | M2 | PLANNED | B T W | — |
| M10-07 | Unit of Work | NFR-REL-001 | DbContext + explicit transaction boundary per command | `INFRA/Persistence/` | Rollback test | M3 | PLANNED | B T W | — |
| M10-08 | Factory | FR-ISS-002 | `ComplaintNumber` factory; ProblemDetails factory | `CORE/Issues/`; `API/Problems/` | Unit tests | M2 | PLANNED | B T | — |
| M10-09 | Singleton | Architecture | Singleton DI lifetime (`TimeProvider`, time-zone service) + why not static | `API/Extensions/` | DI test + note | M1 | PLANNED | B T W | — |
| M10-10 | Adapter | DEC-18 | LocalFileStorage adapter; cloud adapter design | `INFRA/Storage/`; `DOC/ARCHITECTURE.md` | Contract tests | M2 | PLANNED | B T W | — |
| M10-11 | State / table-driven state machine | SRS 4, BR-36 | Transition tables for issue and assignment; `PreAssignmentStatus` set / keep / restore | `CORE/Lifecycle/` | Theory tests | M3 | PLANNED | B T | — |
| M10-12 | Strategy | BR-15 | Deadline policy strategy | `CORE/Deadlines/` | Unit tests | M3 | PLANNED | B T | — |

## Module 11: HTML5 and CSS3

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M11-01 | Semantic HTML | NFR-ACC-001 | `header`/`nav`/`main`/`section`/`article` in shell and pages | `UI/layout/` | Accessibility audit | M1 | PLANNED | B D | — |
| M11-02 | Forms | FR-ISS-001 | Report-issue form | `UI/features/citizen/report-issue/` | Component spec + demo | M2 | PLANNED | B T D | — |
| M11-03 | Native validation attributes | FR-ISS-009 | `required`, `minlength`, `maxlength` in labs and forms | `JSL/04-forms/`; `UI/` | Lab demo | M2 | PLANNED | B D | — |
| M11-04 | Accessibility | NFR-ACC-001 | axe/Lighthouse audit and fixes | `DOC/TESTING.md` | Audit report | M8 | PLANNED | D W | — |
| M11-05 | ARIA | NFR-ACC-005 | `aria-describedby`, `aria-live`, labelled map | `UI/shared/` | Spec + audit | M2 | PLANNED | B T D | — |
| M11-06 | Box model | Styling | Custom component CSS with explanation | `UI/styles/`; `JSL/css-notes.md` | Demo | M2 | PLANNED | B D | — |
| M11-07 | Flexbox | FR-ISS-007 | Timeline layout | `UI/shared/timeline/` | Demo | M2 | PLANNED | B D | — |
| M11-08 | CSS Grid | FR-DSH-001 | KPI tile grid | `UI/features/officer/dashboard/` | Demo | M6 | PLANNED | B D | — |
| M11-09 | Responsive design | NFR-ACC-004 | 360 px → desktop layouts | `UI/` | Screenshots at breakpoints | M2 | PLANNED | B D | — |
| M11-10 | Media queries | FR-EVD-006 | Print stylesheet; custom breakpoint | `UI/styles/print.css` | Print preview screenshot | M7 | PLANNED | B D | — |
| M11-11 | Bootstrap 5 grid | Layout | Grid in pages | `UI/` | Demo | M1 | PLANNED | B D | — |
| M11-12 | Containers, rows, columns | Layout | Grid usage | `UI/` | Demo | M1 | PLANNED | B D | — |
| M11-13 | Typography | Theme | Bootstrap type scale + custom tokens | `UI/styles/` | Demo | M1 | PLANNED | B D | — |
| M11-14 | Utility classes | Layout | Spacing/display utilities | `UI/` | Demo | M1 | PLANNED | B D | — |
| M11-15 | Cards | FR-WRK-001 | Assignment cards | `UI/features/worker/` | Demo | M4 | PLANNED | B D | — |
| M11-16 | Navbars | FR-AUTH-009 | Role-aware navbar | `UI/layout/navbar/` | Spec + demo | M1 | PLANNED | B T D | — |
| M11-17 | Bootstrap forms | F2–F8 | Form controls + validation feedback | `UI/` | Demo | M1 | PLANNED | B D | — |
| M11-18 | Responsive breakpoints | FR-WRK | Worker mobile layout | `UI/features/worker/` | Mobile screenshots | M4 | PLANNED | B D | — |
| M11-19 | Theming (CSS variables / Bootstrap variables) | Theme | CSS custom properties / Bootstrap vars | `UI/styles/theme.css` | Demo | M1 | PLANNED | B D | — |
| M11-20 | Print styles (supporting) | FR-EVD-006 | Print view | `UI/features/shared/print/` | Print screenshot | M7 | PLANNED | B D | — |

## Module 12: JavaScript Fundamentals

All items live in `javascript-labs/` as **plain JavaScript** exercises themed on InfraPulse data. Angular/TypeScript code is **not** counted as evidence for this module.

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M12-01 | let, const, var | Supporting: JSL | Scope/reassignment comparison | `JSL/01-basics/` | Browser/console output | M2 | PLANNED | B D | — |
| M12-02 | Types and operators | Supporting: JSL | `typeof`, arithmetic/logical/nullish operators | `JSL/01-basics/` | Console output | M2 | PLANNED | B D | — |
| M12-03 | Type coercion | Supporting: JSL | `==` vs `===`, truthiness table | `JSL/01-basics/` | Console output | M2 | PLANNED | B D | — |
| M12-04 | Function declarations vs expressions | Supporting: JSL | Both forms, hoisting difference | `JSL/02-functions/` | Console output | M2 | PLANNED | B D | — |
| M12-05 | Closures | Supporting: JSL | Counter/complaint-id generator closure | `JSL/02-functions/` | Console output | M2 | PLANNED | B D | — |
| M12-06 | Hoisting | Supporting: JSL | var/function/let TDZ demo | `JSL/02-functions/` | Console output | M2 | PLANNED | B D | — |
| M12-07 | Scope chain | Supporting: JSL | Nested scopes demo | `JSL/02-functions/` | Console output | M2 | PLANNED | B D | — |
| M12-08 | DOM traversal | Supporting: JSL | Issue list page traversal | `JSL/03-dom/` | Browser screenshot | M3 | PLANNED | B D | — |
| M12-09 | Event handling | Supporting: JSL | Click/submit handlers | `JSL/03-dom/` | Browser demo | M3 | PLANNED | B D | — |
| M12-10 | Event delegation | Supporting: JSL | One listener on list container | `JSL/03-dom/` | Browser demo | M3 | PLANNED | B D | — |
| M12-11 | Form handling | Supporting: JSL | Complaint form with validation + FormData | `JSL/04-forms/` | Browser demo | M3 | PLANNED | B D | — |
| M12-12 | Arrow functions | Supporting: JSL | Arrow vs regular (`this`) | `JSL/05-es6/` | Console output | M3 | PLANNED | B D | — |
| M12-13 | Destructuring | Supporting: JSL | Object/array destructuring of issue data | `JSL/05-es6/` | Console output | M3 | PLANNED | B D | — |
| M12-14 | Spread and rest | Supporting: JSL | Immutable updates, rest params | `JSL/05-es6/` | Console output | M3 | PLANNED | B D | — |
| M12-15 | Template literals | Supporting: JSL | Rendering issue cards | `JSL/05-es6/` | Browser demo | M3 | PLANNED | B D | — |
| M12-16 | ES modules | Supporting: JSL | `import`/`export` between lab files | `JSL/06-modules/` | Browser demo | M4 | PLANNED | B D | — |
| M12-17 | Callbacks | Supporting: JSL | Callback-style simulated API | `JSL/07-async/` | Console output | M4 | PLANNED | B D | — |
| M12-18 | Promises | Supporting: JSL | Promise chain, `Promise.all` | `JSL/07-async/` | Console output | M4 | PLANNED | B D | — |
| M12-19 | async / await | Supporting: JSL | Async rewrite of the same flow | `JSL/07-async/` | Console output | M4 | PLANNED | B D | — |
| M12-20 | Fetch API | SRS 8.3 lookups | Fetch `/api/v1/lookups/categories` | `JSL/08-fetch/` | Browser demo against running API | M4 | PLANNED | B D | — |
| M12-21 | Error handling | Supporting: JSL | try/catch, HTTP error vs network error, ProblemDetails parsing | `JSL/08-fetch/` | Browser demo | M4 | PLANNED | B D | — |
| M12-22 | JSON parsing | Supporting: JSL | `JSON.parse`/`stringify`, reviver for dates | `JSL/08-fetch/` | Console output | M4 | PLANNED | B D | — |
| M12-23 | Data transformations (map / filter / reduce) | Supporting: JSL | Group issues by status | `JSL/09-transformations/` | Console output | M4 | PLANNED | B D | — |
| M12-24 | `this` binding (supporting) | Supporting: JSL | call/apply/bind demo | `JSL/02-functions/` | Console output | M2 | PLANNED | B D | — |
| M12-25 | Event loop (supporting) | Supporting: JSL | Microtask vs macrotask ordering | `JSL/07-async/` | Console output | M4 | PLANNED | B D | — |
| M12-26 | AI-assisted JavaScript review | Module 21 log | AI review of lab code | `DOC/AI-ASSISTED-DEVELOPMENT.md` | Log entry | M4 | PLANNED | W | — |

## Module 13: TypeScript

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M13-01 | Basic types | SPA models | Typed models (`strict` on) | `UI/core/models/` | `ng build` with strict | M1 | PLANNED | B T | — |
| M13-02 | Interfaces | SRS 8.3 | API contract interfaces | `UI/core/models/` | Spec usage | M1 | PLANNED | B T | — |
| M13-03 | Enums (or const unions; trade-off noted) | SRS 4 | `IssueStatus`, `Priority` | `UI/core/models/enums.ts` | Spec | M2 | PLANNED | B T W | — |
| M13-04 | Type inference | SPA | Inferred locals/returns | `UI/core/services/` | Code walkthrough | M1 | PLANNED | B | — |
| M13-05 | Union types | SRS 4 | Status unions, result unions | `UI/core/models/` | Spec | M2 | PLANNED | B T | — |
| M13-06 | Intersection types | FR-VER | Composed view models | `UI/features/officer/` | Spec | M3 | PLANNED | B T | — |
| M13-07 | Classes | SPA | Services/components | `UI/` | Specs | M1 | PLANNED | B T | — |
| M13-08 | Inheritance | SPA | Base list component | `UI/shared/base/` | Spec | M3 | PLANNED | B T | — |
| M13-09 | Abstract classes | SPA | Abstract base API service | `UI/core/services/base-api.service.ts` | Spec | M3 | PLANNED | B T | — |
| M13-10 | implements vs extends | SPA | `implements OnInit` vs `extends BaseList` | `UI/` | Walkthrough note | M3 | PLANNED | B W | — |
| M13-11 | Access modifiers | SPA | `private readonly`, `protected` | `UI/` | Code walkthrough | M1 | PLANNED | B | — |
| M13-12 | Utility types (Partial, Pick, Omit, Readonly, Record) | Forms | Update/command models | `UI/core/models/` | Spec | M3 | PLANNED | B T | — |
| M13-13 | Type guards | FR-AUTH-009 | `isProblemDetails(err)` guard | `UI/core/http/` | Spec | M1 | PLANNED | B T | — |
| M13-14 | Discriminated unions | UI state | `LoadState<T>` (`loading`/`loaded`/`error`) | `UI/shared/state/` | Spec | M2 | PLANNED | B T | — |
| M13-15 | Generics | NFR-PERF-003 | `PagedResult<T>`, generic API calls | `UI/core/models/`; `UI/core/services/` | Spec | M2 | PLANNED | B T | — |
| M13-16 | Module declarations (`declare module`, `.d.ts`) | F6 | Type augmentation note for Leaflet | `UI/types/`; `DOC/` | Build + note | M6 | PLANNED | B W | — |
| M13-17 | Decorators | Supporting | Custom decorator exercise + explanation | `JSL/ts-decorators/` or `UI/shared/decorators/` | Spec / output | M3 | PLANNED | B T W | — |
| M13-18 | Angular decorators | SPA | `@Component`, `@Injectable`, `@Input`, etc. explained | `UI/` | Code walkthrough | M1 | PLANNED | B W | — |

## Module 14: Angular

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M14-01 | Angular CLI | M0 | `ng new`/`ng generate` commands recorded | `frontend/infrapulse-ui/`; `README.md` | Transcript | M0 | PLANNED | B D | — |
| M14-02 | Project structure | Architecture | `core/`, `features/`, `shared/`, `layout/` | `UI/` | Walkthrough | M0 | PLANNED | B W | — |
| M14-03 | NgModules | Supporting area | One deliberate NgModule feature (help/about) | `UI/legacy/help/help.module.ts` | Spec + note | M7 | PLANNED | B T W | — |
| M14-04 | Standalone components | SPA | Default for all features | `UI/` | Specs | M1 | PLANNED | B T | — |
| M14-05 | Templates | SPA | Component templates | `UI/` | Specs | M1 | PLANNED | B T | — |
| M14-06 | Interpolation | SPA | `{{ }}` | `UI/` | Specs | M1 | PLANNED | B T | — |
| M14-07 | Property binding | SPA | `[prop]` | `UI/` | Specs | M1 | PLANNED | B T | — |
| M14-08 | Event binding | SPA | `(event)` | `UI/` | Specs | M1 | PLANNED | B T | — |
| M14-09 | Two-way binding | FR-AUTH-007 | `[(ngModel)]` in profile form | `UI/features/profile/` | Spec | M2 | PLANNED | B T | — |
| M14-10 | @Input / input() | FR-ISS-007 | Timeline, status badge inputs | `UI/shared/` | Spec | M2 | PLANNED | B T | — |
| M14-11 | @Output / output() | FR-VER-001 | Filter bar emits | `UI/shared/filter-bar/` | Spec | M3 | PLANNED | B T | — |
| M14-12 | Lifecycle hooks | F6 | Map init/destroy | `UI/shared/map/` | Spec | M2 | PLANNED | B T | — |
| M14-13 | ViewChild | F6 | Map container reference | `UI/shared/map/` | Spec | M2 | PLANNED | B T | — |
| M14-14 | Content projection | SPA | Panel/card wrapper | `UI/shared/panel/` | Spec | M3 | PLANNED | B T | — |
| M14-15 | Structural directives | SRS 6 (UI hints) | Custom `*hasRole` | `UI/shared/directives/` | Spec | M3 | PLANNED | B T | — |
| M14-16 | Attribute directives | BR-17 | `appOverdueHighlight` | `UI/shared/directives/` | Spec | M3 | PLANNED | B T | — |
| M14-17 | *ngIf, *ngFor | Supporting area | Used only in the legacy NgModule area | `UI/legacy/help/` | Spec + note | M7 | PLANNED | B T W | — |
| M14-18 | @if, @for (control flow) | SPA | Main app control flow | `UI/` | Specs | M1 | PLANNED | B T | — |
| M14-19 | Pipes | SPA | `date` (IST), `async` | `UI/` | Specs | M2 | PLANNED | B T | — |
| M14-20 | Custom pipes | BR-17, SRS 4 | `statusLabel`, `istDate`, `relativeDeadline` | `UI/shared/pipes/` | Specs | M3 | PLANNED | B T | — |
| M14-21 | Dependency injection | SPA | `inject()` / constructor DI | `UI/core/` | Specs | M1 | PLANNED | B T | — |
| M14-22 | Services | SPA | API + state services | `UI/core/services/` | Specs | M1 | PLANNED | B T | — |
| M14-23 | HTTP interceptors | FR-AUTH-009 | Auth + refresh + error interceptors | `UI/core/http/` | Specs (`HttpTestingController`) | M1 | PLANNED | B T | — |
| M14-24 | Routing | SPA | Route config | `UI/app.routes.ts` | Specs | M1 | PLANNED | B T | — |
| M14-25 | Lazy loading | NFR-PERF-005 | `loadChildren`/`loadComponent` per role | `UI/app.routes.ts` | Build chunk output | M1 | PLANNED | B D | — |
| M14-26 | Route guards | FR-AUTH-009 | Auth/role/password-change guards | `UI/core/guards/` | Specs | M1 | PLANNED | B T | — |
| M14-27 | Nested routes | FR-VER | Issue detail child routes (overview/assignments/history) | `UI/features/officer/issue-detail/` | Spec | M3 | PLANNED | B T | — |
| M14-28 | Observables | SPA | Service streams | `UI/core/services/` | Specs | M1 | PLANNED | B T | — |
| M14-29 | Subject and BehaviorSubject | FR-AUTH-009 | Auth state; refresh-in-flight gate | `UI/core/auth/` | Specs | M1 | PLANNED | B T | — |
| M14-30 | map, filter | SPA | Response shaping | `UI/core/services/` | Specs | M1 | PLANNED | B T | — |
| M14-31 | switchMap | FR-VER-001 | Search-as-you-type; filter → reload | `UI/features/officer/issues/` | `fakeAsync` spec | M3 | PLANNED | B T | — |
| M14-32 | mergeMap | FR-WRK-008 | Parallel photo uploads with concurrency limit | `UI/features/worker/evidence/` | Spec | M4 | PLANNED | B T | — |
| M14-33 | combineLatest | FR-DSH-005 | Filters + data streams | `UI/features/officer/dashboard/` | Spec | M6 | PLANNED | B T | — |
| M14-34 | Subscription management | SPA | `takeUntilDestroyed`, async pipe | `UI/` | Specs | M2 | PLANNED | B T | — |
| M14-35 | Async pipe | SPA | Lists | `UI/` | Specs | M2 | PLANNED | B T | — |
| M14-36 | HttpClient | SPA | API services | `UI/core/services/` | Specs | M1 | PLANNED | B T | — |
| M14-37 | HTTP operations (GET / POST / PUT / DELETE) | SRS 8.3 | Full CRUD in admin | `UI/features/admin/` | Specs | M2 | PLANNED | B T | — |
| M14-38 | Reactive forms | FR-ISS-001 | Report form | `UI/features/citizen/report-issue/` | Spec | M2 | PLANNED | B T | — |
| M14-39 | Template-driven forms | FR-AUTH-007 | Profile form | `UI/features/profile/` | Spec | M2 | PLANNED | B T | — |
| M14-40 | FormGroup, FormControl, FormArray | FR-ISS-001/003 | Photos as FormArray | `UI/features/citizen/report-issue/` | Spec | M2 | PLANNED | B T | — |
| M14-41 | Custom validators | FR-ISS-004, NFR-SEC-002 | Coordinate-pair, password-policy validators | `UI/shared/validators/` | Specs | M2 | PLANNED | B T | — |
| M14-42 | Dynamic forms | FR-ADM-001 to 003 | Master-data form from field config | `UI/features/admin/master-data/` | Spec | M7 | PLANNED | B T | — |
| M14-43 | Service-based state | SPA | `AuthStore`, filter store | `UI/core/state/` | Specs | M1 | PLANNED | B T | — |
| M14-44 | NgRx awareness | Architecture, ADR-018 | Comparison: signals/service state vs NgRx (no NgRx in v1) | `DOC/ARCHITECTURE.md`; `DOC/architecture/ARCHITECTURE-DECISIONS.md` | Document | M6 | PLANNED | W | — |
| M14-45 | Signals | SPA | `signal`/`computed` in stores | `UI/core/state/` | Specs | M3 | PLANNED | B T | — |
| M14-46 | Performance and change detection (OnPush, `track`, lazy loading) | NFR-PERF-005 | OnPush components, `@for track` | `UI/`; `DOC/ARCHITECTURE.md` | Build budget + note | M6 | PLANNED | B D W | — |

> AI-generated Angular code review is tracked under Module 21 (M21-12) to avoid double counting.

## Module 15: Angular Testing

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M15-01 | Jasmine | NFR-TST-002 | Jasmine specs | `UI/**/*.spec.ts` | `ng test` output | M0 | PLANNED | B T | — |
| M15-02 | Karma | NFR-TST-002, ADR-032 | Karma runner explicitly configured (`ng new --test-runner=karma`; not the Vitest default) | `frontend/infrapulse-ui/angular.json`; `frontend/infrapulse-ui/karma.conf.js` | `ng test --watch=false` output | M0 | PLANNED | B T | — |
| M15-03 | Matchers | Specs | Built-in + custom matcher | `UI/testing/` | Spec run | M1 | PLANNED | B T | — |
| M15-04 | Spies | Specs | `jasmine.createSpyObj` | `UI/` | Spec run | M1 | PLANNED | B T | — |
| M15-05 | TestBed | Specs | Component/service config | `UI/` | Spec run | M1 | PLANNED | B T | — |
| M15-06 | Component testing | FR-ISS-001 | Report-form spec | `UI/features/citizen/report-issue/` | Spec run | M2 | PLANNED | B T | — |
| M15-07 | Shallow vs deep testing | FR-VER | Same component tested both ways + note | `UI/features/officer/issue-detail/` | Spec run + note | M3 | PLANNED | B T W | — |
| M15-08 | Mocked services | Specs | Provider overrides | `UI/` | Spec run | M1 | PLANNED | B T | — |
| M15-09 | Asynchronous testing (`fakeAsync`, `waitForAsync`) | M14-31 | Debounced search spec | `UI/features/officer/issues/` | Spec run | M3 | PLANNED | B T | — |
| M15-10 | HTTP testing utilities (`HttpTestingController`) | FR-AUTH-009 | Interceptor + refresh-once spec | `UI/core/http/` | Spec run | M1 | PLANNED | B T | — |

## Module 16: Full-Stack Integration

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M16-01 | End-to-end flow: Form → HTTP service → Controller → Service → EF Core → SQL Server → Response → Observable → UI | FR-ISS-001 | Documented walkthrough of the report flow | `DOC/ARCHITECTURE.md` | Walkthrough + recorded demo | M2 | PLANNED | B D W | — |
| M16-02 | CORS | NFR-SEC-006 | Dev vs prod origins | `API/Program.cs` | Preflight test | M1 | PLANNED | B T | — |
| M16-03 | proxy.conf.json | Dev workflow | `/api` → API | `frontend/infrapulse-ui/proxy.conf.json` | Demo | M0 | PLANNED | B D | — |
| M16-04 | Environment-specific API URLs | NFR-DEP-001 | Angular environments | `frontend/infrapulse-ui/src/environments/` | Build per configuration | M0 | PLANNED | B D | — |
| M16-05 | Backend validation surfaced in UI | FR-ISS-009 | ProblemDetails `errors` → form controls | `UI/shared/forms/` | Spec + demo | M2 | PLANNED | B T D | — |
| M16-06 | Angular error interceptor | FR-AUTH-009 | Central HTTP error handling | `UI/core/http/error.interceptor.ts` | Spec | M1 | PLANNED | B T | — |
| M16-07 | Component error display | SPA | Error banner component | `UI/shared/error-banner/` | Spec | M2 | PLANNED | B T | — |
| M16-08 | Global error handling (frontend `ErrorHandler` + backend middleware) | NFR-LOG-006 | Both ends with correlation id | `UI/core/`; `API/Middleware/` | Specs + integration test | M1 | PLANNED | B T | — |
| M16-09 | JWT login | FR-AUTH-002 | Login page → token | `UI/features/auth/` | Spec + demo | M1 | PLANNED | B T D | — |
| M16-10 | Token handling | FR-AUTH-009 | In-memory access token + refresh cookie | `UI/core/auth/` | Specs | M1 | PLANNED | B T | — |
| M16-11 | Authorization headers | FR-AUTH-009 | Bearer header via interceptor | `UI/core/http/auth.interceptor.ts` | Spec | M1 | PLANNED | B T | — |
| M16-12 | Route guards | FR-AUTH-009 | See M14-26 | `UI/core/guards/` | Specs | M1 | PLANNED | B T | — |
| M16-13 | Secured backend endpoints | FR-AUTH-006 | Authorize by default | `API/` | 401/403 tests | M1 | PLANNED | B T | — |
| M16-14 | Development / staging / production configuration | NFR-DEP-001 | Both ends per environment | `API/appsettings*.json`; `src/environments/` | Builds per environment | M0 | PLANNED | B D | — |
| M16-15 | File upload end to end | FR-ISS-003 | Multipart from Angular to storage with EXIF strip | `UI/`; `API/`; `INFRA/Storage/` | Integration test + demo | M2 | PLANNED | B T D | — |

## Module 17: Microservices Concepts (documentation only, by design)

Location: `docs/architecture-labs/microservices.md` and ADR-001 in `docs/architecture/ARCHITECTURE-DECISIONS.md`. No microservices are implemented (DEC-17).

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M17-01 | Monolith vs microservices | DEC-17, ADR-001 | Trade-off analysis for InfraPulse | `DOC/architecture/ARCHITECTURE-DECISIONS.md` (ADR-001) | ADR | M0 | PLANNED | W | — |
| M17-02 | Domain-driven design awareness (bounded contexts) | SRS 2.2 | Context map | `DOC/architecture-labs/microservices.md` | Document | M9 | PLANNED | W | — |
| M17-03 | Logical domains of InfraPulse | SRS 2.2 | Identity, Reporting, Operations, Analytics, Admin | Same | Document | M9 | PLANNED | W | — |
| M17-04 | Service discovery | Future | Concept + how it would apply | Same | Document | M9 | PLANNED | W | — |
| M17-05 | API gateway | Future | Gateway role sketch | Same | Document | M9 | PLANNED | W | — |
| M17-06 | Ocelot | Future | Sample route config (illustrative, not built) | Same | Document | M9 | PLANNED | W | — |
| M17-07 | YARP | Future | Comparison with Ocelot | Same | Document | M9 | PLANNED | W | — |
| M17-08 | Load balancing | Future | Strategies explained | Same | Document | M9 | PLANNED | W | — |
| M17-09 | REST communication between services | Future | Sync call trade-offs | Same | Document | M9 | PLANNED | W | — |
| M17-10 | RabbitMQ | Future | Exchange/queue sketch | Same | Document | M9 | PLANNED | W | — |
| M17-11 | Azure Service Bus | Future | Topic/subscription sketch | Same | Document | M9 | PLANNED | W | — |
| M17-12 | Asynchronous messaging | Future | Outbox pattern note | Same | Document | M9 | PLANNED | W | — |
| M17-13 | Event-driven architecture | Future | Event flow diagram | Same | Document | M9 | PLANNED | W | — |
| M17-14 | IssueSubmitted event | FR-ISS-001 | Event contract sketch | Same | Document | M9 | PLANNED | W | — |
| M17-15 | IssueAssigned event | FR-VER-007 | Event contract sketch | Same | Document | M9 | PLANNED | W | — |
| M17-16 | IssueResolved event | FR-WRK-012 | Event contract sketch | Same | Document | M9 | PLANNED | W | — |
| M17-17 | ADR: modular monolith decision and future evolution | DEC-17, ADR-001 | ADR with evolution path | `DOC/architecture/ARCHITECTURE-DECISIONS.md` (ADR-001) | ADR | M0 | PLANNED | W | — |

## Module 18: Docker and CI/CD

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M18-01 | Docker images | NFR-DEP-002 | API/UI/MVC images | `DEP/Dockerfiles/` | `docker images` output | M9 | PLANNED | B D X (Docker deferred to M8) | — |
| M18-02 | Containers | NFR-DEP-002 | Run images | `DEP/docker-compose.yml` | `docker ps` output | M9 | PLANNED | B D X (Docker) | — |
| M18-03 | Dockerfiles | NFR-DEP-002 | One per deployable | `DEP/Dockerfiles/` | Build output | M9 | PLANNED | B D X (Docker) | — |
| M18-04 | Multi-stage .NET builds | NFR-DEP-002 | SDK build → ASP.NET runtime image | `DEP/Dockerfiles/api.Dockerfile`, `mvc.Dockerfile` | Image size comparison | M9 | PLANNED | B D X (Docker) | — |
| M18-05 | Frontend Dockerfile | NFR-DEP-002 | Node build → static server | `DEP/Dockerfiles/ui.Dockerfile` | Build output | M9 | PLANNED | B D X (Docker) | — |
| M18-06 | Docker Compose | NFR-DEP-002 | API + UI + MVC + SQL Server | `DEP/docker-compose.yml` | `compose up` demo | M9 | PLANNED | B D X (Docker) | — |
| M18-07 | Local development environment via Compose | NFR-DEP-002 | Dev profile | `DEP/docker-compose.override.yml` | Demo | M9 | PLANNED | B D X (Docker) | — |
| M18-08 | CI/CD pipeline concept | NFR-DEP-003 | Pipeline stages diagram | `DOC/ARCHITECTURE.md` | Document | M0 | PLANNED | W | — |
| M18-09 | Build stage | NFR-DEP-003 | Restore/build backend + frontend | `GH/workflows/ci.yml` | Workflow run | M0 | PLANNED | B D X (repo access) | — |
| M18-10 | Test stage | NFR-DEP-003 | `dotnet test` + `ng test` headless + coverage | `GH/workflows/ci.yml` | Workflow run | M0 | PLANNED | B D X (repo access) | — |
| M18-11 | Scan stage | NFR-SEC-013, NFR-MNT-006 | Vulnerable packages, npm audit, Sonar | `GH/workflows/ci.yml` | Workflow run | M8 | PLANNED | B D X (repo access) | — |
| M18-12 | Deploy stage | NFR-DEP-005 | Image publish / documented deploy | `GH/workflows/cd.yml` | Workflow run or documented dry run | M9 | PLANNED | B D W X (repo access) | — |
| M18-13 | GitHub Actions | NFR-DEP-003 | Workflows authored locally first | `GH/workflows/` | Run history | M0 | PLANNED | B D X (repo access) | — |
| M18-14 | Kubernetes awareness | Section 10 | Concepts + sample manifest (not deployed) | `DOC/architecture-labs/kubernetes.md` | Document | M9 | PLANNED | W | — |

## Module 19: Cloud Awareness

Location: `docs/CLOUD-ARCHITECTURE.md`. Actual cloud deployment is optional (NFR-DEP-005).

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M19-01 | IaaS | NFR-DEP-005 | VM-based option for InfraPulse | `DOC/CLOUD-ARCHITECTURE.md` | Document | M9 | PLANNED | W | — |
| M19-02 | PaaS | NFR-DEP-005 | App Service / managed SQL option | Same | Document | M9 | PLANNED | W | — |
| M19-03 | SaaS | NFR-DEP-005 | Examples (Sonar Cloud, GitHub) | Same | Document | M9 | PLANNED | W | — |
| M19-04 | AWS | NFR-DEP-005 | Service mapping | Same | Mapping table | M9 | PLANNED | W | — |
| M19-05 | Azure | NFR-DEP-005 | Service mapping + reference diagram | Same | Mapping table + diagram | M9 | PLANNED | W | — |
| M19-06 | GCP | NFR-DEP-005 | Service mapping | Same | Mapping table | M9 | PLANNED | W | — |
| M19-07 | Compute | NFR-DEP-005 | App Service / ECS / Cloud Run | Same | Mapping table | M9 | PLANNED | W | — |
| M19-08 | Storage | DEC-18 | Blob / S3 / GCS via storage adapter | Same | Mapping table | M9 | PLANNED | W | — |
| M19-09 | Managed databases | NFR-DEP-005 | Azure SQL / RDS / Cloud SQL | Same | Mapping table | M9 | PLANNED | W | — |
| M19-10 | API gateways | M17-05 | APIM / API Gateway / Apigee | Same | Mapping table | M9 | PLANNED | W | — |
| M19-11 | Serverless | FR-EVD | Candidate: report generation | Same | Document | M9 | PLANNED | W | — |
| M19-12 | Cloud architecture diagram | NFR-DEP-005 | Mermaid diagram | Same | Diagram | M9 | PLANNED | W | — |

## Module 20: Security Practices (OWASP Top 10, 2021)

> The concept names below follow the OWASP 2021 categories used by the HCL syllabus and are kept unchanged. The product's threat assessment targets **OWASP Top 10:2025** (NFR-SEC-015, ADR-028); SECURITY.md maps each 2021 category to its 2025 counterpart.

Location: `docs/SECURITY.md`, linking to code and tests.

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M20-01 | A01 Broken Access Control | BR-28, BR-34, BR-37, SRS 6 | Policy handlers, query-level scoping, 404 concealment | `API/Authorization/`; `INFRA/Queries/` | Cross-citizen / cross-worker / admin-denied tests | M3 | PLANNED | B T W | — |
| M20-02 | A02 Cryptographic Failures | NFR-SEC-001/004, BR-33 | Identity hashing, hashed refresh tokens, CSPRNG temp passwords, HTTPS/HSTS | `INFRA/Identity/` | Tests + config review | M1 | PLANNED | B T W | — |
| M20-03 | A03 Injection | NFR-SEC-007, FR-EVD-003 | Parameterised EF/SQL; CSV formula escaping | `INFRA/`; `API/Formatters/` | Injection tests | M7 | PLANNED | B T W | — |
| M20-04 | A04 Insecure Design | SRS 4, BR-10, BR-31 | Server-side state machine, evidence rules, reopen serialisation; threat model | `CORE/Lifecycle/`; `DOC/SECURITY.md` | Transition + concurrency tests | M3 | PLANNED | B T W | — |
| M20-05 | A05 Security Misconfiguration | NFR-SEC-006/010/014/018 | Headers, CORS, no stack traces, Swagger off in Production, no default admin credential | `API/Program.cs` | Header/config tests | M8 | PLANNED | B T W | — |
| M20-06 | A06 Vulnerable and Outdated Components | NFR-SEC-013 | Vulnerability scans in CI; image library licence + CVE check | `GH/workflows/` | Scan output | M8 | PLANNED | B D W X (repo access for CI) | — |
| M20-07 | A07 Identification and Authentication Failures | FR-AUTH-003/005/010/011, NFR-SEC-011, BR-38 | Lockout, rate limits, reuse detection, forced change, one-time bootstrap, offline recovery | `API/`; `INFRA/Identity/` | Tests | M1 | PLANNED | B T W | — |
| M20-08 | A08 Software and Data Integrity Failures | BR-35, BR-39, NFR-SEC-009 | Signature check, re-encode, SHA-256, lockfiles | `INFRA/Storage/` | Upload tests (polyglot / renamed exe / decompression bomb) | M2 | PLANNED | B T W | — |
| M20-09 | A09 Security Logging and Monitoring Failures | NFR-LOG-004 | Security events logged without secrets | `API/`; `INFRA/Identity/` | Log-capture tests | M5 | PLANNED | B T W | — |
| M20-10 | A10 Server-Side Request Forgery | NFR-SEC-015 | Analysis of a hypothetical geocoding call; allow-list design | `DOC/SECURITY.md` | Document (+ validation test if a design stub is built) | M8 | PLANNED | W | — |
| M20-11 | Threat modelling (STRIDE) | NFR-SEC-015 | DFD + STRIDE table | `DOC/SECURITY.md` | Document | M0 | PLANNED | W | — |
| M20-12 | Security tests | NFR-TST-004 | Tests tagged `Category=Security` | `TST/Security/` | Test run | M8 | PLANNED | B T | — |

## Module 21: AI-Augmented Development

Location: `docs/AI-ASSISTED-DEVELOPMENT.md` (running log + concept notes). AI review is **not** peer review (see evidence-integrity rule 2).

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M21-01 | LLM fundamentals | Supporting doc | Tokens, context windows, hallucination | `DOC/AI-ASSISTED-DEVELOPMENT.md` | Document | M1 | PLANNED | W | — |
| M21-02 | NLP basics | Supporting doc | Tokenisation, embeddings overview | Same | Document | M1 | PLANNED | W | — |
| M21-03 | GenAI in the SDLC | Whole project | Log entries across phases | Same | Log entries | M0 | PLANNED | W | — |
| M21-04 | AI vs agents vs agentic AI | Supporting doc | Chat vs coding agent (Claude Code) | Same | Document | M1 | PLANNED | W | — |
| M21-05 | Responsible AI | CLAUDE.md rules | Human review, no secrets/PII in prompts, honest testing | Same; `CLAUDE.md` | Policy section | M0 | PLANNED | W | — |
| M21-06 | Secure prompting | NFR-SEC-012 | Prompt hygiene checklist + examples | Same | Document | M1 | PLANNED | W | — |
| M21-07 | Few-shot prompting | Supporting doc | Logged example (e.g. test generation from examples) | Same | Log entry | M2 | PLANNED | W | — |
| M21-08 | Persona prompting | Master brief | "Technical Architect" persona prompt logged | Same | Log entry | M0 | PLANNED | W | — |
| M21-09 | Iterative refinement | SRS v0.1 → v0.2 → v0.3 → v0.4 | Assessment → SRS iterations logged | Same | Log entry | M0 | PLANNED | W | — |
| M21-10 | Context management | `CLAUDE.md`, memory | How project context is supplied to the agent | Same | Document | M0 | PLANNED | W | — |
| M21-11 | GitHub Copilot Chat | Supporting doc | Comparison session on one task | Same | Log entry | M3 | PLANNED | D W | — |
| M21-12 | Coding agents and AI code review | All modules | AI review findings with accepted/rejected outcomes; includes AI Angular review | Same | Log entries | M1 | PLANNED | W | — |
| M21-13 | Record of prompts, mistakes, corrections, testing, human decisions | Whole project | Running log table | Same | Log table | M0 | PLANNED | W | — |

## Module 22: Agile and Project Readiness

Location: `docs/AGILE-PLAN.md` unless stated. **Peer review (M22-11) requires a human reviewer** (DEC-57; reviewer identity EXT-03). AI review (M21-12) and self-review do not count.

| ID | Concept | Feature mapping | Technical implementation | Planned source files | Planned test / demo evidence | MS | Status | Remaining work | Verified evidence |
|---|---|---|---|---|---|---|---|---|---|
| M22-01 | Sprints (2-week) | CON-06 | Sprint plan mapped to M0–M9 | `DOC/AGILE-PLAN.md` | Sprint plan | M0 | PLANNED | W | — |
| M22-02 | Stand-ups (solo adaptation: daily log) | CON-06 | Daily yesterday/today/blockers log | `DOC/agile/daily-log.md` | Log entries | M1 | PLANNED | W | — |
| M22-03 | Retrospectives | CON-06 | One per sprint | `DOC/agile/retros/` | Retro notes | M1 | PLANNED | W | — |
| M22-04 | User stories | SRS 3 | Stories derived from FRs with AC links | `DOC/AGILE-PLAN.md` | Backlog | M0 | PLANNED | W | — |
| M22-05 | Estimation (story points) | Backlog | Points + velocity tracking | `DOC/AGILE-PLAN.md` | Backlog | M0 | PLANNED | W | — |
| M22-06 | Definition of Done | CLAUDE.md | DoD incl. tests, docs, traceability update, self-review | `DOC/AGILE-PLAN.md` | Document | M0 | PLANNED | W | — |
| M22-07 | Status updates | CON-06 | End-of-sprint status reports | `DOC/agile/status/` | Reports | M1 | PLANNED | W | — |
| M22-08 | Blockers | EXT-01 to EXT-05, Docker | Blocker log | `DOC/AGILE-PLAN.md` | Log | M0 | PLANNED | W | — |
| M22-09 | Pull request descriptions | Workflow | PR template + real PRs | `GH/pull_request_template.md` | PR links | M1 | PLANNED | B D X (repo access) | — |
| M22-10 | Jira / ticket awareness | Workflow | GitHub Issues/Projects board + Jira mapping note | `DOC/AGILE-PLAN.md` | Board screenshot | M0 | PLANNED | B D W X (repo access) | — |
| M22-11 | Peer code review (human reviewer only) | Workflow | Another person reviews PRs or walkthroughs; comments and resolutions recorded. AI/self-review recorded separately and **not** counted. | PR reviews; `DOC/agile/peer-reviews.md` | Reviewer comments | M1 | PLANNED | H X (reviewer, EXT-03; repo access for PRs, EXT-02) | — |
| M22-12 | Technical presentation | Capstone | Final deck | `DOC/presentation/` | Deck | M9 | PLANNED | W D | — |
| M22-13 | Code walkthrough | Capstone | Walkthrough script of key flows | `DOC/presentation/walkthrough.md` | Script + recording | M9 | PLANNED | W D | — |
| M22-14 | Technical Q&A preparation | Capstone | Q&A bank | `DOC/presentation/qa-bank.md` | Document | M9 | PLANNED | W | — |
| M22-15 | Requirements baseline (SRS sign-off) | SRS | Approval record of SRS version | `DOC/SRS.md` (approval entry) | Owner's approval | M0 | PLANNED | H W | — |

---

## Change log

| Date | Change |
|---|---|
| 2026-12-04 | Initial matrix: 434 concepts across 22 modules, all PLANNED. |
| 2026-12-04 | Expanded for SRS v0.2: added feature mapping, technical implementation, planned source files, planned test/demo evidence, remaining-work codes and verified-evidence columns; separated Visual Studio vs VS Code evidence; separated human peer review from AI/self-review; added blocker markers. All 434 concepts preserved; all remain PLANNED. |
| 2026-12-04 | Re-linked for SRS v0.3 (no concept added, removed or re-statused): baseline v0.3; feature/technical links updated on M02-13, M02-18, M02-19, M05-17, M05-27, M06-21, M06-39, M07-05, M09-06, M10-11, M20-01, M20-05, M20-07, M20-08 and M21-09 for BR-36 to BR-39, DR-10, DR-11, NFR-SEC-018/019 and NFR-PRV-006. All statuses remain PLANNED. |
| 2026-12-04 | Re-linked for SRS v0.4 (no concept added, removed or re-statused): baseline v0.4 final approval candidate; M02-14 linked to BR-40 (synthetic-only demo import); M21-09 iteration chain extended to v0.4. All statuses remain PLANNED. |
| 2026-12-04 | Re-linked for SRS v0.5 and the Architecture Decision Register (no concept added, removed, renamed or re-statused): baseline updated; `MVC/` path root now `backend/InfraPulse.Portal/`; OQ references in notes and remaining-work codes replaced by external dependencies EXT-02/03/04 where the design is resolved; mappings updated on M02-14, M03-03, M07-09, M10-06, M14-44, M15-02, M17-01, M17-17, M22-08; Module 20 note on OWASP 2021 names vs the 2025 product target. All statuses remain PLANNED. |
