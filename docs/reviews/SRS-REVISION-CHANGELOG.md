# SRS revision changelog

This file records each targeted revision of [SRS.md](../SRS.md). The SRS's own Appendix C keeps a one-line history; full detail is here.

**Attribution terms (clarified in v0.5.1).** "Author" in earlier sections means the assistant that drafted the revision. Three distinctions apply throughout, as in SRS Appendix B:

- **Owner-directed:** a requirement or decision specified or directed by the project owner in a review instruction. "Confirmed" means the owner re-directed it in a later instruction.
- **Assistant-selected** (or assistant-proposed): a mechanism, detailed rule or value chosen by the assistant, either as a draft proposal or, from v0.5, under the owner's delegation of the remaining project-start decisions.
- **Formal baseline approval:** the owner's explicit approval of a complete SRS version. **No version recorded here has received it.** The owner approved the v0.1 direction *in principle* only, at the v0.2 review.

---

## Revision 0.3 (2026-12-04)

| Item | Value |
|---|---|
| From → to | SRS v0.2 (draft) → SRS v0.3 (draft, awaiting approval) |
| Scope | Four owner-directed targeted revisions. Documentation only. |
| Files changed | `docs/SRS.md`, `docs/TRACEABILITY.md` (links only), `CLAUDE.md` (version references only), this file (new) |
| Not done | No software installed, no project scaffolded, no database created, no application code, no commits, no pushes. |
| Approval state | **Not approved.** All mechanisms and values below are author proposals until the owner approves v0.3. (v0.3 was never formally approved; its four requirements were later confirmed by owner direction in the v0.4 instruction.) |

### Revision 1: Persisted pre-assignment status

**Problem.** v0.2 said a declined issue "returns to the awaiting-assignment status it had before (Verified or Reopened)" without saying where that status was stored. After one or more reassignments the previous status is no longer visible on the issue, and it cannot be derived reliably: `ReopenCount > 0` does not imply Reopened, because an issue reopened from Rejected goes back to Submitted and is then re-verified.

**Change.** One nullable column, `Issues.PreAssignmentStatus` (Verified / Reopened), is the simplest design that meets the requirement:

| Transition | Effect |
|---|---|
| IT-04 / IT-05 (assign from Verified / Reopened) | Set to the from-status |
| IT-06, IT-09, IT-11 | Unchanged |
| IT-08 reassign (any number of times) | Unchanged |
| IT-07 decline (AT-03) | Issue status := `PreAssignmentStatus`, then cleared |
| IT-10 resolve | Cleared |

Invariant (DR-10 CHECK constraint): non-null **if and only if** the status is Assigned, InProgress or SubmittedForCompletion. A missing value during a decline is treated as a data-integrity fault: the transaction rolls back with `500` and an Error log, and the status is never guessed.

| Affected | IDs |
|---|---|
| New | BR-36, DR-10, definitions "Pre-assignment status" and "Assignment cycle" (section 1.3) |
| Changed | BR-08 (wording now refers to the persisted field); IT-04, IT-05, IT-07, IT-08, IT-10 guard columns; diagram labels IT-07a/b; AT-03 effect; FR-VER-007 (AC-1 changed, AC-4 added); FR-VER-008 (AC-1 changed, AC-4 added: the multiple-reassignment worked example); FR-WRK-004 (AC-1 changed, AC-3 and AC-4 added); NFR-TST-003 (BR-36 test cases) |
| Lifecycle model | **Preserved.** No state or transition added, removed or renumbered. Only the restore target of IT-07 is now specified precisely. |
| Data model | `Issues.PreAssignmentStatus?` added (section 7.1); DR-10 added (section 7.2) |

### Revision 2: Administrator least privilege

**Change.** Administrator access is split into five areas (new section 6.5, BR-37):

| Area | Administrator | Officer |
|---|---|---|
| 1. System administration (config view, audit log, system dashboard, demo import) | ✓ | ✗ |
| 2. User and role management | ✓ (account identity only; phone subject to OQ-24) | ✗ |
| 3. Master data and resolution policies | ✓ | R |
| 4. Operational issue management | ✗ (aggregate dashboards and administrative issue references only) | ✓ |
| 5. Citizen contact details, coordinates and photos | ✗ (exceptional access only via FR-ADM-010 if OQ-22 is accepted) | ✓ |

Officers keep all operational access. Administrators now get `403` from every issue, assignment, evidence, map, print and export endpoint. Where an admin task must mention issues (deactivation blocked by active assignments, the portal summary), only **administrative issue references** are returned: complaint number, category, ward, department, status, priority, key dates, overdue flag and active-assignment state with the staff name. No citizen data, free text, address, coordinates or photos are included.

**Exceptional access.** FR-ADM-010 defines the authorization, justification and audit rules: one issue, read-only, a justification of at least 20 characters with a reason category, a 60-minute grant, every read audited, plus a security log event. It is **conditional on OQ-22**, whose proposed default is *not in v1* (the admin asks an officer). The question was not decided.

| Affected | IDs |
|---|---|
| New | BR-37, NFR-PRV-006, FR-ADM-010 (conditional), section 6.5, legend value **Ref**, definition "Administrative issue reference", OQ-22, OQ-24 |
| Changed: roles narrowed to Officer | FR-LIF-003, FR-LIF-004 (+AC-2), FR-MAP-002, FR-MAP-003, FR-MAP-004 (+AC-2), FR-MAP-005, FR-EVD-003, FR-EVD-004, FR-EVD-006 (+AC-2), FR-MVC-002, FR-MVC-003, FR-MVC-005 |
| Changed: admin scope limited | FR-DSH-001 (+AC-2, aggregates only, no drill-down), FR-MVC-001 (+AC-3), FR-MVC-007 (+AC-2), FR-ADM-001/002/003 AC-2 (counts only), FR-ADM-004 (AC-3 references only, +AC-5 citizen account view) |
| Changed BRs | BR-02 (admin read access sentence), BR-29 and BR-34 ("officers and admins" → officers). Both are directly affected by this revision. |
| Matrix | Section 6.1: admin column for list, details, contact, coordinates, photos, public and internal history, export/print → ✗. Section 6.2: admin assignment reads → ✗. Section 6.3: all admin evidence → ✗. Section 6.4: "Officer dashboard / map" split into analytics (Admin ✓, aggregates) and issue map (Admin ✗); added rows for administrative references, exceptional access and recovery. |
| Other | User class description (section 2.3), section 7.3 PII handling, section 8.3 admin `403` note, NFR-LOG-004 |
| Decisions | DEC-33 added. **DEC-04 amended** ("Officers and admins see all" no longer holds for admins). The original text is kept and the amendment is marked inline. |
| OQ-19 | **Still Open.** It asks about admin lifecycle *actions*. Its proposed default text said "admins have read-only access to issues"; a v0.3 note marks that part as superseded by BR-37. The question itself was not answered. |

### Revision 3: Secure initial administrator bootstrap

**Change.** FR-AUTH-010 ("Seeded administrator") is rewritten in place, keeping its ID, as "Initial administrator bootstrap". FR-AUTH-011 (Administrator recovery) is new.

