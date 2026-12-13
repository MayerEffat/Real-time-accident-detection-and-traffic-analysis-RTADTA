# Project Design Decisions

**Project:** Real-Time Accident Detection and Traffic Analysis  
**Purpose:** Record the decisions agreed during the project discussion as a reference for continued design.  
**Status:** Decisions approved by the project owner for the current design discussion. This document does not constitute final approval of the physical database schema or migrations.

> This is a new, standalone file. It does not replace or modify any previous project document. Transfer these decisions to the decision registry and related documents after formal review.

## 1. Relationship Between Traffic Analysis and Incident

**Decision:** `TrafficAnalysis` belongs to an `Incident`, not to a `VideoAsset`.

**Rationale:** The purpose of traffic analysis is to determine road conditions around the time an accident is detected so that appropriate precautions can be taken. The analysis is therefore associated with the incident that triggered it, while preserving the analysis time and the data available then.

## 2. `VideoAsset`, `MediaAsset`, and Evidence Relationship

**Decision:**

- `VideoAsset` represents the uploaded source file, its metadata, and its storage location.
- `MediaAsset` represents an item derived from a source, such as a video frame or short clip, with its timestamp, reference, and creation details.
- The original video file is not stored as a `MediaAsset`, and its data is not duplicated there.
- In the MVP, an incident is linked to its `DetectionResult`. This relationship is sufficient to represent the incident's connection to AI output and the evidence used during its review. No separate direct relationship from `Incident` to each `MediaAsset` will be added to this design.

## 3. Cameras and Video Sources

**Decision:** `Camera` is not required for file upload or processing in the MVP, and no default camera record is created for uploaded files.

The primary input for the first release is recorded images or videos. Connecting the system to live road cameras remains a possible future enhancement; the MVP design should not prevent adding that source later.

The video source is optional when reliable source information is available. When no live camera is present, the system should display a map of the area around the user's/session's location as a visually engaging feature that can evolve to support live camera integration. The project's map design and experience should be its own, while an external provider may supply map or coordinate data. Provider, licensing, and location-source details must be decided before implementation.

## 4. Interrupted Processing Job Retries — PND-032

**Decision:** The system does not automatically restart an interrupted job when the application starts. After restart, the job is shown as `Interrupted` and becomes eligible for retry through an explicit user action.

The approved limit is two additional attempts after the first attempt. Attempts and failure reasons are retained. Once the limit is reached, the user must address the cause before another retry.

## 5. Preventing Duplicate Incidents on Reprocessing — PND-028

**Decision:** The same video must not create duplicate incidents when it is reprocessed within the same user session, so repeated processing does not create duplicate incidents or change the session's result. Reprocessing may be allowed in a new session or by another user.

Duplicate prevention should be implemented at the session/request level using the simplest practical MVP mechanism. Complex matching based on location, time windows, or automatic incident merging is not required. The precise session definition and idempotency key will be specified during detailed design.

## 6. Location, Maps, and Map Provider — PND-009 to PND-011

**Decision:** External APIs may provide map data, geocoding, and routing data. The map presentation and visual experience are owned by the project and must be distinct and engaging; a provider's map interface must not be displayed unchanged as the primary experience.

**Approved approach:** Use MapLibre GL as the map renderer, with an OpenStreetMap-based provider (for example, Geoapify) for tiles, geocoding, and routing. Use a customized map style, markers, and interactions. Retain all attribution required by the data and tile providers.

**Provider constraint:** Provider embeds and providers that require their own map UI (for example, Google Maps data displayed only on a Google map) must not be used as the primary solution. Provider-specific integration must remain replaceable, and core database entities must not depend on a particular provider.

The map may show the user's available current location when opening a session or an incident location when available. If a location cannot be determined, show a clear unavailable state; do not invent a location. This map capability is intended to be available in the MVP independently of live road cameras.

**Routing and route scoring — PND-010 and PND-011:** Route recommendations and route scores are outside the MVP scope. Any route or traffic-route demonstration in the MVP must be clearly labeled as illustrative/simulated and must not be presented as a real operational recommendation. A future operational routing feature may use live camera data and other approved sources after those integrations and scoring rules are designed and approved. Do not represent a simulated route as live camera-derived data.

## 7. File Formats, Size, and Duration Limits — PND-027

**Decision:** Accept image and video files up to **100 MB**. The 100 MB limit is a conservative maximum; typical files are expected to be substantially smaller.

**Supported video containers:** MP4, MOV, MKV, AVI, and WebM, provided the installed FFmpeg build can decode the contained codec. The tested codecs include H.264, HEVC, MPEG-4, VP8, VP9, AV1, and Theora. FLV, WMV, MPG, and OGG/OGV also decoded and normalized in the test corpus; they may be accepted as extended formats if supported by the final intake implementation.

**Supported image formats:** JPG, PNG, and WebP as the primary formats. BMP, TIFF, and GIF were also decoded and normalized successfully and may be enabled where needed.

**Duration behavior:** Videos from **1 second through 120 seconds** are within the intended acceptance range. Videos under 60 seconds are accepted; a non-blocking warning may indicate that shorter clips provide less context. Videos longer than 120 seconds are not automatically rejected; they require segmentation into windows no longer than 120 seconds or operator selection of a time range before analysis. The exact segmentation workflow remains to be specified.

**Required intake checks:** enforce the 100 MB file-size limit before processing; identify the actual content rather than trusting the extension; and perform a verification decode with error detection. Corrupt or unidentifiable files are rejected with a clear message. The original uploaded file is not modified. Internal normalization to MP4 (H.264 + AAC, up to 1080p) for video and WebP for images succeeded on the tested corpus, but the final normalization requirement should be confirmed against the target application environment.

