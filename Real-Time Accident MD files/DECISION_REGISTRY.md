# Decision Registry — v0.1
**Project:** Real-Time Accident Detection & Traffic Analysis | **Last updated:** 2026-12-04

## Status meanings
Approved = explicitly agreed. Pending = unresolved. Proposed = candidate only. Conflict = stop affected work and request resolution.

## 1. Approved decisions
| ID | Decision | Status | Boundary |
|---|---|---|---|
| DEC-001 | Supervisor approves incident reports; Operator reviews incidents and may prepare reports. | Approved | This explicitly supersedes the earlier v0.1 Operator-approval baseline, based on the latest approved decision summary. Operator may start simulation only after Supervisor approval. No autonomous approval. |
| DEC-002 | Operator may edit Operator Notes only. | Approved | Original AI data and all system-derived data are read-only. |
| DEC-003 | Rejected candidate is recorded as False Alarm. | Approved | Use the DEC-034 reason catalogue; Other requires a comment. |
| DEC-004 | Report delivery is simulation only. | Approved | No real emergency-service transmission. |
| DEC-005 | Recorded video is the first MVP input. | Approved | Live camera/RTSP conditional/later. |
| DEC-006 | Python AI engine runs as separate local process through CLI request/response JSON files. | Approved | Each request/response carries JobId; stdout/stderr are logs. Exact JSON schema and process failure semantics remain to be specified. |
| DEC-007 | PostgreSQL is the database. | Approved | EF Core Code-First is the sole migration source; generate SQL scripts from migrations. |
| DEC-008 | One UI-independent PostgreSQL schema serves the shared application core. | Approved | WPF is the MVP client; field-level physical baseline is approved for planning only; final migration authorization remains gated by PND-004. |
| DEC-009 | Clean Architecture + modular design. | Approved | Layer rules in ARCHITECTURE.md. |
| DEC-010 | Dependency Injection and Repository Pattern. | Approved | Unit of Work pending. |
| DEC-011 | WPF is the primary MVP UI; Application contracts remain independent of the UI. | Approved | Avalonia is not part of the MVP commitment. |
| DEC-012 | Monorepo repository direction. | Approved | Branch/PR workflow applies. |
| DEC-013 | Background processing is required. | Approved | PostgreSQL ProcessingJob + WPF-hosted worker approved in DEC-037. |
| DEC-014 | Local UI updates; SignalR not selected. | Approved | Poll every 15 seconds while the app runs; refresh on return to the active window; stop at logout/exit; in-app badges only (DEC-056). |
| DEC-015 | Local-first with possible future central deployment. | Approved | Central deployment not committed. |
| DEC-016 | Deactivate users rather than deleting them; preserve business, AI, report, delivery-attempt, status-history, and audit records without deletion. | Approved | This preservation rule does not prohibit policy-governed soft deletion/purge of derived evidence clips (DEC-048); original-source retention is separate (DEC-050). |
| DEC-017 | Every incident status transition is recorded. | Approved | Incident, report, and delivery have separate lifecycle states; see DEC-032. |
| DEC-018 | Original AI output is immutable. | Approved | Human edits/annotations stored separately. |
| DEC-019 | MVP traffic analysis is video-based. | Approved | External feeds future unless approved. |
| DEC-020 | Report stores traffic snapshot from report-creation time. | Approved | Later refresh cannot rewrite it. |
| DEC-021 | Route candidates are future scope; routing and route scoring are not part of the MVP. | Approved | DEC-049 allows no route display in the bounded MVP map; no score is defined. |
| DEC-022 | Guest is a non-persisted, read-only demo mode; no operational access. | Approved | Guest is not a stored User role/account and receives no persisted operational notifications. |
| DEC-023 | Operator confirms/rejects; Supervisor approves reports, can cancel approval before delivery, and can close/reopen incidents. | Approved | Lifecycle states and allowed transitions are in DEC-042/043. |
| DEC-024 | False Alarm requires a predefined reason. | Approved | Other requires a comment; all other reasons may have an optional comment. |
| DEC-025 | Each SimulationDelivery run retries automatically, at most three total attempts, one second between failed attempts. | Approved | Third failed attempt is terminal; no further automatic retry for that run. |
| DEC-026 | Windows 10/11; installer and portable delivery desired. | Approved | Packaging details pending. |
| DEC-027 | Unit, integration, UI, performance, security, AI tests required. | Approved | Thresholds pending. |
| DEC-028 | Held-out AI test dataset; prevent leakage. | Approved | Split protocol pending. |
| DEC-029 | `main`, `develop`, feature branches, PR + review. | Approved | Branch protection pending. |
| DEC-030 | PascalCase types/methods, camelCase locals/parameters, `I` interface prefix. | Approved | See architecture rules. |
| DEC-031 | Use a relational core; JSONB is limited to immutable opaque original AI payload and opaque request/response diagnostics where required. | Approved | Queryable metadata, derived values, and audit context use typed relational fields; do not use JSONB for AuditLog details. |
| DEC-032 | Incident, Report, and Delivery use separate lifecycle states. | Approved | Follow-on transitions in DEC-042/043; every incident transition is audited. |
| DEC-033 | Operator Notes are the only editable report content in the MVP. | Approved | Original AI data and all system-derived data are read-only; preserve note history. |
| DEC-034 | Adopt the initial False Alarm reason catalogue. | Approved | No collision visible; duplicate detection; insufficient/obstructed video; Other (comment required for Other). |
| DEC-035 | Adopt the proposed core role-permission matrix and MVP screen scope. | Approved | See `UI_UX_SPECIFICATION.md`; enforce permissions in Application Services. |
| DEC-036 | Stored accounts use one fixed role (`Operator`, `Supervisor`, `Admin`); Guest is demo-only and not stored. | Approved | Application policies enforce permissions; 30-minute inactivity timeout; 15-minute lockout after 5 consecutive failures; security implementation direction is DEC-055. |
| DEC-037 | Persist ProcessingJob records in PostgreSQL and run a Background Worker inside WPF. | Approved | Manual retry policy is DEC-053; same-session upload deduplication is DEC-052; processing retries remain distinct linked jobs. |
| DEC-038 | Store original and derived media files outside PostgreSQL in an application-managed directory. | Approved | Preserve path/reference, metadata, and hash; derived incident clips follow DEC-048, while original source retention follows DEC-050. |
| DEC-039 | Store timestamps in UTC and display in the device's local timezone; Dashboard has no default date filter and offers an optional range filter. | Approved | Window is resizable/maximizable; minimum dimensions follow WPF prototyping. |
| DEC-040 | Persist local notifications in PostgreSQL. | Approved | Refresh/polling behavior is defined in DEC-056. |
| DEC-041 | Defer Live/RTSP, incident plotting, routing, advanced analytics, and injury/severity estimation from MVP. | Approved | The only map scope is DEC-049's conditional standalone user-location map; unsupported data remains `Unavailable` or `Not assessed`. |
| DEC-042 | Incident transitions: PendingReview → Confirmed/FalseAlarm; Confirmed → Closed; Closed → Reopened → Closed after another review. FalseAlarm is terminal. Only Supervisor closes/reopens; initial closure requires final delivery state. | Approved | Reopening preserves existing report and delivery records and creates no new report/delivery automatically. |
| DEC-043 | Report transitions Draft → Approved by Supervisor; Supervisor may cancel before delivery starts, returning it to Draft; each approval/cancellation is audited. | Approved | Operator may start simulation only after approval. |
| DEC-044 | A Report is required only for a Confirmed Incident; an Incident has zero or one Report; every Report belongs to exactly one Confirmed Incident. IncidentId is unique in Report. | Approved | Create report only after confirmation; FalseAlarm incidents have no report. Enforce unique IncidentId in DB. |
| DEC-045 | Reopened incidents require another review; Supervisor may close again. Preserve report, revisions, approval history, and all previous SimulationDelivery records. New delivery runs are created only by explicit action and audited. | Approved | Report revisions are append-only; reopening does not auto-create a report or delivery. Each delivery run has up to three attempts. |
| DEC-046 | Approve the bounded video/image intake policy and validation order. | Approved | 100 MiB (104,857,600 bytes); core video containers MP4/MOV/MKV/AVI/WebM; primary images JPG/PNG/WebP; videos 1–120 seconds, under 60 seconds advisory, longer inputs require Operator time-range selection. Identify content, then error-sensitive decode. Real-dataset and clean Windows 10/11 validation remain release gates. |
| DEC-047 | Creating a new ReportRevision after approval returns the Report to Draft and requires fresh Supervisor approval before any subsequent delivery run. | Approved | Preserve all prior revisions and approval events; each approval must identify the revision it approves. A new delivery run remains an explicit, audited action. |
| DEC-048 | Retain incident evidence as derived video clips with state-based retention, soft delete, restore, and purge. | Approved | Draft-report clips: 30 days from latest ReportRevision; non-Draft report clips remain while non-Draft; PendingReview clips remain while pending; FalseAlarm clips: 30 days after rejection; confirmed/no-report clips: until report creation or closure, then 30 days from the latest relevant event. Reopening suspends deletion; later closure/revision resets the applicable date. Admin/Supervisor may soft-delete only when eligible; restore before purge; purge after 30 soft-deleted days, audit failures, alert Admin after 3 consecutive failures, treat missing file as already purged. Applies only to derived clips, not source/business/audit records. Clip timing: 5-second pre-roll, 5-second quiet window, up to 5-second post-roll, 30-second cap (project decision §23). |
| DEC-049 | Include a bounded standalone, non-operational user-location map in MVP only if MapLibre/WebView2 passes target-Windows validation. | Approved | No incident plotting or routing. Cairo is a labeled demo fallback only. Provider selection, terms, attribution, location permission, and Windows rendering remain gates. |
| DEC-050 | Ask about retaining the original source only after processing, evidence extraction, and report generation reach the safe point; a declined source enters 30-day Draft grace before purge. | Approved | Never purge before processing/evidence extraction finish; preserve metadata/hash/audit. Source policy is separate from DEC-048. |
| DEC-051 | Daily local database+media backup, 7 daily and 4 weekly copies, manual Admin backup, RPO 24 hours, RTO 4 hours; use a fixed cutoff, DB snapshot, media manifest, and hash validation. | Approved | A documented Windows/realistic-volume restore drill is required before operational acceptance; post-cutoff changes belong to a later backup. |
| DEC-052 | Retry incomplete uploads; after a successful upload, same-session duplicate content opens the existing item. | Approved | Enforce uniqueness on successful `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` rows only. Failed/incomplete uploads create no source row and may be retried. Do not place this unique constraint on `processing_jobs`; linked processing retries remain allowed. Logical terminology is mapped in `DATABASE_DESIGN.md` §6. PostgreSQL verification remains under PND-004. |
| DEC-053 | Retry processing jobs manually only when the prior failure is retryable; allow at most two additional linked jobs (three runs total). | Approved | `Interrupted` is retryable. Engine exit codes 4 (model loading), 5 (inference), 6 (engine timeout/stop not caused by a user cancellation or graceful app-shutdown cancellation), and 7 (output writing) are retryable. Codes 1 (unknown/general; escalate to Admin), 2 (invalid request), and 3 (unsupported/corrupt input) are not. `Cancelled` is never retryable. Each retry creates a new `processing_jobs` row linked by `previous_job_id`; show attempt X of 3 and the preceding failure reason. See DEC-059. |
| DEC-054 | Use optimistic concurrency for Incident and Report; reject stale saves and require reload. | Approved | PostgreSQL `xmin` is preferred; confirm compatibility with selected EF Core/Npgsql versions before implementation. |
| DEC-055 | Use ASP.NET Core `PasswordHasher` (PBKDF2), Windows DPAPI for local secrets, and NTFS permissions for media/backup folders. | Approved | Select password work factor by target-Windows benchmark; desktop provider keys remain extractable and require provider restrictions/quotas. |
| DEC-056 | Poll the current user's unread notifications every 15 seconds while the app runs; refresh immediately on return to active window and after local actions. | Approved | Stop at logout/exit; in-app badges only; no OS toasts or SignalR. |
| DEC-057 | Create incident evidence provenance from each Python candidate's own evidence list at candidate creation. | Approved | Each incident's evidence creates its own `media_assets` row with physical `incident_id`, `video_asset_id`, `source_start_ms`, `source_end_ms`, `media_kind`, and `content_hash_sha256` fields. Same-source evidence for two incidents yields separate rows. Unassigned evidence remains immutable source/result context, creates no `media_assets` row, and is excluded from reports. Incident assignment is immutable; no reassignment. `MediaAsset` rows reference media files but do not own them; soft deletion of one row cannot remove a file referenced by another live row. See DEC-057 and mapping in `DATABASE_DESIGN.md` §6. |
| DEC-058 | On graceful app shutdown, stop claiming queued work and cooperatively cancel active processing with a five-second deadline; recover orphaned jobs at next startup. | Approved | Cancellation acknowledged within five seconds sets `Cancelled`; timeout or crash leaves the job `Processing` until startup recovery marks it `Interrupted`. `Queued` jobs remain queued and resume automatically. See DEC-058; safe orphan detection remains a PND-036 implementation detail. |
| DEC-059 | Apply the approved retry taxonomy and manual retry UI to `processing_jobs`. | Approved | Only codes 4–7 and `Interrupted` are retryable; codes 1–3 and `Cancelled` are not. Any requested cancellation (user or graceful app shutdown) remains `Cancelled` even if the engine returns code 6; code 6 is retryable only for an engine timeout/stop with no cancellation request. Manual Retry only, two additional runs maximum; each run is a new row with `previous_job_id`, and the UI shows attempt X of 3 and the previous failure reason. |

