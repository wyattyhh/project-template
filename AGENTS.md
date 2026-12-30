# AGENTS.md — Agent Operating Contract

> Any AI agent (Claude Code, Codex, Cursor, WorkBuddy, OpenCode, Muse) working in this repo
> follows this contract. Read this file, `STATE.md`, and the active spec before writing code.

## Project
- Name: {{PROJECT_NAME}}
- What it is: {{ONE_LINE_DESCRIPTION}}
- Positioning: a commercial product. Decisions optimize for paying users, reliability, and maintainability — not demo speed.
- Stack: {{STACK}}
- Deploy target: {{DEPLOY_TARGET}}

## Cold start protocol
1. Read `STATE.md` (where we are), `ROADMAP.md` (where we are going).
2. Read the active feature spec under `specs/` named in STATE.md.
3. Check `decisions/` before re-litigating a settled choice.
4. Run the verification commands below and confirm green before changing anything.

## Spec-driven workflow (Spec Kit)
Every feature goes through four gates. Do not skip gates; do not write code before Gate 3.
1. **Constitution** — `.specify/memory/constitution.md`: non-negotiable principles. Changes need owner approval.
2. **Specify** — `specs/<nnn>-<feature>/spec.md`: user stories, acceptance criteria, out of scope. No tech choices here.
3. **Plan** — `specs/<nnn>-<feature>/plan.md`: architecture, data model, contracts, risks, verification strategy.
4. **Tasks** — `specs/<nnn>-<feature>/tasks.md`: ordered, independently verifiable slices. Implement one slice at a time.

## Working rules
- Smallest usable slice first. Ship, verify, then extend.
- Every slice ends with a runnable verification (test, script, or manual checklist in tasks.md). "Looks done" is not done.
- Bug fixes come with a regression test.
- Consequential choices (stack, vendor, pricing, data model) are recorded in `decisions/` before implementation.
- Never commit secrets. `.env` stays local; `.env.example` documents required keys.
- Money, auth, and data-deletion paths get extra review and explicit tests.
- If a requirement is ambiguous and the choice is expensive to reverse, ask the owner. Otherwise decide, record in decisions/, move.

## Commands
- Install: `{{INSTALL_CMD}}`
- Dev: `{{DEV_CMD}}`
- Test: `{{TEST_CMD}}`
- Lint/typecheck: `{{LINT_CMD}}`
- Build: `{{BUILD_CMD}}`
- Deploy: `{{DEPLOY_CMD}}`

## Shutdown protocol (every session, no exceptions)
1. Update `STATE.md`: what changed, what is verified, what is next, what is blocked.
2. Append one entry to `journal/YYYY-MM-DD.md`: done, decisions, surprises, open questions.
3. Tick completed items in `ROADMAP.md` and the active `tasks.md`.
4. Commit with a message that says why, not just what. Leave the tree green or say exactly why not in STATE.md.
