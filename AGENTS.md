# Agent instructions

## Workflow
- Read README.md, ROADMAP.md and the linked project documentation before editing. Inspect current code and git status; preserve unrelated local changes.
- Prefer small, understandable changes and existing dependencies; discuss major architecture changes before implementation.
- Diagnose before modifying. Distinguish measured results, assumptions, automated tests and real hardware validation.
- Run relevant existing tests and report failures or checks not performed. Update documentation when behaviour, requirements or next steps change.
- Keep ROADMAP.md current as a navigation and priority guide; avoid duplicating authoritative detailed documents.
- Never commit credentials, private keys, personal data, runtime databases or machine-specific secrets. These repositories are public.
- Ask before privileged operations, installing system packages, restarting live services, destructive actions or changing production configuration. Remote access is not blanket permission.
- Review diffs before commits; push only when authorized. Never force-push or discard user changes.

## Project-specific rules
- Read docs/HANDOFF.md, docs/ARCHITECTURE.md, docs/DATA_MODEL.md and docs/ROADMAP.md.
- Preserve PHP/SQLite/vanilla JS, collector independence, scan locking and shared cache revision invalidation.
- Never reset or overwrite live SQLite history; use isolated test databases. Keep var outside public web root.
- Respect robots, fetch restrictions and source boundaries. Do not expose unauthenticated Settings publicly.
- Verify scan/window limits against current code and docs before changing them. Run documented PHP lint and CLI tests; live cron/browser verification is separate.
