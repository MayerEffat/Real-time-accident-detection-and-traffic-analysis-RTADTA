# Real-Time Accident Detection & Traffic Analysis
## Project Master Specification — v0.1
**Last updated:** 2026-12-03 | **Status:** Working baseline

## 1. Status vocabulary
- **Approved:** explicitly agreed; implement within its boundaries.
- **Pending:** unresolved; do not assume or implement a permanent choice.
- **Proposed:** candidate only, not approved.
- **Conflict:** conflicting instructions; stop affected work and request resolution.
- **Out of Scope:** excluded from the current baseline.

## 2. Product vision
A desktop Accident Detection & Monitoring System that analyzes recorded road-media files, identifies candidate incidents, supports human review, presents video-derived traffic conditions, and prepares a simulation-only emergency-response report. A bounded standalone map of the user's current location may be shown if target-Windows MapLibre/WebView2 validation passes; it does not plot incidents or provide routes. This is an **operator-assisted decision-support system**, not an autonomous emergency-dispatch system.

## 3. Goals
1. Recorded-video processing as the first MVP.
2. Candidate incident detection and operator review.
3. Immutable original AI results.
4. Restricted textual report editing.
5. Incident confirmation / False Alarm rejection and auditable status history.
6. Video-based traffic analysis and report-time traffic snapshots.
7. Conditional standalone user-location map; no MVP routes or route scores.
8. Simulation-only report delivery.
9. WPF as the primary MVP UI over a shared Application/Domain core; Application contracts remain UI-independent.
10. Local-first operation, with future central deployment possible.

## 4. Non-goals
- Real emergency-service dispatch or transmission.
- Autonomous incident approval.
- Operator editing of incident location, original AI output, or recommended route.
- Unsupported claims about injuries, severity, or emergency units.
- Assuming an external traffic feed, map provider, or routing provider.
- Treating recorded-video processing as proof of real-time performance.

## 5. MVP and later scope
**MVP:** desktop app, recorded image/video upload and processing, derived incident video-clip evidence, candidate incident review, confirmation/False Alarm, permitted text edits, incident-linked video traffic analysis where supported, report preparation, simulated delivery, audit history, dashboard, prepared Demo mode, and a standalone non-operational user-location map only if the target-Windows rendering gate passes. Camera entities/live feeds, incident plotting, routing, and route scoring are excluded.

**Conditional/later:** live camera/RTSP, external traffic sources, central deployment, web client, routing/route scoring, advanced analytics, and map/provider functionality beyond DEC-049's bounded standalone map.

## 6. Roles and workflow
Stored accounts have one fixed role: Operator, Supervisor, or Admin; Guest is a non-persisted, read-only Demo mode. Permissions are Application Policies, not editable database permission tables. Admin manages local accounts. Session timeout is 30 minutes; lockout is 15 minutes after 5 consecutive failed logins. Workflow: sign in → upload recorded media/demo asset → retry incomplete uploads as needed; successful-upload uniqueness is `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`, and a same-session duplicate opens the existing item → create persistent `ProcessingJob` → WPF worker invokes Python CLI → validate the immutable result → create each candidate Incident and its `MediaAsset` rows from only that candidate's evidence list, preserving unassigned evidence as source context excluded from reports → Operator reviews, adds Operator Notes, and confirms/rejects as False Alarm → create report only after confirmation → Supervisor approval → explicit simulated delivery. On graceful shutdown, stop claiming jobs and cooperatively cancel active work for up to five seconds; acknowledged cancellation becomes `Cancelled`. On timeout/crash, leave the job `Processing`; startup recovery marks orphaned work `Interrupted` while queued jobs resume automatically. Retry is manual only: codes 4–7 and `Interrupted` are retryable; codes 1–3 and `Cancelled` are not; at most two additional linked `ProcessingJob` rows, showing attempt X of 3 and the preceding failure reason. FalseAlarm incidents have no Report.

## 7. Review and report rules
**Operator may:** review evidence; edit Operator Notes only; confirm; reject as False Alarm using the approved reason catalogue; prepare a report only for a Confirmed Incident; initiate a delivery simulation only after Supervisor approval and by explicit action.

**Operator may not:** change original AI output or any system-derived data (including location, route recommendation/geometry, vehicle count, and traffic snapshot), unsupported facts, or trigger real dispatch. **Supervisor:** approves reports; may cancel approval before delivery begins and reopen a closed incident. Any new ReportRevision created after approval returns the report to Draft and requires fresh Supervisor approval before another delivery run; previous approval events remain preserved. See the approved state model in the UI/database documents.

Report fields may include incident type, severity, location, timestamp, vehicle count, response recommendation, priority, estimated injured persons (only if supportable), incident-time road status, derived video-clip evidence, and Operator Notes. MVP route fields remain `Unavailable`/not applicable; unsupported values display `Unavailable` or `Not assessed`; never guess. Guest is not a stored account or a source of operational writes/notifications.

## 8. AI and traffic principles
- Python AI engine is a separate local process initially.
- Recorded video is MVP input; live camera/RTSP is conditional/later.
- Original AI output is immutable; human notes/edits are stored separately.
- `TrafficAnalysis` belongs to an `Incident`, not directly to a `VideoAsset`; use recorded-media/incident-time analysis for MVP, with external sources future unless approved.
- A report retains the traffic snapshot captured at report creation; later refreshes must not rewrite it.
- Routing and route scoring are outside MVP; do not generate route candidates or scores.
- Do not infer injury count/severity without a validated, approved method.

