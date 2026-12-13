# Requirements Traceability Matrix — v0.1
**Note:** implementation areas are planned locations, not evidence that code exists. A requirement without test evidence is Implemented–Unverified, not Done.

## Functional requirements
| ID | Requirement | Design | Planned implementation | Verification |
|---|---|---|---|---|
| FR-001 | Authenticated login | Master §12; UI-001 | Identity | Valid/invalid login tests |
| FR-002 | Guest read-only access restricted to Demo Data; no operational incidents | DEC-036 | Identity/Authorization | Verify demo records visible, operational records inaccessible, all writes denied |
| FR-003 | Enforce the approved Operator/Supervisor/Guest/Admin permissions at the Application boundary | DEC-035 | Application authorization policies | Positive/negative tests for every approved capability |
| FR-004 | End local session after 30 minutes of inactivity | DEC-036 | Identity | Expired session rejected at boundary |
| FR-005 | Temporarily lock account for 15 minutes after 5 consecutive failed login attempts | DEC-036 | Identity | Lockout threshold and expiry tests |
| FR-006 | Restricted admin settings | UI-010 | Administration | Unauthorized access tests |
| FR-007 | Confidence/log access is Admin-only | UI_UX_SPECIFICATION.md §5 | Presentation/Authorization | UI + service access tests |
| FR-008 | Login audit events | Master §12 | Audit | Verify event policy |
| FR-009 | Recorded video input | DEC-005 | Media ingestion | Upload sample video |
| FR-010 | Store media reference/metadata | Master §10 | Media persistence | DB integration test |
| FR-011 | Store media hash | Master §10 | Media integrity | Known-file hash test |
| FR-012 | Store upload date/metadata | Master §10 | Media persistence | Persistence test |
| FR-013 | Show processing state | UI-004 | Processing/UI | State transition test |
| FR-014 | Show processing failures | UI-004 | Processing/Notifications | Simulated failure |
| FR-015 | Process outside UI thread | Master §9 | Background processing | UI responsiveness test |
| FR-016 | Preserve immutable AI result | DEC-018 | AI results | Update prevention test |
| FR-017 | Create candidate incident from supported result | Master §5 | Incident | Fixture integration test |
| FR-018 | Pending-review queue | UI-005 | Incident queries | Queue test |
| FR-019 | Operator reviews evidence | DEC-001 | Review | Workflow UI test |
| FR-020 | Operator confirms incident | DEC-001 | Review | Authorized confirmation test |
| FR-021 | Operator rejects as False Alarm | DEC-003 | Review | Status/audit test |
| FR-022 | Rejection requires predefined reason | DEC-024 | Review validation | Missing/valid reason tests |
| FR-023 | Rejection allows optional comment | DEC-024 | Review | Persistence test |
| FR-024 | Record every status transition | DEC-017 | Incident history | History integration test |
| FR-025 | Create a report only after Incident confirmation; FalseAlarm incidents have no Report | DEC-044 | Reporting | Confirmed incident can create one Report; FalseAlarm cannot |
| FR-026 | Operator may edit Operator Notes only | DEC-002/033 | Reporting/revisions | Allow-list tests; all other report fields reject writes |
| FR-027 | Original AI data and all system-derived fields are read-only to Operator | DEC-002/031 | Reporting/authorization | Attempted-write tests for AI, location, route, traffic, vehicle fields |
| FR-028 | Edits never overwrite AI output | DEC-018 | Reporting/AI | Original result unchanged |
| FR-029 | Report retains creation-time traffic snapshot | DEC-020 | Reporting/Traffic | Refresh immutability test |
| FR-030 | Unsupported facts shown unavailable/not assessed | Master §7 | Reporting | Missing-data tests |
| FR-031 | Simulated delivery only | DEC-004 | Delivery | Verify no external dispatch call |
| FR-032 | Each SimulationDelivery run has at most 3 total attempts, waiting 1 second after each failure; third failure is terminal for that run | DEC-025 | Delivery | Verify per-run attempt count, interval, terminal state, and no further automatic retry |
| FR-033 | Video-based traffic analysis | DEC-019 | Traffic | Labeled-clip evaluation |
| FR-034 | Vehicle count/classification where supported | Master §8 | Traffic | Compare to annotated truth |
| FR-035 | Density/congestion where supported | Master §8 | Traffic | Validate calculation |
| FR-036 | Road availability where supported | Master §8 | Traffic | Scenario tests |
| FR-037 | Preserve traffic snapshots | DEC-020 | Traffic persistence | Snapshot immutability test |
| FR-038 | MVP does not produce or display route candidates or route scores; routing is deferred/out of scope | DEC-021; DEC-041 | Routing (later) | Verify no route-generation calls or route claims in MVP; display `Unavailable`/not applicable where needed |
| FR-039 | No unsupported live-traffic/route claims | PND-009–011 | Routing | Claims and integration review |
| FR-040 | Dashboard total accidents | UI_UX_SPECIFICATION.md §6 | Dashboard | Aggregate query test |
| FR-041 | Confirmed/False Alarm/pending counts | UI_UX_SPECIFICATION.md §6 | Dashboard | Aggregate tests |
| FR-042 | Average preparation-time analytics are deferred from MVP | UI-013 | Analytics (later) | Formula tests when scoped |
| FR-043 | Advanced congestion statistics are deferred; MVP shows supported per-incident traffic fields only | DEC-019 | Traffic/Analytics (later) | Labeled-clip evaluation when scoped |
| FR-044 | Recent incidents and pending queue | UI_UX_SPECIFICATION.md §6 | Dashboard | Sorting/filter tests |
| FR-045 | Notify new incidents/pending review | UI_UX_SPECIFICATION.md §6 | Notifications | Event integration tests |
| FR-046 | Notify processing/delivery failures | UI_UX_SPECIFICATION.md §6 | Notifications | Failure event tests |
| FR-047 | Admin user/application settings are MVP; camera management is deferred | DEC-035; UI-010 | Administration | Admin authorization tests; no camera CRUD in MVP |
| FR-048 | Audit history | Master §12 | Audit | Actor/action/time checks |
| FR-049 | Daily local DB+media backups; retain 7 daily/4 weekly, support Admin manual backup, target RPO 24h/RTO 4h, and use a fixed cutoff, DB snapshot, media manifest, and hash validation | DEC-051 | Operations | Restore drill on target Windows with realistic DB/media volume; verify cutoff manifest/hashes and RTO |
| FR-050 | Prepared Demo mode | Master §4 | Demo/seed data | Repeatable demo walkthrough |
| FR-051 | Provide a standalone non-operational current-location map only if MapLibre/WebView2 passes target-Windows validation; never plot incidents or routes; otherwise show stored values/Unavailable | DEC-049 | Map/Location | Windows visual/runtime checklist, permission-denied/offline/fallback tests; provider terms/attribution review |
| FR-052 | WPF is the MVP UI and calls UI-independent Application contracts | DEC-011 | WPF Presentation/Application | Contract and Application use-case tests; no UI dependency in Application |
| FR-053 | Keep Incident, Report, and Delivery lifecycle states separate | DEC-032 | Incident/Reporting/Delivery | State transition tests per lifecycle; no status leakage between aggregates |
| FR-054 | Persist processing attempts as linked `processing_jobs`; never auto-retry `Interrupted`; manual Retry only, at most two additional jobs linked by `previous_job_id` | DEC-037; DEC-053/059 | Processing/Application/Infrastructure | Verify retry limit, predecessor linkage, and no automatic retry; see FR-072 for exact retry taxonomy and UI |
| FR-055 | Use per-job request.json and response.json, each carrying JobId; reserve stdout/stderr for logs | DEC-006; PND-031 | Python adapter | Contract correlation tests; detailed schema/error/timeout tests after PND-031 approval |
| FR-056 | Enforce same-session uniqueness only on successful `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`; failed/incomplete uploads create no source row and may retry; linked processing retries are not constrained | DEC-037; DEC-052 | Media ingestion/Processing | Test failed-upload retry, successful same-session duplicate resolution, concurrent same-session upload race yielding one `video_assets` row, re-upload in a new session, and linked reprocessing; enforce no dedup unique constraint on `processing_jobs` |
| FR-057 | Persist local notifications in PostgreSQL and poll unread items every 15 seconds while app runs; refresh on return to active and after local actions; stop at logout/exit | DEC-040; DEC-056 | Notifications | Persistence/restart and timer/return/logout tests; no OS toasts or SignalR |
| FR-058 | Store timestamps in UTC and display in device-local timezone | DEC-039 | Persistence/UI | Time-zone conversion tests including daylight-saving transitions |
| FR-059 | No default Dashboard date filter; optional date-range filter is available | DEC-039 | Dashboard | Verify initial all-time results and range boundaries |
| FR-060 | Store source media and derived incident clips outside PostgreSQL; preserve metadata/hash; Admin/Supervisor may soft-delete only eligible derived clips under DEC-048; source files follow separate DEC-050 retention | DEC-038; DEC-048/050 | Media/Authorization/Retention | Verify clip-only authorization, restore/purge audit, source safe-point gate, and no business/audit deletion |
| FR-061 | Supervisor alone may close/reopen Confirmed incident; closing requires final delivery state | DEC-042 | Incident/Application | Authorized transition and precondition tests |
| FR-062 | Report cancellation before delivery returns it to Draft; approval/cancellation events are audited | DEC-043 | Reporting/Audit | Cancel/reapprove history and state tests |
| FR-063 | Supervisor approves a report before Operator can initiate simulated delivery | DEC-001, DEC-043 | Reporting/Authorization/Delivery | Supervisor approval authorization test; pre-approval delivery attempt denied; approval audit verified |
| FR-064 | Incident has zero or one Report; every Report belongs to exactly one Confirmed Incident; Report.IncidentId is unique | DEC-044 | Reporting/Database | Unique constraint test; creation blocked for non-Confirmed incident |
| FR-065 | Reopen requires Supervisor, another review, preserves prior reports/revisions/approvals/delivery runs, and permits Supervisor re-closure | DEC-045 | Incident/Reporting/Audit | Reopen authorization; history preservation; re-review and re-close tests |
| FR-066 | Each new delivery run requires explicit action and creates an audited SimulationDelivery record; reopening does not trigger one | DEC-045 | Delivery/Audit | No automatic run on reopen; explicit action creates one run with actor/time |
| FR-067 | Creating a new ReportRevision after approval returns the Report to Draft; a Supervisor must approve that revision before another delivery run; prior approval history is preserved | DEC-047 | Reporting/Approval/Delivery | Revision creation resets status; delivery is denied until the current revision is approved; prior approval events remain queryable |
| FR-068 | Ask whether to keep the original source only after processing, evidence extraction, and report generation reach the safe point; if declined, retain in 30-day Draft grace before eligible purge | DEC-050 | Media retention/UI | Verify no premature prompt/purge; verify 30-day grace and preservation of metadata/hash/audit |
| FR-069 | Present a derived incident video clip with consecutive-event grouping, 5-second quiet window, up to 5-second pre/post-roll, source clamping, and 30-second cap; apply DEC-048 state-based retention, audited restore, and purge-failure escalation; use first available detection timestamp when start is missing and never invent timestamps | DEC-048 | Media extraction/Incident review/Retention | Boundary tests for missing start/end, quiet-window restart, source edges, 30-second cap, status-based retention clocks, restore, and 3-failure Admin alert |
| FR-070 | Enforce approved media intake policy: 100 MiB maximum, content-based identification, error-sensitive decode, approved core formats, 1–120 second direct range, advisory under 60 seconds, and Operator range selection above 120 seconds | DEC-046; PND-027 | Media ingestion | Real-dataset inventory and clean Windows 10/11 format/normalization matrix; performance threshold remains PND-014 |
| FR-071 | On graceful shutdown stop claiming work and request cooperative cancellation for up to 5 seconds; acknowledged cancellation becomes `Cancelled`; crash/deadline expiry leaves `Processing` for next-start recovery to `Interrupted`; preserve `Queued` jobs and resume them automatically | DEC-058 | WPF worker/startup recovery | Exercise acknowledged cancel within 5 sec, deadline expiry, forced process death, orphan recovery, and queued-job resume; do not claim Windows app acceptance from fixture tests |
| FR-072 | Manual retry only: codes 4–7 and `Interrupted` retryable; codes 1–3 and `Cancelled` not; at most 3 total attempts, each retry a new linked `processing_jobs` row; show attempt X of 3 and prior failure reason | DEC-053/059 | Processing UI/Application | Table-test each code/status, user/app-cancellation-vs-code-6 precedence, max attempts, `previous_job_id`, and displayed attempt/failure reason |
| FR-073 | At candidate creation, create incident-specific `media_assets` from only that Python candidate's evidence; keep assignment immutable; unassigned evidence stays in immutable source/result context, creates no `media_assets` row, and is excluded from reports; multiple incident rows may reference one physical file | DEC-057 | Python adapter/Application/Media | Multi-candidate fixture with overlapping ranges; prove correct rows/incident FKs, no reassign path, report exclusion for unassigned evidence, and independent row deletion/shared-file reference safety |

