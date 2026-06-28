# CLAUDE.md

**This repository follows `AGENTS.md` — read it first, along with `MASTER_PLAN.md` and `PLAN.md`.** Everything in AGENTS.md applies to Claude Code.

For how all the execution docs fit together (spine vs. `specs/` vs. `PLAN.md` vs. governance) and the per-phase loop, see **`AGENTS.md` → "Document map & workflow"** — that is the canonical navigation reference; build to the **interface seams in `MASTER_PLAN.md` §6**, and read only your current phase's `specs/` file.

## Claude-specific notes
- **Models:** use the breadth/depth tiers from MASTER_PLAN — depth `claude-opus-4-8`, mid `claude-sonnet-4-6`, breadth `claude-haiku-4-5-20251001`. Verify IDs and API specifics with the `claude-api` skill before writing client code; check current OpenAI/Google IDs at build time too.
- **Skills:** use `/code-review` on each phase's diff before marking it done; `/security-review` before anything touches secrets or external posting.
- **Plan mode:** for multi-file phases, plan first; one phase per session per AGENTS.md.
- **Stay in-phase.** If you discover work outside the current phase, note it in `CHANGES.md` or add a task to a later phase in `PLAN.md` — don't silently expand scope.
- **Memory:** record durable, non-obvious project facts to your memory dir; keep code structure facts in the repo, not memory.
