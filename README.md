# Orchestrate Task

An agent skill for running large work as **parallel milestone sessions** managed by one
orchestrator chat. Works on **Claude Code**, **Codex**, and **Gemini CLI / Antigravity /
any agent CLI**.

The orchestrator plans the work into milestones, starts one child session per milestone
(own worktree, cut from one run branch), and then acts as their manager: it hands out
one goal at a time, reviews every finished milestone, merges it into the run branch,
unblocks or guides stuck children, keeps them from sitting idle, and asks you only what
only you can decide, one question at a time.

Parallel work costs more tokens than sequential work. Use this when it clearly saves
wall-clock time on work that splits into independent milestones. For small features,
single-module refactors or debugging, ask the agent directly.

## How it works

1. **Platform and models.** Detects where it runs, discovers the models available
   *right now* (nothing is hardcoded), and proposes a model per role: `plan`, `review`,
   `work`, `principal`. You confirm or change it.
2. **Plan.** The `plan` model splits the work into milestones of 3–6 ordered goals
   (each ≤1 day, one evidence bundle, at most one approval gate). Every file has one
   owner; shared hotspots and cross-milestone contracts are frozen. The orchestrator
   checks the planner's claims against the code, has the `review` model check the
   contracts, then asks you to approve, with every open question in one numbered list.
3. **Children.** One run branch is cut from the base; one child session per milestone
   starts right away in its own worktree off that branch, briefed with its owned files,
   frozen files, contracts, standing decisions, test commands and done-definition.
4. **Strict TDD per goal.** Failing tests first (saved), minimal fix (saved), mutation
   check (revert the fix, new tests must fail).
5. **Manager loop.** A heartbeat sweeps every child, then handles each one that needs
   something: confirm the goal and send the next one, run the review, answer a blocker
   itself or with a concrete approach, grant a device lease, or queue a question for you.
   Children never message the orchestrator; it pulls their status files.
6. **Review every milestone.** Each goal is confirmed on its approved plan note and its
   evidence; the `review` model then judges the whole milestone against the run:
   tests, layering, contracts, cross-milestone and integration risk, looping review →
   fix → re-review on its own. Risky goals are reviewed one by one; `review cadence:
   goal` reviews every goal.
7. **Merge and integrate.** A reviewed milestone merges into the run branch without
   asking. When all are in, the integration check runs once there, on the real system.
   The run branch goes into the base, and anything deploys, only after your yes.
8. **Clean up.** Emulators stop and the run's own merged worktrees are removed
   (branches kept); deleting merged branches and archiving children is one last card.

## A quiet chat

Children report all the time, but you only watch the orchestrator. So the chat shows
**one thing at a time**:

- **Needs you** (a blocker, an approval, a question) → one card with the orchestrator's
  recommendation. Reply "ok" or choose another option. The rest of the queue is just a
  count. Only a blocker jumps the queue.
- **Good to know** (goal done, review passed, test passed) → collected into a short
  digest every 30 minutes, or when you type `digest`.
- **Bookkeeping** → files only. Child updates that need nothing from you get no reply
  in the chat.

`BOARD.md` in the run folder always shows the full picture; `status` prints it.
`quiet`, `normal` and `verbose` change how much reaches the chat. Every line names its
milestone and goal, and every message ends with the question waiting for you, so it
isn't lost on a phone.

## Safety gates

Lessons from real runs, enforced on every run (`references/gates.md`):

- **Production:** the project's deploy policy is read first; live state is read before
  every change, and a state the orchestrator didn't set is never overridden; one
  approved step at a time.
- **Permission checks:** if one stops an action, nobody does it another way or in
  another session; it becomes a question for you.
- **Irreversible work** (backfills, migrations, deletes) answers a checklist before any
  code: dry run by default, empty results fail, prod interlock, bounded, undo plan.
- **Merges:** a milestone enters the run branch only after its review passed and its
  suite is green. The run branch's merge card is shown only when it contains the latest
  base, CI is green, reviews and PR comments are done, and the integration and
  real-system check passed on that exact head. A run waiting only for your merge stays
  in the blocker banner, with alerts, until merged.
- **Plans** check contracts against real responses, walk product rules through every
  user state, and note background cost. Finished milestones pick up approved backlog
  goals instead of sitting idle; heavy jobs share a load budget.

## Standing rules (you shouldn't have to repeat yourself)

Distilled from corrections repeated across real runs (`references/standing-rules.md`):

- **Asks only what only you can decide:** product choices, the base merge, prod,
  sign-ins, permissions. Starting children, next goals, reviews, run-branch merges,
  tests and cleanup just happen.
- **Remembers:** every general answer goes into the run's `DECISIONS.md`, is read
  before every question, and can be saved into the project config for the next run.
- **Explains plainly:** cards say what the problem is with an example, options with
  effort, a recommendation, and what happens if you say nothing.
- **Tells you where things stand:** digests and `status` carry %, ETA and what waits
  on you, or "Nothing waits on you".
- **Does it itself:** reads logs, data and screens instead of asking; seeds test data
  by script; asks for your hands only for sign-ins and OTPs, all at once.
- **Root cause first, verified on the real system;** in-scope bugs fixed in the run,
  out-of-scope ones filed and listed.
- **`away`:** everything you'll be needed for in one list, then it runs unattended.

## Dashboard

A local web page for the run, the same for every agent platform:

```bash
python3 ~/.claude/skills/orchestrate-task/dashboard/server.py <run folder> --open
```