## 2. Pending decisions
| ID | Decision required | Why it matters | Until resolved |
|---|---|---|---|
| PND-004 | Final consistency pass and PostgreSQL/provider verification of the planning baseline, including `video_assets` uniqueness, incident evidence provenance, shared-file purge safety, retry behavior, and job lifecycle | Prevents schema mismatch, duplicate successful uploads, accidental retry blocking, and evidence/file loss | Verify unique `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`—not a `processing_jobs` constraint—and the successful-upload transaction in PostgreSQL. The supplied report states 8/8 fixture tests passed on PostgreSQL 16.2 in a Linux VM. T1/T2 exercised a partial unique index on `fixture_processing_job`, so they do not verify the approved VideoAsset constraint. T6 supports independent per-incident rows at fixture level but not candidate-specific application assignment at creation. T7 used a small Python worker, not the WPF app/Windows or a measured five-second deadline. T8 indexed fixture `is_read`, whereas the planning baseline uses `notifications.read_at`; it does not verify the planned notification query/index. Validate `media_assets.incident_id`, Python candidate-to-evidence mapping, immutable incident assignment, shared-file reference checks before purge, and retry/recovery transactions against the final schema. Do not create SQL/EF migrations until consistency review, correct-target PostgreSQL verification, and explicit final sign-off. |

