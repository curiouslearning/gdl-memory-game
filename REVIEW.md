# Code review guidance

Read by the managed Claude Code Review on pull requests, and by the `code-reviewer` agent before it runs
`/code-review`. `CLAUDE.md` and `.specify/memory/constitution.md` also apply. Report what they break.

Our users are children learning to read, often on low-end shared Android devices with poor connectivity. Our
content tools are used by staff who publish to those devices. Weigh every finding against that.

## What Important means here

Mark a finding **Important** only if, once merged, it would:

- produce wrong behaviour against an acceptance criterion in `specs/<feature>/spec.md`
- break a contract another project depends on (API shape, content schema, event, migration)
- leak or newly collect a child's personal data, or reach a child without a parental gate
- break accessibility for a keyboard, switch or screen-reader user, or make a child-facing screen depend on reading
- lose or corrupt data (migrations, deletes, offline sync, caching)
- fail a quality gate, or pass it only because a check was weakened, skipped or suppressed
- regress a documented performance budget or the offline experience

Everything else is a **Nit**. Report at most five nits per review, and none on lines the PR did not change.

## Always check

- **Spec traceability**: every acceptance criterion the change claims has a test that would fail without it.
  Test names read as behaviour.
- **Tests**: assert observable behaviour, mock only external boundaries, are deterministic, and contain no
  `.only`/`.skip`/sleep-based waits.
- **Boundaries**: external input is validated before it reaches business rules. Errors use the project's single
  error shape and leak no internals.
- **Architecture**: no deep imports into another module's internals, no dependency pointing the wrong way, no
  feature logic in shared code, no new global mutable state.
- **Type and contract safety**: no new escape hatches (untyped values, suppressions, unchecked casts) without a
  justification comment. Shared shapes come from one source of truth.
- **Commits**: one task per commit, Conventional Commit subject with the task ID, no unrelated changes riding
  along. A fix for an earlier task is a new task.
- **Dependencies**: a new dependency is justified in `plan.md`. No second library doing an existing one's job.
- **Localisation**: no hard-coded user-facing strings. Text handling is grapheme-aware where scripts need it,
  and layouts survive right-to-left text.
- **Docs**: `CHANGELOG.md` has a user-facing entry. README or ADRs are updated when setup, gates or a
  cross-cutting decision changed.

## Skip

- Formatting, import order and lint-style issues: the linter and formatter gates own them.
- Generated files, lockfiles (except unexplained changes), build output, snapshots and vendored code.
- Spec artifacts under `specs/` (`spec.md`, `plan.md`, `tasks.md`, ...) unless they contradict the code.
- Suggestions to add abstraction, configuration or generality that no spec asks for.

## Security

Security has its own pass (`/security-review` plus `.claude/claude-security-guidance.md`). Here, flag only
security issues that are also correctness bugs, and don't duplicate that pass.

## Project-specific

<!-- Add the stack- and domain-specific checks for this repository below. Keep them short and checkable.
     Subdirectory REVIEW.md files add checks for changes under that path. Examples:
     - All routes under /api/admin call requireRole('admin') before any read.
     - Every migration has a matching down/rollback and is backwards-compatible with the previous release.
     - Canvas/game loop code allocates nothing per frame.
-->