**Evidence and limitations:** The attached test report describes 52 test files (24 videos and 28 images): full decoding passed for 51/52, with the intentionally truncated file correctly failing an error-sensitive decode; normalization succeeded for 50/50 files submitted to normalization. A 105 MB padded test file decoded successfully, confirming that the size limit must be enforced as a separate file-size check. The test corpus is not the project’s actual dataset, and timings were measured in a Linux VM rather than the target Windows hardware. Therefore, codec support and performance must be confirmed on the deployment build and actual project files before implementation sign-off. The supplied draft report labels the proposal as not yet approved; this document records the project owner’s requested acceptance policy, while real-dataset and target-hardware validation remain open.
## 8. Concurrent Updates to Incidents and Reports — PND-033

**Decision:** Use a simple safeguard against losing updates when multiple users edit the same record. If a user saves after the data they were working on has changed, notify them that a newer update exists and require them to reload before saving.

Status changes, status history, and audit records must be saved as one unit. Choose the simplest implementation compatible with the database and EF Core, without adding synchronization complexity beyond the MVP's needs.

## 9. Passwords, Encryption, Secrets, and Notifications — PND-016 and PND-021

**Decisions and principles:**

- Store passwords using a dedicated, secure password-hashing algorithm with a unique salt per password. Never store plaintext passwords or reversibly encrypted passwords.
- Do not store secrets or passwords in the repository or logs. Use the simplest secure store available and appropriate for a local Windows application.
- Apply the basic security measures the project needs without adding encryption or key-management complexity that does not fit the MVP. Details for protecting media files and backups should be set according to the delivery environment.
- Keep notifications persisted in PostgreSQL. Refresh the UI using a simple local mechanism while the application is running, and update it immediately after actions performed by the application. SignalR or network notification infrastructure is not needed for the MVP.

## 10. Fixed System Values

**Decision:** Represent most predefined values as fixed application values rather than as reference tables that users can manage.

This includes roles, statuses, False Alarm rejection reasons, and other values that users are not expected to manage during operation. Enforce allowed values in application logic; database constraints may also enforce them after the physical design is approved. Use reference tables only if a genuine need arises to manage values without a new release.

## 11. Media Retention, Deletion, Backups, and Recovery — PND-015 and PND-017

**Decision:** The media retained for incident evidence consists of captured incident images/snapshots, not the original uploaded source video or image files. The authorized roles for media deletion are **Admin** and **Supervisor**. Deletion is a **soft delete**: the media record is marked deleted and retained according to the applicable retention policy rather than being immediately and irreversibly removed.

For incident snapshots associated with a report in `Draft` status, retain the snapshots for **30 days**; after that period they may be soft-deleted. If the report is not in `Draft` status, retain its incident snapshots. The exact event from which the 30-day period is counted, and the retention/deletion treatment for incidents that have no report, must be specified in implementation policy. Soft-deleted media cleanup and any eventual physical purge must respect audit and recovery needs.

**Still pending:** backup schedule and retention, recovery point objective (RPO), recovery time objective (RTO), backup coverage for database and retained snapshots, and the exact physical purge process. No backup frequency or recovery target is established by this decision.
## 12. Items Not Settled by This Document

These decisions do not settle the following details, which remain to be completed before the relevant implementation:

- Map provider and API, its terms and licensing, how the user's location is obtained, and how the UI obtains permission to use it.
- Sources of live traffic data or the method for calculating road conditions around an incident.
- Final image/video formats and testing in the project environment, including behavior for files outside the target duration.
- Media retention period, authorized deletion policy, backup schedule, and recovery targets.
- Python contract details, response validation, errors, timeouts, and cancellation.
- Final field types, constraints, indexes, keys, and migration plan under PND-004.

**Implementation rule:** Do not create final SQL or migrations until the physical design has been reviewed and approved under PND-004. This document records only the decisions above and does not automatically close the other pending decisions.



## 13. Review of Consolidated Pending-Decision Proposals

This section reviews `pending-points-decision-draft.md` and the accompanying user-provided solution text. “Approved” below means approved as a project direction in this discussion. It does not authorize physical schema, SQL, migrations, or provider-specific implementation where those remain gated.

### Approvals

