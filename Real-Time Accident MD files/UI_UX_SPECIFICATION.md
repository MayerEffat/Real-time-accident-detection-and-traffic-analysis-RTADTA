# UI/UX Specification — v0.1
**Status:** Approved MVP behavior baseline; detailed wireframes and some security parameters remain Pending.

## 1. Principles
Desktop-first Windows 10/11; English UI; fixed sidebar; Dark/Light themes; resizable/maximizable window (minimum dimensions pending prototype); WPF is the MVP UI. Application contracts remain independent of the UI. Clearly label Demo data. Guest is a non-persisted, read-only Demo mode, not a stored account. Never imply simulated delivery is real dispatch. Confidence scores and technical logs are Admin-only. Store timestamps in UTC and display device-local time.

## 2. Main shell
```text
┌──────────────────────────────────────────────────────────────────┐
│ Top bar: Page title | Notifications | User menu | Theme          │
├───────────────┬──────────────────────────────────────────────────┤
│ Fixed sidebar │ Main content area                                │
│ Dashboard     │ Page-specific content                            │
│ Monitoring    │                                                  │
│ Videos        │                                                  │
│ Incidents     │                                                  │
│ Reports       │                                                  │
│ Map           │                                                  │
│ Analytics     │                                                  │

│ Notifications │                                                  │
│ Audit History │                                                  │
│ Settings      │                                                  │
└───────────────┴──────────────────────────────────────────────────┘
```
Navigation visibility follows authorization, but hiding an item is not a security boundary.

## 3. Screen inventory
| ID | Screen | Purpose / content | Notes |
|---|---|---|---|
| UI-001 | Login | Credentials, sign-in, non-persisted Guest read-only access to Demo Data | Stored roles are Operator/Supervisor/Admin; target-Windows password work-factor benchmark pending |
| UI-002 | Dashboard | Total/confirmed/False Alarm/pending counts, recent incidents, pending queue | MVP; advanced stats deferred |
| UI-003 | Live Monitoring | Camera feeds/status | Future; not in MVP |
| UI-004 | Video Upload & Processing | File selection, validation, retention choice, progress, retry/failure | MVP; policy approved; real-dataset/Windows validation pending |
| UI-005 | Incident Management | Search/filter/sort/status/source/timestamp | MVP |
| UI-006 | Accident Details | Evidence, detection summary, location if available, traffic | Original AI result immutable |
| UI-007 | Review & Approval | Confirm, False Alarm, Operator Notes only | Core workflow |
| UI-008 | Emergency Reports | Confirmed-incident report preview, revision/approval history (only Operator Notes editable), delivery-run history | No real dispatch; no report for FalseAlarm |
| UI-009 | Map | Standalone non-operational map of the user's current location and surroundings | MVP only if MapLibre/WebView2 passes target-Windows validation; no incident plotting or routing; fallback to stored values/Unavailable |
| UI-010 | Admin & Application Settings | User account management and application preferences | MVP (admin-only); camera management deferred |
| UI-011 | Notifications | New incident, pending review, processing/delivery failures | MVP; persisted in PostgreSQL; same-area alert deferred |
| UI-012 | Audit History | Actor, action, entity, timestamp | MVP; authorized roles only |
| UI-013 | Analytics | Accident/traffic trends, preparation time | Deferred; MVP dashboard limited to core counts/recent queue |

## 4. Core workflow UX
Login/Guest → upload recorded video or prepared demo → validation/progress → candidate incident Pending Review → inspect evidence → edit Operator Notes only → Confirm or reject as False Alarm. Confirmed → prepare Draft report → Supervisor approves → Operator explicitly starts clearly labelled delivery simulation. FalseAlarm → no report. Show prior report revisions and delivery runs; incident, report, and delivery states remain separate. Creating a new report revision after approval returns the report to Draft and requires fresh Supervisor approval before another delivery run; retain prior approval events. Never label a button as real emergency dispatch; use wording such as “Run Delivery Simulation”.

## 5. Report review rules
**Editable:** Operator Notes only.
**Read-only:** original AI data (including confidence/model metadata) and all system-derived data (location, route, vehicle count/classification, traffic analysis/snapshot, timestamp/provenance). Unsupported values display `Unavailable` or `Not assessed`.
False Alarm reasons: No collision visible; Duplicate detection; Insufficient/obstructed video; Other. `Other` requires a comment; comment is optional for other reasons. Confirmation reason is optional.