## Database requirements
| ID | Requirement | Design | Verification |
|---|---|---|---|
| DB-001 | PostgreSQL | DEC-007 | Connection/migration test |
| DB-002 | EF Core migrations | DEC-007/PND-004 | Only after final consistency pass, PostgreSQL verification, and explicit PND-004 sign-off; apply to a clean DB |
| DB-003 | SQL scripts generated from EF Core migrations | DEC-007/PND-004 | Only after final consistency pass, PostgreSQL verification, and explicit PND-004 sign-off |
| DB-004 | UI-independent PostgreSQL schema; WPF is the MVP client | DEC-008 | Schema access through Application/Infrastructure; no UI-specific persistence |
| DB-005 | Deactivate users; preserve incident, AI, report, delivery-attempt, status-history, and audit records | DEC-016 | Deactivation test; no ordinary delete path for preserved records |
| DB-006 | Persist incident transitions | DEC-017 | Referential/integration test |
| DB-007 | Immutable AI results | DEC-018 | Update prevention |
| DB-008 | Media path/reference, metadata, hash, upload date | Master §10 | Persistence validation |
| DB-009 | Preserve Operator Notes revisions with editor/time provenance | DEC-033 / Report revisions | Revision history integration test |
| DB-010 | Report-linked traffic snapshot | DEC-020 | Snapshot reference test |
| DB-011 | Traceable delivery attempts | PRP-004 | Attempt history test |
| DB-012 | Audit actor/action | Master §12 | Audit completeness |
| DB-013 | Prevent orphan records | DATABASE_DESIGN.md | Constraint tests |
| DB-014 | Index common queue/history lookups | DATABASE_DESIGN.md | Query-plan review |
| DB-015 | Restore DB and media consistently | Master §12 | Restore drill |
| DB-016 | Version/review schema changes | DEC-007 | Migration PR review |
| DB-017 | Field-level PostgreSQL baseline is approved for implementation planning; no final SQL/EF migration until consistency pass, PostgreSQL verification, and explicit final sign-off | PND-004 | Verify planning-only status and no migration artifact before gates close |
| DB-018 | Restrict JSONB to immutable opaque AI output and opaque request/response diagnostics where required; never use it for AuditLog details | DEC-031 | Schema review + queryability/audit-format test |
| DB-019 | Store exactly one fixed role value per stored User (`Operator`, `Supervisor`, `Admin`); Guest is non-persisted Demo-only; no dynamic RolePermission tables | DEC-036 | Auth/schema integration test; prove Guest needs no operational User row |
| DB-020 | One VideoAsset may have multiple ProcessingJobs; each DetectionResult belongs to one VideoAsset; DetectionResult may produce multiple Incident candidates | DEC-037 / DATABASE_DESIGN.md | FK/cardinality integration tests |
| DB-021 | Persist ProcessingJobs, Notifications, and delivery attempts in PostgreSQL | DEC-037, DEC-040, DEC-025 | Persistence/restart tests |
| DB-022 | A Report may have multiple SimulationDelivery run records; each run has up to 3 DeliveryAttempts; preserve optional immutable TrafficSnapshot | DEC-045, DEC-025 | FK/unique/check tests; delivery history survives reopen |
| DB-023 | Store media path/reference, metadata, hash, upload timestamp outside PostgreSQL file content | DEC-038 | File/DB consistency test |
| DB-024 | Report.IncidentId is NOT NULL, FK to Incident, and UNIQUE; Application verifies Incident is Confirmed when creating Report | DEC-044 | Unique/FK and transactional precondition tests |
| DB-025 | Preserve report revisions, approval/cancellation history, and all delivery-run records across incident reopen | DEC-045 | Reopen integration test; no cascade deletion |
| DB-026 | Record each report approval against the specific ReportRevision and associate each SimulationDelivery run with the approved revision it uses | DEC-047 / DATABASE_DESIGN.md | Persistence tests verify revision-level approval and delivery provenance |
| DB-027 | Use optimistic concurrency for Incident/Report, reject stale saves, and require reload; keep state changes/history atomic | DEC-054 | Verify `xmin` support in selected EF Core/Npgsql versions; concurrent-update integration test |
| DB-028 | Enforce successful-source uniqueness on `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` only; failed/incomplete uploads create no source row and may retry; `processing_jobs` reprocessing rows are not deduplicated | DEC-052/PND-004 | PostgreSQL test on the actual `video_assets` target: concurrent same-session duplicates yield one source row and resolve to it; failed upload retry; new-session upload; linked reprocessing remains allowed. T1/T2 of the supplied report tested `fixture_processing_job`, not this constraint. |
| DB-029 | Each `media_assets` row references one immutable `incident_id`, its source `video_asset_id`, and producing `detection_result_id`; assign only the evidence listed for that candidate at creation | DEC-057; PND-004 | Verify FK/cardinality, immutable incident assignment, source/result/incident same-chain integrity, candidate-specific evidence mapping, and exclusion of unassigned source context from reports |
| DB-030 | Keep source retention separate from derived-clip retention; preserve source metadata/hash/audit after eligible purge | DEC-050 | Verify safe-point state, 30-day Draft grace, backup rotation, and no purge while processing/evidence extraction is incomplete |
| DB-031 | `MediaAsset` is metadata/reference, not physical-file ownership; deleting one incident row cannot delete a file referenced by another live row; physical purge checks for any live reference | DEC-057; DEC-048 | Shared-file integration test: soft-delete one row, preserve the shared file and other incident row, and purge only after no live references remain |

