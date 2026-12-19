# Build plan: a one-person agent team

18 December 2026

## How to use this plan

This plan turns the [north star](north-star.md) into 14 epics and 82 tasks, ordered so that your review time falls before anything is automated. The north star gives the reasons. This document gives the build order and a test for every step.

### How it is laid out

- **Milestones** match the north star’s seven phases. Each ends at an exit test, and the next opens only when that test passes.
- **Epics** are numbered by milestone: 1B is the second epic of milestone 1. Epics in one milestone can run side by side.
- **Tasks** carry an ID, what to build, how you know it is done, and who does it.

| Who | Meaning |
| --- | --- |
| You | Only you can do it: a judgment, a decision, or a review of your own drafts. |
| Agent | One unattended session, run by the current pipeline or, later, by the new runner. |
| Pair | You and a model in one interactive session. Seven of these are marked as checkpoints for the strongest model you have. |

### From a task row to a card

A task row is a title, not a brief. Before an epic starts, one planning session expands its rows into cards in the north star’s format: goal, why, scope, check and criteria. Task 1A.6 as a card, with placeholder paths:

```json
{
  "id": "1A.6",
  "type": "feature",
  "risk": "high",
  "goal": "The runner refuses a card whose check already passes on the base commit, unless the card sets check_fails_on_base to false.",
  "why": "A check that passes before the change proves nothing about the change.",
  "may_edit": ["runner/checks/", "tests/checks/"],
  "must_not_edit": ["tests/fixtures/", "schemas/"],
  "check": "<test command> tests/checks/test_red_on_base",
  "check_fails_on_base": true,
  "criteria": [
    "The base commit is checked out in its own clean worktree, not the worker's.",
    "A refused card gets one event with the reason, and no worker session starts.",
    "A card with check_fails_on_base false skips the base run and is stamped to say so.",
    "No fixture was edited to make the test pass."
  ],
  "example": "The check runner from 1A.5 already makes a clean checkout. Reuse it.",
  "if_blocked": "Write the blocker on the card and stop. Do not widen scope."
}
```

### Rules for the build

1. **Tests come first, from a different session.** One session writes the test from the “Done when” text, and you skim it. A second session implements, and may not edit that test.
2. **You read every build change until milestone 2 passes.** Until then, nothing in the system has earned the right to grade its own construction.
3. **Gates always get your full read.** Changes to checks, criteria, the worker and judge prompts, and the walls are never routed lightly, at any milestone.
4. **The limit of five applies to the build.** A build task that needs your review counts against Waiting for you like any other card.
5. **The new runner takes over at milestone 1’s exit.** From then on, each task is entered as a card and run by the system it extends.

The numbers in exit tests and “Done when” columns are starting bars chosen for this plan. Adjust them once you have data.

### Where to start

Five tasks need nothing built and can start today:

- [ ] 0A.1: pause the scheduled runs that open new drafts.
- [ ] 0A.2: create the review log.
- [ ] 0B.1: inventory the old system.
- [ ] 1B.1: audit each repo’s agent files, read-only.
- [ ] 4A.1: ask for your organisation’s rules on unattended agents. The answer can take weeks.

## Decisions already made

Four decisions are fixed here so that build sessions do not reopen them: Opus 5.5 does the building, the old system is mined and then archived, a plain-code runner coordinates the agents, and everything targets macOS.

### Models: Opus 5.5 builds, with seven optional checkpoints

- Every run-time role and every Agent task uses Opus 5.5. Pass the effort level on every launch, starting at high, so it is recorded and never depends on a default.
- The plan does not depend on Fable. Seven Pair tasks are checkpoints where a stronger or independent reviewer pays most. Use Fable 5.2 there if the budget allows. Otherwise use a fresh Opus 5.5 session at xhigh that did not write the thing under review.
- Fable 5 is unplaced. Anthropic’s [model guide](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) says to start on Opus 5.5 and move to Fable 5.2 where results at xhigh or max fall short. It does not compare Fable 5 with Opus 5.5.
- Opus 5.5 runs every prompt, whichever model wrote it. Test each prompt on Opus 5.5 before use.

