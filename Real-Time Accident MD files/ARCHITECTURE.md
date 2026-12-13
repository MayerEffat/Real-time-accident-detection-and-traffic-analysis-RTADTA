# System Architecture — v0.1
**Status:** Logical architecture baseline; implementation choices remain Pending where marked.

## 1. Goals
Keep business rules independent from UI technology; use WPF for the MVP while keeping Application contracts UI-independent; isolate Python AI processing; keep local-first/offline-capable core; process videos in background; preserve auditability and immutable AI results; leave a future path to central deployment without committing to it for MVP.

## 2. Logical layers
### Domain
Core business concepts and rules: Incident/lifecycle, Report/review, Traffic/route, value objects and invariants. No dependency on Application, Infrastructure, WPF, Avalonia, database, or provider SDKs.

### Application
Use cases: ingest video, start/monitor processing, create candidate incident, review/confirm/reject, prepare/revise report, create traffic snapshot, simulate delivery, query dashboard/audit. Depends on Domain; defines contracts required from Infrastructure; uses Result Pattern for expected failures; no UI-specific types.

### Infrastructure
Implements technical contracts: PostgreSQL/EF Core, repositories, application-managed media storage, Python CLI process adapter, persistent ProcessingJobs and WPF-hosted background worker, backup/restore orchestration, logging/audit, and selected provider adapters. Does not own business policy.

### Presentation
WPF desktop application for the MVP. Views and view models call UI-independent Application contracts/use cases. No duplicated business rules; no direct DB/Python calls from UI handlers. Avalonia is not an MVP deliverable.

## 3. Logical component diagram
```mermaid
flowchart TB
 subgraph Presentation
  WPF[WPF Desktop UI]
 end
 subgraph SharedCore[Shared .NET Core]
  APP[Application Use Cases]
  DOM[Domain Model]
  PORTS[Application Contracts]
 end
 subgraph Infrastructure
  DB[PostgreSQL + EF Core]
  MEDIA[Media Storage]
  WORKER[Background Processing]
  ADAPTER[Python Engine Adapter]
  LOG[Structured Logging / Audit]
 end
 PY[Local Python AI Process]
 WPF --> APP
 APP --> DOM
 APP --> PORTS
 DB --> PORTS
 MEDIA --> PORTS
 WORKER --> PORTS
 ADAPTER --> PORTS
 ADAPTER <--> PY
 LOG --> PORTS
```
Logical only. The MVP uses direct Application Services; no local ASP.NET Core API host is selected.

## 4. Proposed monorepo layout
```text
AccidentDetection/
  docs/ (project documentation; see README)
  src/
    AccidentDetection.Domain/
    AccidentDetection.Application/
    AccidentDetection.Infrastructure/
    AccidentDetection.Shared/
    AccidentDetection.Presentation.Wpf/
  ai/python-engine/
  database/migrations/
  database/scripts/
  tests/
    AccidentDetection.UnitTests/
    AccidentDetection.IntegrationTests/
    AccidentDetection.UiTests/
```
This is a proposed structure, not a mandate to create empty projects or final namespaces.

## 5. Dependency rules
Allowed: WPF Presentation → UI-independent Application contracts; Application → Domain; Infrastructure → Application contracts and Domain as needed; composition root wires implementations. Forbidden: Domain → Infrastructure/Presentation; Application → WPF; UI event handlers directly query DB or invoke Python shell commands; provider SDKs in Domain/Application.

## 6. Dependency Injection
Composition root registers DbContext/repositories, use cases, media storage, Python adapter, background services, logging/audit, and authorization. Exact host project and lifetimes are Pending.

## 7. Python integration
Approved direction: separate local process invoked through CLI. Each job uses separate request/response JSON files containing JobId; stdout/stderr are reserved for logs. .NET validates and persists the response, creates each candidate Incident, then creates `media_assets` rows from only that candidate's own evidence list; unassigned evidence remains in immutable source/result context, creates no `media_assets` row, and is excluded from reports (DEC-057). Retry classification is approved in DEC-059; PND-031 remains for the exact versioned JSON contract, model identity/version, response validation, and engine-owner conformance. PND-036 remains for user-cancel mechanics and safe orphan ownership detection. Runtime/model distribution is PND-034. Enforce same-session upload uniqueness only on `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` (DEC-052); linked processing retries are separate `processing_jobs` rows using `previous_job_id` (DEC-053/059).