- One decision at a time: blockers first, then merges, approvals and questions, each
  with its options, recommendation and evidence. Your answer goes to `ANSWERS.md`;
  the orchestrator applies it on its next check, exactly like a reply in the chat.
- Milestone tracks with a station per goal and a merge square; click one for its goals,
  evidence, latest events, and pause/resume.
- A side chat on any card, option or milestone: a read-only helper (the run's review
  model) answers from the run files, one model call per question. "Add to my answer as
  a note" carries a reply into your decision.
- Local only: bound to 127.0.0.1 with a per-session token. Python 3 standard library,
  nothing to install. Try it on the bundled sample: `dashboard/sample-run`.

Details: [references/dashboard.md](skills/orchestrate-task/references/dashboard.md).

## Commands

| You type | Does |
|---|---|
| `/orchestrate-task <goal or tickets>` (Codex: `$orchestrate-task …`) | Start a run |
| `… resume <run folder>` | Continue a run from its files, e.g. in a new chat |
| `… models` | Show the model for each role |
| `… models set review=codex:<model>@high` | Change a role (`plan` and `review` may use another platform's CLI, read-only) |
| `… models refresh` | Rediscover models |
| `… platform` | Compare the platforms installed on this machine and get a recommendation |
| `status` / `board` / `blockers` · `next` · `digest` · `details M3` (mid-run) | Board · current or next card · news · one milestone's recent events |
| `quiet` · `normal` · `verbose` (mid-run) | How much reaches the chat |
| `dashboard` (mid-run) | The command that opens the run's local page |
| `away` · `back` · `cleanup` (mid-run) | Answer everything up front, then run unattended · catch up · clean up what is merged and tested |

## Platforms

| | Claude Code (desktop app) | Codex (app) | Gemini CLI / Antigravity / any CLI |
|---|---|---|---|
| Children | Visible sessions in a sidebar group | Visible threads | Background headless runs + logs |
| Heartbeat | Built in (`loop`) | Built in (automation) | cron / launchd / shell loop, or manual |
| Explicit-only | Yes | Yes | Gemini: `/skills disable orchestrate-task` + a custom command (see `platforms/cli-fallback.md`) |

Run `/orchestrate-task platform` to see which fits your machine.

## Install

The skill folder is `skills/orchestrate-task/` (keep `platforms/`, `references/`,
`agents/`).

```bash
git clone https://github.com/sandeep84397/orchestrate-task.git
```

Then link or copy the folder where your agent looks for skills:

| Agent | Location |
|---|---|
| Claude Code | `~/.claude/skills/orchestrate-task` |
| Codex | `~/.agents/skills/orchestrate-task` (or `$CODEX_HOME/skills`) |
| Gemini CLI | `~/.agents/skills/orchestrate-task` or `~/.gemini/skills/orchestrate-task` |

One clone with symlinks keeps every agent on the same version:

```bash
ln -s "$PWD/orchestrate-task/skills/orchestrate-task" ~/.claude/skills/orchestrate-task
```

```bash
ln -s "$PWD/orchestrate-task/skills/orchestrate-task" ~/.agents/skills/orchestrate-task
```

Restart the agent if the skill doesn't appear. On Claude Code and Codex the skill is
explicit-only: it never starts sessions unless you invoke it. Gemini CLI has no such
flag; see `platforms/cli-fallback.md` for how to keep it from activating on its own.

## Project config

Per-project facts (repos, test commands, devices and leases, frozen hotspots, gates,
board) live outside the skill at `~/.config/orchestrate-task/projects/<project>.md`.
The first run in a new project creates it from
`references/project-config-template.md` and asks you for anything it can't find.
Models are never stored there.

## Files

- [SKILL.md](skills/orchestrate-task/SKILL.md): commands, rules, phases
- [platforms/](skills/orchestrate-task/platforms): `claude-code`, `codex`, `cli-fallback` adapters and `choose-platform`
- [references/models.md](skills/orchestrate-task/references/models.md): discovery, roles, `models` commands
- [references/pull-loop.md](skills/orchestrate-task/references/pull-loop.md): manager loop
- [references/chat-ux.md](skills/orchestrate-task/references/chat-ux.md): what reaches the chat — lanes, cards, digest, board
- [references/gates.md](skills/orchestrate-task/references/gates.md): production, permissions, irreversible work, merge readiness
- [references/writing.md](skills/orchestrate-task/references/writing.md): how messages, cards and reports are written
- [references/standing-rules.md](skills/orchestrate-task/references/standing-rules.md): what runs without asking, run branch, cleanup, standing decisions, away mode
- [references/dashboard.md](skills/orchestrate-task/references/dashboard.md) and [dashboard/](skills/orchestrate-task/dashboard): the local web page, its card and answer files
- [references/](skills/orchestrate-task/references): plan prompt and template, child brief, status/register formats, goal review prompt
- [tests/regression-scenarios.md](skills/orchestrate-task/tests/regression-scenarios.md): replay checklist

## Validation status

The regression scenarios are replay checklists, not automated tests. The dashboard
has automated tests: `cd skills/orchestrate-task/dashboard && python3 -m unittest`. The milestone
process ran live on Claude Code (four milestones, Android + backend) before it was made
platform-neutral; the Codex and CLI adapters have not had a recorded live run yet.

## License

[MIT](LICENSE). Independent community skill; not an official product of Anthropic,
OpenAI or Google.
