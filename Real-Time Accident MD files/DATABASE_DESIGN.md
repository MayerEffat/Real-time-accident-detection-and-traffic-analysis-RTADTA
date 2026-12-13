# Database Design — v0.1
**Status:** Logical design plus field-level PostgreSQL baseline approved for implementation planning under PND-004. Final consistency/constraint verification remains open; executable DDL and EF Core migrations are not authorized until explicit final sign-off. **Database:** PostgreSQL (Approved).

## 1. Purpose and principles
This document defines the approved logical model and the field-level planning baseline; final requirement consistency and PostgreSQL verification remain required before migrations. WPF is the MVP client. Use relational tables/typed columns for business data. Stored users have one fixed role (`Operator`, `Supervisor`, `Admin`); Guest is a non-persisted Demo-only mode. JSONB is limited to immutable opaque original AI output and opaque request/response diagnostics where required; audit details must be typed or deferred. Preserve immutable AI results, keep system-derived data read-only, store Operator Notes separately, record every incident transition, preserve report-time traffic snapshots, keep media outside PostgreSQL in an application-managed directory, deactivate users instead of deleting them, preserve audit/history, persist notifications and ProcessingJobs, and enforce referential integrity.

## 2. Conceptual entity inventory
| Entity | Purpose | Notes |
|---|---|---|
| User | Local application identity | Exactly one fixed role value; Guest is Demo-only |
| Camera | Future live-camera metadata | Excluded from MVP schema; no default Camera row for uploaded files |
| VideoAsset | Uploaded/recorded video metadata + storage reference | MVP |
| ProcessingJob | Persistent record of one processing run for a VideoAsset | Multiple jobs per video; interrupted jobs retry-eligible after restart |
| MediaAsset | Per-incident evidence metadata/reference to a derived clip | Direct Incident FK plus source VideoAsset and DetectionResult provenance; metadata row does not own the file |
| Incident | Candidate/confirmed/False Alarm record | Own lifecycle, separate from report/delivery |
| DetectionResult | Original AI output/provenance | Immutable; opaque raw payload may use JSONB |
| IncidentStatusHistory | Every status transition | Required |
| TrafficAnalysis | Incident-time traffic analysis | Belongs to Incident, not VideoAsset |
| RoadSegment | Road network segment | Future; excluded from MVP |
| TrafficSnapshot | Point-in-time traffic state | Required for report snapshot |
| RouteRecommendation | Recommendation set | Future; routing/scoring excluded from MVP |
| RouteOption | Primary/alternative candidate | Future; excluded from MVP |
| EmergencyReport | Prepared report for Confirmed Incident only | Zero or one per Incident; IncidentId unique; only Operator Notes editable |
| ReportRevision | Append-only report revision, including editable Operator Notes | Preserve all prior revisions and approval history |
| ReviewAction | Operator/Supervisor action | Report approval/cancellation identifies the specific ReportRevision reviewed |
| RejectionReason | False Alarm reason catalogue | Fixed application values; no lookup table in MVP |
| SimulationDelivery | One explicitly triggered simulated delivery run | A Report may have multiple historical runs; each run references the approved ReportRevision it uses and is audited |
| DeliveryAttempt | Individual attempt/outcome within one SimulationDelivery run | At most three total attempts per run; one-second wait after failure; third failure is terminal |
| AuditLog | Traceable audit event | Required |
| Notification | User-facing event | Required |