- **PND-004 — migration workflow only:** Approve `DATABASE_DESIGN.md` §6 as a review starting point, subject to review against §10. EF Core Code-First migrations are the source of truth; SQL scripts are generated from migrations, not maintained as a second hand-written schema. The physical schema itself remains unapproved until its review is complete.
- **PND-009 — map direction and location separation:** Approve MapLibre as the intended renderer and an OSM-based provider direction (Geoapify is a candidate), behind a replaceable provider adapter. The map's current location is independent of incident location. Incident location comes from recorded-video/camera metadata only when available. Provider selection remains conditional on a practical test, licensing/terms review, and secure key handling.
- **PND-010/011 — routing and scoring:** Approve deferring operational routing and route scoring from the MVP. Routing returns `Unavailable`; any demo route must be explicitly labeled “Simulated — illustrative only.” No score is defined.
- **Road status at incident time:** Approve using the recorded video and incident-time `TrafficAnalysis` as the MVP source, with values preserved in the report-time snapshot. Unsupported values remain `Unavailable`; thresholds must come from labeled clips rather than invented values.
- **PND-015 — backup policy:** Approve a daily local backup to a configurable folder, retaining 7 daily and 4 weekly copies, plus a manual Admin backup action. Approve proposed targets RPO 24 hours and RTO 4 hours, with one documented restore drill before acceptance. Backup files and media require access controls.
- **PND-017 — media retention policy (formal change):** Approve incident evidence clips/snapshots as retained media; Admin and Supervisor may soft-delete them. For Draft reports, the 30-day clock starts from the latest `ReportRevision`. PendingReview evidence is retained while under review; FalseAlarm evidence is retained for 30 days from rejection; Confirmed incidents without a report are retained until report creation or incident closure, then 30 days after closure. Soft deletion hides the media immediately; a background purge may physically delete the file after a further 30 days, recording the purge in `AuditLog`; metadata and hash remain. Backups are not rewritten retroactively and expire through normal backup rotation.
- **PND-027 — intake policy:** Approve core video containers MP4, MOV, MKV, AVI, WebM, with codec support validated by FFmpeg; extended FLV, WMV, MPG may be accepted through normalization. Accept images in the tested formats recorded in §7. Enforce 100 MB before processing. Accept video from 1 to 120 seconds; under 60 seconds is accepted with a non-blocking advisory; over 120 seconds requires operator time-range selection. Validate actual content, not just extension, then perform error-sensitive decode. Run the matrix on clean Windows 10/11 and inventory the real project dataset before implementation sign-off.
- **PND-028 — duplicate prevention:** Approve one login session as the scope (login until logout or the existing 30-minute inactivity timeout). Use SHA-256 content hash + user + session identifier for a single indexed duplicate lookup. Re-uploading the same file in the same session opens the existing result; reprocessing across sessions is allowed. No fuzzy matching in MVP.
- **PND-032 — retry behavior:** Approve manual retry for Interrupted jobs and transient failures only, at most two additional attempts. Deterministic input/validation failures are not retryable. Each retry creates a new `ProcessingJob` linked to the previous job; preserve failure reasons and show attempt count.
- **PND-033 — concurrency behavior:** Approve optimistic concurrency for Incident and Report. A stale save is rejected with a reload message. PostgreSQL `xmin` is the preferred simple EF Core/Npgsql implementation, subject to confirming provider support in the selected version; no custom version table is needed.
- **PND-016 — local security direction:** Approve ASP.NET Core's built-in password hasher (PBKDF2) and Windows DPAPI protection for local application secrets. Protect media and backup folders with Windows NTFS permissions. Document that local folder permissions are the MVP protection boundary.
- **PND-021 — notifications:** Approve polling the current user's unread notifications every 15 seconds while the UI is active, plus immediate local refresh after actions performed by the application. Do not use SignalR.
- **Map presentation settings:** Approve one project-owned `map-style.json` and a consistent incident marker. The map's current-location center is independent from incident location. Use current location when available; otherwise Cairo at 30.0444, 31.2357, zoom 11 only as a clearly labeled demo default, never as an incident location.
- **Long videos:** Approve operator time-range selection before analysis for videos longer than 120 seconds. Defer automatic overlapping segmentation and cross-window matching.

### Conflicts and rejected details

1. **PND-017 conflicts with DEC-016 and DEC-038.** DEC-016 currently requires preservation of incident/AI/report/delivery/audit history without soft deletion; DEC-038 says Supervisor manual video deletion is not supported in MVP. The approved policy above is a deliberate change: it applies to incident evidence media, not preserved business/audit records or source uploads. Record the conflict resolution and amend DEC-016/DEC-038 in the official registry before implementation. The original source upload is not covered by this media-deletion permission.
2. **Interactive map scope conflicts with DEC-041 and FR-051 if treated as an MVP commitment.** This approval is limited to the map/provider direction and separation of current location from incident location. If an interactive map is required in MVP, formally revise the existing deferral; otherwise keep the map as a future feature and show stored values/Unavailable in MVP.
3. **PND-027 evidence is supportive, not conclusive.** The supplied 52-file corpus is not the actual project dataset and was tested in a Linux VM. Do not claim all listed codecs work on the target Windows package until the real dataset inventory and clean Windows test matrix are completed.
4. **Do not put a private provider API key in ordinary application settings.** Use DPAPI-protected settings for a secret key. Also verify the selected provider's current terms, attribution requirements, and free-tier limits before selecting it.
5. **PND-031 and PND-036 exact Python contract/cancellation mechanics remain pending.** The draft points to a separate `pnd031-pnd036-decision-draft.md`, which was not provided here. Do not approve its unspecified JSON fields, heartbeat protocol, cancellation-file protocol, or partial-output handling based only on the summary; the later five-second app-shutdown policy is defined in §24, but user-cancel mechanics remain pending.
6. **PND-004 physical schema remains pending.** This earlier note is superseded by §24: use physical `login_session_id` and `previous_job_id` for approved session scope/retry linkage. Other soft-delete and retention fields remain subject to PND-004 review.

## 14. Remaining Pending Items

- Complete formal registry updates for the PND-017 conflict and map/MVP scope, if interactive mapping is to ship in the MVP.
- Finish PND-004 physical schema approval before creating final DDL or migrations.
- Confirm the provider by practical test, including terms, attribution, key protection, offline behavior, and how the WPF application renders MapLibre.
- Run the real dataset inventory and clean Windows 10/11 PND-027 test matrix; confirm actual file types and duration behavior.
- Obtain and review the detailed PND-031/PND-036 draft with the Python engine owner; settle JSON fields, validation, error mapping, timeout/progress, cancellation, and partial-output handling.
- Verify `xmin` concurrency support in the chosen EF Core/Npgsql versions.

## 15. User Clarifications and Approvals

This section supersedes any inconsistent wording in earlier sections of this file.

### DEC-048 — Incident video evidence