### Approved MVP role-permission matrix
| Capability | Operator | Supervisor | Guest | Admin |
|---|---|---|---|---|
| View operational dashboard/videos/incidents/reports | Yes | Yes | No | Yes |
| View Demo Data | Yes | Yes | Read-only | Yes |
| Upload/process recorded video | Yes | No | No | No |
| Review, confirm, reject candidate | Yes | No | No | No workflow bypass |
| Edit Operator Notes | Yes | No | No | No |
| Approve report | No | Yes | No | No workflow bypass |
| Start simulation after report approval | Yes | No | No | No workflow bypass |
| Cancel approval before delivery starts | No | Yes | No | No |
| Reopen closed incident / close after re-review | No | Yes | No | No |
| View confidence/technical logs | No | No | No | Yes |
| Manage users/application settings | No | No | No | Yes |
| View audit history | No | Yes | No | Yes |
All permissions are enforced in Application Services; screen visibility is not authorization. Stored roles are Operator/Supervisor/Admin; Guest is non-persisted and Demo-only. Session timeout and lockout are specified in `DECISION_REGISTRY.md`. Use ASP.NET Core `PasswordHasher` (PBKDF2), DPAPI for local secrets, and NTFS permissions for media/backup folders; choose the work factor after target-Windows benchmarking (PND-016). Supervisor is the report approver; Operator may start simulation only after approval.

### Approved MVP screen scope
MVP screens: Login/Guest (non-persisted Demo-only Guest), Dashboard (core counts/recent queue with optional date range and no default date filter), Video Upload & Processing, Incident Management, Accident Details, Review & Approval, Emergency Reports/Simulation, standalone Map (conditional on target-Windows MapLibre/WebView2 validation), Notifications, Audit History, and Admin & Application Settings. Live Monitoring, camera management, incident plotting, routing, advanced analytics, injury/severity estimation, and same-area notifications are excluded/deferred. If the map test fails, retain supported stored values and explicit Unavailable states without an interactive map.

### Key MVP screen behavior
- **Login/Guest:** credential validation and sign-in; Guest is non-persisted read-only Demo access only, with no operational record access or writes. Show disabled/locked-account messaging; timeout/lockout values are approved.
- **Dashboard:** show total, confirmed, False Alarm, and pending-review counts plus recent incidents and the pending queue. Failed video processing must be visible as a failure, not interpreted as zero accidents.
- **Video Upload & Processing:** accept core containers MP4/MOV/MKV/AVI/WebM when bundled FFmpeg can decode; validate actual content rather than extension, enforce 104,857,600-byte maximum before processing, then run error-sensitive decode. Videos 1–120 seconds are accepted; under 60 seconds show a non-blocking advisory; over 120 seconds require Operator time-range selection (automatic segmentation is out of MVP). Show upload and processing separately: failed/incomplete upload can be retried; after success, duplicates matching `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` open the existing item. Processing is `Queued`/`Processing`/`Completed`/`Failed`/`Interrupted`/`Cancelled`; queued work resumes after restart, while orphaned Processing jobs become Interrupted. Retry is manual only for codes 4–7 and Interrupted, never codes 1–3 or Cancelled; cap at three runs, each linked by `previous_job_id`, and show “Attempt X of 3” plus the preceding failure reason. Ask whether to keep the original only after processing, evidence extraction, and report generation reach the safe point; a declined source enters 30-day Draft grace before purge. Never purge before processing/evidence extraction finish. Clean Windows 10/11 and real-dataset validation remain pending (PND-027); user-cancel protocol and safe orphan detection remain under PND-036.
- **Incident Management:** searchable/filterable list by status, source video, and timestamp; Reopened incidents return to review. Supervisor may close again after review. Do not create a report or delivery automatically on reopening.
- **Accident Details:** show evidence derived only from that candidate's Python evidence list; the associated `media_assets.incident_id` is fixed at creation and evidence is never reassigned. Evidence without an incident association remains in immutable source/result context, creates no `media_assets` row, and is excluded from reports. Multiple incident rows may reference a shared physical clip; removing one row must not remove the file while another live row refers to it. Show provenance; original AI result/confidence is Admin-only; derived location/traffic/vehicle fields are read-only; unsupported values are unavailable. Clip timing follows DEC-048: 5-second pre-roll, 5-second quiet-window grouping, up to 5-second post-roll, source clamping, 30-second maximum; do not invent timestamps.
- **Review & Approval:** display evidence and provenance; edit Operator Notes only; confirm or select a False Alarm reason; require a comment for Other; show validation errors beside the relevant control.
- **Emergency Reports/Simulation:** available only for Confirmed incidents; FalseAlarm has no report. Show Draft/Approved separately from delivery state, append-only revisions, approval history, and all delivery runs. Supervisor approves and may cancel before delivery begins, returning the report to Draft. Any new revision after approval also returns the report to Draft and requires fresh Supervisor approval before another run. Operator explicitly starts each simulation after approval; no new run is created by reopening. Each run is associated with the approved revision used and has up to three attempts with one-second waits after failures. Never label simulation as real dispatch.
- **Notifications:** persist operational notifications for stored users; poll unread items every 15 seconds while the app runs (including minimized/inactive), refresh immediately on return to the active window and after local actions, and stop on logout/exit. In-app badges only; no OS toasts. Guest demo state is not persisted as an operational notification.
- **Audit History:** read-only filterable actor/action/entity/time history for Supervisor/Admin; Guest has no access to operational audit history.
- **Admin & Application Settings:** create/manage/disable local user accounts and application preferences; no camera management or workflow bypass in the MVP.