## 8. Background processing
Required responsibilities: media ingestion/validation, AI processing, incident-linked traffic analysis, simulation retries, notifications. The WPF-hosted worker stops claiming jobs on graceful shutdown and cooperatively cancels active jobs with a five-second deadline; acknowledged cancellation becomes `Cancelled`. A crash or graceful-shutdown deadline expiry leaves the job `Processing` until next-start recovery marks orphaned jobs `Interrupted`; queued jobs stay `Queued` and resume automatically (DEC-058). Manual Retry only: codes 4–7 and `Interrupted` are retryable, codes 1–3 and `Cancelled` are not; max three total runs, each retry a new linked row using `previous_job_id`, with attempt X of 3 and prior failure reason shown (DEC-059). Any user or graceful app-shutdown cancellation takes precedence over engine exit code 6 and is never retryable. Initial-upload uniqueness is only `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` (DEC-052), never a `processing_jobs` uniqueness rule. Failed/incomplete uploads create no source row and may be retried. Verify exact schema/provider behavior before migrations. UI must remain responsive. Notification persistence and 15-second in-app polling are approved (DEC-056); no SignalR or OS toasts.

## 9. Hosting decision gate
**Approved for MVP:** direct in-process Application Services behind UI-independent contracts. Do not host a local ASP.NET Core API for the MVP. Reconsider only if a later approved requirement introduces another client or a needed process/security boundary.

## 10. Persistence
PostgreSQL, EF Core Code-First as the sole migration source, SQL generated from migrations, Repository Pattern, Unit of Work Pending, user deactivation, preserved business/audit history, immutable AI output, and report-time traffic snapshots. The field-level PND-004 baseline is approved for implementation planning, not migration execution. No SQL/EF migration until final consistency review, PostgreSQL uniqueness verification, and explicit sign-off. See `DATABASE_DESIGN.md` and `pnd-004-physical-schema-review.md`.

## 11. Security
Authentication/authorization at Application boundaries; stored fixed roles are Operator/Supervisor/Admin; Guest is non-persisted Demo-only; approved Operator/Supervisor workflow rules; Admin-only technical views; 30-minute inactivity timeout and 15-minute lockout after 5 consecutive failures; structured audit. Use ASP.NET Core `PasswordHasher` (PBKDF2), Windows DPAPI for local secrets, and NTFS permissions for media/backup folders (DEC-055). Benchmark the password work factor on target Windows and treat desktop provider keys as extractable; protect exposure with provider restrictions/quotas (PND-016). Never log secrets or put audit details in JSONB.

## 12. Offline behavior
Core desktop workflow should function locally. The standalone user-location map is an MVP capability only if MapLibre/WebView2 and provider tests pass on target Windows (DEC-049); provider selection/terms/attribution/location permission remain gated (PND-009). No incident plotting, routing, or route scoring in MVP. External map services may require internet and must show explicit unavailable/offline states. Never fabricate cached/live or incident-location values. Central deployment is possible future evolution, not MVP commitment.

## 13. Errors and observability
Expected business/validation failures: Result Pattern. Unexpected exceptions: global handling. Standard traceable error codes, structured logs, correlation IDs where available. User messages must not expose stack traces/secrets.

## 14. Testing
Domain unit tests; Application use-case/authorization tests; Infrastructure integration tests for PostgreSQL/media/Python; UI workflow tests; performance (FPS/latency/resources); security; AI held-out evaluation with no leakage.

## 15. Deployment
Windows 10/11; installer and portable options are desired (DEC-026), and the end-user machine must not require Visual Studio/Python development setup. Pending under PND-034: .NET self-contained choice, Python runtime/model packaging, installer technology, code signing/update, media/database locations, backup packaging.

## 16. Architecture decision checklist
- [x] Primary MVP UI selected (WPF)
- [x] Hosting selected (direct Application Services)
- [x] Python protocol family selected (CLI + JSON contract)
- [x] PostgreSQL-backed ProcessingJob + WPF-hosted background worker selected
- [ ] Unit of Work decision recorded
- [x] Security direction approved; target-Windows work-factor benchmark remains open
- [ ] Packaging approved
- [x] Bounded standalone map scope approved; WebView2/provider/location acceptance remains open; routing and incident plotting are excluded

## 17. Media and backup boundaries
Store original uploads and derived incident clips outside PostgreSQL with relative storage keys, hashes, and relational metadata. Write files atomically and treat a referenced file as immutable. Multiple incident-specific `media_assets` rows may reference one physical file; deletion of one metadata row must not delete the shared file while another live row references it, and purge must check for any live reference. Source retention (DEC-050) and derived-clip retention (DEC-048) are separate; do not purge a source before processing and evidence extraction finish. A backup operation establishes a fixed cutoff at start, captures a consistent database snapshot and a manifest of referenced media/hashes at that cutoff, then validates hashes; post-cutoff changes belong to a later backup. Daily local DB+media backup, 7 daily/4 weekly copies, Admin manual backup, RPO 24h, and RTO 4h are the approved policy (DEC-051). Operational acceptance requires a documented restore drill on target Windows with realistic data volume.