- **No hard-coded or default credential** anywhere in the repository. An automated scan of source and `appsettings*.json` enforces this (FR-AUTH-010 AC-8).
- **Credentials come from protected configuration:** `Bootstrap:AdminEmail`, `Bootstrap:AdminFullName` and `Bootstrap:AdminInitialPassword`, from user-secrets (Development) or environment variables / a secret store (other environments). The password is at least 16 characters and meets the policy.
- **Provisioning check.** A single-row `SystemBootstrap` table (DR-11: PK `Id`, `CHECK (Id = 1)`) is the persisted proof that provisioning happened. Provisioning runs only if there is no record **and** no Administrator. The user and the record are created in one transaction, and the primary key makes concurrent instances safe.
- **Never recreated or reset on restart.** Once the record exists, startup ignores the bootstrap settings. If the password setting is still present, it logs a Warning (without the value).
- **Backfill.** If an Administrator exists but there is no record, the record is written and nothing else changes.
- **Forced change at first login.** The account gets *must change password* and the temporary-password expiry (OQ-16), so the first login yields the existing restricted session (FR-AUTH-008).
- **Never logged.** Only the user id is logged. The AuditLog actor is `System` (`ActorId` is now nullable for System actions). Missing or invalid settings fail startup and name the key, never the value.
- **Recovery (FR-AUTH-011).** This applies only when no administrator can log in. It is an explicit offline operator command: confirmation flag, reason, and a new one-time secret supplied for that run. It resets or creates an Administrator, never elevates a non-admin, forces a password change, revokes tokens, rotates the security stamp, writes an audit entry and a security log event, and is never reachable over HTTP.

| Affected | IDs |
|---|---|
| New | FR-AUTH-011, BR-38, NFR-SEC-018, DR-11, entity `SystemBootstrap`, definition "Bootstrap administrator" |
| Changed | FR-AUTH-010 (rewritten, same ID), NFR-SEC-012 ("seed admin password" → "bootstrap administrator password"), NFR-LOG-004, AuditLogs `ActorId?`, section 7.3 Secret class, section 8.3 note, user class "Account creation" |
| Consistency with auth | Reuses existing mechanisms unchanged: password policy (NFR-SEC-002), restricted session and expiry (FR-AUTH-008, OQ-16), token revocation and stamp rotation (BR-33 e), admin-to-admin reset (FR-ADM-008), last-admin protection (BR-25). |

### Revision 4: Image-processing resource limits

**Change.** BR-39 fixes the processing order:

1. byte size
2. type and signature
3. **header-only** dimension, pixel-count and frame checks before full decoding
4. full decode with a timeout and a concurrency limit
5. orientation applied, metadata stripped and the image re-encoded
6. output size check
7. store the file
8. save the evidence row

The rules:

- Only JPEG and PNG decoders are enabled.
- Multi-frame and animated images are rejected.
- Multi-file requests are all-or-nothing, and the error identifies the failing file.
- Images are never downscaled.
- EXIF, XMP, IPTC, GPS, comments, thumbnails and the ICC profile are all removed (BR-35 is unchanged and strengthened).
- Rejections are logged at Warning without the file name or contents.

**Proposed defaults** are separated from **configuration options**. Section 9.1.1 has one row per setting: `MaxFileBytes`, `MaxRequestBytes`, `MaxFilesPerRequest`, `AllowedFormats`, `MaxWidthPx/HeightPx`, `MaxDecodedPixels`, `MaxFrames`, `ProcessingTimeoutSeconds`, `MaxConcurrentDecodes`, `DecodeQueueWaitSeconds`, `MaxOutputBytes`, `JpegQuality` and downscaling. Each row gives the proposed default, the allowed configuration range and the error response. All values are validated at startup. The defaults are pending OQ-23.

New error types:

| Status | Types |
|---|---|
| `413` | `image-too-large-bytes` |
| `415` | `unsupported-image-type` |
| `422` | `image-dimensions-exceeded`, `image-pixel-count-exceeded`, `image-multiframe-not-allowed`, `image-malformed`, `image-processing-timeout`, `image-output-too-large` |
| `503` | `image-processing-busy` (with `Retry-After`) |

| Affected | IDs |
|---|---|
| New | BR-39, NFR-SEC-019, NFR-TST-009, section 9.1.1, OQ-23, definition "Decoded pixel count" |
| Changed | FR-EVD-002 (from a pointer to 8 ACs), FR-ISS-003 AC-1 (refers to BR-39), NFR-SEC-009 (cross-reference), BR-35 (cross-reference), ASM-04 (camera default mode, rejection above limits), section 8.3 status codes (`422`, `503`) |
| Consistency with uploads | 5 MB per file, 5 photos per citizen report, 10 per assignment, JPEG/PNG only and magic-byte checks are all **unchanged**. The 26 MB request limit is derived from 5 × 5 MB plus form fields. |

### Decisions made in this revision

| ID | Decision | Nature |
|---|---|---|
| DEC-32 | Pre-assignment status persisted and restored on decline | Owner-directed requirement; mechanism proposed by author |
| DEC-33 | Administrator least privilege; amends DEC-04 | Owner-directed requirement; detailed rules proposed by author |
| DEC-34 | Secure bootstrap and offline recovery | Owner-directed requirement; mechanism proposed by author |
| DEC-35 | Configurable, validated image-processing limits | Owner-directed requirement; values pending OQ-23 |

No existing Open question was converted into a decision. No recommendation was recorded as an approval.

### Open questions after this revision

- **New:**
  - OQ-22: exceptional admin access in v1?
  - OQ-23: image-limit defaults.
  - OQ-24: may admins see citizen phone numbers?
- **Still open from v0.2:**
  - OQ-01 to OQ-06
  - OQ-08 to OQ-12
  - OQ-14 to OQ-21
  - OQ-19 carries a v0.3 note.
- **Resolved earlier:** OQ-07 and OQ-13.

### Traceability changes

All 434 concept IDs, concept names, statuses (all PLANNED) and verified-evidence cells (all "—") are byte-identical to v0.2. Only link columns changed:

| Concept | Change |
|---|---|
| M02-13 | + BR-39; header-first, bounded re-encode |
| M02-18 | + NFR-SEC-019, BR-38; `ImageProcessingOptions`, `BootstrapOptions` |
| M02-19 | + BR-38; seed admin → bootstrap credentials |
| M05-17 | + DR-11 |
| M05-27 | + DR-10, DR-11 |
| M06-21 | + 422, 503 |
| M06-39 | + FR-EVD-002, NFR-SEC-019; 422/503 tests |
| M07-05 | + BR-37; admin-denied tests |
| M09-06 | + BR-38 |
| M10-11 | + BR-36 |
| M20-01 | + BR-37 |
| M20-05 | + NFR-SEC-018 |
| M20-07 | + FR-AUTH-010/011, BR-38 |
| M20-08 | + BR-39; decompression-bomb test |
| M21-09 | v0.1 → v0.2 → v0.3 |

The baseline line now reads v0.3, and a change-log row was added.

### CLAUDE.md

Two references changed from "SRS v0.2" to "SRS v0.3" (current phase and phase gate). This is an accuracy fix. No new instruction was added, because none of the four revisions creates a lasting working rule beyond what the SRS itself states.

### Validation results (documentation checks only)

These checks were run by script against `docs/SRS.md`, `docs/TRACEABILITY.md` and saved copies of the v0.2 files. **No application tests exist or were run.** There is no code, build or test suite at this phase.