## 9. Architecture baseline
Clean Architecture + modular design: Domain has no dependency on other application layers; Application depends on Domain; Infrastructure implements contracts defined by Application; WPF Presentation depends on UI-independent Application contracts. Dependency Injection and Repository Pattern are approved. Unit of Work is **Pending**. WPF is the primary MVP UI. Direct Application Services are selected; no local ASP.NET Core API host is part of the MVP. A PostgreSQL-backed ProcessingJob record and WPF-hosted background worker are approved. Python is a separate local CLI process using per-job request/response JSON files with JobId; stdout/stderr are logs. Local-first; future central deployment is possible, not committed.

## 10. Database baseline
PostgreSQL; EF Core Code-First is the sole migration source, with SQL scripts generated from migrations. The field-level physical baseline is approved for implementation planning under PND-004; no SQL/EF migration is authorized until final consistency review, PostgreSQL verification, and explicit sign-off. Use relational typed fields; JSONB is limited to opaque original AI output and opaque request/response diagnostics where needed, never audit details. Guest is non-persisted. Enforce successful-upload uniqueness only on `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`; failed/incomplete uploads create no source row and may be retried. Reprocessing uses new linked `processing_jobs` rows and is not constrained by source deduplication. Each Python candidate owns its evidence list; at candidate creation .NET creates incident-specific `media_assets` rows with immutable `media_assets.incident_id`, source/result provenance, and only that candidate's evidence. Unassigned evidence remains source-level context in the immutable result linked to the source, creates no `media_assets` row, and is excluded from reports. Multiple incident rows may reference one physical file; a row deletion does not delete a file while any other live row references it. See the logical-to-physical mapping in `DATABASE_DESIGN.md` §6. TrafficAnalysis belongs to Incident; report snapshots are immutable. Each Incident has zero or one Report; only Confirmed incidents may have one, with unique Report.IncidentId. Reports have append-only revisions, revision-specific approvals, and explicit delivery runs. A post-approval revision resets the Report to Draft and requires fresh Supervisor approval. Reopening creates no report/delivery automatically. Preserve business/audit history; derived clips and source uploads follow separate DEC-048/050 policies. See `DATABASE_DESIGN.md` and `pnd-004-physical-schema-review.md`.

## 11. UI baseline
Desktop, English UI, fixed sidebar, Dark/Light themes; WPF is the MVP UI. The window is resizable/maximizable; minimum dimensions follow prototyping. Store timestamps in UTC and display device-local time. Dashboard has no default date filter and offers an optional range filter. Notifications persist in PostgreSQL and follow DEC-056's 15-second in-app polling. Guest is a non-persisted read-only Demo mode. Confidence scores and technical logs are Admin-only. The bounded standalone map is conditional on target-Windows validation; the approved MVP screen set and deferred screens are in `UI_UX_SPECIFICATION.md`.

## 12. Security, audit, reliability
Stored roles are Operator/Supervisor/Admin; Guest is a non-persisted, read-only Demo mode. Session timeout is 30 minutes; lockout is 15 minutes after 5 consecutive failed logins. Audit login, review, approval, report edit, delivery, and media lifecycle actions. Expected failures use Result Pattern; unexpected failures use global handling; structured logging and traceable errors. Use ASP.NET Core `PasswordHasher` (PBKDF2), DPAPI for local secrets, and NTFS permissions for media/backup folders; target-Windows work-factor benchmark remains pending. Daily DB+media backups retain 7 daily/4 weekly copies with RPO 24h/RTO 4h; fixed cutoff, snapshot, manifest, and hash validation are required. A real Windows restore drill is required before operational acceptance. Local core works offline; map/provider services may require internet and explicit unavailable states.

## 13. Testing and quality
Required: unit, integration, UI, performance, security, AI evaluation. AI evaluation must use held-out test data and prevent leakage. Measure FPS, latency, and resource usage. Metric priority: Recall, latency, F1, Precision, FPR, FNR. Thresholds and benchmark hardware are **Pending**.

## 14. Deployment
Windows 10/11; installer + portable option. Target machine must not require Visual Studio or a Python development environment. Packaging, Python runtime bundling, update strategy, and signing are **Pending**.

## 15. Engineering and Git
Branches: `main`, `develop`, feature branches; PR + review. PascalCase types/methods; camelCase locals/parameters; interfaces start with `I`; organize by business capability. XML docs for public APIs/important services. Document complex algorithms, not obvious code.

## 16. Open decision gates
Remaining gates: PND-004 final consistency pass and PostgreSQL verification of the approved `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` constraint, candidate-specific `media_assets.incident_id` provenance, shared-file purge safety, and job lifecycle. The supplied PostgreSQL report does not verify the approved dedup target: T1/T2 used a partial index on `fixture_processing_job`. No SQL/EF migrations until explicit final sign-off. PND-009 provider terms/attribution/location permission and MapLibre/WebView2 target-Windows acceptance; PND-014 performance thresholds/hardware; PND-015 realistic-volume Windows restore drill; PND-016 password work-factor benchmark; PND-017 purge/restore and source-grace edge-case validation; PND-018 central deployment scope; PND-019 Unit of Work; PND-027 real-dataset and clean Windows 10/11 intake matrix; PND-031 versioned Python contract/model/response validation and process-level error mapping; PND-036 user-cancel mechanics and safe orphan ownership detection; PND-033 `xmin` compatibility test; PND-034 packaging/runtime; PND-035 accessibility/localization; minimum window dimensions and visual review after WPF prototyping. Approved policies are recorded in DEC-046 and DEC-048–059; they do not imply test/implementation completion. Routing and scoring are out of MVP.

## 17. Change control
Any change to an approved decision must include rationale and impact on requirements/design/database/UI/tests, be approved by the decision authority, be added to `DECISION_REGISTRY.md`, and update affected documents. An unrecorded chat suggestion is not an approved decision.