The retained incident evidence is a **video clip showing the portion of the recording where the detected incident occurs**, not merely a still image. The clip is extracted from the uploaded source and presented for review as video. It is a derived `MediaAsset`, separate from the original source `VideoAsset`. Soft-delete permissions apply only to eligible derived evidence clips under the retention rules; they do not delete the source file, incident, AI result, report, or audit history.

Apply these retention rules to incident clips: Draft-report clips are retained for 30 days from the latest `ReportRevision`; clips for non-Draft reports are retained while the report remains non-Draft; PendingReview clips remain while review is pending; FalseAlarm clips are retained for 30 days after rejection; Confirmed incidents without a report are retained until a report is created or the incident is closed, then for 30 days after closure. After soft deletion, a background purge may physically remove the clip after a further 30 days, recording the purge in `AuditLog` while retaining metadata and hash. Backups are not rewritten; deleted files expire through normal backup rotation. Admin and Supervisor may soft-delete only when the retention rules permit it.

### DEC-049 — Standalone map in MVP

Approve the bounded MVP map: a standalone, non-operational map of the user's current location and surroundings, independent of incidents. It does not plot incidents or provide routing. Use current location when available; otherwise Cairo (30.0444, 31.2357), zoom 11, only as a clearly labeled demo default. Incident location remains a separate value and is included only when available from recorded-video/camera metadata. The map ships interactively only if MapLibre works acceptably inside WPF on the target Windows environment; otherwise use the existing stored-values/`Unavailable` behavior. Geoapify is a candidate provider, not a final selection. Do not expose private provider keys in ordinary application settings; verify provider terms and attribution.

### Approved pending-decision directions

- **PND-015:** Daily local `pg_dump` plus media-folder backup to a configurable location; retain 7 daily and 4 weekly copies; Admin can start a manual backup; target RPO 24 hours and RTO 4 hours. A documented restore drill is required before operational acceptance.
- **PND-027:** Accept common core video containers MP4, MOV, MKV, AVI, and WebM when the bundled FFmpeg can decode them; extended FLV, WMV, and MPG may be accepted after normalization. Accept tested common image formats. Enforce the 100 MB limit before processing. Accept videos from 1 through 120 seconds; clips under 60 seconds are accepted with a non-blocking advisory. For longer videos, the operator selects a time range before analysis; automatic segmentation is out of MVP. Validate content rather than extension and run an error-sensitive decode. Real-dataset inventory and clean Windows 10/11 validation remain required before implementation sign-off.
- **PND-028:** Deduplicate only within one login session (through logout or the existing 30-minute inactivity timeout) using file SHA-256, user, and session identity. A repeat upload in that session opens the existing result; reprocessing in another session is allowed. No fuzzy matching.
- **PND-032:** Manual retry after `Interrupted` and transient retryable failures only, with at most two additional attempts. Each retry is a new job linked to its predecessor; deterministic invalid-input failures are not retryable.
- **PND-033:** Reject stale Incident/Report updates and require reload. PostgreSQL `xmin` is the preferred simple EF Core/Npgsql concurrency mechanism, subject to a compatibility check in the selected versions.
- **PND-021:** Poll the current user's unread notifications every 15 seconds while the UI is active and refresh immediately after the user's own actions. No SignalR.
- **PND-016:** Use ASP.NET Core's built-in `PasswordHasher` (PBKDF2), Windows DPAPI for local secrets, and NTFS access controls for media/backup folders. Select the final work factor after benchmarking the .NET hasher on target Windows hardware; Linux/Python measurements are not sufficient to set it.

These approvals are project directions and policy decisions. Proposed database fields and physical schema remain subject to PND-004 approval. Test evidence supports feasibility but does not replace the required Windows, PostgreSQL, real-dataset, provider, or restore validation.

## 16. Final Detailed Decisions Review

The user approved the suitable decisions in `final-detailed-decisions-draft.md`, with the technical refinements and validation gates below. This section supersedes conflicting earlier wording in this document. It records policy and design direction; it does not authorize final physical schema or migrations before PND-004 approval.

### PND-004 — Physical schema review process

Approve one field-level review of `DATABASE_DESIGN.md` §6 against §10. EF Core Code-First migrations are the sole schema source; SQL scripts are generated from migrations. Do not create migrations before approval.

Approve a nullable self-reference from `processing_jobs` to its preceding row through `previous_job_id`, with no cascade delete. **Final deduplication decision (supersedes prior alternatives in this document):** enforce same-session uniqueness only on successful `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` rows. Failed/incomplete uploads create no `video_assets` row and may be retried. Do not place the deduplication constraint on `processing_jobs`; reprocessing uses a new linked row and remains allowed. Logical terminology is mapped in `DATABASE_DESIGN.md` §6. PostgreSQL/provider behavior remains to be verified under PND-004.

### PND-031 / PND-036 — Python contract and cancellation

Approve freezing the JSON field list with the Python engine owner before schema version 1.0; use Major.Minor compatibility, supporting the current and previous minor version and rejecting unknown major versions. Approve four-layer response validation before persistence and no incident creation from an invalid/partial response. Approve progress heartbeats, a configurable overall timeout, and a default 10-minute ceiling subject to target-Windows measurement. A 30-second no-progress timeout may be used as a starting default, but must be calibrated against normal model initialization/inference on target hardware so slow but healthy jobs are not killed.

The earlier proposed 10-second process-tree termination grace is superseded by §24's five-second cooperative app-shutdown deadline. User-cancel mechanics and Windows process-tree behavior remain PND-036. `Cancelled` jobs are distinct from `Failed` and are never retry-eligible (DEC-059). Discard partial AI outputs; archive request/diagnostic material needed for audit, then clean temporary files under the approved retention policy. The request/response fields, protocol-level code propagation, Windows process-tree behavior, and timeout values remain subject to engine-owner agreement and Windows validation; retry classification itself is fixed by DEC-059.