## Non-functional requirements
| ID | Requirement | Design | Verification |
|---|---|---|---|
| NFR-001 | UI remains responsive during processing | Master §9 | Responsiveness test |
| NFR-002 | Report FPS/latency/resource usage | Master §13 | Repeatable benchmark |
| NFR-003 | Explicit performance thresholds | PND-014 | Approved benchmark criteria |
| NFR-004 | Held-out AI test set | DEC-028 | Dataset split audit |
| NFR-005 | Prevent data leakage | DEC-028 | Preprocessing/split review |
| NFR-006 | Recall first in metric priority | Master §13 | Evaluation report review |
| NFR-007 | Structured logging | Master §12 | Log schema test |
| NFR-008 | Result Pattern for expected failures | Master §15 | Failure-path unit tests |
| NFR-009 | Global handling for unexpected failures | Master §12 | Fault injection |
| NFR-010 | XML docs for public APIs/important services | Master §15 | Code review |
| NFR-011 | Windows 10/11 target | Master §14 | Clean-machine test |
| NFR-012 | Installer and portable options | DEC-026 | Install/launch tests |
| NFR-013 | No VS/Python dev setup required for users | Master §14 | Clean-machine test |
| NFR-014 | Local core works offline where possible | Master §12 | Offline test |
| NFR-015 | Backup/restore DB and media with a fixed cutoff/manifest/hash validation, 7 daily/4 weekly copies, RPO 24h, and RTO 4h | DEC-051 | Target-Windows realistic-volume restore drill |
| NFR-016 | Hash passwords with ASP.NET Core PasswordHasher (PBKDF2); protect local secrets with DPAPI and media/backup directories with NTFS permissions | DEC-055 | Target-Windows work-factor benchmark and access-control/security review (PND-016) |

## Completion evidence
For each requirement, record implementation PR/commit, relevant tests, passing evidence, limitations, and reviewer. Do not mark Done based on a screen/class existing alone.