| # | Check | Method | Result |
|---|---|---|---|
| 1 | All referenced requirement IDs exist | Regex extraction of every FR/NFR/BR/DR/IT/AT/DEC/OQ/ASM/CON/FUT-RET reference vs IDs defined in headings and table rows | **Pass**: 0 undefined references in SRS.md (305 defined IDs). In TRACEABILITY.md one hit, `DR-00`, is a regex false positive inside the file name `ADR-001`. |
| 2 | BR references valid | Same as 1; BR-01 to BR-39 defined once each, no gaps | **Pass** |
| 3 | Lifecycle transitions consistent | Manual review: IT-01 to IT-13 and AT-01 to AT-09 unchanged in from/to states; the `PreAssignmentStatus` effect table covers all 13 IT transitions; the invariant holds after every transition (set when entering Assigned from Verified/Reopened, kept through Assigned/InProgress/SubmittedForCompletion, cleared on leaving to Verified/Reopened/Resolved) | **Pass** |
| 4 | Issue and assignment models agree | Manual review: AT-03 → IT-07 restore; AT-09 → IT-08 keep; AT-06 → IT-10 clear; section 7.1 attribute and DR-10 match section 4.2 | **Pass** |
| 5 | Matrix matches FRs | Manual review of every FR whose actor list includes Admin (FR-DSH-001 to 006, FR-ADM-*, FR-LIF-005, FR-EVD-005, FR-MVC-001/004/007) against sections 6.1 to 6.5; grep confirms no remaining admin "R" or "R all" cells | **Pass** |
| 6 | Bootstrap consistent with auth | Manual review against FR-AUTH-008 (restricted session, expiry), NFR-SEC-002, BR-25, BR-33, FR-ADM-008, NFR-SEC-012 | **Pass** |
| 7 | Image limits do not contradict uploads | Manual review: 5 MB/file, 5 per report, 10 per assignment, JPEG/PNG unchanged; ASM-04 12 MP default is within 40 MP / 8192 px | **Pass** |
| 8 | ACs cover all four revisions | R1: FR-VER-007 AC-1/AC-4, FR-VER-008 AC-1/AC-4, FR-WRK-004 AC-1/AC-3/AC-4. R2: FR-LIF-004 AC-2, FR-MAP-004 AC-2, FR-DSH-001 AC-2, FR-EVD-006 AC-2, FR-MVC-001 AC-3, FR-MVC-007 AC-2, FR-ADM-004 AC-3/AC-5, FR-ADM-010 AC-1 to AC-4. R3: FR-AUTH-010 AC-1 to AC-8, FR-AUTH-011 AC-1 to AC-5. R4: FR-EVD-002 AC-1 to AC-8 | **Pass** |
| 9 | 434 traceability IDs present and unique | Extracted ID column | **Pass**: 434 rows, 434 unique, 0 duplicates |
| 10 | No traceability status changed | Diff of (ID, concept, status, verified evidence) vs v0.2 snapshot | **Pass**: identical; 434 PLANNED, 0 evidence entries |
| — | No v0.2 requirement removed or renumbered | Set difference of defined IDs v0.2 vs v0.3 | **Pass**: 0 removed; 19 added |
| — | Pre-existing observation | ID order check | ASM-07 is listed between ASM-01 and ASM-02. This was already the case in v0.2 and was left unchanged to avoid unrelated edits. |

### Issues needing an owner decision

1. **Approve or amend SRS v0.3** as a whole, including the author-proposed mechanisms behind DEC-32 to DEC-35.
2. **OQ-22:** exceptional admin access. The proposed default is "no, ask an officer". If accepted, FR-ADM-010 becomes in scope for M7.
3. **OQ-23:** image-limit values. One concern: some current phones capture 48 to 50 MP in high-resolution mode (for example 8160 × 6120), which exceeds both 8192 px per side and 40 MP. Most such files also exceed 5 MB, so they would already be rejected, but the owner should confirm that rejecting them (rather than downscaling) is acceptable.
4. **OQ-24:** citizen phone numbers in admin user management.
5. **DEC-04 amendment:** the owner should confirm the amended wording.
6. **Demo import (FR-EVD-005)** still lets an administrator load issue records in Development or Staging. The data is intended to be synthetic, so BR-37 is not breached in practice. The owner may want to state explicitly that demo data must not contain real citizen data, or move import to officers.

*All six items above were settled in revision 0.4 below.*

---

## Revision 0.4 (2026-12-04): final approval candidate

| Item | Value |
|---|---|
| From → to | SRS v0.3 (draft) → **SRS v0.4: Final Approval Candidate. Awaiting explicit project-owner approval.** |
| Scope | Four final corrections (A–D), closure of OQ-19, OQ-22, OQ-23 and OQ-24, and confirmation of DEC-04 and DEC-32 to DEC-35. Documentation only. |
| Files changed | `docs/SRS.md`; `docs/TRACEABILITY.md` (baseline, two link cells, change-log row); `CLAUDE.md` (two version/phase references); this file |
| Not done | No software installed, no project scaffolded, no database created or changed, no application code, no commits, no pushes, no deployment. M0 not started. `docs/AI-ASSISTED-DEVELOPMENT.md` not created (as instructed). |
| Approval state | **Not formally approved.** The SRS must be approved by the project owner in a later conversation. |

### Owner-directed decisions vs implementation proposals

**Owner-directed** (specified in the v0.4 instruction; this is not formal approval of SRS v0.4, which was never given):

| ID | Decision |
|---|---|
| DEC-32 | Persist the pre-assignment status and restore it on worker decline (confirmed) |
| DEC-33 | Administrator least privilege (confirmed) |
| DEC-34 | Secure one-time bootstrap and offline recovery (confirmed) |
| DEC-35 | Configurable image-processing limits and safe decoding (confirmed) |
| DEC-04 | Amendment confirmed: administrators have no operational issue access |
| DEC-36 | Resolves OQ-19: administrators perform no lifecycle actions |
| DEC-37 | Resolves OQ-22: no exceptional administrator access in v1 |
| DEC-38 | Resolves OQ-23: image defaults accepted; incoming and processed limits separate |
| DEC-39 | Resolves OQ-24: no citizen phone for admins; email only as the login identifier |
| DEC-40 | Demo import is synthetic-only and stays with administrators (correction C) |

**Implementation proposals by the author (assistant)** (part of the v0.4 text; they were to take effect only on formal approval of v0.4, which was never given. Where they survive in later versions, they await sign-off with the current baseline):

| Proposal | Where |
|---|---|
| Configuration ranges narrowed so they cannot exceed the stated ceilings: `MaxFileBytes` 1–5 MB (was 1–10), `MaxOutputBytes` 1–10 MB (was 1–20), `MaxRequestBytes` capped at 26 MB. This tightens the limits; it does not weaken them. | Section 9.1.1 |
| New problem type `upload-request-too-large` (`413`) for the per-request limit, distinct from per-file `image-too-large-bytes` | Section 8.3, section 9.1.1 |
| Synthetic-data markers: a `"synthetic": true` file declaration; reserved email domains (`example.com/.org/.net`, `.example`, `.invalid`, `.test`); empty phone numbers; no image fields in the schema; an `IsSynthetic` flag on Users and Issues | BR-40, FR-EVD-005 AC-4 to AC-7, section 7.1 |
| The import service re-checks the environment itself (defence in depth beyond route registration) | FR-EVD-005 AC-3 |
| FR-ADM-010 kept under its ID as Won't (v1). AC-1 to AC-3 are labelled a non-v1 reference design; only AC-4 (no such endpoint exists) is a v1 criterion. | FR-ADM-010 |
| "Minimum account-management fields" interpreted as last login, the must-change-password flag and lockout state | BR-37, FR-ADM-004 AC-5 |

### Correction A: OQ-19 closed, officer-only lifecycle

- **BR-02** is rewritten. Administrators cannot do any of the following:
  - verify or reject issues;
  - set or change an issue's priority, department or target date;
  - assign or reassign workers;
  - approve or reject completion;
  - resolve or reopen issues, or review reopen requests;
  - perform any other officer-only transition.
- These actions belong exclusively to Municipal Officers.
- Resolution-period policy maintenance (FR-ADM-007) is clarified as master-data configuration, not an issue action.
- **What administrators retain:** system administration, user and role management, master data and configuration, audit and configuration access, aggregate-only dashboards, and synthetic demo import (section 6.5 area 1, DEC-36).
- **Section 6:**
  - The intro paragraph no longer says "subject to OQ-19". It now states that the denials apply equally to the API, MVC portal, dashboard drill-downs, exports, print views and evidence endpoints.
  - Lifecycle rows in 6.1 now cite BR-02.
  - In 6.2, approve/reject completion changed from "✗ (OQ-19)" to "✗ (BR-02)".
  - Area 4 of 6.5 updated accordingly.