### PND-009 — Map provider, location, and attribution

Approve OpenFreeMap as the preferred no-key tile-provider candidate with MapLibre as renderer, subject to its current terms and required attribution. Geoapify remains a candidate for future geocoding or other keyed services; MapLibre/OpenStreetMap responsibilities should remain behind a replaceable provider adapter. Do not embed a private API secret in ordinary application settings. If a future client-side key is unavoidable, treat it as extractable and control exposure through provider restrictions/quotas rather than claiming DPAPI makes it secret from the local user.

Use Windows location when available and permitted; otherwise allow manual location selection. Cairo may be used only as an explicitly labeled demo default. Incident location remains independent and comes only from recorded-video/camera metadata when available. Attribute the map visibly in the UI and in About as required by the selected style/data terms. Interactive map launch remains conditional on a successful MapLibre-in-WebView2 test on target Windows; if that gate fails, revert to stored values/`Unavailable`.

### DEC-048 — Retention clock, restore, and purge failure

Approve the state-based retention rules: Draft report clips count 30 days from the latest ReportRevision; non-Draft report clips are retained indefinitely while non-Draft; FalseAlarm clips count 30 days from rejection; PendingReview clips remain while pending; Confirmed without a report is retained until a report is created or the incident closes, then 30 days from the latest relevant event. Reopening a case suspends deletion eligibility; a subsequent closure or report revision establishes the applicable new date.

Approve soft-delete restoration by Admin/Supervisor before physical purge, with an AuditLog entry. After 30 days in soft-deleted state, a background purge may remove the file while retaining metadata/hash. Purge failures are audited, retried on a later run, and surfaced to Admin after three consecutive failures; a missing file is treated as already purged with an audit note. Never delete the database metadata row as a side effect of file purge. Backups are not rewritten; deleted files age out through normal backup rotation.

**Important scope:** this retention policy applies to extracted incident video clips (`MediaAsset`), not the original uploaded source (`VideoAsset`) or preserved operational/audit records. The exact physical deletion of a source upload remains outside this decision.

### PND-021 — Notification timer

Approve application-level polling every 15 seconds while the application is running, including when its window is minimized or inactive. On return to the active window, refresh immediately and show the accumulated unread count. Stop polling after logout or application exit. MVP notifications are in-app badges only; no operating-system toast notifications.

### PND-027 — Accurate clip extraction and validation gate

Approve frame-accurate re-encoding for the selected analysis range; stream copy is allowed for preview only and must be identified as approximate. Approve the existing 100 MB and 1–120 second policy, including accepting shorter clips with a non-blocking advisory and requiring operator range selection for inputs longer than 120 seconds.

Before production acceptance, run the inventory and full test matrix on the real project dataset and a clean target Windows 10/11 environment. Confirm that core formats decode and normalize with the bundled FFmpeg. Record normalization time for a 120-second clip on the target machine. The specific acceptable time threshold must be set with PND-014 performance targets; until then, the benchmark is evidence, not a pass/fail acceptance criterion.

### PND-015 — Restore verification

Approve a documented restore drill before MVP release and after schema changes: restore to a separate scratch database, verify `pg_restore`, compare key table counts against the backup report, verify hashes for a sample of retained incident clips, and measure elapsed time against the four-hour RTO. A failed check makes that backup procedure unaccepted until corrected.

## 17. Final Tech Lead Review — Remaining Gates and Risks

The policy decisions above are now settled for this project discussion. The following are implementation/acceptance gates, not open policy choices:

- Record DEC-048 and DEC-049 in the official registry, amend DEC-016/DEC-038/DEC-041 and the affected requirements/UI documentation, and mark the corresponding conflicts resolved only after those edits are made.
- Complete PND-004 field-level physical design review; only then approve keys, indexes, constraints, nullability, enum representation, and generate migrations. Keep the same-session dedup constraint separate from retry-job history.
- Confirm the exact Python JSON field list with the engine owner and validate cancellation/process-tree termination on Windows.
- Test MapLibre/WebView2, provider terms/attribution, and location permissions on the target Windows setup. If map testing fails, apply the specified fallback.
- Inventory the real dataset and run the media matrix on Windows; performance thresholds must come from PND-014, not be invented from Linux VM timings.
- Perform an actual PostgreSQL-plus-media restore drill; simulated rotation alone does not establish recoverability.
- Verify the built-in password hasher configuration and choose its work factor using measurements on target Windows hardware. Protect provider credentials as client-extractable if used in the desktop app.

No final DDL or migrations have been created. No source project documents were modified as part of this review; this is a decision record in the existing user-facing output file.

## 18. Release-Gate Report Review and Approved Test Decisions

Reviewed `release-gates-verification-report.md`. Approve the test methods and results as evidence at the scope actually tested. A passing Linux/mock/scratch test is not represented as a Windows, production-schema, real-dataset, or real-engine pass.

### Approved decisions and test practices

