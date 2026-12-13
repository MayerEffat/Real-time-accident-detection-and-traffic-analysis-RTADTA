# AI Agent Rules — Mandatory Instructions (v0.1)
Applies to coding, documentation, database, UI, and AI/ML agents.

## 1. Source of truth
Read `PROJECT_MASTER_SPECIFICATION.md`, `DECISION_REGISTRY.md`, and the task-specific document before changing anything. If sources conflict, do not choose one silently: record the conflict and stop affected work. Approved = implement within boundaries; Pending = do not decide; Proposed = candidate only; Conflict = stop; Out of Scope = do not implement without formal change.

## 2. Non-negotiable rules
1. Operator-assisted decision support, not autonomous dispatch.
2. Delivery is simulation only. Never call real emergency-service endpoints.
3. Recorded video is MVP input; do not silently make RTSP a requirement.
4. Supervisor report approval is required before simulation delivery; Operator may start simulation only after approval.
5. Operator edits permitted text fields only.
6. Operator cannot alter location, route recommendation/geometry, or original AI output.
7. False Alarm rejection requires predefined reason; comment is optional.
8. Original AI output is immutable; store human notes/revisions separately.
9. Never infer unsupported injuries, severity, emergency units, or facts.
10. Unsupported data must be shown as Unavailable/Not assessed.
11. Later traffic refresh must not rewrite report-time snapshot.

## 3. Never invent pending decisions
Do not decide or implement without approval: Python CLI schema/version/model/response conformance (PND-031); user-cancel mechanics and safe orphan ownership detection (PND-036); runtime/model packaging (PND-034); central deployment (PND-018); Unit of Work (PND-019); performance targets/hardware (PND-014); final map provider/terms/attribution/location permission and target-Windows rendering acceptance (PND-009); real-dataset/clean-Windows media validation (PND-027); formal accessibility target/additional localization (PND-035); and final migration authorization under PND-004. The retry exit-code policy and shutdown lifecycle are approved in DEC-058/059. Approved policies include manual processing retry (DEC-053), source-upload deduplication (DEC-052), optimistic concurrency with `xmin` preferred but compatibility testing pending (DEC-054), backup/security/notification/media and job-lifecycle policies (DEC-048–059), and the 100 MiB intake policy (DEC-046). The PND-004 field-level baseline is for implementation planning only: no SQL/EF migrations until consistency review, PostgreSQL verification, and explicit final sign-off. When blocked, state what is missing, why it matters, options/trade-offs labelled Proposed, and a safe non-committal boundary.

## 4. Architecture
- Domain depends on no other application layer.
- Application depends on Domain.
- Infrastructure implements Application-defined contracts.
- Presentation calls Application; business rules do not live in UI.
- Use DI and Repository Pattern. Do not add Unit of Work without approval.
- Keep WPF Presentation separate from UI-independent Application contracts; do not duplicate business logic.
- Background work must not block UI; use the approved PostgreSQL-backed ProcessingJob and WPF-hosted worker. Do not add SignalR by assumption.
- Keep provider-specific SDKs behind adapters.

## 5. Database
- PostgreSQL; EF Core Code-First is the sole migration source; generate SQL scripts from migrations.
- Stored User roles are fixed (`Operator`, `Supervisor`, `Admin`); Guest is non-persisted Demo-only; do not create dynamic RolePermission tables.
- Persist notifications and ProcessingJobs. Store source media and derived clips externally in an application-managed directory. Admin/Supervisor may soft-delete only eligible derived clips under DEC-048; original source retention/purge is separate under DEC-050. Never delete business/audit history.
- WPF is the MVP client; persistence remains independent of presentation.
- Deactivate users; preserve incidents, AI results, report revisions, delivery attempts, status history, and audit history.
- Record every incident status transition.
- Preserve AI results as immutable. Store media externally and persist reference/metadata.
- Preserve report-time traffic snapshots. Use FK/constraints for integrity.
- PND-004 field-level schema is approved for implementation planning only. Do not create SQL/EF migrations until the final consistency pass, PostgreSQL verification against the correct target, and explicit final sign-off. `media_assets.incident_id` is required by DEC-057; do not add `audit_logs.details jsonb`; preserve the JSONB boundary in DEC-031.
- Enforce successful-source uniqueness only on `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`. Failed/incomplete uploads create no source row and may be retried. Do not add this deduplication constraint to `processing_jobs`; linked reprocessing jobs remain allowed (DEC-052). The supplied report T1/T2 used `fixture_processing_job` and does not verify the approved unique target. Verify PostgreSQL/provider behavior under PND-004.
- At candidate creation, map only that Python candidate's evidence list to rows with immutable `media_assets.incident_id`; do not reassign evidence between incidents. Unassigned evidence remains immutable source/result context, creates no `media_assets` row, and is excluded from reports. Metadata-row deletion never deletes a shared file with another live reference; check live references before purge (DEC-057).
- On app shutdown, stop claiming jobs; cooperative cancellation has a five-second deadline. Acknowledged app-shutdown cancellation becomes `Cancelled`; crash/deadline expiry stays `Processing` until startup recovery marks the orphan `Interrupted`; preserve and resume `Queued` rows (DEC-058).
- Manual retry only: codes 4–7 and `Interrupted` retry; codes 1–3 and `Cancelled` do not. Any user or graceful app-shutdown cancellation takes precedence over engine code 6. Cap at three runs; retries use a new `processing_jobs` row with `previous_job_id`; show attempt X of 3 and prior failure reason (DEC-059).
- Never store plaintext passwords or secrets.

