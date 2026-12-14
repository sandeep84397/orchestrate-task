# Standing rules: what the orchestrator does without asking

Every rule here was a correction the user had to repeat across real runs ("why are you
asking me to start M6?", "merge into the run branch, we discussed it", "worktree hata
do", "status?", "samjha nahi"). They are defaults for every run. The project config and
`DECISIONS.md` may tighten or loosen them; the user's words in this run always win.

## 1. Ask only what only the user can decide

After the plan is approved, the run moves on its own. The user's "go" for routine steps
is always yes, so asking for it only costs hours (one run sat 4 hours on an "ok").

**Never ask, just do (and log it in FEED):**
- start every child after plan approval; start a queued milestone the moment a slot
  frees;
- send `NEXT`, `GUIDE`, `UNBLOCK`, `MERGE-BASE`; grant and revoke leases;
- run reviews and the review → fix → re-review loop until it passes;
- run tests, builds, emulators and device checks under leases;
- merge a finished milestone into the **run branch** (§2) once its gates hold;
- restart a stuck or crashed child; take over a goal a child can't finish (as a new
  child or a `GUIDE`, never in this chat);
- remove the worktrees this run created, once their work is merged and tested (§3);
- read anything it can read itself: code, logs, database rows, consoles, the screen.
  Check it yourself before asking the user a fact.

**Always ask (one card, `references/chat-ux.md`):**
- product decisions and scope changes (a real choice between options);
- merging into the **base** or any shared or release branch; pushing shared branches;
- deploys and every production change (`references/gates.md` §1);
- `[irreversible]` runs (`references/gates.md` §3);
- sign-ins, OTPs, credentials, and permission prompts (`references/gates.md` §2);
- deleting anything this run did not create, or anything not yet merged.

Before any question, check `DECISIONS.md` (§4). If it already holds the answer, act on
it and don't ask. When a permission the user already gave arrives, retry the blocked
step; don't drop it.

## 2. Run branch: contracts first, one branch per run, milestones merge into it

The flow, in the user's words: contracts ready → one branch for the run cut from the
base → one worktree per milestone cut from that branch → milestones finish on their own
→ merged into the run branch → tested there together → only then the base.

1. **Contracts before children.** No child starts until every contract (C1…) is frozen
   in PLAN.md and reviewed by the `review` role together with the plan (Phase 2).
   Milestones then build against contracts and fakes, never against each other.
2. **Run branch.** At setup, per repo, op `run branch` creates it from the base SHA
   (name from the project config, else `run/<run-name>`) in its own **integration
   worktree**. Every merge into it and the integration check happen in that worktree,
   never in the user's checkout. Every milestone's base branch is cut from it.
   Throwaway experiments get their own branch from a clean base, never the run
   branch.
3. **Milestone → run branch: no ask.** When a milestone's gates hold (all goals done,
   milestone review passed at its head, its own suite green), the orchestrator merges
   it into the run branch (`git merge --no-ff`, never rebase or force-push), runs the
   milestone's focused tests on the merged result, records the SHA, and logs it as a
   Digest item. A conflict or a red test → blocker for that milestone; nothing is
   forced.
4. **Run branch → base: one approval.** After every milestone is merged, an
   **integration child** in the integration worktree runs the integration check once
   (`references/gates.md` §4b). It also owns every later fix on the run branch (PR
   review comments, a rerun after the base moved), so the milestone children can be
   closed. Then one merge card for the whole run. Pushing the run branch, opening its PR, and resolving
   external PR reviewers' comments (the project config names them) happen before that
   card; the card says they are done.
5. Branch names are plain and stable: `run/<run-name>` and `run/<run-name>-M<n>-<slug>`
   unless the project config says otherwise. The user should never have to ask "which
   branch is this?" — every merge card and digest names the target branch.

## 3. Cleanup after the work is safe

Never during the run. When the run branch has passed the integration check (the work
is complete and tested), or when a milestone is merged and the user asks. Fixes after
this point go to the integration child, so nothing here is needed again:

1. Stop emulators and background jobs the run started; release every lease.
2. For each worktree the run created (recorded in REGISTER): check `git status
   --porcelain` is empty and its branch head is contained in the run branch; then
   `git worktree remove <path>` (never `--force`). The branch stays, so nothing is lost.
   Dirty or unmerged → leave it and list it in the close-out card.
3. Mark the milestone child sessions completed. The integration worktree and its
   child stay until the base merge, then go the same way.
4. At close-out, **one** card for what remains: "Delete <n> merged branches (local
   <n>, remote <n>) and archive <n> child chats?" with the counts and any reason to
   keep one. Merged local branches use `git branch -d` (refuses unmerged work). A
   project config `cleanup: auto` makes this step need no card.

## 4. Standing decisions (`DECISIONS.md`)

"I told you this before" is the most expensive message in a run. Every answer that is a
general rule, not a one-time choice, becomes a line in `<run>/DECISIONS.md`:

```markdown
| # | decision | from | applies to |
|---|---|---|---|
| D1 | Test on production; no staging (no users yet) | project config | all |
| D2 | Milestones merge into the run branch without asking | user, plan approval | merges |
| D3 | New screens only get the UI review skill; existing screens untouched | user, Q3 | M2, M4 |
```

- Seed it at Phase 0 from the project config's "Standing decisions" section.
- Read it at the start of every tick (the heartbeat prompt says so) and before every
  question.
- Paste the lines that concern a milestone into its brief and, when new, into its next
  `NEXT`.
- At close-out, offer in the cleanup card to copy the project-wide ones into the
  project config, so the next run starts with them.

## 5. Do it yourself; ask the user only for their hands

- The user's hands are needed only for sign-ins, OTPs, approval clicks and physical
  devices. Batch them: one card naming each device and the exact account for it
  ("emulator 1: the test admin account · your phone: your own number"), then carry on.
- Before a device test session: list the devices, install the latest build on each,
  then ask for all sign-ins at once.
- Seed test data with scripts and existing runbooks or skills (fixtures, test
  tournaments, moderation, votes), not by asking the user to click through the app.
  Reuse what worked in earlier runs; a new constraint needs a reason from the code.
- Use the browser profile and accounts the project config names for each service.

## 6. Engineering standards children inherit

- **Root cause before the fix.** A bug fix states how the bug got in, with evidence,
  before code changes. No shortcuts that hide the symptom; no unrelated behaviour
  change ("no functional drift").
- **Verify before claiming.** "Fixed" means the evidence shows it on the real system
  the plan names (device, server). Every completion and merge card says what ran
  where: suite, device or emulator, real server or fakes.
- **In-scope bugs are fixed in the run**, as a new goal in the owning milestone, not
  parked. **Out-of-scope work** never grows the run: it becomes a ticket (if board
  edits are granted) or a line under "Deferred" in REGISTER, and an investigation the
  user wants now goes to its own chat or run, so tracks don't mix.
- Architecture rules from the principal persona apply to every goal.

## 7. When the user is away

"Sleeping", "going out", "kal subah dekhenge", or `away`:
1. One message, as an exception to one-question-at-a-time: a numbered list of
   everything only the user can give that the next hours will need (sign-ins, gates,
   merges, product choices), each with a recommendation. "all ok" or "1 ok, 3 B"
   answers it.
2. Then work runs unattended: everything not waiting on the user continues; new
   questions queue; blockers still alert.
3. When the user is back (`back`, or any message): a digest first, then the top card.

"Hold", "pause", "abhi kuch mat karo" take effect at once (`PAUSE` to every child or
the named one). On "resume": a 3-line recap (where we are, what changed, what's next),
then continue.