- **G1 / PND-004:** Approve the field-by-field review worksheet and the rule that no production DDL/migrations are generated before explicit schema approval. Approve physical `processing_jobs.previous_job_id` as a nullable self-reference with no cascade deletion, subject to the field-level PND-004 review. Approve using `xmin` as the preferred optimistic concurrency token; the reported PostgreSQL two-writer test supports the behavior. The 10/10 SQLite logic simulation is supporting evidence only, not a PostgreSQL schema test.
- **Deduplication rule:** enforce uniqueness only on successful `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` rows. Incomplete/failed uploads create no `video_assets` row; new linked `processing_jobs` rows remain allowed for reprocessing. No unique index on initial jobs is selected. Verify the approved source-table constraint and transaction behavior in PostgreSQL under PND-004. Logical terminology is mapped in `DATABASE_DESIGN.md` §6.
- **G2 / DEC-049:** Approve the submitted WPF/WebView2 test project, MapLibre v4 UMD direction, local-host mapping, fallback states, and nine-point Windows visual checklist as the acceptance method. Approve the Linux resource/style checks and five Node fallback simulations as preliminary evidence only. DEC-049 becomes operationally accepted only after `dotnet restore/build/run` and the visual checklist pass on target Windows.
- **G3 / PND-015:** Approve the end-to-end backup/restore procedure, integrity checks, and failure scenarios as the required restore-drill method. The PostgreSQL 16.2 scratch test supports the procedure. Production acceptance still requires running the scripts on Windows against realistic database and media volume and measuring RTO.
- **G4 / PND-027:** Approve the adversarial test cases and the required intake order: explicit size check, identify content independently of extension, then full error-sensitive decode. Preserve acceptance of valid VFR media even when average frame rate is unavailable; reject zero-byte/corrupt files; allow exactly the configured size limit and reject anything above it. Windows and real-dataset execution remain required.
- **G5 / PND-031/036:** Approve the JSON Schema and neutral conformance runner as the contract test method, and the seven mock-engine scenarios as preliminary evidence. The contract is not frozen at version 1.0 until the Python engine owner signs the field/error/timeout/cancellation sheet and the runner passes against the real engine.
- **Cancellation/error distinction:** user-requested cancellation is a terminal `Cancelled` outcome and is not retryable. A timeout or internal engine interruption may be retryable only if the approved error map marks it so. Do not treat a user cancellation as the same retryable exit-code case as a timeout. The exact approved code map and five-second app-shutdown deadline are recorded in §24; that later owner decision supersedes this earlier general wording.
- **PND-027 size unit:** Define the limit explicitly as **100 MiB = 104,857,600 bytes** to match the reported exact-boundary test. The UI may display “100 MB (100 MiB)” if desired, but implementation compares bytes to 104,857,600. This supersedes ambiguous “100 MB” wording.

### Items not approved as final based on this report alone

- **Physical schema:** 144 worksheet recommendations are not a substitute for the human field-level decision. The 41 change/reject/hybrid rows and final constraints still require PND-004 sign-off. In particular, `MediaAsset` fields and location/traffic table scope need review; do not infer schema approval from the test report.
- **Map production readiness:** Linux tests cannot establish WPF visual quality, WebView2 runtime behavior, offline behavior, or Windows WebGL performance.
- **Backup readiness:** toy-volume timings do not establish the four-hour RTO at real project size.
- **File support/performance:** generated adversarial files do not replace inventory of the real dataset or a clean Windows run.
- **Python contract:** mock-engine conformance does not replace owner sign-off and testing against the actual engine.

The report's stated statuses and the approvals above are intentionally distinct: policies and test methods can be approved now, while each environment-dependent acceptance gate remains open until the named execution evidence is produced.

## 19. PND-004 Scope Decisions Approved by User

**Date:** 2026-12-03

1. **MVP schema scope:** Approved — include only tables required by the MVP decisions and workflows. Exclude future-only routing/network entities such as `RoadSegment`, `RouteRecommendation`, and `RouteOption`. Fixed rejection reasons remain application values rather than a configurable reference table.
2. **Same-session duplicate prevention:** Approved — enforce uniqueness only on successful `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` rows. Retry jobs are new linked `processing_jobs` records and are excluded from this unique constraint. Failed/incomplete uploads create no successful source row and may be retried. This supersedes earlier candidate locations described in §§18–19; PostgreSQL verification remains under PND-004. Logical terminology is mapped in `DATABASE_DESIGN.md` §6.

These approvals settle schema scope and duplicate/retry behavior; they do not yet approve every entity field, type, constraint, index, or migration.

## 20. PND-004 Conceptual Entity and Relationship Decisions Approved

**Date:** 2026-12-03  
**Status:** Entity boundaries and relationship decisions approved by the user. This is not yet approval of every PostgreSQL field type, nullability, constraint/index definition, or migration.

1. **Camera:** Exclude Camera from the MVP physical schema. Uploaded recorded media does not require a Camera row or Camera foreign key. Live-camera support remains future scope.
2. **VideoAsset:** Represents uploaded source images/videos and their metadata/storage reference. Camera linkage is not required in MVP. Apply the approved 100 MiB (104,857,600-byte) size limit; duration applies to videos only. Accepted core containers/formats and validation behavior are defined in §7 and §18.
3. **MediaAsset:** Add `MediaAsset` to the schema as the derived incident evidence video clip extracted around the detected event. Keep it distinct from the original `VideoAsset`; apply the approved retention, soft-delete, restore, and purge rules.
4. **Duplicate prevention and retries:** Enforce same-login-session duplicate prevention only on successful `video_assets` source rows. Retry attempts remain distinct `processing_jobs` rows linked by physical column `previous_job_id`; the deduplication uniqueness rule must not block retries.
5. **DetectionResult:** Associate each persisted AI result with the `ProcessingJob` that produced it, as well as its source media provenance. Preserve the original result as immutable; JSONB is limited to opaque raw AI output.
6. **TrafficAnalysis:** Belongs to `Incident`, not `VideoAsset`. Store analysis status and timing in relation to the incident.
7. **TrafficSnapshot:** Represents a point-in-time traffic state for an incident analysis. An EmergencyReport refers to the snapshot selected at report creation; later traffic updates must not mutate that snapshot. Future road-network and route entities are excluded from MVP.
8. **Incident location:** The incident location is independent of the map user's current location. Populate it only from recorded-video/camera metadata when available; otherwise show `Unavailable`.
9. **EmergencyReport and ReportRevision:** Preserve zero-or-one report per Confirmed incident, with a required unique Incident relationship. Keep revisions append-only and associate approvals and each delivery run with the specific report revision approved for that run.
10. **SimulationDelivery timestamps:** Do not keep redundant `CreatedAt` and `TriggeredAt` fields for the same event. Use one timestamp for the explicit user-triggered run unless a separate, distinct creation event is established during the physical field review.
11. **Fixed values:** Roles, lifecycle states, and False Alarm reasons remain fixed application values, not configurable reference tables. Enforce valid values in application logic and, where appropriate, database constraints.
12. **Deletion, audit, and concurrency metadata:** Approved as suitable and consistent. The physical design must support soft-delete actor/time, restore actor/time, purge outcome/time, and optimistic concurrency for Incident and EmergencyReport. Preserve audit history. Prefer PostgreSQL `xmin` for concurrency, subject to the already required EF Core/Npgsql version check. These are design requirements; exact column names and physical constraints remain subject to the final PND-004 schema review.

