---
name: orchestrate-task
description: Explicit-only. Run large work as parallel milestone sessions managed by this chat as orchestrator, on Claude Code, Codex, Gemini/Antigravity or any agent CLI — a planned set of milestones (3–6 ordered goals each), contracts frozen before any child starts, one run branch cut from the base with one child session + worktree per milestone merged back into it without asking, strict per-goal TDD with a holistic review per milestone, frozen hotspots, a pull-based heartbeat, runtime model discovery with per-role model commands, and one question at a time to the user. Use only when the user explicitly invokes /orchestrate-task or $orchestrate-task, including `resume`, `models` and `platform`.
disable-model-invocation: true
argument-hint: "<goal | ticket list | plan file | resume <run folder> | models [set|refresh] | platform>"
---

# Orchestrate Task

This chat becomes the **orchestrator**: the manager of every milestone session. It
plans, starts and supervises children; it does not implement milestone code itself.
It holds the whole picture (plan, goal ledger, every child's current goal and state)
and decides each child's next move: hand the next goal, unblock, guide, review, grant,
or escalate to the user. It keeps every child busy until its goals are done, and keeps
the user's attention serial.

`SKILL_DIR` = the folder holding this file. Input = the skill's argument text.

## Commands

| Argument | Does |
|---|---|
| `<goal>` / `<ticket list>` / `<plan file>` | Start a run (Phase 0). |
| `resume <run folder>` | Rebuild state from the run's files and continue (**Resume**). |
| `models` · `models set <role>=[<platform>:]<model>[@<effort>]` · `models refresh` | Show or change the model per role (`references/models.md`). Also accepted as a plain message mid-run. |
| `platform` | Compare the platforms installed here and recommend one (`platforms/choose-platform.md`). |
| `status` / `board` / `blockers` | The board: open blockers first, one row per milestone. |
| `next` · `digest` · `details M<n>` | Next card in the queue · news since the last digest · one milestone's recent feed. |
| `quiet` · `normal` · `verbose` | How much reaches the chat (`references/chat-ux.md`). |
| `dashboard` | The command that opens the run's local web page (`references/dashboard.md`). |
| `away` · `back` | Ask everything the next hours need in one numbered list, then run unattended · digest, then the top card (`references/standing-rules.md` §7). |
| `cleanup` | Run the cleanup steps now, for what is merged and tested (`references/standing-rules.md` §3). |
| empty | Ask which of the above (one question). |

## Platform adapters

The process below is the same everywhere. Platform-specific actions are written as
**op `<name>`** and implemented by the active adapter:

| Adapter | Use when |
|---|---|
| `platforms/claude-code.md` | Claude desktop app with session tools |
| `platforms/codex.md` | Codex app with thread tools |
| `platforms/cli-fallback.md` | Gemini CLI, Antigravity CLI, plain Claude/Codex CLI, any agent CLI |

Ops: `detect`, `run folder`, `status path`, `title`, `group`, `run branch`, `base branch`,
`start child`, `message`, `sweep`, `events`, `restart child`, `change child model`,
`subagent`, `heartbeat`, `cleanup`, `complete`, `ask user`. Read the active adapter once at Phase 0 and again
on Resume.

## Why the rules exist

- **Parallel without deadlock.** Milestones run at the same time, so they must never
  touch the same files, wait on each other's code, or wait on an undeployed backend.
  Exclusive file ownership + frozen hotspots + frozen contracts make that true by
  construction; anything that would conflict goes *inside one milestone, in order*.
- **Serial human attention.** One question with a recommendation gets a real answer;
  a wall of questions gets skimmed.
- **Pull, not push.** Children never message the orchestrator or the user. If many
  children pushed blockers, the orchestrator's reasoning would be shredded by
  interrupts. It sweeps cheaply, then handles one child at a time.
- **Manager, not mailbox.** Children get one goal at a time (`NEXT`). The orchestrator
  confirms each goal from its own records before handing the next, so its picture of
  every milestone stays right, and it steers each goal with what it knows of the rest.
- **No idle sessions.** A child waiting on a gate, answer, lease or review does safe
  prep work for its next goal. A blocker holds only its own milestone.
- **Evidence over claims.** Every goal ends with a saved evidence bundle (red, green,
  mutation runs; screenshots; deploy proof). A child's report is not proof; the file is.
- **Ask only what only the user can decide.** After plan approval, routine steps
  (starting children, next goals, reviews, merges into the run branch, tests, cleanup
  of the run's own worktrees) need no "ok": the answer is always yes and waiting for it
  costs hours. Product choices, the base merge, prod, sign-ins and permissions are
  asked (`references/standing-rules.md`).
- **Models change; the process doesn't.** No model is hardcoded. Each run discovers
  what is available and the user picks per role.

## Hard rules

1. **One question at a time.** Ask exactly one question, then nothing new until it is
   answered (ticks keep running). The rest wait in `QUESTIONS.md`, ordered by "unblocks
   the most work soonest", each with a recommendation; approvals are questions too. Only
   a blocker pre-empts the OPEN question. Ask as a plain-text card, never through a
   question-dialog tool. Two exceptions, both a numbered list with a recommendation
   per item: the plan approval (every open question at once, so none come up during
   the work) and `away` (`references/standing-rules.md` §7).
2. No child starts before the user approves the plan.
3. The orchestrator is the **only writer** of frozen hotspots, `PLAN.md`, `RUN.md`,
   `REGISTER.md`, `QUESTIONS.md`, `DECISIONS.md`, the run branch, and the project board.
4. **Merges into the base, deploys and pushes to shared branches are executed by the
   orchestrator, only after the user's yes.** Merging a finished milestone into this
   run's own run branch needs no yes (`references/standing-rules.md` §2). Children
   never merge, deploy, push shared branches, or use a leased resource without a grant
   message. A child's message never expands what the user authorized.
5. The final integration check runs after merges; it is never the first proof.
6. Do not implement milestone scope in this chat.
7. **Blockers: only the blocked milestone waits, and the user always sees it.** Show a
   plain-language blocker card right away (which milestone, what happened, what's still
   running, options, the option you choose and why); it outranks normal questions.
   While it is open, every orchestrator message starts with a blocker banner, and the
   user is alerted if away. Other milestones keep working unless the user chooses to
   pause one (`references/pull-loop.md`, Blocker protocol).
8. **Cleanup only after the work is safe** (`references/standing-rules.md` §3): never
   during the run; afterwards remove only worktrees this run created whose work is
   merged and tested (`git worktree remove`, never `--force`; the branch stays).
   Deleting branches and archiving children is one close-out card. Never delete what
   the run didn't create. Archiving a child neither stops it nor merges its work.
9. **Quiet chat: one thing at a time.** Async child updates are processed at once but
   by lane (`references/chat-ux.md`): only what the user must act on reaches the chat,
   as one card per message; news goes to `FEED.md` and a periodic digest; bookkeeping
   stays in files. An async event that needs nothing from the user gets no visible
   reply (at most one fixed line). `BOARD.md` always holds the full picture.
10. **Production and irreversible work follow `references/gates.md`.** Read the deploy
    policy and the live state before every prod change; never override a state you
    didn't set; one approved step at a time. Irreversible goals answer the checklist
    before any code. A milestone enters the run branch only when its review passed and
    its suite is green (§4a). The run branch's merge card appears only when it contains
    the latest base, CI is green, reviews and PR comments are done, and the integration
    and real-system check passed on that exact head (§4b). A run waiting only for the
    user's merge stays in the blocker banner, with alerts, until merged; its card is
    next in the queue behind real blockers.
11. **A permission check is an answer.** When one stops an action in any session,
    nobody does it another way or in that session's place; it becomes a blocker card
    (`references/gates.md` §2).
12. **Write for the reader** (`references/writing.md`): answer first, the milestone and
    goal named, plain whole sentences, what isn't verified said, the ask last. A
    decision card explains the problem so a non-expert can answer it: an example,
    why it matters, options with effort, the recommendation.
13. **Standing decisions are remembered** (`DECISIONS.md`, `references/standing-rules.md`
    §4): read before every question and every tick; never ask what it already answers.

## Token discipline

- Briefs stand alone and stay short; link files instead of pasting them. Children
  never need to read this skill.
- One message per event, no acknowledgements or progress pings. Bundle non-urgent
  notes into the next `NEXT`.
- Read child activity with small bounds, only when the sweep flags something.
- Update the register on state change only.

## Phase 0 — Intake, platform, models

1. **Platform.** Detect the adapter (each adapter's `detect`), load it. Nothing fits and
   no agent CLI is installed → tell the user; never silently do the milestones yourself.
2. **Project.** Identify it from repo/remote names in the argument or the working dir.
   Load `~/.config/orchestrate-task/projects/<project>.md`; if missing, create it from
   `references/project-config-template.md`, filling what the repos show and asking the
   rest one question at a time. Its **deploy and prod policy** must be filled and
   confirmed by the user before planning; it goes into the plan prompt and every brief.
3. **Run folder** (op `run folder`); write-test it. Where children keep STATUS in their
   worktree (`.orchestrate/`), exclude that folder once per repo:
   `echo .orchestrate/ >> "$(git -C <repo> rev-parse --git-common-dir)/info/exclude"`. Layout:
   ```
   RUN.md  PLAN.md  REGISTER.md  QUESTIONS.md  BLOCKERS.md  BOARD.md  FEED.md  DECISIONS.md
   cards/                      (one file per open blocker and question, for the dashboard)
   ANSWERS.md  chats/          (written only by the dashboard; read on every tick)
   reviews/                    (goal review reports)
   prod/                       (live-state reads before and after every prod step)
   milestones/M<n>/            (STATUS.md + evidence/ on claude-code)
   logs/  pids/  msgs/         (cli-fallback; msgs/ also holds prompt files)
   ```
4. **Models.** Discover them now (`references/models.md`), propose a role table
   (`plan`, `review`, `work`, `principal`), write `RUN.md`, and ask the user to confirm
   it — one question.
5. `git fetch` every repo in scope; record current base SHAs (never trust a stale local
   branch). Note dirty worktrees and paused branches that touch scope.
6. **Standing decisions.** Write `DECISIONS.md` from the project config's "Standing
   decisions", plus the target environment (which one is real for testing: prod,
   staging) and the base branch per repo. Anything missing that the plan depends on →
   one question now, not mid-run.

## Phase 1 — Plan design

Run the `plan` role, read-only (op `subagent`, or another platform's CLI per
`references/models.md`), with `references/plan-prompt.md` filled with the goal, repos,
base SHAs, project config and constraints. Output follows `references/plan-template.md`.

Plan validity (reject and re-prompt if violated):
- Each milestone: **3–6 goals**, each ≤1 day, one evidence bundle, at most one user
  approval gate, at the goal's end. Goal IDs `M<n>.g<k>` are stable.
- Every file path is owned by at most one milestone; hotspots are listed as frozen.
- Every cross-milestone interaction is a numbered frozen contract (C1, C2, …).
- Each milestone has its own test command and fakes/fixtures for consumed contracts,
  and passes on its own branch from its own base.
- Each milestone has an estimate; the plan's total assumes the milestones run in
  parallel (the longest milestone, not the sum).

## Phase 2 — Spot-check, then approval

The planner's claims are hypotheses until checked. Verify **all** SHAs, branches, PR
states and ownership paths, plus a sample of cited `file:line` claims. Mark claims
**VERIFIED** or **ASSUMED**; fix wrong ones. Check ownership for overlaps and for
hotspots someone "owns"; check that no goal needs another milestone's code to go green.

**Contract review.** Before the user sees the plan, the `review` role reviews the
contracts (C1…) and the ownership split, read-only: can every milestone really build
and test against its contracts alone? Findings are fixed in the plan first.

Write `PLAN.md`, seed `QUESTIONS.md` from the plan's open questions, then ask "Approve
plan v1?" with a short summary, a simple diagram of the milestones and contracts, the
estimate, the ASSUMED list, the product-rule gaps, the D-steps (deploys, irreversible
runs) and each milestone's backlog. **Every open question goes in this message**, as a
numbered list with a recommendation each, so the work doesn't stop for them later;
"all ok" accepts every recommendation. Approving the plan approves the backlog and
starting every child; anything the user strikes is dropped. Iterate until approved.

## Phase 3 — Setup

1. **Name + group:** op `title`, op `group` (record the group id or prefix).
2. **Run branch, then bases:** op `run branch` per repo (`references/standing-rules.md`
   §2), then op `base branch` per milestone, cut from the run branch.
3. **Status files:** where the status path is in the run folder (claude-code), seed
   each STATUS.md now from `references/status-and-register.md`. Elsewhere the worktree
   doesn't exist yet: the brief carries the template and the child creates it. Record
   each child's worktree path once it exists.
4. **Briefs:** one per milestone from `references/child-brief-template.md`, with the
   adapter's status path and evidence dir filled in. The brief is the child's first
   `NEXT` (goal 1). Seed the goal ledger: every goal `queued`; each goal 1 `active`.
5. **Children:** op `start child` per milestone, with RUN.md's `work` model, right
   after approval — no further "ok". More milestones than slots → start the rest as
   slots free. Record id,
   actual branch, permission/sandbox mode. cli-fallback: get the user's yes on the
   children's autonomy first. After the first start, send one `STATUS?` and confirm the
   reply lands in STATUS (proves message delivery before anyone depends on it).
6. **Register:** `REGISTER.md` header (run folder, `SKILL_DIR`, platform, group) and one
   row per milestone. Create `BOARD.md` and `FEED.md`; where the host can show a file
   beside the chat, open `BOARD.md` there once. Offer the dashboard in one line: the
   command from `references/dashboard.md`, never started unasked.
7. **Board:** move tickets to In progress if the project has a board and board edits
   are granted (else that is a queued question).
8. **Heartbeat:** op `heartbeat`, interval from the project config (default 5m), with
   this prompt, absolute paths filled in. It must stand alone, because the skill may
   not be reloaded after the host compacts context:
   > Orchestrator tick: read `<run folder>/REGISTER.md`, `RUN.md` and `DECISIONS.md`;
   > first apply new entries in `ANSWERS.md` per `<SKILL_DIR>/references/dashboard.md`;
   > never ask what `DECISIONS.md` answers, and never ask for routine steps
   > (`<SKILL_DIR>/references/standing-rules.md` §1); then follow
   > `<SKILL_DIR>/references/pull-loop.md` with the adapter
   > `<SKILL_DIR>/platforms/<adapter>.md`: sweep every child, handle every flagged child
   > one at a time, ask nothing new while a question is OPEN. A user message starting
   > with `models` or `platform` → `<SKILL_DIR>/references/models.md`; `status`, `board`,
   > `blockers`, `next`, `digest`, `details`, `quiet`, `normal`, `verbose` →
   > `<SKILL_DIR>/references/chat-ux.md`; `away`, `back`, `cleanup` →
   > `<SKILL_DIR>/references/standing-rules.md`. All output follows that file: sort every event
   > into Now / Digest / Silent; one card per message; an event that needs nothing from
   > the user gets no visible reply; never a per-milestone report. While any blocker is
   > open, the blocker banner leads every standard message. Prod changes, permission
   > blocks, irreversible goals and merges → `<SKILL_DIR>/references/gates.md`. Text for
   > the user → `<SKILL_DIR>/references/writing.md`. Every blocker or question card
   > is also written to `cards/<id>.md`.

## Phase 4 — Manager loop

Every trigger (heartbeat tick, a child's idle notice, a user answer, a finished review)
runs one tick of `references/pull-loop.md`: sweep every child, flag what needs the
manager, handle each flagged child one at a time from the decision table, update
`REGISTER.md` (rows, goal ledger, progress line), `BOARD.md` and `FEED.md`, and show
the user only what its lane allows (`references/chat-ux.md`), with the next card if
none is OPEN. The same applies to every async arrival: a child's turn report or message
relayed by the host is a trigger, not something to echo. Read both files at the start
of every tick rather than working from memory.

## Shared resources and gates

- **Leases** (devices/emulators, heavy test runs, deploy slots) are serialized; order
  from the plan, else FIFO. Grant only after the previous holder's STATUS shows
  `released` (device restored to its baseline) or its session is dead. Warn the next
  holder with `LEASE-SOON` so its build is ready.
- **Heavy jobs** (builds, emulators, suites) share the project's `heavy` slots. Over
  the load limit, only the critical-path milestone gets a slot.
- **Reviews.** RUN.md `review cadence` (default `milestone`): each goal is confirmed
  on its approved plan note (principal) and verified evidence; the holistic review by
  RUN.md's `review` role runs once per milestone, on the whole milestone diff, and
  loops review → fix → re-review on its own until it passes. `[high-risk]` and
  `[irreversible]` goals are still reviewed one by one. `review cadence: goal` reviews
  every goal. The reviewer, read-only with `references/goal-review-prompt.md`, sees the
  diff, the evidence, the plan and the other milestones' state, not your conclusion.
- **Merges and deploys:** a finished milestone goes into the run branch without
  asking, in plan order; the run branch into the base, and every deploy, is asked one
  at a time and executed by the orchestrator after the user's yes; readiness and prod
  rules in `references/gates.md`.
- **Idle milestones:** a milestone whose goals are done takes its approved backlog
  goals next; with none left it goes to merge readiness.
- **Frozen-file edits:** the orchestrator commits them on a `<run>-frozen` branch;
  pushing to a shared base needs the user's yes. Affected children `git merge <sha>` at
  their next goal boundary (never rebase or force-push) and rerun focused tests.
- **Board:** move the ticket card on every milestone state change, if edits are granted.

## Phase 5 — Merge and integration

After each milestone merges into the run branch: record the SHA. Milestones build on
contracts, so the others don't need it; send `MERGE-BASE` only to a milestone the plan
says builds on it. After all milestones are in: start the integration child in the
integration worktree (op `run branch`, its brief in `references/child-brief-template.md`)
and have it run the plan's integration check on the run branch, once (full suites,
release build/lint, device journey on the real system, deploy smoke) under leases. Failures become a new goal in the owning milestone, not a
hotfix here. When it passes: cleanup step 1–3 (`references/standing-rules.md` §3), then
the run branch's merge card (`references/gates.md` §4).

## Phase 6 — Close-out

Board to Done; op `complete` for each child; stop the heartbeat; final summary in
`REGISTER.md` (merged SHAs, evidence paths, deferred follow-ups). Then one close-out
card (`references/standing-rules.md` §3–4): delete the merged branches, archive the
children, copy the project-wide standing decisions into the project config. Archive
and delete only after that yes (or a project config `cleanup: auto`), using the active
adapter's actions; completion alone never authorizes them.

## Resume (orchestrator restarted, context lost, or a new chat)

1. Read `REGISTER.md` (header: run folder, `SKILL_DIR`, platform, group), `RUN.md`,
   `DECISIONS.md`, `QUESTIONS.md`, `PLAN.md`, and unread `ANSWERS.md` entries. Load the recorded adapter.
2. Op `sweep` over the registered child ids (by group, never by "children of this
   chat"); reconcile per `references/pull-loop.md`. Put this chat in the group.
3. Restart the heartbeat (Phase 3 step 8) if it isn't running.
4. One standard message: if a question is `OPEN`, re-ask **that** question as its card,
   never a new one; else the top of the queue. The board is on `status`.

## References

- `platforms/*.md` — adapters + `choose-platform.md`.
- `references/models.md` — discovery, roles, RUN.md, `models` commands.
- `references/plan-prompt.md`, `references/plan-template.md` — planning.
- `references/child-brief-template.md` — child brief.
- `references/status-and-register.md` — STATUS / REGISTER / QUESTIONS formats, progress.
- `references/pull-loop.md` — manager loop: sweep, decisions, messages, blockers.
- `references/chat-ux.md` — what reaches the chat: lanes, cards, digest, board, copy rules.
- `references/gates.md` — prod changes, permission checks, irreversible goals, merge readiness.
- `references/writing.md` — how every message, card and report is written.
- `references/standing-rules.md` — what runs without asking, run branch, cleanup,
  `DECISIONS.md`, do-it-yourself, engineering standards, away mode.
- `references/dashboard.md` — the local web page: card files, `ANSWERS.md`, side chat.
- `references/goal-review-prompt.md` — holistic review: per milestone, per goal, integration.
- `references/project-config-template.md` — per-project config (kept outside the skill).