## 3. Conceptual relationships
 - Stored User has one fixed role (`Operator`, `Supervisor`, `Admin`); Guest is non-persisted Demo-only. Authorization policies are defined in Application; no dynamic RolePermission tables.
 - Camera is excluded from MVP. VideoAsset has no Camera FK or default Camera row.
 - A successful source upload is unique by the physical key `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`; failed/incomplete uploads create no source row and may be retried. Do not add this uniqueness constraint to `processing_jobs`.
 - Each `DetectionResult` belongs to its producing `ProcessingJob` and source `VideoAsset`; one result envelope may produce multiple Incident candidates. Preserve the original result immutably.
 - At candidate creation, .NET creates a distinct `MediaAsset` row for each candidate using only that candidate's evidence list from the Python response. Each row has a direct `media_assets.incident_id` FK and source/DetectionResult provenance. Evidence with no incident association remains source-level context in the immutable `DetectionResult` payload linked to the `VideoAsset`; it creates no `media_assets` row and is excluded from reports. Incident assignment is immutable; evidence is never reassigned between incidents. Multiple incident rows may reference the same source/file and overlapping source ranges.
 - Incident has IncidentStatusHistory and may have TrafficAnalysis results; TrafficAnalysis belongs to Incident, not VideoAsset.
 - TrafficAnalysis may produce TrafficSnapshots.
 - Routing and route-scoring entities are excluded from the MVP.
 - Each Incident has zero or one EmergencyReport; only Confirmed incidents may have one. Report.IncidentId is required and unique.
 - Each Report has multiple append-only revisions, one optional immutable TrafficSnapshot, and zero or more explicitly triggered SimulationDelivery runs; each run references the approved ReportRevision it uses and has up to three DeliveryAttempts.
 - User performs AuditLog events and may receive Notifications.

A successful initial upload is represented by a committed `video_assets` row. Enforce same-session uniqueness only on `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`. A failed or incomplete upload creates no source row and may be retried. Do not place the deduplication constraint on `processing_jobs`; each reprocessing attempt is a new linked job and remains allowed. Verify PostgreSQL/provider behavior, concurrent duplicate handling, and the upload transaction before migrations. At candidate creation, create each `media_assets` row from that candidate's own evidence list, with immutable `media_assets.incident_id`; unassociated evidence remains source-level context and is excluded from reports. Test clip/source/result provenance, shared-file reference checks before physical deletion, snapshot/report incident consistency, retry-chain limits, and provider behavior in PostgreSQL.

## 4. Conceptual ERD
```mermaid
erDiagram
 VIDEO_ASSET ||--o{ MEDIA_ASSET : source_for
 INCIDENT ||--o{ MEDIA_ASSET : owns_evidence
 DETECTION_RESULT ||--o{ MEDIA_ASSET : evidence_for
 VIDEO_ASSET ||--o{ DETECTION_RESULT : analyzed_as
 VIDEO_ASSET ||--o{ PROCESSING_JOB : processed_by
 DETECTION_RESULT ||--o{ INCIDENT : creates
 INCIDENT ||--o{ INCIDENT_STATUS_HISTORY : transitions
 INCIDENT ||--o{ TRAFFIC_ANALYSIS : analyzed
 TRAFFIC_ANALYSIS ||--o{ TRAFFIC_SNAPSHOT : snapshots

 INCIDENT ||--o| EMERGENCY_REPORT : reported
 EMERGENCY_REPORT ||--o{ REPORT_REVISION : revised
 EMERGENCY_REPORT ||--o{ REVIEW_ACTION : reviewed
 TRAFFIC_SNAPSHOT o|--o| EMERGENCY_REPORT : snapshot_for
 EMERGENCY_REPORT ||--o{ SIMULATION_DELIVERY : delivery_runs
 SIMULATION_DELIVERY ||--o{ DELIVERY_ATTEMPT : attempts
 USER ||--o{ AUDIT_LOG : performs
 USER ||--o{ NOTIFICATION : receives
```
This diagram omits Camera and routing entities because they are outside MVP scope. Each MediaAsset has a direct Incident FK plus source and detection provenance. Multiple incident-specific metadata rows may reference one physical clip; deleting one row does not delete the file while another live row references it. The Incident–Report relation is zero-or-one Report per Incident; every Report requires exactly one Confirmed Incident. Report.IncidentId must be unique. Each delivery run is an explicit action, not an automatic consequence of reopening.