### Resulting MVP entity set

The conceptual MVP schema includes: `User`, `VideoAsset`, `MediaAsset`, `ProcessingJob`, `DetectionResult`, `Incident`, `IncidentStatusHistory`, `TrafficAnalysis`, `TrafficSnapshot`, `EmergencyReport`, `ReportRevision`, `ReviewAction`, `SimulationDelivery`, `DeliveryAttempt`, `AuditLog`, and `Notification`. `Camera`, `RoadSegment`, `RouteRecommendation`, `RouteOption`, and configurable `RejectionReason` are excluded from the MVP schema.

### Remaining PND-004 work

The conceptual boundaries and relationships above are approved. The remaining PND-004 work is to complete the consolidated field-level schema proposal with PostgreSQL types, nullability, primary/foreign keys, uniqueness/check constraints, and indexes; verify the approved VideoAsset-only deduplication constraint and retry behavior; and finalize incident-to-clip provenance and migration workflow for review. No final SQL or migrations are authorized until that physical proposal is approved.

## 21. User Decisions — Source Retention, Backup Cutoff, Upload Retry, Location, and Evidence Clip

**Date:** 2026-12-03  
**Status:** Approved by the user. This section supersedes any inconsistent earlier wording.

1. **Original source-file retention:** After upload, ask the user: “Do you want to keep the original file?” If Yes, retain the source. If No, do not retain it after it is no longer needed for processing. The system must not delete the file before processing and required evidence-clip extraction have completed. The evidence clip remains governed by the separate incident-media retention policy. Preserve the user's choice in the upload workflow; exact storage of that choice is subject to PND-004.
2. **Backup cutoff and validation:** A backup represents the data state at the time the backup operation starts. Establish a fixed cutoff/manifest at start, include the database state and the media files referenced at that cutoff, then validate file hashes so missing, partial, or changed files are detected. Changes made after the cutoff belong to a later backup. To make this reliable, media files should be written atomically and treated as immutable once referenced; the backup must not silently mix post-cutoff database rows with an incomplete media copy. Retain the backup manifest and validation result with the backup.
3. **Upload retry and duplicate prevention:** A failed/incomplete upload may be retried. Once upload succeeds, prevent uploading the same file again within the same login session and direct the user to the existing uploaded item/result. This upload rule is separate from processing retries: a successfully uploaded file whose AI processing fails may receive a new linked `ProcessingJob` retry according to PND-032, without duplicating the source upload or creating a duplicate incident in that session. The system must distinguish upload failure from processing failure in state and UI.
4. **Incident location:** Populate incident location only when coordinates are included in the incident/video metadata. Otherwise store/show `Unavailable`. The incident location is independent of the map's current location, map center, or demo fallback.
5. **Incident evidence clip window:** The extracted incident clip begins **5 seconds before** the incident start/detection timestamp and ends **5 seconds after** the incident end or the timestamp of the last related incident event/annotation, whichever is later. Clip bounds are clamped to the source file's beginning and end. If no incident end/last-event timestamp is available, the clip ends 5 seconds after the best available detection/event timestamp and is labeled according to the available evidence; do not invent an incident end time. Preserve source-relative start/end timestamps with the clip for provenance. Frame-accurate re-encoding is used for the analysis/evidence clip; stream-copy output is preview-only and approximate.

### Implementation notes for PND-004 and workflow design

- Add a user choice and upload workflow state for source retention; do not infer consent from a default checkbox.
- Duplicate prevention applies after a successful upload record is committed. A failed transfer without a committed source record remains retryable.
- A backup cutoff should be a consistent database snapshot plus a manifest of immutable media references/hashes. A plain directory copy without a cutoff/manifest is insufficient to prove a consistent backup.
- Persist only verified incident coordinates. Current-device location and the map demo center must never populate incident coordinates.
- Review the exact metadata available from the AI engine before finalizing how incident start/end and “last related event/annotation” are represented.

## 22. Final PND-004 Field-Level Baseline and Latest User Decisions

The user authorized choosing suitable names, fields, PostgreSQL types, constraints, and indexes with minimal complexity. The MVP physical-design baseline is documented in `pnd-004-physical-schema-review.md` in this documentation folder. It remains a review specification, not executable SQL or a migration.

Latest approved workflow details:

- Ask whether to retain the original source only after processing and report generation reach the agreed safe point. If the user declines, move the source into a 30-day Draft grace period before automatic purge; keep metadata/hash and audit history.
- Backup uses a fixed cutoff at operation start plus a database snapshot, media manifest, and hash validation. Changes after the cutoff belong to a later backup.
- A failed/incomplete upload can be retried. After successful upload, block duplicate upload in the same login session and direct the user to the existing result. Processing retries use new linked jobs and remain allowed under PND-032.
- Incident coordinates are populated only from coordinates attached to incident media/metadata, never from current map location or demo center.
- Evidence clips start 5 seconds before the first event in a consecutive group; each new related event restarts a 5-second quiet window. Finalize after 5 seconds without another related event, include up to 5 seconds after the last event, clamp to source boundaries, and cap the clip at 30 seconds.
- The physical schema baseline is approved for implementation planning. Before migrations, verify the approved unique key `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` against processing-retry behavior in PostgreSQL. Failed/incomplete uploads create no source record; linked reprocessing jobs remain allowed. No migrations or final SQL have been created. Logical terminology is mapped in `DATABASE_DESIGN.md` §6.

## 23. Owner Clarifications After Cross-Document Review

**Date:** 2026-12-03  
**Status:** Explicitly confirmed by the project owner; this section controls where earlier wording conflicts.

1. PND-004 is approved as a field-level PostgreSQL baseline for implementation planning, superseding the earlier conceptual-only gate. This does **not** authorize executable SQL or EF Core migrations. The final requirements consistency pass and PostgreSQL verification remain mandatory before those artifacts are authorized.
2. The §22 source-retention workflow supersedes §21: ask only after processing, evidence-clip extraction, and report generation reach the agreed safe point. If the user declines retention, keep the source in a 30-day Draft grace period, then it may be purged automatically. Never purge before processing and evidence extraction complete; preserve metadata, hash, and audit history.
3. The §22 consecutive-event evidence-clip rule supersedes §21's timestamp-window rule: begin up to 5 seconds before the first event, restart a 5-second quiet window for each related event, finalize after 5 seconds without another event, include up to 5 seconds after the last event, clamp to source boundaries, and cap the saved clip at 30 seconds. If a reliable incident start is missing, use the first available detection/event timestamp; if an end is missing, use the quiet-window rule. Never invent timestamps.
4. Keep JSONB limited to immutable opaque original AI output and opaque request/response diagnostics where required. Do not use JSONB for `AuditLog` details; represent any required audit context with typed fields or defer it until defined.
5. Earlier direction said not to add a direct Incident FK to MediaAsset; this was explicitly superseded by the final owner decision in §24.
6. Same-session duplicate prevention applies to successful initial uploads only. Enforce unique `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`, not a unique constraint on `processing_jobs`. Failed/incomplete uploads create no source row and may be retried; reprocessing creates a new linked job and remains allowed. Verify PostgreSQL/provider behavior before migrations.

## 24. Final Owner Decisions — Physical Naming, Evidence Provenance, Worker Lifecycle, and Retry Policy

**Date:** 2026-12-04  
**Status:** Explicitly approved by the project owner; this section supersedes conflicting earlier wording.

1. **Physical naming:** For decisions that name database columns, use the literal physical names from the baseline. The successful-source unique key is `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)`. Logical shorthand is explanatory only and must be paired with the logical-to-physical mapping table in `DATABASE_DESIGN.md` §6.
2. **Candidate-specific evidence provenance:** At candidate creation, each Python incident candidate carries its own evidence list (timestamps/ranges). .NET creates a separate `MediaAsset` metadata/reference row for each candidate using only that candidate's evidence, with physical `incident_id`, `video_asset_id`, `source_start_ms`, `source_end_ms`, `media_kind`, and `content_hash_sha256`. The `media_assets.incident_id` assignment is immutable; never reassign evidence between incidents. Evidence with no incident association remains `VideoAsset`-level context and is excluded from reports. Overlapping ranges for two incidents create two rows for the same source.
3. **Shared file lifecycle:** A `MediaAsset` row is not the physical file owner. Soft-deleting one incident row does not delete another row or the shared file. Before physical purge, check whether any live row still references the file; purge only when no live reference remains.
4. **Worker shutdown/recovery:** On graceful application shutdown, stop claiming queued jobs and request cooperative cancellation of active processing with a five-second deadline. If acknowledged within the deadline, set the job to `Cancelled`. If the application crashes or the deadline expires, leave the job `Processing`; on the next startup, recovery marks orphaned `Processing` jobs `Interrupted`. Preserve `Queued` jobs across restart and resume them automatically. Safe orphan ownership detection remains subject to PND-036 if multiple workers/app instances can run concurrently.
5. **Retry policy:** Retry is manual only through Retry. Retryable engine exit codes: 4 (model loading), 5 (inference), 6 (engine timeout/stop absent any user or app-shutdown cancellation), and 7 (output writing). Codes 1 (unknown/general; escalate to Admin), 2 (invalid request), and 3 (unsupported/corrupt input) are not retryable. `Interrupted` is retryable; `Cancelled` never is. If a user/app cancellation produced engine code 6, cancellation intent wins and the job remains non-retryable `Cancelled`. Maximum is two additional attempts (three runs total); every retry is a new linked `processing_jobs` row using `previous_job_id`. Show “Attempt X of 3” and the preceding failure reason.
6. **PostgreSQL report scope:** The supplied 2026-12-04 report is evidence from temporary fixtures, not schema approval. T1/T2 tested a partial unique index on `fixture_processing_job`, so they do not verify the approved `video_assets` constraint. T6 tests independent incident rows at fixture level; it does not prove the application maps each Python candidate's evidence correctly at creation. PND-004 and final sign-off remain open.