- **Other updates:**
  - OQ-19 is Resolved (DEC-36).
  - Two "Won't have" bullets were added to section 10.
- **Checked unchanged:** the FR-VER, FR-WRK-012/013 and lifecycle FRs already listed Officer only. Section 4 is byte-identical to v0.3.
- **Affected:** BR-02, BR-37, sections 6, 6.1, 6.2, 6.5 and 10, OQ-19, DEC-36, DEC-04.

### Correction B: incoming vs processed image size

Both limits are now stated explicitly as separate checks:

| Limit | Value | Applies to | When checked | On failure |
|---|---|---|---|---|
| Incoming | 5 MB | Uploaded bytes | First, before any header parsing or decoding | `413` `image-too-large-bytes` |
| Processed | 10 MB | Stored output | After orientation, metadata removal and re-encoding | `422` `image-output-too-large` |

- The 10 MB limit never permits an incoming file above 5 MB.
- There is no automatic downscaling.
- **Unchanged:** 5 photos per report, 10 per assignment, JPEG and PNG only.
- **Affected:**
  - BR-35 and BR-39
  - FR-EVD-002: new AC-9 (5 MB + 1 byte) and AC-10 (output too large)
  - Section 8.3 (`413` and `422` descriptions)
  - Section 9.1.1: setting names, ranges and an explanatory paragraph
  - NFR-SEC-009, NFR-SEC-019 and NFR-TST-009 (size tests)
  - Section 7.1: IssueEvidence `SizeBytes` ≤ `MaxOutputBytes`
  - DEC-38

### Correction C: synthetic-only demo import

- **New BR-40** and **NFR-PRV-007**.
- **FR-EVD-005** gains AC-3 to AC-9:
  - the service refuses to run in Production;
  - the synthetic declaration is required;
  - photos and binary fields are rejected;
  - emails must use reserved domains and phone numbers must be empty;
  - every created record carries the `IsSynthetic` flag;
  - imported records get the same validation, state-machine rules, constraints, authorization and audit as any other;
  - the import summary contains no personal data.
- **Ownership:** the feature stays with administrators (section 6.4, area 1 of 6.5) and was **not** transferred to officers. Imported issues remain hidden from administrators (BR-37).
- **Other affected:**
  - Section 7.1: `IsSynthetic` on Users and Issues
  - Section 7.3: new "Synthetic (demo)" class
  - NFR-LOG-004: demo-import security events
  - BR-37 area 1 wording
  - DEC-40

### Correction D: administrator access to citizen email

- **What administrators see:** for citizen accounts only the account ID, full name, email (**strictly as the login identifier**), role, status, creation date and minimum account fields.
- **What they never see:**
  - the phone number or any other contact channel;
  - issue descriptions, photos, addresses or coordinates;
  - issue history, complaint records or evidence.
- **Email never opens operational records:** knowing a citizen's email gives no access to them. FR-ADM-004 AC-7 requires `403` from every operational endpoint even when the email is used as a filter.
- **Affected:**
  - BR-37
  - FR-ADM-004: AC-5 rewritten, new AC-6 (DTO contract test) and AC-7
  - NFR-PRV-001 (cross-reference) and NFR-PRV-006 (allowed fields, no `phoneNumber`)
  - Sections 6.1, 6.4, 6.5 (areas 2 and 5) and 7.3
  - OQ-24 Resolved; DEC-39

### Other updates

- **FR-ADM-010** is now Won't (v1) (OQ-22, DEC-37).
- **Section 11.1** F8 row updated.
- **Section 11.2** module 7 now cites BR-02, BR-40 and NFR-PRV-007.
- **NFR-LOG-004:** the "exceptional access" clause was removed.
- **Version labels:**
  - SRS header version and status set to v0.4;
  - Appendix C row added;
  - TRACEABILITY baseline set to v0.4;
  - CLAUDE.md phase references set to v0.4.

### New and changed IDs

| | IDs |
|---|---|
| **Added** | BR-40, NFR-PRV-007, DEC-36, DEC-37, DEC-38, DEC-39, DEC-40 |
| **Changed** | BR-02, BR-35, BR-37, BR-39; FR-ADM-004, FR-ADM-010, FR-EVD-002, FR-EVD-005; NFR-PRV-001, NFR-PRV-006, NFR-SEC-009, NFR-SEC-019, NFR-TST-009, NFR-LOG-004; OQ-19, OQ-22, OQ-23, OQ-24; DEC-04, DEC-32 to DEC-35 |

**Removed or renumbered:** none.

### Traceability changes

| Concept | Change |
|---|---|
| Baseline | v0.4 final approval candidate |
| M02-14 | + BR-40; synthetic-import schema tests |
| M21-09 | Iteration chain extended to v0.4 |
| Change log | Row added |

All 434 concept IDs, names, statuses (all PLANNED) and verified-evidence cells (all "—") are unchanged.

### Open questions after v0.4

| Status | Questions |
|---|---|
| **Open (unchanged)** | OQ-01 to OQ-06, OQ-08 to OQ-12, OQ-14 to OQ-18, OQ-20, OQ-21 |
| **Resolved** | OQ-07 (DEC-25), OQ-13 (DEC-26), OQ-19 (DEC-36), OQ-22 (DEC-37), OQ-23 (DEC-38), OQ-24 (DEC-39) |

The open questions still carry their proposed defaults, which the SRS uses provisionally. Approving v0.4 does not answer them.

### Validation results (documentation checks only)

All checks were run by script or by inspection against `docs/SRS.md`, `docs/TRACEABILITY.md` and saved copies of v0.3. **No application tests exist or were run.**

| # | Check | Result |
|---|---|---|
| 1 | All FR/NFR/BR/DR/IT/AT/DEC/OQ/ASM/CON/FUT-RET references resolve | **Pass**: 0 undefined in SRS.md (312 defined IDs) and 0 undefined in TRACEABILITY.md. The extraction regex now ignores matches inside words, so the v0.3 `DR-00` / `ADR-001` false positive is gone. |
| 2 | BRs defined exactly once | **Pass**: BR-01 to BR-40, no duplicates, no gaps |
| 3 | Decision and OQ references valid | **Pass**: DEC-01 to DEC-40 and OQ-01 to OQ-24 defined once each |
| 4 | OQ-19, 22, 23, 24 final status | **Pass**: all Resolved. No remaining "subject to / pending / only if" wording for these four (grep). |
| 5 | DEC-04 consistently amended | **Pass**: DEC-04, DEC-33, BR-37 and section 6 all say admins have no operational issue access |
| 6 | No admin lifecycle or operational access | **Pass**: grep of the section 6 Admin column shows grants only for aggregate dashboards, Ref, system dashboard, master data, users, membership, policies, audit, synthetic import, portal sign-in (non-issue pages) and profile. The only FR headings that include Admin are FR-DSH (aggregate), FR-ADM, FR-EVD-005, FR-MVC-001/004/007. |
| 7 | Email visibility consistent | **Pass**: BR-37, FR-ADM-004 AC-5 to AC-7, NFR-PRV-006, sections 6.1, 6.4, 6.5 and 7.3, OQ-24 and DEC-39 use the same field list |
| 8 | Image-size limits distinguished | **Pass**: every 5 MB / 10 MB mention reviewed (grep); no leftover 1–10 MB or 20 MB range |
| 9 | Synthetic-data rules consistent | **Pass**: BR-40, FR-EVD-005, NFR-PRV-007, sections 6.4, 6.5 and 7.1/7.3, DEC-40 |
| 10 | Lifecycle and assignment models | **Pass**: section 4 byte-identical to v0.3 |
| 11 | 434 HCL IDs present and unique | **Pass**: 434 rows, 434 unique, 0 duplicates |
| 12 | No status or evidence change | **Pass**: (ID, concept, status, evidence) identical to the original snapshot; 434 PLANNED |
| 13 | No v0.3 requirement removed or renumbered | **Pass**: 0 removed; 7 added |
| 14 | Four v0.3 revisions intact | **Pass**: BR-36, BR-38, DR-10, DR-11, FR-AUTH-010, FR-AUTH-011 and NFR-SEC-018 are byte-identical to v0.3. BR-37 and BR-39 changed only by the clarifications above. Header-first decoding, single-frame JPEG/PNG, all-or-nothing uploads, no downscaling and `403` admin restrictions are all still stated. |
| — | Pre-existing observation | ASM-07 is still listed between ASM-01 and ASM-02 (unchanged since v0.2) |

