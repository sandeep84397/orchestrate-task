# Project config: <project>

Copy to `~/.config/orchestrate-task/projects/<project>.md` (outside the skill, so the
skill folder holds no personal paths). Fill from the repos where verifiable; ask the user
for the rest one question at a time. Mark unconfirmed values `ASSUMED`.

## Match
- repo names / remotes: <names that select this config>

## People and style
- user: <name> · communication style for briefs: <e.g. "terse, no filler, keep code and paths verbatim">
- principal persona: <agent name that approves layering + tests, e.g. an architect agent; each adapter finds that agent's file on its platform>
- other personas (optional): <frontend/backend/QA agent types>

## Models
Not stored here. Every run discovers available models at setup and records the role
choices in its own RUN.md (`references/models.md`). Optional preference only:
- prefer: <e.g. "review on a different vendor than work"> 

## Repos
| alias | path | default base branch | release branch | hosted CI? |
|---|---|---|---|---|

## Worktrees and branches
- location rule: <where new worktrees must live; check mount first>
- run branch: <name pattern, default `run/<run-name>`; cut from the base at setup; milestones merge into it without asking>
- cleanup: card | auto — <`auto`: after the base merge, delete merged branches and archive children without a card>
- commits: <author identity; trailers allowed? e.g. "author <name>; no co-author or session trailers">

## Test commands
| repo | focused | full suite | emulator/env vars | known-red exclusions |
|---|---|---|---|---|

## Frozen-by-default hotspots
- <build files, nav graph, shared strings, DB schema, DI root, API spec, infra, CI>

## Deploy and prod policy (required before any run)
- allowed deploy path: <e.g. "Cloud Build from main only"; nothing else deploys>
- who runs it: <orchestrator after the user's yes | the user only>
- forbidden: <e.g. deploys from a dev machine, temp/test versions in prod, direct DB edits>
- read live state: <commands that print traffic split, serving versions, flags>
- prod data scripts: <allowed? who runs them? test account rules>

## Shared resources (leases)
- devices: <name/serial, allowed ops, never-touch devices, baseline to restore after each use>
- heavy slots: <max builds/emulators/suites at once, default 2> · load limit: <e.g. load average 1.5 × cores>
- deploys: <deploy slots, environments>

## Test environment
- where the integration check runs: <prod | staging | local> — <why, e.g. "production: no users yet; staging is stale">
- test data: <scripts/runbooks/skills that seed it; fixtures to keep between runs>

## Accounts and browsers
- <service> → <browser + profile, account> (e.g. "cloud console, analytics → browser X, profile Work"; "GitHub PRs → browser X, profile Personal"; "never the built-in browser")
- sign-ins the user does by hand: <OTP, phone numbers — never written to files>

## Reviews
- review cadence: milestone | goal (default milestone)
- external PR reviewers: <bots or people whose comments must be fixed and who must approve before the base merge | none>
- UI rules: <e.g. "new screens only: design source of truth + UI review skill; existing screens untouched" | none>

## Gates
- merge gate (required): contains base + CI green + merge review + real-system check on the exact head · real-system check: <how, what counts> | none — <reason>
- merges need: milestone → run branch: no ask · run branch → base: <user yes>
- deploys need: <user yes>
- standing grants (if any): <e.g. children may push own feature/* + draft PRs>

## Board
- <project board / tool, columns, fields> · orchestrator may edit: <yes/no/ask>

## Decision-log protocol (optional)
- <tool/steps children call before and after a decision | none>

## Standing decisions
Seeded into every run's DECISIONS.md. One line each; add the project-wide ones a run
learned at its close-out.
- <e.g. "tests run locally; no paid CI runs">

## Heartbeat
- heartbeat: 5m
