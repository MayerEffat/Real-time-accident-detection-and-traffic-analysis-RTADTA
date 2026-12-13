# Accident Detection Project Documentation — v0.1

Initial documentation baseline for the Real-Time Accident Detection & Traffic Analysis graduation project.

- `PROJECT_MASTER_SPECIFICATION.md`: product scope and source of truth.
- `DECISION_REGISTRY.md`: approved, pending, and proposed decisions.
- `REQUIREMENTS_TRACEABILITY.md`: requirements mapped to design, implementation areas, and verification.
- `AI_AGENT_RULES.md`: mandatory contributor/AI-agent rules.
- `DATABASE_DESIGN.md`: logical model plus PND-004 field-level planning baseline; not migration authorization.
- `ARCHITECTURE.md`: logical architecture and open choices.
- `UI_UX_SPECIFICATION.md`: desktop UI screens and interaction constraints.

**Important:** Items marked Pending or Proposed are not approved decisions. Same-session duplicate enforcement is on successful `video_assets(content_hash_sha256, uploaded_by_user_id, login_session_id)` rows only; failed/incomplete uploads may retry, and linked `processing_jobs` remain allowed. Candidate-specific evidence is stored in incident-linked `media_assets` metadata rows; shared files are purged only after checking for other live references. Shutdown/recovery and retry behavior follow DEC-058/059. The PND-004 baseline is for implementation planning only; do not create SQL/EF migrations until final consistency review, correct-target PostgreSQL verification, and explicit sign-off. The supplied PostgreSQL report tested a job-level fixture index for T1/T2, not the approved source constraint.