## 5. Integrity invariants
### Immutable AI output
DetectionResult stores original engine output. Human corrections/annotations are separate. Preserve model/version/provenance when available. Never update original detection values from report editing.

### Incident history
Every transition appends previous status, new status, actor/system, timestamp, and reason/context where applicable. Status update and history insert should be atomic.

### Report edits
Operator Notes are the only editable report content in the MVP. Original AI data and all system-derived data (location, routes, vehicle count/classification, congestion, timestamps, and traffic snapshots) are read-only. Preserve note revisions with editor/time provenance.

### Traffic snapshot
Report references snapshot captured at report creation. Later analysis creates a new snapshot; it must not mutate the old one. Missing data stays explicit.

### Simulation delivery
Records must clearly indicate simulation mode, attempts, and outcomes. No record should imply a real emergency-service transmission. Automatic retry is capped at three total attempts, with a one-second wait after each failed attempt; the third failure is terminal and has no further automatic retry.

### Soft delete and media retention
Users are deactivated instead of deleted. Incident, DetectionResult, report revisions, delivery attempts, status history, and audit records are preserved and are not soft-deleted. Derived incident clips follow DEC-048: Draft-report clips are retained 30 days from the latest ReportRevision; clips for non-Draft reports remain while non-Draft; PendingReview clips remain while pending; FalseAlarm clips are retained 30 days after rejection; confirmed incidents without a report are retained until report creation or closure, then 30 days from the latest relevant event. Reopening suspends deletion eligibility; later closure or report revision establishes a new applicable date. Admin/Supervisor may soft-delete only eligible clips; allow restore before purge; after 30 soft-deleted days a background purge may remove the file while retaining metadata/hash. Audit purge failures and alert Admin after three consecutive failures; treat a missing file as already purged with an audit note. Original source files are governed separately by DEC-050: ask after processing, evidence extraction, and report generation reach the safe point; if declined, retain for a 30-day Draft grace period before eligible purge. Never purge a source before processing/evidence extraction completes. Backups are not rewritten; deleted/expired files age out through normal rotation.

### Separate lifecycle states
Incident, report, and delivery states are separate:
- Incident: `PendingReview`, `Confirmed`, `FalseAlarm`, `Closed`, `Reopened`. FalseAlarm is final and has no Report. Only Supervisor closes/reopens; reopening requires another review and may be followed by Supervisor closure. Preserve prior reports and delivery records; reopening creates no report/delivery automatically.
- Report: `Draft`, `Approved`. Reports exist only for Confirmed incidents. Supervisor approves and may cancel before delivery begins, returning the report to `Draft`; each approval/cancellation is a separate audit event tied to the relevant revision. Creating a new ReportRevision after approval returns the Report to `Draft`; a Supervisor must approve that revision before any subsequent delivery run. Preserve all prior revisions and approval events.
- Delivery: `NotStarted`, `Queued`, `InProgress`, `Succeeded`, `Failed`.
Each incident transition and each report/delivery action is recorded in its own history/audit record. Update the incident status and its history atomically.

### False Alarm reasons and JSONB boundary
Approved reasons: `NoCollisionVisible`, `DuplicateDetection`, `InsufficientOrObstructedVideo`, `Other`. `Other` requires a comment; comments for the other reasons are optional. Use JSONB only for immutable opaque original AI payload and opaque request/response diagnostics where required. Do not use JSONB for audit details. Store queryable model metadata, confidence values, and derived values in typed columns or normalized child rows.

## 6. Field-level physical planning baseline (not migration authorization)

Logical-to-physical terminology mapping (logical labels are explanatory only; decisions and schema constraints use the physical names):

| Logical label | Physical column | Context / note |
|---|---|---|
| `content_hash` | `video_assets.content_hash_sha256` | SHA-256 of uploaded source bytes |
| `user_id` | `video_assets.uploaded_by_user_id` | User who uploaded the source |
| `login_session_id` | `video_assets.login_session_id` | Login session scope |
| `start_sec` | `media_assets.source_start_ms` | Source-relative start; stored in milliseconds |
| `end_sec` | `media_assets.source_end_ms` | Source-relative end; stored in milliseconds |
| `kind` | `media_assets.media_kind` | Evidence kind |
| `hash` | `media_assets.content_hash_sha256` | SHA-256 of the derived media file |