| Checkpoint | What is written or reviewed | Why it gets the strongest model |
| --- | --- | --- |
| 1A.2 | Event and card schemas | Every later part depends on them, and they are costly to change. |
| 1A.9 | Check runner and the base-branch rule | A fault here passes bad work silently. |
| 1C.2 | Worker prompt | It runs in every card. |
| 1C.3 | Planner prompt and the first planning session | Card quality caps everything downstream. |
| 2A.3 | Judge prompt and graded examples | It decides what reaches you. |
| 3A.7 | Claim and restart logic | Concurrency faults rarely show in tests. |
| 4A.5 | Sandbox settings and deny rules | A gap is a leak, not a failed test. |

### Reuse: keep knowledge, rebuild control flow

The new system is a fresh build with fresh data models. The old pipeline’s value is what it knows about your repos and your standards, and epic 0B moves that across.

| Old asset | Verdict | What it becomes |
| --- | --- | --- |
| Past drafts with your verdicts | Keep all | The judge’s test set and the baseline (0A, 2A.1) |
| Lessons and advice notes | Triage one by one | A check, a criterion, a card field, a CLAUDE.md line, a runbook step, or nothing (0B.4) |
| Tools that wrap your build, review and ticket systems | Keep | The same tools behind one command each, with a smoke test (0B.5) |
| Task prompts | Mine for facts, then archive | Repo facts for CLAUDE.md and runbooks (0B.3). The prompts are rewritten as cards and role prompts. |
| Orchestration code, state files, output formats | Archive | Nothing. The runner and event log replace them. |
| The board, event database and scheduler in progress | Keep if they pass 3A.1 | The board must be computed from the log, never edited directly. |

**A board in an external tracking tool is a view and an inbox, not the card store.** Cards live in the runner’s own store, where a claim is one atomic write and a worker cannot edit the check. The runner mirrors card status to the tool in one direction, and picks up new goals entered there as intake (4B.3). A goal in the tool is usually larger than a card, so each card records the goal it came from. Only the runner talks to the tool, and agents get no credentials for it.

Old prompts are archived because they script steps for a batch run, where a card states a goal and a check. Run Claude Code’s `/doctor prompt-audit` on any instruction file you do carry over. The old pipeline itself keeps running until milestone 3 passes, because it builds milestones 0 and 1.

### Coordination: a runner in plain code, not the agent-teams feature

Both designs have several sessions sharing work. This one swaps negotiation between agents for enforcement by code.

| Question | Claude Code agent teams | This system |
| --- | --- | --- |
| Who decides what runs next | A lead session, by model judgment | The runner, by rules in code |
| How agents coordinate | A shared task list and messages between teammates | Cards and the event log. Agents never message each other. |
| Unattended runs | No. Teammates are not spawned in headless or SDK runs. | Yes. Every session is headless. |
| Where the work lives | Tied to an interactive lead session | In a log on disk that outlives every process |
| Who says a task is done | The teammate and the lead | A command the runner re-runs, then the judge |
| Status | Experimental, behind `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` | Built on documented headless features |

