# Hosted Claude Design / Codex → Git: evidence and workflow

Public evidence checked 2026-10-05. Recheck fast-moving vendor surfaces before future capability claims. This reference concerns the hosted product; the parent skill's CLI/API design doctrine is not evidence about hosted exports or connectors.

## Reusable rules

- Separate project source/design assets, curated requirements/decisions, raw conversation backups and hosted editable state. A Git commit, a transcript export and a lossless app-state backup are different acceptance products.
- Prefer Git as the accepted project record. Use supported design handoff into an isolated import path, validate source/assets/visual fidelity, then publish through an approved branch/PR. Preserve raw exports privately; do not mirror whole agent homes or account exports into shared repos.
- Prefer supported Claude Code `/design` / `/design-sync` surfaces, with portable ZIP/HTML as the fallback. Do not call `/design-sync` an account-wide or whole-project history mirror merely because it reads a design system.
- Treat DesignSync file tools as account/client-specific until their live catalog and schemas are verified. Public reports of `list_files`, `get_file`, `write_files` are useful feasibility evidence, not a stable general API contract. An Anthropic-hosted MCP endpoint does not establish ordinary API-key auth, Codex auth compatibility or unattended triggering.
- Distinguish a working file bridge from triggering the standalone hosted design agent. New designs from Claude Code are officially documented; that does not prove an unattended standalone-project trigger/webhook or complete history export.
- Read issue resolution/comments before relying on its title. A reported missing Design connector was later attributed by the author to `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` suppressing DesignSync. Diagnose; never silently remove a privacy setting.
- Do not equate Claude's GitHub knowledge refresh with repository writeback. It refreshes selected files from a branch; Git writes need a separate supported coding/Git path.
- For a connect-once, cloud-edit, automatic-Git-sync request, preserve the hosted Claude Design UI as the editing surface. Do not substitute manual ZIP exports, coding-agent migration or a PR approval on every change as the answer. Distinguish a native vendor switch from a custom persistent collector; verify project file enumeration/read capability before promising polling, and never assume local filesystem watchers observe remote edits. A separately approved dedicated sync branch can receive automatic commits/pushes while production merge/deployment remains separate. State latency, debounce, no-change behavior, auth/collector downtime, conflict and deletion handling; collector failure must retain the last good Git snapshot.
- Preserve one authority per destination path. Record import hashes and repo base; detect concurrent changes and require reconciliation. Avoid automatic writes into production source, silent deletes, direct-main pushes or overwriting active agent worktrees.
- Reject archive traversal/absolute paths/symlinks and bound decompressed count/size. Inventory source/assets rather than assuming a stable ZIP schema; do not execute imported content during ingestion.
- Make repeat imports idempotent. ZIP metadata and collection timestamps must not create payload churn; keep volatile run records separate from stable manifests. Define binary/LFS policy explicitly.
- Export Codex history via version-specific app-server `thread/list` pagination and `thread/read` with `includeTurns`, filtered to approved projects and archive states. Do not resume/start a generation to read stored history. Do not infer all-cloud/account coverage from one local store.
- Capture future Codex automation with `codex exec --json`; `-o` stores the final answer only. Raw events belong in private storage; a curated Markdown view is not native resumable history.
- Use Claude account export for documented user/chat data, but inspect an approved real export before claiming standalone Design canvas/comment/history completeness. Local Claude Code SDK sessions and its `SessionStore` are separate from hosted Design exports.
- For repo-first Claude Code artifacts, specify a repo-local source path. Official docs say default source is in a temporary directory outside the project. Hosted Code artifacts have publish versions; standalone Design's guide separately says no version history. Never collapse these surface-specific claims.
- Pilot one representative design and one selected thread. Require complete needed assets, clean unchanged reimport, expected changed import, deliberate conflict rejection, privacy review, rendered/interaction proof and exact remote tree readback before scaling.

## Primary evidence

- Claude Design guide: https://support.claude.com/en/articles/14604416-get-started-with-claude-design — ZIP/HTML/PDF/PPTX exports, local/Web Claude Code handoff, `/design` and `/design-sync`, beta limitations and standalone version-history limitation.
- Design-system setup: https://support.claude.com/en/articles/14604397-set-up-your-design-system-in-claude-design — `/design-sync` reads React tokens/components.
- GitHub knowledge import: https://support.claude.com/en/articles/10167454-use-the-github-integration — selected file refresh, not commit/PR metadata.
- Claude Code artifacts: https://code.claude.com/docs/en/artifacts — local-source publishing, explicit temporary default, attach/update and per-publish versions.
- Codex worktrees: https://learn.chatgpt.com/docs/environments/git-worktrees — detached HEAD, create branch/commit/push/PR and local handoff.
- Codex app-server: https://developers.openai.com/codex/app-server/ — stored-thread list/read, includeTurns, pagination and version-specific generated schemas.
- Codex future events: https://learn.chatgpt.com/docs/non-interactive-mode — `exec --json`, output-last-message and output-schema.
- Claude account export: https://support.claude.com/en/articles/9450526-export-your-claude-data — account/chat exports, Team/Enterprise Primary Owner boundary.
- Claude SDK sessions: https://code.claude.com/docs/en/agent-sdk/sessions — local JSONL, conversations not filesystem.
- Claude SDK storage: https://code.claude.com/docs/en/agent-sdk/session-storage — SessionStore persistence; not a hosted Design mirror.

## Public issue evidence (not verified client behavior)

- https://github.com/anthropics/claude-code/issues/69246 — author corrected missing-connector diagnosis to local privacy-variable suppression; ZIP fallback described.
- https://github.com/anthropics/claude-code/issues/69324 — built-in `claude_design` MCP endpoint and authentication/entitlement failure report.
- https://github.com/anthropics/claude-code/issues/82958 — user reports DesignSync read/write tools working but requests standalone generation trigger. Bot inactivity closure is not a shipped API or a product roadmap decision.

No local account capability, file export completeness, cross-client MCP auth, complete history mirror or lossless editable round trip was tested during this public research. Label those gaps explicitly.