| PND-009 | Verify MapLibre/WebView2 on target Windows; finalize provider, terms, attribution, location permission, and offline behavior | Map capability and legal/operational compliance | OpenFreeMap is the preferred no-key candidate; Geoapify is a candidate only. Do not treat either as final until validation and terms review pass. |

| PND-014 | FPS/latency/resource targets and hardware | Acceptance testing | Measure; do not invent thresholds. |
| PND-015 | Windows restore-drill acceptance against realistic database/media volume | Operations/recovery | Backup policy is approved (DEC-051); do not claim operational recovery readiness until drill and RTO measurement pass. |
| PND-016 | Target-Windows password-hasher work-factor benchmark and local secret protection verification | Security | Security direction is approved (DEC-055); no production work factor or secret-protection acceptance claim before measurement/review. |
| PND-017 | Validate retention/restore/purge behavior and resolve any remaining source-grace edge cases | Storage/data safety | Clip and source policies are approved (DEC-048/050); do not purge until safe-point/retention conditions and restore paths are enforced. |
| PND-018 | Central deployment in deliverables? | Architecture/infrastructure | Local-first only. |
| PND-019 | Unit of Work usage | Persistence abstraction | Repository approved; no UoW by assumption. |
| PND-027 | Inventory actual project media and run clean Windows 10/11 intake/normalization matrix | Upload validation and processing capacity | Policy is approved (DEC-046); sample/runtime validation and PND-014 time threshold remain open. |
| PND-031 | Python CLI contract: schema/versioning, model identity/version, response validation, and process/protocol details | Reliable .NET-to-Python processing | Retry classification for engine exit codes 1–7 is approved in DEC-059; finalize the versioned JSON contract, how those codes are represented across process/response boundaries, and engine-owner conformance. Do not claim the scratch fixture tests validate the real engine. |
| PND-033 | Confirm `xmin` support in the selected EF Core/Npgsql versions and test conflicting updates | Prevent lost updates | Concurrency policy is approved (DEC-054); compatibility and integration tests remain required. |
| PND-034 | Runtime and distribution packaging details | Installer/portable delivery and clean-machine operation | Installer and portable options are desired; do not select packaging/runtime mechanisms yet. |
| PND-035 | Accessibility conformance target and additional localization scope | Acceptance criteria and UI scope | Follow existing accessibility/usability baseline; no formal conformance target or extra languages selected. |
| PND-036 | User-initiated upload/processing cancellation mechanics and safe ownership detection for orphan recovery | Correct partial-work cleanup and avoid interrupting another active worker | App-shutdown semantics are approved in DEC-058; user cancellation is terminal `Cancelled` and never retryable under DEC-059. Define the user-cancel protocol, temporary-file cleanup, and how startup distinguishes truly orphaned `Processing` rows if multiple app/worker instances can exist. |