### Remaining concerns (none blocking)

1. **Synthetic names cannot be machine-verified.** A real person's name can't be detected automatically. BR-40 therefore places responsibility on the importing administrator and enforces only what can be checked structurally (declaration, reserved email domains, empty phone, no images).
2. **Deleting a demo dataset is not possible in v1.** DR-04 forbids hard-deleting issues, so administrators can import synthetic datasets but not remove them. This is acceptable in Development and Staging (reset the database instead); a future "purge synthetic data" feature would need an explicit DR-04 exception.
3. **Staff phone numbers.** Correction D covers citizen accounts. Whether administrators see phone numbers of **staff** accounts (officers, workers) is not specified; the current text neither grants nor forbids it explicitly.
4. **High-resolution phone captures** (48–50 MP) will be rejected under the accepted defaults. This was raised in v0.3 and the owner accepted the defaults as they are.

*Concerns 1, 3 and 4 above were addressed in v0.5: fixture packs (1), staff phones not collected (3), defaults confirmed (4). Concern 2 (no deletion of demo data) stands and is recorded in ADR-011.*

---

## Revision 0.5 (2026-12-04): project baseline candidate

| Item | Value |
|---|---|
| From → to | SRS v0.4 (final approval candidate) → **SRS v0.5: Project Baseline Candidate. Awaiting formal project-owner sign-off.** |
| Scope | Close all remaining questions; replace demo upload with fixture packs; define the capstone release boundary and production-readiness preconditions; define contact-information boundaries; make the Portal a real component; adopt the Architecture Decision Register. Documentation only. |
| Files changed | `docs/SRS.md`; `docs/TRACEABILITY.md` (baseline, one path root, notes and link/remaining-work cells, change-log row); `CLAUDE.md` (phase and baseline references); this file |
| Files created | `docs/architecture/ARCHITECTURE-DECISIONS.md` (ADR-001 to ADR-040, V-01 to V-10, EXT-01 to EXT-05) |
| Not done | No software installed, no solution or workspace created, no database, no application code, no environment-variable, Git-config or remote change, no commit, no push, no deployment. M0 not started. `docs/AI-ASSISTED-DEVELOPMENT.md` not created. No implementation prompt generated. |
| Approval state | **Not formally signed off.** |

### Decision authority

The project owner **delegated the remaining project-start decisions** to the assistant and listed the selected direction in the v0.5 instruction. Decisions specified in that instruction are recorded as owner-directed (`DEC-41` to `DEC-62`, and the ADR decisions the instruction specified). Mechanisms the instruction did not specify were selected by the assistant under the delegation; they are listed below and in the ADR register's *Decision attribution* (v0.5.1). The delegation is not formal baseline approval.

**Assistant-selected interpretations and mechanisms** (chosen under the delegation where the instruction was silent; flagged so the owner can correct them at sign-off):

| Item | Interpretation or proposal |
|---|---|
| "RxJS 7.4" | Read as the RxJS 7 line with a **minimum of 7.4.0**, the floor of Angular 22's official peer range `^7.4.0`. The latest 7.x patch is installed at M0 (ADR-017). Pinning literally to 7.4.0 would select a very old patch. |
| Exact patch versions | Not recorded. Angular's official compatibility page gives ranges, not a latest patch, so all pins happen on install day (V-02). |
| Fixture-pack mechanics | • Packs are embedded resources in Infrastructure.<br>• Idempotency is recorded as an AuditLogs entry (pack id, version, SHA-256) checked under an application lock, instead of a new entity.<br>• Imported accounts get no usable password; admins issue temporary passwords through FR-ADM-008.<br>• Packs never contain Administrator accounts or secrets.<br>• Imported issues reach their states through the Core state machine as actor `System-DemoImport`. |
| Officer access to citizen phone | "Operationally necessary and authorised" is implemented as: visible on the officer issue-detail view only, never in lists, maps, dashboards, exports or print summaries (BR-41). |
| New Portal requirements | FR-MVC-008 (account management) and FR-MVC-009 (audit view) were given priority **S** (Should). |
| End-to-end test | Implemented as an API-level acceptance test plus a documented manual UI walkthrough. Browser automation (e.g. Playwright) is deferred because it is a new dependency (ADR-033). |
| Stack choices beyond the instruction | • Explicit hand-written DTO mapping (no AutoMapper).<br>• Built-in OpenAPI generation with a Swagger UI package to be chosen (V-06).<br>• Bootstrap, Leaflet and Chart.js used without wrapper libraries.<br>• `IMemoryCache` for the security stamp. |
| Password minimum | Changed from 8 (v0.4) to **12** as directed (NFR-SEC-002). This strengthens the control. |

### Questions resolved

| OQ | Final status | Decision |
|---|---|---|
| OQ-01 | External dependency (EXT-01); planning Resolved | DEC-41 |
| OQ-02 | External dependency (EXT-02); policy Resolved | DEC-42 |
| OQ-03 to OQ-06 | Resolved | DEC-43 to DEC-46 |
| OQ-07 | Resolved (confirmed) | DEC-25 |
| OQ-08 to OQ-12 | Resolved | DEC-47 to DEC-51 |
| OQ-13 | Resolved (confirmed) | DEC-26 |
| OQ-14 to OQ-18 | Resolved | DEC-52 to DEC-56 |
| OQ-19 | Resolved (confirmed) | DEC-36 |
| OQ-20 | Resolved (policy); reviewer identity is EXT-03 | DEC-57 |
| OQ-21 | Resolved; installation is EXT-04 | DEC-58 |
| OQ-22, OQ-23, OQ-24 | Resolved (confirmed) | DEC-37, DEC-38, DEC-39 |

No entry remains Open, and none is marked Deferred. Every place that said "subject to OQ-nn" or "proposed default" now states the decision (grep: 0 remaining).

### External dependencies (new SRS section 2.7)

| ID | Dependency | Owner | Target |
|---|---|---|---|
| EXT-01 | HCL submission date | Project owner (from HCL) | Before M0 sprint planning |
| EXT-02 | Ownership or admin access of `origin` | Project owner with the repository creator | Before any push or CI run |
| EXT-03 | Human peer reviewer identity | Project owner | Named by M3; reviews by M9 |
| EXT-04 | Visual Studio Community installation approval | Project owner | M3 |
| EXT-05 | Per-step tool installation approvals | Project owner | M0 |

None is marked complete.

### Requirement changes