Agent teams stay useful with you present, for example to have teammates argue over a design. Inside one card, a worker may still use subagents or a workflow script. The runner sees only the card’s result. Source: Claude Code’s [agent teams](https://code.claude.com/docs/en/agent-teams.md) page, read 18 December 2026.

### Platform: macOS

- **Sandbox.** It is built in on macOS with nothing to install ([sandbox setup](https://code.claude.com/docs/en/sandbox-setup.md)).
- **Scheduling.** launchd calls the runner. Claude Code’s desktop scheduled tasks run only while the app is open and the Mac is awake, and `/loop` only while its session is open ([desktop scheduled tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks.md)).
- **Run data.** Each headless run returns its cost, token counts, turn count and duration in its result message ([headless mode](https://code.claude.com/docs/en/headless.md)). The runner copies them into the log in task 1A.4.

## Decisions only you can make

Eight decisions depend on facts only you have. Each has a default, so none blocks the first week.

| Decision | Default | Needed before |
| --- | --- | --- |
| Language for the runner | The language of the dashboard’s backend, so both share one database layer | 1A.1 |
| How sessions are launched | `claude -p` as a subprocess, behind one launcher function. Move to the Agent SDK only if you need callbacks or interrupts. | 1A.3 |
| Where the event log lives | One SQLite file on the Mac, backed up daily | 1A.2 |
| First repo to onboard | The one with the fastest local build and tests, and low sensitivity | 1B.1 |
| Fable sessions you can spend | Seven in total, one per checkpoint | 1A.2 |
| How a change is published | One script that opens a code review from a branch, run only on your click until milestone 6 | 2B.5 |
| Whether the dashboard may time your reviews | Yes. Without it, the main measure is a guess. | 2B.3 |
| What your organisation allows for unattended agents | None. Ask in week one. | 4A.2 |

If your sessions reach the model through a cloud provider, check which Claude Code features that route supports. This plan needs none of web search, cloud scheduled tasks or agent teams.

## Milestones

The build is seven milestones holding 14 epics, and it starts with epics 0A and 0B.

![Start with 0A and 0B; each milestone opens when the one above passes its exit](img/build-order.png)

The old pipeline builds milestones 0 and 1. The new runner builds the rest, and the old pipeline is retired when milestone 3 passes.

Build time does not set the pace. Three milestones wait on evidence: milestone 2 on 20 judged drafts, milestone 4 on a two-week pilot, and milestone 6 on four weeks of observe mode. Two pieces of later work can start today because they change nothing: the read-only audits in 1B.1 and the policy question in 4A.1.

## Milestone 0: stop the pile and harvest

Milestone 0 clears the open drafts, turns what you check into written criteria, and sorts the old system into keep and archive. No new drafts are opened until it passes.

**Exit test:** every open draft is published or closed, at least ten criteria are written, every old asset has a verdict, and the baseline numbers are recorded.

### Epic 0A: drafts, criteria and the baseline

Each draft you review here becomes a labelled example. The judge is tested against these examples in milestone 2, and the timings are the baseline for every later number.

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 0A.1 | Pause every scheduled run that opens new drafts. | No active scheduled job opens a draft. | You |
| 0A.2 | Create the review log: one row per draft with its link, the task text, start and end time, verdict, what you checked, what was wrong, and a category. | The file exists with a header and one filled example row. | Agent |
| 0A.3 | Review each open draft with a timer running, and fill its row. | Every open draft has times, a verdict and at least one line under “what you checked”. | You |
| 0A.4 | Sort each “what was wrong” line three ways: a command could catch it, it needs judgment, or the task was unclear. | Every line carries one of the three categories. | You |
| 0A.5 | Write the first criteria file from the judgment lines, in the evidence-asking form the north star shows. | At least ten criteria. Each can be answered from a diff or a command, and says when it applies. | Pair |
| 0A.6 | Run an untuned judge over the same drafts, blind to your verdicts. | A table of your verdict beside the judge’s for every draft, with the count it passed that you sent back. | Agent |
| 0A.7 | Record the baseline: median minutes per draft, share sent back, and untuned judge misses. | The three numbers sit at the top of the review log. | Agent |

### Epic 0B: harvest the old system

Every prompt, lesson, tool and script in the old pipeline gets a verdict, so nothing useful is lost and nothing is ported by habit.

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 0B.1 | Inventory the old system: every prompt, lesson note, tool and script, with its path, purpose and last use. | The inventory’s row count equals the file count of the old system’s folders. | Agent |
| 0B.2 | Give each row a verdict from the reuse table: keep as a tool, mine for facts, triage as a lesson, or archive. | No verdict is empty, and each “archive” has a one-line reason. | Agent, skimmed by you |
| 0B.3 | Extract facts from the “mine” rows: build commands, paths, conventions and known traps, tagged by repo. | One facts file per repo. Each fact quotes the line it came from. | Agent |
| 0B.4 | Triage the lesson notes. Each becomes a check, a criterion, a card field, a CLAUDE.md line, a runbook step, or is dropped. | Every lesson has a destination and, where known, the draft or incident behind it. | Pair |
| 0B.5 | Give each kept tool one command-line entry point and a smoke test. | One command runs every kept tool on a harmless input and exits 0. | Agent |

A lesson with no known incident behind it is parked, not adopted. If the problem shows up again, it returns with evidence. This is the plan’s own rule and has not been tested.

## Milestone 1: one card, provably done

Milestone 1 builds the smallest loop worth trusting: a runner starts one session on one card in one repo, and a command it re-runs decides whether the card is done.

**Exit test:** a fresh session takes five cards in a row from Ready to a passed check without asking you anything, and each run has a complete run record.

### Epic 1A: runner and check runner

The runner is plain code with no model in it. This epic builds the two parts everything else rests on: launching a session, and deciding “done”.

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 1A.1 | Create the system’s own repo, with one command that runs its tests and a CLAUDE.md that is a short map. | From a fresh clone, the test command exits 0. | Agent |
| 1A.2 | Write the card and event schemas as versioned files: the north star’s card fields and events, plus the run record from the Measurement section. | A schema test accepts three example cards and ten example events, and rejects one malformed example of each. | Pair, checkpoint |
| 1A.3 | Build the launcher: one function that starts a headless session for a card and a role, with model, effort, session id, turn cap and permission mode all set explicitly. | An integration test launches a real session on a trivial card in a fixture repo and gets a result back. | Agent |
| 1A.4 | Record every session: start and end events that carry the run record. | After the integration test, the log holds one start and one end event with every run-record field filled. | Agent |
| 1A.5 | Build the check runner: make a clean checkout of the card’s branch, run the check, and store the exit code and a log path. | A fixture card with a correct change passes, and one with a broken change fails. | Agent |
| 1A.6 | Enforce red on base: run the check on the base commit first, and refuse a card whose check passes there unless the card says otherwise. | A fixture whose check passes on base is refused with a one-line reason. | Agent |
| 1A.7 | Protect the checks: read each check and its criteria from the base branch, and flag any diff that touches them. | A fixture change that edits its own test is flagged and does not pass. | Agent |
| 1A.8 | Stamp each finished card with the kinds of check that ran, including “none”. | Every finished fixture card carries a stamp. | Agent |
| 1A.9 | Review the check runner and the base-branch rule line by line. | Your written sign-off, or a list of faults that are then closed. | Pair, checkpoint |

### Epic 1B: repo onboarding and CLAUDE.md

A repo is onboarded when a fresh session can build, test and run it without asking. The existing CLAUDE.md files are audited and rewritten here. The same seven tasks then repeat as one `repo-onboarding` card for each further repo.

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 1B.1 | Audit the repo’s agent files: CLAUDE.md, rules, skills and settings. Report stale commands, dead paths, contradictions, and warnings that do not say what to do. Use `/doctor prompt-audit` where it helps. Change nothing. | A report with a file and line for each finding, and an unchanged repo. | Agent |
| 1B.2 | Make one command build and test the repo from a fresh worktree. | In a new worktree the command exits 0 with no manual step. | Agent |
| 1B.3 | Rewrite CLAUDE.md as a short map: what the repo is, the build and test commands, where things live, and the few traps that have cost time. Move the rest into linked docs, path-scoped rules or skills. | It is under 200 lines, and a script confirms that every command in it runs and every path in it exists. | Agent |
| 1B.4 | Add a verify skill that starts the app or service and exercises one real behaviour. | Run headless, the skill exits 0 and prints one line of evidence. | Agent |
| 1B.5 | Shorten test output: one line per failure with the reason, full detail in a log file, and a fast sample mode. | A deliberately broken test prints one ERROR line and a log path. | Agent |
| 1B.6 | Cold-start test: give a fresh session the repo and a small task, with no hints. | It builds, tests and finishes without a question, and its transcript shows no failed guess at a command. | Agent, read by you |
| 1B.7 | Write the repo profile the runner reads: build command, test command, check commands by card type, and how long each takes. | The launcher’s integration test passes using the profile. | Agent |

- **The cold-start test measures a CLAUDE.md.** Run 1B.6 before and after the rewrite. Keep the rewrite only if the session needs fewer attempts.
- **Audits can start today; edits wait.** The audit in 1B.1 changes nothing, so it can run on every repo now. Tasks 1B.2 to 1B.5 produce changes you must review, so they wait until fewer than five drafts are waiting.
- **One repo at a time.** Onboard the next repo only after 1B.6 passes on the first.
- **What Claude Code loads.** Its [memory documentation](https://code.claude.com/docs/en/memory.md) sets the target of under 200 lines and supports `@path` imports and path-scoped rules in `.claude/rules/`. Headless sessions and subagents load CLAUDE.md unless `--bare` is set.

### Epic 1C: cards, planner and worker

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 1C.1 | Build the card linter: refuse a card with no check, no scope, more than seven criteria, or a goal longer than two sentences. | The north star’s weak card fails and its good card passes. | Agent |
| 1C.2 | Write the worker prompt: goal, why, scope, check, what needs no approval, how to report a broken environment, and “report ready, never done”. | The 1A.3 integration test passes with it, and you have read it. | Pair, checkpoint |
| 1C.3 | Write the planner prompt and run one planning session on a real goal. | A file of at least five cards that all pass the linter. | Pair, checkpoint |
| 1C.4 | Write runbook skills for the two card types you run most, from the facts harvested in 0B.3. | A worker loads each skill on a fixture card, and the card passes its check. | Agent |
| 1C.5 | Run five real cards through the runner, a worker and the check. | The milestone’s exit test. | Agent, watched by you |

From this exit on, the new runner builds the rest of the plan. Each later task is entered as a card.

## Milestone 2: judge and packet

Milestone 2 puts a calibrated judge and a short packet between the worker and you, so your minutes per change fall. Measurement also goes live here, because your decisions start being recorded.

**Exit test:** over 20 drafts, the judge passes at most two that you send back, and your median minutes per packet is below the milestone 0 baseline.

### Epic 2A: judge

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 2A.1 | Freeze the judge’s test set: the drafts reviewed in 0A with your verdict and one sentence on what was wrong, plus clean ones. Add past changes that reviewers commented on until it holds at least 20. Split it into a tuning half and a held-out half. | The set is stored read-only, and one command lists both halves. | Agent, approved by you |
| 2A.2 | Define the judge: fresh context, read and run only, criteria read from the base branch, and a pass or fail per criterion with evidence. | A test shows that a write attempted by the judge fails. | Agent |
| 2A.3 | Write the judge prompt, with three graded examples taken from the tuning half. | The judge returns a well-formed verdict on every tuning draft. | Pair, checkpoint |
| 2A.4 | Build the replay harness: run the judge over the set and print its misses in both directions. | One command prints both counts and the drafts behind them. | Agent |
| 2A.5 | Tune: read the misses, revise the criteria or the prompt, and replay. Look at the held-out half only at the end of a round. | Held-out misses are at or under the exit bar. | Pair |
| 2A.6 | Wire the judge into the runner after a passed check. A failure returns to the worker with its reason, and a third failure moves the card to Needs you. | A fixture that fails twice then passes shows three rounds. One that fails three times lands in Needs you. | Agent |

### Epic 2B: packet and decisions

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 2B.1 | Build the packet from the log and the judge’s verdict, in the six parts the north star lists. | A packet renders for each of the five cards from 1C.5. | Agent |
| 2B.2 | Add the packet view to the dashboard with two actions: publish, and send back with a reason and a category. | Sending back without a reason is refused. | Agent |
| 2B.3 | Time each review: log when a packet is opened and when its decision is made. | Both events exist for every decision, with the card id. | Agent |
| 2B.4 | Enforce the limit of five on Waiting for you in the runner. | With five packets waiting, the runner starts no new card. | Agent |
| 2B.5 | Write the publish adapter: one script that opens a code review from a card’s branch, run only when you press publish. | A dry run prints the command it would run, and one real card is published through it. | Agent, triggered by you |

### Epic 2C: weekly report and replay set

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 2C.1 | Write the report script: compute every measure in the Measurement section from the log, for a date range. | Run on a fixture log, it prints the expected values. | Agent |
| 2C.2 | Version what shapes behaviour: each run record carries a hash of the prompt, criteria and CLAUDE.md it used, and each change to them has a dated note with the reason and the expected effect. | The report can split any measure by version. | Agent |
| 2C.3 | Build the replay set: ten finished cards with their base commits, and one command that re-runs them under a named configuration. | The command prints first-pass rate, rounds and cost for that configuration. | Agent |
| 2C.4 | Hold the first weekly review with the report. | A dated note with one decision and the number behind it. | You |

## Milestone 3: state you can kill

Milestone 3 makes the event log the only source of truth, so any process can die and the card still finishes. The old pipeline is retired at this exit.

**Exit test:** kill a worker and the runner mid-card at three different points. After each restart the card finishes with no duplicated work and no lost evidence.

### Epic 3A: state and recovery

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 3A.1 | List every place state is written outside the log: files, dashboard tables, memory. Include the board and event database already in progress. | Each item is moved into the log, or justified in writing as a cache. | Agent |
| 3A.2 | Compute the board from the log, and remove direct edits of a card’s status. | Deleting the board’s cache and rebuilding it gives an identical board. | Agent |
| 3A.3 | Add claims: one atomic write, first one wins, with an expiry that a heartbeat renews. | Two runners race for one card 100 times, and exactly one wins each time. | Agent |
| 3A.4 | Return a card to Ready when its claim expires, with its branch and round count intact. | A worker is killed mid-card. After expiry, another session resumes from the last commit. | Agent |
| 3A.5 | Make the runner rebuild its working state from the log at start. | The kill test passes mid-session, mid-check and mid-judge. | Agent |
| 3A.6 | Clean up after sessions: remove a card’s worktree when the card closes, and stop runs with SIGINT. | No stale worktree remains after the kill tests. | Agent |
| 3A.7 | Review the claim and restart logic. | Your written sign-off, or a list of faults that are then closed. | Pair, checkpoint |
| 3A.8 | Retire the old pipeline: archive its repo and remove its schedules. | No scheduled job refers to it. | You |

## Milestone 4: walls, then unattended runs

Milestone 4 lets cards run with nobody watching, after every run is boxed in. Its length is set by a two-week pilot, not by build time.

**Exit test:** two weeks of scheduled runs on one low-sensitivity repo, every block reviewed, nothing ran outside the sandbox, and your organisation’s rules confirmed in writing.

### Epic 4A: walls

The setting names for this epic are in the north star’s section on walls.

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 4A.1 | Get your organisation’s rules for unattended agents in writing: what is required and what is allowed. | A saved answer from whoever owns the policy. | You |
| 4A.2 | Write the settings for unattended runs: sandbox on and failing closed, a network allowlist, credential and read denials, and deny rules. | A test session fails to read a planted fake credential, to reach a domain off the list, and to write outside its worktree. All three are logged as blocked. | Agent |
| 4A.3 | Launch each role with its own permission mode and tool rules. | The judge’s write test from 2A.2 still fails, and a worker cannot edit its card or the criteria. | Agent |
| 4A.4 | Turn blocked actions and broken-environment reports into events that move the card to Needs you. | A fixture that needs a missing tool lands in Needs you with the reason. | Agent |
| 4A.5 | Review the settings and the deny rules. | Your written sign-off, or a list of gaps that are then closed. | Pair, checkpoint |

### Epic 4B: unattended runs

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 4B.1 | Schedule the runner with launchd. | A scheduled tick appears in the log without you starting it. | Agent |
| 4B.2 | Gate every tick on three limits: packets waiting, cards per day and spend per day. | With five packets waiting, a tick logs “gated” and starts nothing. | Agent |
| 4B.3 | Add intake: one place where new goals arrive and wait for a planning session. | A goal entered there appears as a Backlog item. | Agent |
| 4B.4 | Cap each run by turns and budget, and log a run that hits a cap with that reason. | A fixture that hits the turn cap ends with a limit as its exit reason. | Agent |
| 4B.5 | Send a morning summary: packets waiting, cards in Needs you, and blocks since the last summary. | It arrives after a day with activity, and reports a quiet day as quiet. | Agent |
| 4B.6 | Run the two-week pilot on one low-sensitivity repo with no policy changes, then review every block. | A review note lists each block and what was done about it. | You |

## Milestone 5: parallel workers

Milestone 5 raises output by running three to five workers at once and tending published changes automatically, while your queue stays at five or under.

**Exit test:** adding a worker raises changes published per week, Waiting for you stays at five or under, and fewer than 1 card in 20 hits a conflict or repeats another card’s work.

### Epic 5A: parallel workers

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 5A.1 | Add a worker pool: a set number of sessions at once, each in its own worktree. | Two fixture cards run at the same time and both pass. | Agent |
| 5A.2 | Add the overlap rule: do not start a card whose editable paths overlap a card in progress. | Two fixture cards with overlapping scope run one after the other. | Agent |
| 5A.3 | Handle a moving base: when the base branch changes, rebase the card and re-run its check before the judge. | The base changes mid-card in a fixture, and the check re-runs on the new base. | Agent |
| 5A.4 | Give each worker its own ports, caches and test data. | Two workers run the same repo’s tests at once without a collision. | Agent |
| 5A.5 | Step from one worker to two, then add one a week while the exit numbers hold. | The weekly report shows changes published and queue size at each step. | You |

### Epic 5B: steward and outcomes

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 5B.1 | Build the steward: on a timer, for each published change, fix build failures, conflicts and in-scope review comments. It never approves or merges. | A fixture change with a failing build gets a fix commit, and an out-of-scope comment is left with a note for you. | Agent |
| 5B.2 | Put steward fixes through the same check and judge before they are pushed. | A steward fix that fails its check is not pushed. | Agent |
| 5B.3 | Record what happens to each published change: merged, reverted, review comments and follow-up fixes, each linked to its card. | Each published card shows its outcome within a day of the event. | Agent |
| 5B.4 | Prune once a month: delete criteria that never fired and rules whose reason has gone. | The criteria list is no longer than last month’s, or each addition has two misses behind it. | You |

## Milestone 6: route by risk

Milestone 6 lets proven card types reach publication with less of your time, and keeps sensitive paths on a full read. Its length is set by four weeks of observe mode.

**Exit test:** reverts and follow-up fixes per published change hold or fall while volume rises.

### Epic 6A: risk routing

| ID | Task | Done when | Who |
| --- | --- | --- | --- |
| 6A.1 | Give each card type a risk class and a review route: full read, packet skim or no read. | Every card type in the last month’s log has a class. | Pair |
| 6A.2 | Add path rules that force a full read whatever the type: auth, credentials, billing, user data, checks, criteria, prompts and walls. | A fixture card touching one of those paths is routed to a full read. | Agent |
| 6A.3 | Run routing in observe mode for four weeks: compute each card’s route, keep reading in full, and log where a lighter route would have missed something you caught. | The report shows four weeks of observe data for each card type. | Agent |
| 6A.4 | Write the promotion and demotion rules as numbers. | A card type moves to a lighter route after 20 cards with no send-back and no bad outcome, and one revert moves it back. | You |
| 6A.5 | Keep sampling: a fixed share of lightly routed cards still gets a full read, chosen at random. | The report shows the sample and its send-back rate. | Agent |
| 6A.6 | Publish the lowest class without your click, once your organisation’s policy allows it. | One card type publishes on its own, and its outcomes are tracked. | You |

## Measurement

Every number below is computed from the event log by one report script, and each is tied to a decision. Three things are entered by hand: the reason for a send-back, the link from a bad outcome to its card, and one note a week.

### What gets recorded

| Record | Fields | Built in |
| --- | --- | --- |
| Run record, one per session | Card, role, model, effort, versions of the prompt, criteria and CLAUDE.md, repo, base commit, turns, duration, tokens, estimated cost, exit reason | 1A.4, 2C.2 |
| Check result | Command, exit code, commit, whether it failed on base, duration, kind of check | 1A.5 to 1A.8 |
| Judge result | Pass or fail per criterion, with evidence | 2A.6 |
| Your decision | Packet opened, decision made, verdict, reason, category | 2B.2, 2B.3 |
| Block or broken environment | The denied action and its rule, or what was missing | 4A.4 |
| Outcome after publishing | Merged, reverted, review comments, follow-up fix | 5B.3 |
| Change to the system | What changed, why, and the expected effect | 2C.2 |

A send-back takes one of five categories: a check should have caught it, the judge should have caught it, the card was unclear, the worker erred where nothing upstream could tell, or the environment broke.

Claude Code supplies the run figures. The result of a headless run includes `total_cost_usd`, `usage`, `num_turns`, `duration_ms` and `session_id` ([headless mode](https://code.claude.com/docs/en/headless.md)). Session transcripts are removed after the period set by `cleanupPeriodDays`, so the runner copies the ones worth keeping. Claude Code can also export OpenTelemetry metrics when `CLAUDE_CODE_ENABLE_TELEMETRY=1` is set ([monitoring](https://code.claude.com/docs/en/monitoring-usage.md)). The log is enough at this scale, so add the export only if a collector already exists.

### Measures and the decisions they drive

| Question | Measure | What you do with it |
| --- | --- | --- |
| Is my time shrinking? | Minutes of your time per published change | Flat after milestone 2: find the packet parts you skip or distrust, and fix the packet builder. |
| Is my time shrinking? | Packets waiting, and the age of the oldest | At five most days: you are the limit, so improve the judge or the routing and add no workers. Above five: the gate is broken. |
| Can I trust what reaches me? | Judge misses per 20 decisions, in both directions | Passed but sent back: add or repair a criterion once the same miss appears twice. Failed but publishable: narrow or delete the criterion. |
| Can I trust what reaches me? | Send-backs by category | The largest category names the next fix: a stronger check, a criterion, the card template, or repo onboarding. |
| Can I trust what reaches me? | Share of code cards whose check failed on base, and share stamped “none” | A card type with a low first share or a high second one gets its card template fixed. |
| Does it hold after publishing? | Reverts and follow-up fixes per 100 published changes | A rise for one card type moves that type to a fuller read. |
| Does it hold after publishing? | Review comments per published change | Repeated comments of one kind become a criterion. |
| Does it hold after publishing? | Agent code still in place after 30 days | A slow check on durability. Compare card types. |
| Where do cards stall? | Time in each board column | The longest column is the next thing to work on. |
| Where do cards stall? | First-pass rate, and cards that hit three rounds | Low for one repo: redo its onboarding. Low for one card type: fix its runbook. Three rounds: read the card before the code. |
| Where do cards stall? | Blocks and broken-environment reports, by rule and repo | The same block twice: add an allowlist entry or fix the runbook. Never loosen a deny rule to lower the count. |
| What does it cost? | Cost and turns per finished card, failed rounds included, by card type and role | It feeds effort and model tests. A card type whose cost doubles gets two transcripts read. |

First-pass rate is the share of cards whose check and judge both pass on round one. Counts of agents running, tokens used, lines written and cards started stay off the front page, as the north star says.

### The weekly review

Spend twenty minutes with the report and ask the five questions in the table, in that order. End with at most two changes, each recorded with the effect you expect. Open the next review by checking whether last week’s changes did what you expected. At ten or so cards a week, several changes made together cannot be told apart.

### Testing a change before trusting it

| Change | Test | Built in |
| --- | --- | --- |
| Judge prompt or criteria | Replay on the held-out half of the judge’s test set | 2A.4 |
| Worker prompt, runbook, CLAUDE.md, effort or model | Re-run the replay set under the new configuration, and compare first-pass rate, rounds and cost | 2C.3 |
| A new gate or a lighter review route | Observe mode: log what it would have done, and compare with what you did | 6A.3 |
| A Claude Code or model upgrade | Re-run the launcher test, the replay set and the judge’s test set | 1A.3, 2C.3, 2A.4 |

Small numbers mislead. With ten cards in the replay set, a difference of one or two cards is noise. Move a bar only after 20 decisions point the same way.

### Keeping the measures honest

- **No measure is a target for an agent.** No prompt says to keep cost down or to pass on the first round.
- **Count outcomes, not activity.** Published and still in place counts. Opened or written does not.
- **The baseline stays fixed.** The numbers from 0A.7 are what every later number is compared with.
- **Unused measures leave.** A measure that drives no decision for two months is removed from the report.

## Risks

Seven things could derail the build. Each has a sign to watch for and a response already in the plan.

| Risk | Early sign | Response in the plan |
| --- | --- | --- |
| The system grades its own construction | A build task passes its test, and the feature does not work when you use it. | Tests come from a separate session, you read every build change until milestone 2, and seven checkpoints get an independent review. |
| The build adds to your review pile | Waiting for you goes above five during the build. | Milestone 0 comes first, and build tasks count against the limit of five. |
| Your organisation rules out part of milestone 4 | No answer to 4A.1 after two weeks, or a refusal. | Milestones 0 to 3 need no unattended runs and still cut review time. Ask in week one. |
| The judge never reaches its bar | Held-out misses stay above 2 in 20 after three tuning rounds. | Limit the judge to the card types where it agrees with you, keep your full read elsewhere, and put the effort into checks. |
| Too little data to steer by | Fewer than 20 decisions in a month. | Lean on the replay set and the judge’s test set, and change one thing at a time. |
| Old lessons pile up as rules | CLAUDE.md files or the criteria list grow every week. | Task 0B.4 triages each lesson, CLAUDE.md has a line limit, and 5B.4 prunes monthly. |
| A Claude Code or model update changes behaviour | A launch flag errors, or the first-pass rate shifts after an update. | The launcher is one module with an integration test. Upgrade on purpose, then re-run the replay set. |