## 3. Proposed directions (not approved)
| ID | Proposal | Rationale |
|---|---|---|
| PRP-001 | Modular monolith for .NET desktop core | Easier student-team delivery |
| PRP-002 | Versioned Python adapter request/response contracts | Decouples .NET from model |
| PRP-003 | Separate report revisions from immutable AI detections | Provenance and audit |
| PRP-004 | Delivery record with individual attempt records | Traceable retries |
| PRP-005 | Persisted local job queue | Superseded by approved DEC-037. |

## 4. Conflict register and handling
| ID | Conflict | Sources | Affected work | Status |
|---|---|---|---|---|
| CON-001 | Whether FalseAlarm incidents require reports. | Prior relationship summary vs latest approved report requirement | Report FK/uniqueness and FalseAlarm workflow | Resolved by DEC-044 on 2026-11-12: no report for FalseAlarm. |
| CON-002 | PND-004 conceptual-only status vs field-level planning baseline | Prior user gate vs latest review documents | Database design and migration authorization | Resolved 2026-12-03: planning baseline approved; SQL/EF migrations remain blocked pending consistency pass, PostgreSQL verification, and explicit final sign-off. |
| CON-003 | AuditLog JSONB details vs JSONB boundary | PND-004 proposal vs DEC-031 | Audit schema and data format | Resolved 2026-12-03: no `audit_logs.details jsonb`; use typed fields or defer. |
| CON-004 | Direct Incident–MediaAsset relationship | Earlier no-direct-link rule vs final per-incident provenance decision | Evidence provenance and shared-file lifecycle | Resolved by DEC-057 on 2026-12-04: `media_assets.incident_id` is required. Each candidate's own evidence is assigned at creation; assignment is immutable. Earlier no-direct-FK wording is superseded. |
| CON-005 | Conflicting source-retention and clip-window wording | `project-design-decisions.md` §§21–22 | Source retention and derived evidence | Resolved 2026-12-03: §22 governs; source decision follows processing/report safe point and 30-day Draft grace; consecutive-event clip rule with 5-second quiet window and 30-second cap governs. |
| CON-006 | Physical uniqueness location for same-session initial-upload deduplication | Earlier candidate wording in `project-design-decisions.md` §§18–19; final decision §23 | Database unique-index design and retry behavior | Resolved 2026-12-04: unique only on successful `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`, never on `processing_jobs`. Failed/incomplete uploads create no source row; linked processing retries remain allowed. PostgreSQL/provider verification of the correct target remains PND-004. |

No unresolved cross-document deduplication conflict remains. Acceptance/implementation gates remain listed under Pending decisions; stop affected work if another conflict appears, record both sources, and request resolution before updating affected documents.
## 5. Decision change template
```text
Decision ID:
Title:
Status:
Context:
Options:
Decision:
Rationale:
Consequences:
Affected requirements/design/database/UI/tests:
Decision owner:
Date:
```