| Area | IDs |
|---|---|
| Added | BR-41, FR-MVC-008, FR-MVC-009, NFR-DEP-006, NFR-DEP-007, NFR-TST-010, DEC-41 to DEC-62, EXT-01 to EXT-05 (section 2.7) |
| Fixture packs | FR-EVD-005 rewritten in place (same ID, AC-1 to AC-9); BR-40 rewritten; NFR-PRV-007 rewritten; DEC-40 marked "mechanism superseded by DEC-59"; sections 6.4, 6.5, 7.1, 7.3, 8.1 and 8.3 (endpoints `GET admin/demo-fixtures`, `POST admin/demo-fixtures/{packId}/import`; `admin/import` removed); section 10 |
| Release boundary | Section 1.2 (new paragraph), ASM-07, section 7.4, NFR-DEP-006, NFR-DEP-007, section 10, DEC-60 |
| Contact information | BR-41; FR-AUTH-007 AC-2 (new); FR-ADM-004 AC-8 (new); FR-EVD-006 (no contact data printed); section 6.1; section 7.1 Users `PhoneNumber` (citizens only); section 7.3; DEC-61 |
| Portal | Section 1.2, section 2.1 diagram label, section 2.2 F10, FR-MVC intro, FR-MVC-008/009, sections 6.4, 6.5 and 8.2; NFR-MNT-001 (Portal in the dependency rule); NFR-PRV-006 (Portal pages in admin-denied tests) |
| Resolved-OQ wording | Definitions (deadline base date); FR-AUTH-008, FR-ISS-006, FR-ISS-008, FR-VER-012, FR-WRK-009, FR-WRK-011, FR-ADM-004 AC-2; BR-10, BR-14, BR-16; section 4.4 allow-list (target date public; Superseded public); section 7.1 note; NFR-SEC-017 |
| Stack and standards | Section 1.4 (EXT, ADR, V prefixes), section 1.5 (OWASP Top 10:2025, WCAG 2.2), section 2.4, CON-01, CON-02, CON-06, CON-07, NFR-SEC-002 (12 characters), NFR-SEC-015 (OWASP 2025 with 2021 mapping), NFR-ACC-001 (WCAG 2.2), NFR-TST-001 (xUnit v3, targets wording), NFR-TST-002 (Karma explicit), NFR-DEP-003 (EXT-02), NFR-DEP-005, sections 8.1, 11.1 and 11.2 |

**Removed or renumbered:** none.

**Explicitly unchanged** (verified, see validation):
- The lifecycle diagrams and transition tables (sections 4.1 to 4.3).
- The image configuration (section 9.1.1).
- BR-02 and BR-35 to BR-39.
- DR-10 and DR-11.
- FR-AUTH-010 and FR-AUTH-011.
- FR-EVD-002 and FR-ADM-010.
- NFR-SEC-018 and NFR-SEC-019.

### Version facts checked (official sources, 2026-12-04)

| Item | Finding | Source |
|---|---|---|
| Angular 22 compatibility | Node `^22.22.3 \|\| ^24.15.0 \|\| ^26.0.0`; TypeScript `>=6.0.0 <6.1.0`; RxJS `^6.5.3 \|\| ^7.4.0` | angular.dev/reference/versions |
| Angular 22 support | Active until 2027-06, LTS until 2028-06 | angular.dev/reference/releases |
| Karma | Vitest is the default for new projects; Karma is "still a supported" runner via `ng new --test-runner=karma` or the `@angular/build:unit-test` builder with `"runner": "karma"` | angular.dev/guide/testing/karma |
| Node.js 26 | Active LTS from October 2026 | nodejs.org release schedule |
| .NET 10 | LTS to 2028-11-14; latest runtime 10.0.15 with SDK 10.0.404, both 2026-11-10 | dotnet.microsoft.com support policy and download pages (via web search) |
| OWASP Top 10:2025 | Published November 2025; SSRF folded into A01; new A03 Software Supply Chain Failures and A10 Mishandling of Exceptional Conditions | owasp.org/Top10/2025 (via web search) |

The selected versions are **mutually compatible** per these ranges: Node 26 and TypeScript 6.0 fall inside Angular 22's ranges, and RxJS 7 ≥ 7.4.0 falls inside its peer range.

**Local machine (read-only check):**
- Node.js **v22.19.0** is below Angular 22's `^22.22.3` floor, so Node 26 must be installed (with approval).
- `dotnet`, `ng` and `sqlcmd` were not found on PATH.

### Traceability changes

| Change | Detail |
|---|---|
| Baseline | SRS v0.5 plus the ADR register |
| Path root | `MVC/` → `backend/InfraPulse.Portal/` |
| Evidence-integrity notes and module summary rows | Blockers now cite EXT-02/03/04 instead of OQ-02/20/21 |
| Rows updated (link, technical, planned-file and remaining-work cells only) | M02-14, M03-03, M04-04, M07-09, M10-06, M14-44, M15-02, M17-01, M17-17, M22-08, M22-11 |
| Module 20 | Note added: concept names keep OWASP 2021 categories; the product target is 2025 |
| Change log | Row added |

Concept names, statuses and evidence cells are untouched.

### Part 1 investigation: `infrapulse-project.md`

| Check | Result |
|---|---|
| Exists in the repository? | **No.** `find` over the repository found no such file. |
| What it is | Claude Code's **auto-memory file** for this project, at `C:\Users\ssrat\.claude\projects\c--Users-ssrat-Desktop-InfraPulse-INFRAPULSE\memory\infrapulse-project.md`, outside the repository. |
| `git status --short` | `?? CLAUDE.md`, `?? docs/` only: the repository has **no commits**, and everything is untracked. |
| `git diff -- infrapulse-project.md` | Empty output, exit 0. Git has no knowledge of the file (it is outside the work tree). |
| Actual change | During v0.3 and v0.4 the assistant updated one line of its own memory file to record the current SRS version. The current text reads: "The SRS (docs/SRS.md, v0.4 "Final Approval Candidate" as of 2026-12-04; revisions are logged in docs/reviews/SRS-REVISION-CHANGELOG.md) needs explicit user approval…". No other content changed. |
| Relevance | Assistant session memory only. It is not project documentation and is not part of any deliverable. |
| Action in v0.5 | **Not modified, discarded or overwritten**, as instructed. It now lags behind (it says v0.4). Updating it is left to the owner's decision. |
| Other unexplained changes | None. The repository contains only `CLAUDE.md`, `docs/SRS.md`, `docs/TRACEABILITY.md`, `docs/reviews/SRS-REVISION-CHANGELOG.md` and the new `docs/architecture/ARCHITECTURE-DECISIONS.md`. The remote `origin` is unchanged. |

### Snapshots