## 6. AI and traffic
Approved directions: separate local process invoked through CLI using per-job request/response JSON files containing JobId; stdout/stderr are logs; keep .NET integration behind an adapter. Exact JSON schema and process failure semantics are pending. Never claim accuracy without evaluation evidence. Use held-out data and prevent leakage. Report Recall, latency, F1, Precision, FPR, FNR in that order; measure FPS, end-to-end latency, and resource use. Keep source media, raw model output, system-derived data, and Operator Notes distinguishable. Do not fabricate route distance, duration, congestion, or live status.

## 7. Report and workflow
Operator confirms or rejects. False Alarm requires the approved reason catalogue and is final; it has no Report. A Confirmed Incident may have one Report; every Report belongs to one Confirmed Incident and IncidentId is unique. Only Operator Notes are editable. Original AI data and all system-derived data are read-only. Supervisor approves reports and may cancel before delivery, returning report to Draft with an audit event. Creating a new ReportRevision after approval also returns the report to Draft and requires fresh Supervisor approval before a subsequent delivery run; retain prior revision-specific approval events. Operator starts each simulation run only after approval and by explicit action. Preserve revisions, approval history, and previous delivery runs across reopen. Each delivery run has at most three attempts, with one-second waits after failures; third failure is terminal. Supervisor may reopen a Closed incident for another review and close it again afterward; reopening creates no report or delivery automatically.

## 8. UI
English, fixed sidebar, Dark/Light, desktop-first/resizable/maximizable. WPF is the MVP UI. Confidence/technical logs Admin-only. Guest is non-persisted read-only Demo mode; demo data is visibly labelled. The standalone user-location map is conditional on target-Windows MapLibre/WebView2 validation; no incident plotting or routing. Store UTC/display device-local time; Dashboard has optional range filter and no default date filter. Poll persisted unread notifications every 15 seconds while the app runs; refresh on return to active and after local actions; stop at logout/exit; no OS toasts or SignalR. Include loading, empty, error, offline, unavailable, partial/stale, and permission-denied states. Hiding a button is not authorization; enforce at Application boundary.

## 9. Security and engineering
Audit login, review, approval, report edit, delivery. Structured logs and traceable errors. Result Pattern for expected failures; global handling for unexpected failures. Never log secrets/tokens/passwords. PascalCase types/methods; camelCase locals/parameters; interfaces begin `I`. Organize by business capability. XML docs for public APIs/important services. Comment complex algorithms, not obvious code. Use async I/O; do not block UI thread. Explain new dependencies and compatibility.

## 10. Git
Use `main`, `develop`, feature branches; PR + review. Do not commit secrets, local DB files, generated media, or build output. Include requirement IDs in PRs. Do not overwrite teammates' work without coordination.

## 11. Required workflow
Before coding: read docs, identify requirement IDs and decisions, list blockers, affected files, and tests. During coding: smallest coherent change, preserve contracts, add tests, update docs, stop on conflict. Before completion: build, run tests, inspect diff, scan for secrets, update traceability with evidence.

## 12. Completion report
```text
Task:
Requirement IDs:
Decision IDs:
Files changed:
Implementation summary:
Tests and results:
Build result:
Security/data-integrity notes:
Known limitations:
Pending decisions:
Docs updated:
PR/commit:
```

## 13. Stop conditions
Stop if documents conflict; a pending decision blocks correctness; a change enables real dispatch; AI output/location/route becomes editable; unsupported injury/severity claims are required; a migration locks unapproved schema; provider terms/licensing are unclear; or accuracy/performance claims lack evidence. Default: preserve data, expose uncertainty, never fabricate, request explicit decisions.
