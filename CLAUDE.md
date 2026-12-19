# CLAUDE.md

`docs/specs/` is the source of truth for product behaviour.

<!-- CL START -->
<!-- Written by /cl-scaffold:init. Do not edit between the markers: /cl-scaffold:update replaces this block. -->

## Spec-driven workflow (SDAD)

The four spec documents under `docs/specs/` (`PRD.md`, `DEVSPEC.md`,
`UISPEC.md`, `TESTSPEC.md`) are the source of truth for product behavior.

- **Before any new task:** Read the relevant sections of the four specs
  first. Treat them as authoritative. If a request conflicts with the
  specs, surface the conflict before coding.
- **Before opening any pull request:** bring the specs up to date as part
  of the same branch. Never leave spec updates for a follow-up task. For
  every spec the change affects:
  1. Update the spec's `**Status:**` version and `**Last updated:**`
     date at the top.
  2. Edit the body of the spec to reflect the new behavior (add, remove
     or rewrite sections as needed, leaving no drift behind).
  3. Append one line to the change log at the bottom of each altered
     spec in the exact format:
     `- YYYY-MM-DD — <author> — <one-sentence description of change>`
- **In the pull request description (and the final message):** give a
  summary listing every change made, grouped by spec, with two sub-lists
  per spec: **Added** and **Removed** (use "Changed" only if a rewrite
  isn't a clean add/remove). Include the change-log line written to each
  spec.
- Specs that were not touched by the task must be called out as
  "unchanged" in the summary so the user can confirm nothing was missed.
- Keep the `**Status:**` line to the version number and one short note.
  History belongs in the change log.
- Background: Spec-Driven AI Development (SDAD),
  https://medium.com/@guruduth.banavar/spec-driven-ai-development-engineering-discipline-for-the-ai-coding-era-22a678067b1c

## Curious Learning dev cycle

SDAD is the foundation of the spec, Spec Kit plans, OMC implements, and the
CL review loop and a human check the result.

- `docs/specs/` is the source of truth for behavior. The constitution
  (`.specify/memory/constitution.md`) governs process.
- **Features:** Spec Kit plans (`/speckit-specify` → `/speckit-clarify` →
  `/speckit-plan` → `/speckit-tasks` → `/speckit-analyze` →
  `/speckit-cl-omc-prepare`). OMC implements through `/cl-omc:implement`
  only. Never run `/speckit-implement`, or OMC's `autopilot`, `sdd`, `plan`,
  `ralplan` or `deep-interview`, for feature work.
- **Bug fixes and small changes** take the light path, `/cl-sdad:fix`,
  which runs `/cl-sdad:sync` when a spec changes.
- **Changing the specs:** nothing is written to `docs/specs/` while a
  feature's spec is still in flux (before `/speckit-clarify` is done). A
  feature may add a new section or fill an empty one. Ask the developer
  before changing a section with `Approved` content. Never change a section
  that is `Baseline` or `Not baselined`: it is approved first.
- **Tests:** during task and feature work, run only the tests related to
  the change. Never start the full end-to-end suite on your own. It runs
  before a major change merges, or when the developer asks. A change with
  no code or infrastructure (spec-only edits on merged code) runs no code
  tests; documentation checks still run.
- **Pushing and deploying:** you may push a feature branch you created,
  open a draft pull request, and deploy to the dev environment with the
  constitution's dev deploy command. Only a human merges, pushes to a
  protected branch, or deploys beyond dev. Never force-push, and never
  push to a branch you did not create.
- `/cl-scaffold:status` shows whether the repository is up to spec.

<!-- CL END -->