## 6. Dashboard
MVP: total, confirmed, False Alarm, and pending-review counts; recent incidents; pending queue. Optional date-range filter; no default date filter. Store timestamps in UTC and display them in device-local time. Average preparation time and congestion statistics are deferred until their definitions and supporting data are approved.

## 7. Map and traffic
The MVP map is standalone and non-operational: show the user's current location/surroundings only; do not plot incidents or show routes. Use Windows location only when available and permitted; otherwise allow manual location selection. Cairo (30.0444, 31.2357), zoom 11, is a visibly labeled demo fallback only, never an incident location. Interactive display is conditional on target-Windows MapLibre/WebView2 validation; if it fails, use stored values/Unavailable. OpenFreeMap is a preferred no-key candidate, not a final provider; Geoapify is also only a candidate. Verify provider terms, attribution, permissions, and offline states. Incident details separately display only recorded-media metadata location and supported incident-time traffic fields; label snapshot time and distinguish historical from current conditions. Routing and route scores are outside MVP.

## 8. Notifications
Persisted PostgreSQL notifications include new incidents, pending review, video analysis failures, and delivery simulation failures. Poll the current stored user's unread notifications every 15 seconds while the application runs, including minimized/inactive windows; refresh immediately on return to active and after local actions; stop after logout/exit. Use in-app badges only; no OS toast or SignalR. Selecting an item opens its related record. Guest has no persisted operational notifications. Same-area notifications remain deferred.

## 9. Audit history
Audit concepts: login, review, approval, report edit, delivery simulation. Show actor, action, entity, timestamp, trace/reference where available. Technical logs/confidence restricted to Admin users.

## 10. Global states
Every data-driven screen should consider Loading, Empty, Error, Offline/Unavailable, Permission Denied, Partial Data, Stale Data, and Demo Mode. Demo must be visibly labelled. Failed AI processing must not look like “no accidents found”.

## 11. Accessibility and usability
Keyboard navigation for primary workflows; visible focus; clear labels/validation; do not rely on color alone; confirm destructive/lifecycle actions; actionable errors without exposing secrets. Formal accessibility conformance target and additional localization are pending (PND-035).

## 12. Wireframe gates
Remaining wireframe details: minimum window size/display scaling and visual review. The window is resizable/maximizable; set minimum dimensions after WPF prototyping. WPF, fixed-role policy, Guest Demo-only access, editable-field boundary, session/lockout values, False Alarm reasons, dashboard date filter behavior, and MVP screen scope are approved. This document does not prescribe final colors, typography, icons, or pixel measurements.