Copies of v0.2, v0.3 and v0.4 of `SRS.md` and `TRACEABILITY.md` (plus v0.4 of `CLAUDE.md` and this changelog) are kept in the session scratchpad, `C:\Users\ssrat\AppData\Local\Temp\claude\s\863559646884\scratchpad\`. That location is **temporary** and may be cleared. Since nothing is committed yet, these are the only prior-version copies.

### Validation results (documentation checks only)

All checks were run by script against v0.5 and the v0.4 snapshots. **No application tests exist or were run.**

| # | Check | Result |
|---|---|---|
| 1 | All IDs resolve | **Pass**: 0 undefined SRS IDs in SRS.md, TRACEABILITY.md or the ADR register. ADR, V and EXT references resolve in all three files. (The old regex still reports `DR-00`, a false match inside "ADR-001"; the stricter regex reports none.) |
| 2 | No duplicates | **Pass**: 340 SRS IDs defined once; 40 ADR headings, all in the index with none duplicated; V-01 to V-10 and EXT-01 to EXT-05 defined once |
| 3 | Nothing removed or renumbered | **Pass**: 0 of 304 v0.4 entries removed; 28 IDs added; 55 entries changed, all intended (listed above) |
| 4 | OQ statuses accurate | **Pass**: 24 entries; 22 Resolved, 2 External dependency with resolved policy (OQ-01, OQ-02); OQ-20 and OQ-21 Resolved with EXT parts; 0 Open; 0 provisional phrases left |
| 5 | Decision register matches SRS | **Pass**: every ADR cites existing SRS IDs; DEC-62 points to the register; EXT tables in SRS and register match |
| 6 | Role authorization consistent | **Pass**: section 6 Admin grants limited to aggregate dashboards, Ref, system dashboard, master data, users, membership, policies, audit, fixture-pack import, portal sign-in (non-issue pages) and profile. No lifecycle or issue access. BR-41 matches 6.1, 7.3, FR-ADM-004 and FR-AUTH-007. |
| 7 | Lifecycle and assignment unchanged | **Pass**: sections 4.1 to 4.3 byte-identical to v0.4 |
| 8 | Image limits consistent | **Pass**: section 9.1.1 byte-identical to v0.4; ADR-030 restates the same values |
| 9 | Fixture policy consistent | **Pass**: FR-EVD-005, BR-40, NFR-PRV-007, sections 6.4, 7.3 and 8.3, DEC-59 and ADR-011 agree. No leftover upload wording (`admin/import`, `non-routable`, `example.com`, `.invalid`). |
| 10 | Production boundary explicit | **Pass**: section 1.2, ASM-07, section 7.4, NFR-DEP-006/007, ADR-010, ADR-039 |
| 11 | Framework versions compatible | **Pass** against official ranges (above). The local environment does not yet comply (Node 22.19.0), which is recorded as V-03. |
| 12 | Portal location consistent | **Pass**: `backend/InfraPulse.Portal` in SRS, ADR-002/004 and the TRACEABILITY path root; no `mvc-demo` left |
| 13 | 434 HCL concepts intact | **Pass**: 434 rows, 434 unique IDs, 22 modules; (ID, name, status, evidence) identical to the original snapshot |
| 14 | All PLANNED, no fabricated evidence | **Pass**: 434 PLANNED; 0 non-empty evidence cells |

### Technical validation still required (from the ADR register)

| Item | Validation | Target |
|---|---|---|
| V-01 | Imaging-library proof of concept | Before M2 image work |
| V-02 | Exact version pins on install day | M0 |
| V-03 | Local environment: Node 26, .NET SDK, SQL Server and Angular CLI installs, each with approval | M0 |
| V-04 | Karma workspace check | M0 |
| V-05 | Moq licence/telemetry check | M1 |
| V-06 | Swagger UI package | M1 |
| V-07 | 60 s revocation test | M1 |
| V-08 | Testcontainers on Windows 11 Home | M8 |
| V-09 | Library and tile-policy licences | M2 |
| V-10 | Fixture-pack idempotency and concurrency | M7 |

### Remaining concerns

1. **Synthetic content is still not machine-provable.** The approved-pack restriction plus code review is the primary control (stated in BR-40).
2. **Demo data cannot be deleted** (DR-04). Resetting the development database is the documented path (ADR-011).
3. **Karma is a non-default Angular runner.** It is supported in Angular 22, but its future must be watched before any Angular major upgrade (ADR-032).
4. **The memory file** `infrapulse-project.md` still says v0.4 (left untouched as instructed).
5. **CLAUDE.md** line 63 still states "Node 22 (nvm4w)". That is accurate for the machine today, but it will change when Node 26 is approved and installed.

---

## Revision 0.5.1 (2026-12-04): final baseline candidate

| Item | Value |
|---|---|
| From → to | SRS v0.5 (project baseline candidate) → **SRS v0.5.1: Final Baseline Candidate. Awaiting formal project-owner sign-off.** |
| Scope | Three owner-directed corrections from the v0.5 review: (1) administrative issue references in ADR-007; (2) historical decision attribution; (3) the capstone/production deployment boundary. Documentation only. |
| Files changed | `docs/SRS.md`; `docs/architecture/ARCHITECTURE-DECISIONS.md`; `CLAUDE.md` (two version references); this file |
| Not changed | `docs/TRACEABILITY.md`: none of the three corrections changes a concept mapping, so the file is byte-identical to v0.5. Its baseline row still names SRS v0.5 and will be updated with the next mapping change. |
| Not done | No software installed or upgraded, no solution or workspace created, no database, no scaffolding, no application code, no environment-variable, PATH, Git-config or remote change, no commit, no push. M0 and M1 not started. The memory file `infrapulse-project.md` not touched. Historical snapshots not deleted or overwritten. |
| Approval state | **Not formally approved.** The project remains in the requirements-review phase. |

**Nature of the changes.** All three corrections change **wording only**. No product behaviour, permission, requirement, business rule, transition, entity, field, limit, token policy or test requirement was added, removed or relaxed. No ID was added, removed or renumbered.

### Correction 1: Administrative issue references (ADR-007)

ADR-007 said administrators "see **no** individual operational complaint" and must ask an officer for issue information. That was broader than the SRS, which lets administrators receive de-identified **administrative issue references** (section 1.3, BR-37).

| Location | Change |
|---|---|
| ADR-007 Decision | Split into **A. Prohibited operational issue access**: full issue details; citizen identity or contact information; descriptions and other free text; addresses and precise coordinates; photographs and other evidence; operational issue history; assignment details and operational assignment history; issue maps; operational exports and printable issue reports; every lifecycle action. And **B. Permitted administrative issue references**: complaint number, category, ward, department, status, priority, key dates, overdue flag, and the state and staff name of the active assignment. These are returned only in the workflows the SRS already defines: deactivation blocks (FR-ADM-004 AC-3), the Portal home overdue list (FR-MVC-007 AC-2) and master-data deletion blocks (counts only, FR-ADM-001 / 002 / 003 AC-2). The SRS stays authoritative. |
| ADR-007 Rationale | Explains why references are needed: an administrator must see why an action is blocked. |
| ADR-007 Consequences | References travel only in dedicated admin DTOs checked by contract tests; no separate reference endpoint; anything beyond a reference goes through an officer; no exceptional access (DEC-37). |
| ADR-007 Related SRS | Adds section 1.3, sections 6.4 and 6.5, FR-ADM-001 / 002 / 003 AC-2, FR-ADM-004 AC-3, FR-ADM-010, FR-MVC-007 AC-2, NFR-PRV-006. |
| SRS FR-ADM-010 note | "no technical path to issue data or PII" → "no technical path to issue details or PII", with administrators asking an officer only for information **beyond** the BR-37 references. |
| SRS section 3.10 introduction | "never gives administrators access to individual issues" → "never … access to individual issue details; administrators see only administrative issue references (FR-MVC-007 AC-2)". |

Unchanged: BR-37 (byte-identical), section 1.3 definition, the authorization matrix and section 6.5 (sections 6.1 to 6.5 byte-identical), FR-ADM-010 status (Won't, v1). No endpoint or feature was added.

### Correction 2: Historical decision attribution

The three distinctions are now defined once in SRS Appendix B (*Attribution*), at the top of this file and in the ADR register (*Decision attribution*):

1. **Owner-directed requirement**: specified or directed by the project owner.
2. **Assistant-selected technical decision**: a mechanism chosen by the assistant, as a draft proposal or under the owner's v0.5 delegation.
3. **Formal baseline approval**: explicit owner approval of a complete SRS version. **None has been given for any version.** The owner approved the v0.1 direction *in principle* only (v0.2 review).

| Location | Was | Now |
|---|---|---|
| SRS Appendix B, DEC-04 | "confirmed by the owner in v0.4" | "confirmed by owner direction in the v0.4 instruction" |
| SRS Appendix B, DEC-20 / DEC-21 | Source "Assessment" | Entities identified by the assistant, inclusion owner-directed; frontend 60% assistant-proposed, re-stated by the owner in v0.5 |
| SRS Appendix B, DEC-32 to DEC-35 | "Confirmed by the owner in the v0.4 review" | "Confirmed by owner direction in the v0.4 instruction (not a formal approval of v0.4)". Sources now separate the owner-directed requirement from the assistant-proposed mechanism, rules or values. The transcript shows the owner did direct "Keep `Issues.PreAssignmentStatus`" (v0.4) and listed `SystemBootstrap` (v0.5); those confirmations stay. |
| SRS Appendix B, DEC-38 | "v0.4 review, correction B" | Adds: owner-directed acceptance of values the assistant proposed in v0.3 |
| SRS Appendix B, DEC-61 | "owner-directed" | Adds: limiting officer access to the issue-detail view is assistant-selected |
| SRS Appendix B, DEC-62 | "Architecture Decision Register **adopted** as the technical baseline" | "**recorded** as the proposed technical baseline, awaiting formal sign-off with this SRS"; stack owner-directed, unspecified mechanisms assistant-selected |
| SRS Appendix C | 0.4 "Final approval candidate"; 0.5 "Project baseline candidate" | Each now says "not formally approved and superseded by …"; a note states no version has received formal approval; "confirmed" → "confirmed by owner direction" |
| ADR register header, *Decision source* | "the owner … directed the selections recorded here" | Most decisions owner-directed through the v0.5 instruction; unspecified mechanisms assistant-selected; delegation is not formal approval |
| ADR register, *How to read* | — | New *Decision attribution* bullet listing the assistant-selected parts of ADR-011, ADR-014, ADR-015, ADR-017, ADR-019, ADR-026 and ADR-033 |
| This file, v0.3 | "author proposals until the owner approves v0.3" | Adds: v0.3 was never formally approved; its requirements were later confirmed by owner direction in v0.4 |
| This file, v0.4 | "Owner-approved decisions"; proposals "take effect only when the owner approves v0.4" | "Owner-directed decisions … not formal approval of SRS v0.4"; proposals note that v0.4 was never approved and surviving proposals await sign-off with the current baseline |
| This file, v0.5 | "recorded as owner-directed (DEC-41 to DEC-62, ADR-001 to ADR-040)" | Only what the instruction specified is owner-directed; the "author interpretations" list is now labelled assistant-selected |

Decision IDs, decision texts (other than the DEC-62 verb and the "confirmed" phrasing) and the owner's delegation are unchanged. DEC-01 to DEC-19 and DEC-22 to DEC-31 needed no change: their sources already name the owner's assessment answers or review items.

### Correction 3: Capstone and production boundary

| Location | Change |
|---|---|
| SRS section 1.2 release boundary | v1 must not be presented as production-ready. The synthetic-data rule covers the **whole v1 capstone environment** (fixture packs, manually registered citizens, manually created staff accounts, issue text, addresses and coordinates, uploaded photographs and evidence). **Production is not a supported v1 deployment target;** Production configuration is illustrative or reserved, and Production-specific safeguards (e.g. the fixture-pack refusal) are defence in depth. |
| NFR-DEP-001 | Development and Staging are the configurations used in the capstone environment; Production configuration is illustrative and reserved, not a supported v1 target. |
| NFR-DEP-006 | (a) now lists every data source and states that `IsSynthetic = false` on a manual record does not permit real data; (d) states that Production is not a supported target and that Production references (NFR-DEP-001, NFR-DEP-004, FR-AUTH-010, BR-40) are illustrative or reserved; new (f) requires NFR-DEP-007 (ADR-039) before any real deployment. |
| SRS section 7.3 | New *Capstone data rule* note: `IsSynthetic` marks fixture-pack records only; manually created records must still be fabricated; the PII class describes protection, not permission to hold real data. |
| ADR-010 | Decision, Consequences and Related SRS aligned with the above. Retention stays capstone-only and is not a policy for a future production system. |
| ADR-039 | States that Production is not a v1 target; production retention, archival, deletion and anonymisation are decided under this ADR, not inherited from ASM-07; no production deployment workflow exists in v1. |

Unchanged: ASM-07 and section 7.4 (retention stays a capstone-environment simplification), NFR-DEP-007, BR-40, FR-EVD-005 and every security and privacy requirement. No deployment workflow was introduced and no compliance or readiness claim was made.

### Other edits

- ADR register version → 0.5.1, aligned with SRS v0.5.1; ADR-037 now says M0 starts after sign-off of SRS v0.5.1.
- ADR register *How to read*: the IDs note no longer points to `docs/adr/ADR-001-modular-monolith.md`. TRACEABILITY stopped citing that file in v0.5, so the stale pointer was an inconsistency; the note now says that M17-01 and M17-17 cite ADR-001.
- `CLAUDE.md`: current phase and phase gate now name SRS v0.5.1.

### Validation results (documentation checks only)

Run by script against snapshots of the v0.5 files.

| Check | Result |
|---|---|
| SRS ID definitions (FR, NFR, BR, DEC, OQ, IT, AT, DR, ASM, CON, FUT-RET, EXT) identical to v0.5: none added, removed or renumbered; no duplicates (345 definitions) | **Pass** |
| Every ID referenced in the SRS, ADR register and this file is defined | **Pass**, except known false positives: the state-diagram labels IT-07a/b and IT-08a/b (present since v0.3) and `DR-00` matched inside `ADR-001` |
| SRS sections 4, 5, 6 (authorization matrix, 6.5), 7.1–7.2, 8, 9.1.1 and 9.2–9.8 byte-identical to v0.5 | **Pass** |
| BR-37 and ASM-07 rows byte-identical to v0.5 | **Pass** |
| SRS diff: 19 changed lines plus the new section 7.3 note, Appendix B preamble, Appendix C note and 0.5.1 row, all intended | **Pass** |
| 40 ADR headings, titles and index rows (with statuses) unchanged; only ADR-007, ADR-010, ADR-037 and ADR-039 bodies changed | **Pass** |
| ADR-007 lists every prohibited item and the permitted fields; the fields match the SRS section 1.3 definition | **Pass** |
| ADR-010 and ADR-039 both state that Production is not a supported v1 target | **Pass** |
| Every SRS mention of Production is a refusal, safeguard or configuration name, consistent with section 1.2 and NFR-DEP-006 (12 lines reviewed) | **Pass** (manual review) |
| No positive formal-approval claim in SRS, ADR register, CLAUDE.md or this file | **Pass** (one script hit in this file, "when Node 26 is approved and installed", concerns tool installation, not the baseline) |
| V-01 to V-10 all Open; EXT-01 to EXT-05 all Pending (ADR register and SRS section 2.7) | **Pass** |
| Internal Markdown links and anchors in the four edited files resolve | **Pass** |
| TRACEABILITY.md byte-identical to v0.5: 434 rows, 434 unique IDs, 22 modules, all PLANNED, evidence empty | **Pass** |

### Snapshots

Pre-edit copies of the v0.5 files are in the assistant's session scratchpad (`SRS_v0.5.md`, `ADR_v0.5.md`, `CHANGELOG_v0.5.md`, `CLAUDE_v0.5.md`, `TRACEABILITY_v0.5.md`), next to the earlier v0.2–v0.4 snapshots. They are temporary and outside the repository.

### Remaining concerns

1. **TRACEABILITY baseline row** still names SRS v0.5, because this revision required no mapping change. It should be updated with the next mapping change or at sign-off.
2. **Attribution of DEC-01 to DEC-31** was not re-audited line by line against the original assessment answers; only the entries whose wording implied owner action on assistant-proposed content (DEC-20, DEC-21) were corrected.
3. **The memory file** `infrapulse-project.md` still says v0.4 (left untouched as instructed).