`incident_id` and `video_asset_id` are physical column names as well as logical labels.

The field-level PostgreSQL design is approved for implementation planning only. The full table/column/type proposal and owner-confirmed amendments are in `pnd-004-physical-schema-review.md`. Key invariants: UUID keys; `snake_case`; UTC `timestamptz`; files outside PostgreSQL with relative keys and hashes; Guest is not a stored User; `media_assets.incident_id` directly references `incidents.id`; no `audit_logs.details jsonb`; successful initial-upload uniqueness is enforced on `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`, never on `processing_jobs`. Failed/incomplete uploads create no source row; linked reprocessing jobs remain allowed. Complete the PostgreSQL verification and other consistency checks below before final schema sign-off. No SQL or EF migration is authorized.

## 7. Index and integrity review
Also verify the approved unique source key `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` against successful-upload transaction semantics and confirm no such constraint is added to `processing_jobs`; test that retries and reprocessing remain valid. Verify each `media_assets.incident_id` is immutable after creation; the row's `video_asset_id` and `detection_result_id` belong to the same processing chain and match evidence listed for that exact candidate; shared physical files are not deleted while any live metadata row references them; unassociated source-level evidence is excluded from reports. Also verify: selected traffic snapshot belongs to the report's incident; retry chain points to the same VideoAsset, increments attempt number, has no cycles, and stops at three total attempts; approval and delivery reference the exact currently approved ReportRevision; and coordinates are paired and range-checked.

## 8. Transactions and concurrency
Atomic boundaries: persist validated detection output + candidate Incident rows + their candidate-scoped `media_assets` rows atomically; update incident + append history; save report revision + return an approved report to Draft + audit; record Supervisor approval against a specific revision; record delivery attempt outcome; update media deletion/restoration state with audit. Use optimistic concurrency for Incident and Report; PostgreSQL `xmin` is preferred, with selected EF Core/Npgsql compatibility and conflict tests still required (PND-033).

## 9. Pending data policies
Remaining gates: PND-004 final consistency pass/PostgreSQL verification of the approved `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` unique constraint, successful-upload transaction, retry behavior, and incident-clip provenance; PND-009 provider terms/attribution/location permission and WebView2 validation; PND-014 performance thresholds; PND-015 Windows restore drill; PND-016 target-Windows password work-factor benchmark; PND-017 purge/restore and source-grace edge-case validation; PND-027 real-dataset/Windows format matrix; PND-031 versioned Python contract and process-level code propagation; PND-036 user-cancel mechanics and safe orphan ownership; PND-033 `xmin` compatibility; PND-034 packaging; PND-035 accessibility/localization; PND-018 central deployment; PND-019 Unit of Work.

## 10. Physical schema approval checklist
- [x] MVP entity boundaries and field-level planning baseline recorded
- [x] Primary/foreign keys and approved cardinalities documented for planning
- [x] User deactivation and preservation of incident/AI/report/delivery/audit history
- [x] Camera excluded; clip/source retention policies documented separately
- [x] Fixed values use application constants; no configurable reason/role tables
- [x] JSONB limited to opaque AI payload and opaque request/response diagnostics; no audit-details JSONB
- [x] Deduplication enforcement location approved: successful `VideoAsset` source identity, not `ProcessingJob`
- [ ] PostgreSQL uniqueness, successful-upload transaction, and linked-retry behavior verified
- [x] Optimistic concurrency direction selected; provider compatibility test pending
- [x] Audit/history retention direction documented; exact typed audit context still gated
- [x] EF Core Code-First is the sole migration source; no migrations authorized yet
- [x] PND-004 planning baseline and remaining gates recorded in Decision Registry
