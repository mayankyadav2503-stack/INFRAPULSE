# InfraPulse: project instructions for Claude Code

InfraPulse is a civic infrastructure management system built as an **HCL .NET Full Stack training capstone** (solo project). It has two equal goals:

1. A credible, secure, maintainable full-stack product.
2. Traceable evidence for every concept in all 22 HCL modules: [docs/TRACEABILITY.md](docs/TRACEABILITY.md).

Requirements baseline: [docs/SRS.md](docs/SRS.md). Read it before changing behaviour.

## Current phase

- **Requirements review: SRS v0.5.1 (Final Baseline Candidate) and the Architecture Decision Register (`docs/architecture/ARCHITECTURE-DECISIONS.md`) awaiting formal project-owner sign-off.** No architecture implementation, database creation, project scaffolding or application code until the user explicitly approves the SRS.
- Questions live in SRS Appendix A (as of v0.5 all are Resolved or External dependency) and external dependencies in SRS section 2.7. Architecture decisions live in `docs/architecture/ARCHITECTURE-DECISIONS.md`. **Never decide a new open question silently**, and never mark an external dependency complete until it actually is.
- Greenfield: the absence of code or directories is not a defect.

## Code comments: Hinglish (mandatory)

All **explanatory code comments**, including XML doc comments on public APIs, are written in **Hinglish**: Roman-script Hindi mixed with English technical terms.

```csharp
// RowVersion optimistic concurrency ke liye use ho raha hai.
// Agar kisi doosre officer ne record update kar diya hai,
// toh stale request silently overwrite nahi karegi.
```

Rules:
- Explain **why**: business rules, authorization checks, state transitions, concurrency, non-obvious LINQ, async and cancellation, RxJS operators, Angular state, design patterns, security-sensitive code, validation and error-handling decisions.
- Never use Devanagari (Hindi Unicode) script. Never write explanatory comments only in formal English.
- Keep them concise and accurate. Don't comment obvious lines, getters or setters, or repeat the code.
- **README and `docs/*.md` are written in clear professional English** unless the user asks for Hinglish.

## Working rules

- Inspect before changing. Plan before implementing (purpose, rules, DB, API, UI, HCL mapping, tests, acceptance criteria). Work in small verifiable units.
- Business rules live in the backend Core layer. Angular never decides lifecycle validity.
- Never claim something works without running it (`dotnet build`, `dotnet test`, `ng build`, `ng test`). Report real output, never fabricated results or coverage.
- Update `docs/TRACEABILITY.md` with real evidence paths when a concept advances. Never mark a concept beyond PLANNED without files or tests that prove it. Label debugging evidence by IDE (Visual Studio vs VS Code). Never count AI review or self-review as human peer review.
- Log notable AI-assisted work (prompt, suggestion, corrections, human decision) in `docs/AI-ASSISTED-DEVELOPMENT.md`.
- Don't add packages when an existing dependency covers the need. Don't add out-of-scope features (SRS section 10) without approval.
- Never put secrets, tokens or citizen PII in code, logs, docs or commits.

## Git and GitHub restrictions

The remote `origin` belongs to another account and ownership hasn't been confirmed yet. Until the user confirms access: **no push, no remote URL change, no repository settings changes, no destructive git operations.** Local commits only when asked.

## Environment-modification approval rule (mandatory)

Approving a prerequisite **list** is not blanket permission. **Never modify the user's environment silently.** This covers installing, upgrading or uninstalling software (winget, MSI/EXE installers, `npm install -g`, `dotnet tool install -g`), changing PATH or other environment variables, Windows services, the registry, WSL/Hyper-V/virtualization features, SSH keys and git global config, SQL Server instances, logins and databases, and anything requiring administrator rights.

For **each** such change, one at a time:

1. **Check** whether it is already available (version, location) and report what you found.
2. **Explain** what will change and why it is needed now, including side effects such as disk space, a reboot, background services or admin prompts.
3. **Show** the exact command or the official download/installation steps.
4. **Wait for explicit approval of that specific step** in the current conversation.
5. **Run** it, then **verify** it (version command, service status, connection test) and report the real output.
6. If it fails, **stop**: explain the failure and the alternatives, and get approval before trying anything different (e.g. SQL Server in Docker instead of native).

Project-local actions inside the repository (e.g. `npm install` for an approved project dependency, `dotnet restore`) are allowed during approved implementation work. Each **new** package still has to be justified (no unnecessary dependencies).

## Environment

- Windows 11 Home, PowerShell + Git Bash; Node 22 (nvm4w).
- Prerequisites approved **in principle**, each still subject to the rule above: .NET 10 SDK, dotnet-ef, SQL Server 2025 Developer (native), SSMS, Angular CLI, GitHub CLI + SSH. Visual Studio Community is selected for HCL evidence by M3 (DEC-58), installation still subject to the rule above (EXT-04). WSL2 and Docker Desktop are deferred to M8 unless a technical dependency forces them earlier (discuss first).
- **Current phase gate:** no installs, scaffolding, database creation, application code, commits or pushes while SRS v0.5.1 and the Architecture Decision Register are under review, unless the user explicitly says otherwise.
