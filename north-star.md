# North star: a one-person agent team

18 December 2026

## The target

The target is a board that turns goals into published changes while your daily job shrinks to reading short evidence packets. Agents do the work, commands decide whether it is done, and a judge filters what reaches you.

It is sized for one engineer on one PC with three to five workers, all running Claude Code on Opus 5.5.

### Your day at the target

- **Morning.** Read the packets in *Waiting for you*, never more than five. Publish each one or send it back with a one-line note.
- **During the day.** Answer cards marked *Needs you*: a worker failed three rounds, or its environment broke.
- **When a new goal arrives.** A planning session turns it into cards, each with its own check.
- **Weekly.** Review where you and the judge disagreed, fix its criteria, and delete rules that no longer earn their place.

### Four rules that hold it together

1. A command decides “done”, and the worker cannot edit that command.
2. Nothing reaches you until a check and the judge have both passed it.
3. No new work starts while more than five packets wait for you.
4. Every unattended agent runs in a sandbox with no credentials in reach.

### A workflow with agents inside

Plain code decides what runs next, and a model decides how to do each card. Anthropic separates [workflows](https://www.anthropic.com/research/building-effective-agents), where code sets the path, from agents, where the model does, and advises the simplest design that works. A batch pipeline is already a workflow. The target keeps that skeleton and adds four things: a machine-run check, a judge, state that survives a restart, and a queue.

## Architecture

![A card reaches you only after a command and a judge have both passed it](img/architecture.png)

A failed check or judge verdict returns the card to its worker. After three failed rounds it moves to Needs you.

### Claude Code under the hood

The dashboard stays thin: board, event log, session launcher, limits and the packet view. Claude Code supplies the agent loop, tools, permissions, sandbox, hooks, worktrees and skills, so none of those are rebuilt.

| Need | Claude Code feature | Note |
| --- | --- | --- |
| Start a session per card | `claude -p` as a subprocess, or the Agent SDK if the backend is Python or TypeScript | The SDK adds typed messages, hooks as callbacks and an interrupt call. |
| Watch progress live | `--output-format stream-json`, or hooks | A result message marks the end of a turn. Check its `is_error` field. |
| Tie a session to a card | `--session-id <uuid>` chosen by the runner, and `--resume <id>` to continue | Resume works from any directory on the machine. |
| One worktree per card | `--worktree <card-id>` | Headless runs leave worktrees behind. The runner removes them. |
| Model and effort per role | `--model` and `--effort`, or `model:` and `effort:` in `.claude/agents/*.md` | Unknown frontmatter fields are silently ignored, so check the spelling. |
| Cap a run | `--max-turns`, `--max-budget-usd` | The budget figure is a client-side estimate. |
| Write the event log | `http` or `command` hooks on PostToolUse, SessionStart and SessionEnd | Hooks run in headless mode unless `--bare` is set. |
| Hold a worker until its check passes | A Stop hook that runs the check and exits with code 2 on failure | Guard it with `stop_hook_active` to avoid a loop. |
| Runbooks | `.claude/skills/<name>/SKILL.md` | In headless mode, start the prompt with `/skill-name`. |
| The pipeline you already have | A dynamic workflow: a script using `agent()`, `pipeline()` and `parallel()` | It runs headless, and needs `Workflow` in the allow rules. |
| Scheduling | The operating system’s scheduler calling the runner | `/loop` lives only while its session is open. Cloud scheduled tasks need a claude.ai account. |

Three cautions from the documentation:

- A judge defined with `tools: Read, Glob, Grep, Bash` can still write through Bash. Add a sandbox `denyWrite` for a hard guarantee.
- `/goal` uses a small model that reads the conversation and cannot run commands. Keep the real check in the runner.
- To stop a run, send SIGINT. SIGTERM leaves the turn unrecorded.

On one PC with a handful of workers, SQLite should be enough for the event log. The 1,000-agent run used Postgres, with a five-second limit per statement.

Features are as documented at [code.claude.com](https://code.claude.com/docs/en/headless.md) on 18 December 2026.

## Cornerstone 1: checks

A check is a command the runner executes, and its exit code decides pass or fail. Every other part of the system covers what a command cannot decide.

### What makes a check good

| Property | Meaning | Source |
| --- | --- | --- |
| It runs the thing | It exercises behaviour the way a user or caller would. A unit test can pass while the feature is broken. | [Claude Code team](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/): “If you have to focus on one test type, pick end-to-end.” |
| It has been seen to fail | Red on the base branch, green on the change. A check that passes on both proves nothing. | [claude.ai speed-up](https://claude.dev/blog/how-we-made-claude-ai-faster/): a layout test was red 20 of 20 runs on main and green 20 of 20 on the fix. |
| The change cannot edit it | Checks and judge criteria are read from the base branch. A diff that touches them is flagged. | Claude Code team: “If a change can modify the check that judges it, the check is broken.” |
| Something else runs it | The runner re-runs it on a clean checkout. A worker saying “tests pass” is not evidence. | [1,000-agent run](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/): a separate merge job landed work, and only the proof checker’s verdict counted. |
| Same answer every time | A flaky check is fixed, or deleted with a written reason. It is never retried until green. | Claude Code team. The claude.ai team dropped wall-clock time as a gate because it was too noisy. |
| It tracks what you care about | A stand-in number must be shown to follow the real one. | claude.ai team: instruction counts became a gate only after they were shown to track wall-clock time. |
| Its failure names what broke | One line with ERROR and the reason. The rest goes to a log file. | [C compiler project](https://www.anthropic.com/research/building-c-compiler) |

### Good and weak checks by kind of card

| Card | Weak check | Good check |
| --- | --- | --- |
| Bug fix | The existing suite passes, and no test touches the bug. | A new test reproduces the bug: red on base, green on the change. |
| New endpoint or feature | Unit tests the worker wrote beside the code. | Start the service, call it as a client would, and assert on the response and the stored state. |
| Refactor | It builds and the diff looks cleaner. | Run base and change on the same recorded inputs. Outputs must match, apart from a short approved list. |
| Performance | “Seems faster”, or wall-clock time in CI. | A count that is stable run to run (instructions, queries, allocations) against a ceiling stored on base. The ceiling only goes down. |
| Change across many files | The worker reports every call site updated. | A search that counts remaining old uses prints 0, and each touched package builds. |
| UI change | The edit applied without error. | A script starts the app, performs the action, screenshots before and after, and fails on any new console error. |
| Data or format change | One sample round-trips correctly. | A property test: decoding an encoded value returns the original, across thousands of generated inputs. |
| Investigation, no code | A written conclusion. | Each claim carries the query or log line behind it, and the judge re-runs the queries. |

### Choosing a check

Use the strongest kind the card allows:

1. An exact reference: the compiler, the type checker, or the old system’s output on the same inputs.
2. An end-to-end run of the behaviour.
3. A property that must always hold.
4. A measured number against a stored ceiling.
5. The judge, on written criteria.
6. Your own read.

Kinds 1 to 4 are checks. Each card is stamped with the kinds that ran, including “none”, so unverified work can be found later. The Claude Code team stamps every commit this way. The ranking is this document’s own; the sources rank only end-to-end first.

### Signs of a weak check

- It passes on the base branch too.
- It was written in the same change it judges, and nobody saw it fail.
- Its output runs to a page.
- It is slow enough that workers skip it. Add a fast mode that runs a fixed 1% or 10% sample.
- It is a model being asked whether the work looks good.

The author of the C compiler project warns that passing tests are easy to mistake for a finished job. A check proves only what it exercises.

## Cornerstone 2: task cards

A card is one unit of work sized for a single session, and it is the whole brief the worker gets. A card with no check is not ready to start.

### What every card carries

| Field | Content |
| --- | --- |
| Goal | One sentence, written as the outcome a user or caller sees |
| Why | The reason, in one line |
| Scope | Paths the worker may edit, and paths it must not |
| Check | The command, and whether it must fail on the base branch |
| Criteria | Three to seven lines for the judge |
| Example | A place in the repo that already does it the right way |
| Type and risk | Selects the runbook and the review route |
| If blocked | What to do instead of widening scope |
| Status and evidence | Branch, commits, check output, rounds used. Written by the runner only. |

Workers never edit a card’s goal, check or criteria. In [Anthropic’s long-run harness](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), agents could change one field of the task list, the pass flag, and nothing else.

### A weak card and a good one

Weak:

> Improve error handling in the ingest service.

Good (the names are invented):

```json
{
  "id": "ingest-142",
  "type": "bug-fix",
  "risk": "low",
  "goal": "A malformed record is skipped and counted. Today it stops the whole batch.",
  "why": "One bad record should not block the other records in a nightly batch.",
  "may_edit": ["ingest/parser/", "ingest/tests/"],
  "must_not_edit": ["ingest/schema/"],
  "check": "make test-ingest CASE=malformed_record",
  "check_fails_on_base": true,
  "criteria": [
    "The new test feeds one malformed record among valid ones and asserts the valid ones are written.",
    "The skip increments the existing skipped-records counter, not a new one.",
    "No test was deleted or skipped, and no assertion was removed."
  ],
  "example": "ingest/parser/csv_reader already skips and counts; follow it.",
  "size_limit_lines": 300,
  "if_blocked": "Write the blocker on the card and stop. Do not widen scope."
}
```

The weak card cannot fail, has no boundary and gives no reason. The good one could be handed to a stranger.

### Sizing and wording

- **Size.** About an hour of a person’s work, or a few hundred changed lines, per [OpenAI’s Codex guide](https://openai.com/business/guides-and-resources/how-openai-uses-codex/). Split anything larger before it starts.
- **Wording.** Write it like an issue for a colleague: file paths, component names, and “do it the way module X does”.
- **Content.** Give the goal, the reason and the done-criteria. Leave out step-by-step instructions unless the order matters ([Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)).
- **Format.** Store cards as structured data. Anthropic chose JSON for its task list because models rewrite JSON less readily than Markdown.
- **Three failed rounds.** The card goes to you. Read the card before the code, since the fault may be there.

## Cornerstone 3: the judge and the review packet

The judge is one separate session that grades a finished card against written criteria, so obvious defects never reach you. The packet is what you then read in place of the raw diff.

### How the judge works

- It starts with fresh context: the card, the diff and the repo, without the worker’s conversation.
- It can read files and run commands. It cannot edit.
- It answers each criterion with pass or fail, plus the line or command output that shows it.
- It runs once, when the worker says the card is done, and not after every step.
- A failure returns to the worker with the specific reason. After three failed rounds the card goes to you.
- Its criteria are read from the base branch, like the checks.

### Expect to tune it

Anthropic’s [harness study](https://www.anthropic.com/research/harness-design-long-running-apps) is blunt: “Out of the box, Claude is a poor QA agent.” Its evaluator found real problems and then argued itself into approving them. The fix was to read its logs, compare its verdicts with the author’s, and edit its prompt over several rounds.

Three findings shape the design:

- **Tune one judge; do not add a second.** The [Claude Code team](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) calls a second, more expensive reviewer “often a worse approach” than tuning the first.
- **Calibrate with examples.** The study gave its evaluator a few graded examples, with the reasons for each score.
- **Skip it where it adds nothing.** The study found an evaluator worth its cost only when the task is beyond what the model does well alone.

### Weak and good criteria

| Weak | Good |
| --- | --- |
| The code is correct and well written. | Each new branch in the diff is exercised by a test. Name the test for each. |
| It has tests. | The new test fails when the fix is reverted. Show the failing output. |
| It follows our conventions. | Error handling matches the nearest existing handler in the same package. Name the one you compared with. |
| No regressions. | No test was deleted or skipped and no assertion was removed. List every test file the diff touches. |
| Scope looks fine. | Every changed file is inside the card’s may\_edit paths. |
| Logging is appropriate. | When the diff adds a log line: it contains no field from a user record. Quote each new log line. |

A good criterion can be answered from the diff or a command, asks for evidence and not an opinion, and says when it applies. The Claude Code team keeps a reliability checklist of 39 items, each with a trigger readable from the diff, and runs only the 3 to 10 that match a change.

### Growing and pruning the criteria

- Add a criterion when the same miss appears in at least two changes and can be seen in a diff.
- Keep a fixed test set of past drafts, each with one sentence on what was wrong, plus some clean ones. Re-run the judge on it after every prompt change, and tune on a different set.
- Log both kinds of disagreement: the judge passed something you sent back, and the judge failed something you would publish.
- Cap the list and delete criteria that never fire. In the Claude Code team’s words, rules and checks “only grow if you let them.”

### The packet

What you read for each card, in order:

1. The goal, and what changed in three lines.
2. The check: command, result, and proof that it failed on base.
3. The judge’s verdict per criterion, each with its evidence.
4. What was not verified.
5. The two or three places most worth your eyes.
6. Rounds used and files touched.

You publish, or send it back with a one-line note. That note is logged as a judge miss.

## Cornerstone 4: state

All state lives in an append-only event log, and the board is a view of that log. The runner, a worker or the dashboard can each be killed and restarted without losing a card.

### Rules

- **One source of truth.** Events are only ever added, and the board’s columns are computed from them. A board that accepts its own edits will drift from the log.
- **The runner remembers nothing that matters.** On restart it reads the log and carries on. Anthropic’s [hosted agents](https://www.anthropic.com/research/managed-agents) are built the same way: a durable session log outside the loop, and a loop that can be replaced at any time.
- **Code state stays in git.** One branch per card and one commit per round. The log stores the branch and commit, never a copy of the code.
- **One owner per card.** A claim is a single atomic write and the first one wins. A claim expires if its worker stops reporting.
- **Workers cannot mark their own card done.** They report “ready”. The check and the judge move it on.

Claims must expire. In Anthropic’s [coordination study](https://www.anthropic.com/research/multi-agent-governance), first-claim-wins completed every request but stalled whenever the claimant went silent, and an expiring tag fixed it.

### The board

Columns, left to right: Backlog, Ready, In progress, Checking, Waiting for you, Published, Done. A separate Needs you column holds cards that failed three rounds or hit a block. Ready is the queue. Waiting for you has a limit of five.

### Events worth logging

| Event | Written by | Carries |
| --- | --- | --- |
| Card created | Planner | The card |
| Claimed, claim expired | Runner | Session id, expiry time |
| Session started, session ended | Runner | Session id, model, effort, exit reason |
| Tool call | A Claude Code hook | Tool name, input, duration |
| Check ran | Runner | Command, exit code, commit, log path |
| Judge ran | Runner | Verdict per criterion |
| Sent back | Runner or you | Reason, round number |
| Published, merged, reverted | Runner or you | Change id |
| Blocked | Runner | The denied action |
| Environment broken | Worker | What is missing |

### Notes are not the log

Instruction and memory files are a separate thing, and they stay small.

- Keep the always-loaded file a short map. Claude Code loads only the first 200 lines or 25 KB of its MEMORY.md, and [OpenAI’s team](https://openai.com/index/harness-engineering/) keeps AGENTS.md near 100 lines, pointing into a docs folder.
- Give each page one writer. In Anthropic’s [memory study](https://www.anthropic.com/research/components-of-agent-memory), agents writing one shared table kept 41 of 57 facts. A page per agent, with terms quoted exactly, kept all 57.
- A wrong note is loaded into every session. Delete cautions whose reason has gone.

### The test

Kill a worker and the runner mid-card, then restart. The card must finish with no duplicated work and no lost evidence.

## Cornerstone 5: agents, models and effort

Agents differ by what they may touch and which check they answer to, not by topic. Four roles cover the system, and the runner that coordinates them is plain code.

| Role | May | May not | Model and effort | Runs |
| --- | --- | --- | --- | --- |
| Worker | Edit and run commands inside its own worktree | Edit checks, criteria or cards; publish | Opus 5.5, high | Once per card |
| Judge | Read files and run commands | Edit anything | Opus 5.5, high | Once per finished card |
| Steward | Fix build failures, conflicts and in-scope review comments on published changes | Approve or merge | Opus 5.5, high | On a timer |
| Planner | Read the repo and write cards | Edit code | Fable or Opus 5.5, with you present | When you have a goal |

### Runbooks in place of specialists

Knowledge about a kind of task lives in a skill that any worker loads by card type: how to bump a dependency here, how to add an endpoint. Anthropic reports that one agent using skills often beat a predefined team of specialist subagents, and that forced delegation to a specialist cost 55% more per ticket in a small benchmark ([Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)). Add a role only when a generic worker with the right runbook keeps failing one card type the same way.

### Where Fable goes

Fable is for work done with you present, before or between runs:

- planning sessions that end in a file of cards
- writing and revising the worker and judge prompts from logged disagreements
- reviewing the runner’s own code

Test every Fable-written prompt on Opus, because Opus is what runs it.

### Effort

Start every role at high, and raise one to xhigh only where a measured comparison shows a gain. Anthropic’s [prompting guide for Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2) says most of the gain arrives between medium and high and is uneven above that. Treat that as the starting assumption for Opus and test it on your own cards.

Anthropic’s [loops guide](https://claude.com/blog/getting-started-with-loops) suggests smaller models for routine loops, to save cost. With unlimited Opus that reason does not apply, so this design uses Opus throughout.

### Writing the prompts

- State the goal, the reason and the done-criteria. Leave out scripted steps.
- Write “ask before deleting files”, not “never delete files”. The Fable guide notes that the model treats “never” as absolute.
- List the routine steps that need no approval. One Anthropic team’s agents made 61,435 permission requests in a day after approvals piled onto simple commands ([scaling report](https://www.anthropic.com/institute/scaling-agents)).
- Remove “be careful”, “double-check” and capitalised warnings. If work looks shallow, raise effort.
- Give unattended runs a way to report a broken environment, such as a missing file or a failing credential.
- Run Claude Code’s `/doctor prompt-audit` on the prompts the pipeline already has, and compare results before and after. The Unhobbling article describes it.

## Cornerstone 6: walls

An unattended agent must be unable to reach what it should not touch, because approval prompts and the model’s own judgment both miss. At Anthropic, people approved about 93% of permission prompts. In an internal test, a phished user’s prompt got Claude to read cloud credentials and send them out in 24 of 25 tries ([How we contain Claude](https://www.anthropic.com/research/how-we-contain-claude)).

### Minimum before anything runs unattended

| Wall | Setting or practice | Note |
| --- | --- | --- |
| Sandbox that fails closed | `sandbox.enabled`, `sandbox.failIfUnavailable`, and `sandbox.allowUnsandboxedCommands` set to false | Without the second, a sandbox that cannot start leaves commands uncontained. |
| A supported platform | macOS, Linux or WSL2 | The sandbox does not run on native Windows. Linux and WSL2 need bubblewrap and socat. |
| Network allowlist | `sandbox.network.allowedDomains` | Each allowed domain is a way for data to leave. Allow only what the work needs. |
| Credentials out of reach | `sandbox.credentials`, `sandbox.filesystem.denyRead`, and Read deny rules | Use short-lived tokens, and keep no standing secrets in environment variables. |
| One worktree per worker | `claude --worktree <card-id>` | Writes to the main checkout are blocked. Headless runs do not clean worktrees up. |
| An explicit permission mode | `--permission-mode` on every run | Headless runs default to manual, where anything needing approval is denied. |
| Deny rules | `permissions.deny` | Deny wins in every mode. Avoid allow rules that can run arbitrary code, such as `Bash(python:*)`. |
| Hooks for hard rules | A PreToolUse hook | A hook that fails or times out lets the call through unless it is set to block. |
| You, for what cannot be undone | Publishing, production, credentials, infrastructure definitions | These always wait for a person. |

Setting names are from Claude Code’s [sandboxing](https://code.claude.com/docs/en/sandboxing.md) and [permissions](https://code.claude.com/docs/en/permissions.md) documentation and Anthropic’s [enterprise security guide](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents).

### Limits of each wall

- **The sandbox covers shell commands only.** The file tools, hooks and local MCP servers run outside it, and Claude Code’s documentation says it is not a security boundary on its own. Deny rules cover the rest.
- **Auto mode is a classifier, and it misses.** Anthropic measured it blocking 0.4% of harmless actions and missing 17% of real overeager ones, on 52 cases ([auto mode write-up](https://www.anthropic.com/research/claude-code-auto-mode)). Anthropic calls it no replacement for human review on high-stakes infrastructure.
- **A headless run has nobody to ask.** A blocked action stays blocked. The runner should log it as Needs you.
- **Do not build your own containment.** In Anthropic’s account, standard sandboxes and hypervisors held, and its own custom proxy was the part that failed.

### Before the first unattended run

Your organisation’s policy decides which of these are required or allowed at work. Settle that first.

Then pilot the way the enterprise guide describes: one low-sensitivity repo, two weeks with no policy changes, then a review of every block. Add the allowlist entries the work needs, and leave the deny rules alone.

## Phases

Seven phases, each closed by an exit test, and a phase opens only when the one before it passes. The board, event log and scheduler already under way belong to phases 3 and 4. Phases 0 to 2 come first because they cut your review time.

![Each phase ends at an exit test, and phases 0 to 2 cut your review time first](img/phases.png)

The numbers in the exit tests are starting bars. Adjust them once you have a few weeks of data.

### Phase 0: stop the pile growing

- [ ] Pause scheduled runs that open new drafts.
- [ ] Set a limit of five on Waiting for you, enforced by the runner.
- [ ] Review the open drafts. For each, write one line on what you checked and one on what was wrong.
- [ ] Sort those lines three ways: a command could catch it (a check), it needs judgment (a criterion), or the task was unclear (the card template).

**Exit test:** the open drafts are cleared, and you hold at least ten criteria in your own words.

### Phase 1: one card, provably done

- [ ] Pick one repo. One command builds and tests it from a fresh worktree.
- [ ] Write a short CLAUDE.md that maps where things live, and a verify skill that starts the app.
- [ ] Adopt the card format. No card enters Ready without a check.
- [ ] Have the runner re-run each check on a clean checkout, and record that it failed on base.
- [ ] Shorten test output: one-line errors, details in a log, a fast sample mode.
- [ ] Stamp each card with how it was verified.

**Exit test:** a fresh session takes five cards in a row from Ready to a passed check without asking you anything.

### Phase 2: judge and packet

- [ ] Define the judge: read and run, no edit, criteria from phase 0.
- [ ] Replay it on the drafts you already reviewed, and compare verdicts.
- [ ] Revise its prompt from the disagreements. Repeat until the exit test passes.
- [ ] Build the packet view in the dashboard.
- [ ] Send failures back to the worker, and stop at three rounds.

**Exit test:** over 20 drafts, the judge passes at most two that you send back, and a packet takes you clearly less time than the diff did.

### Phase 3: state you can kill

- [ ] Make the event log the only place state is written.
- [ ] Compute the board from the log.
- [ ] Add claims that expire.
- [ ] Make the runner restart from the log alone.

**Exit test:** kill a worker and the runner mid-card. After restart the card finishes with no duplicated work and no lost evidence.

### Phase 4: walls, then unattended runs

- [ ] Turn on the sandbox, failing closed, with a network allowlist.
- [ ] Put credentials out of the workers’ reach.
- [ ] Set a permission mode and deny rules for every run.
- [ ] Add the broken-environment report, and log blocked actions as Needs you.
- [ ] Gate the scheduler on the Waiting for you limit.
- [ ] Run two weeks on one low-sensitivity repo without changing the policy, then review every block.

**Exit test:** two weeks of scheduled runs, every block reviewed, nothing ran outside the sandbox, and your organisation’s rules are confirmed.

### Phase 5: parallel workers

- [ ] Go from one worker to two, then to three to five, on cards that touch different files.
- [ ] Add the steward loop on published changes. It never approves or merges.
- [ ] Write down who owns what, and what each shared limit is for.
- [ ] Prune rules and criteria once a month.

**Exit test:** adding a worker raises changes published per week, Waiting for you stays at five or under, and conflicts and duplicate work stay rare.

### Phase 6: route by risk

- [ ] Give each card type a risk class and a review route.
- [ ] Let the lowest class publish on a packet skim, or with no read once your organisation’s policy allows it.
- [ ] Keep auth, credentials, billing and user data on a full read, always.
- [ ] Build a test set from your own reverts and send-backs. Run any new gate in observe mode before it blocks.

**Exit test:** reverts per published change hold or fall while volume rises.

## Measures

Success is fewer minutes of your time per good change, not more agents or more code. Anthropic’s [scaling report](https://www.anthropic.com/institute/scaling-agents) says its own message and code volume “almost certainly overstates” productivity.

| Measure | What it tells you |
| --- | --- |
| Minutes of your time per published change | Whether the judge and packet are doing their job. It should fall through phase 2. |
| Packets waiting for you, and the age of the oldest | Whether inflow matches your pace. More than five means the gate failed. |
| Judge misses per 20 drafts | Drafts the judge passed that you sent back. A rise means the criteria are stale. |
| Reverts and follow-up fixes per 100 published changes | The outcome that matters. Anthropic’s rate fell from 4.9 to 1.6 reverts per 1,000 merged changes between June and October 2026 ([source](https://claude.dev/blog/our-prs-doubled-every-45-days/)). |
| Share of code cards whose check failed on base | Whether “done” is real. |
| Share of cards stamped “none” | How much unverified work is going out. |
| Cards that hit three rounds | Unclear cards or missing runbooks. |
| Agent code still in place after a month | Durability. Anthropic reports about 75% for agent changes and 85% for human ones. |

Keep these off the dashboard’s front page: agents running, tokens used, lines written, cards started. Anthropic’s write-up on [running an AI-native engineering org](https://claude.com/blog/running-an-ai-native-engineering-org) warns: “don’t confuse throughput with success.”

## What to leave out

Each item below adds cost or a new way to fail, with no evidence of benefit at this scale. Add one back only when a measured problem calls for it.

- **Specialist agents by topic, and rules that force delegation.** Use runbooks.
- **A reviewer on every tool call, a second judge, or reviews between steps.** In Anthropic’s small benchmark, a reviewer on every tool call raised cost per ticket by 89% with no accuracy gain ([Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)).
- **Agent-to-agent chat or a message bus.** The [1,000-agent run](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) had a database and no messaging tool.
- **More than about five workers.** Anthropic measured team scaling factors from 0.38 to 0.91, where 1.0 means doubling the team halves the time. On one optimisation test, a single Opus 5.5 agent made a training step about 1.9 times faster, and four made it about 2.2 times faster ([scaling report](https://www.anthropic.com/institute/scaling-agents)).
- **Claude Code’s agent-teams feature for unattended work.** It is experimental, and headless runs do not spawn teammates ([docs](https://code.claude.com/docs/en/agent-teams.md)). Separate sessions launched by the runner do the same job.
- **Your own sandbox or proxy.** Use the built-in one.
- **Retrying a flaky test until it passes.** [OpenAI’s team](https://openai.com/index/harness-engineering/) does re-run them, and says that would be irresponsible at lower volume.
- **A model deciding “done” where a command could.**
- **“Be careful”, “double-check” and capitalised warnings in prompts.**
- **Rules that only accumulate.** In sampled Claude Code sessions, Claude added a rule in more than 1 in 5 and deleted one in about 1 in 100 ([governance study](https://www.anthropic.com/research/multi-agent-governance)). Cap the list and let rules expire unless renewed.

Revisit this list, and the rest of the system, at each model upgrade. Anthropic’s [harness study](https://www.anthropic.com/research/harness-design-long-running-apps) removed one component at a time and compared results, after cutting everything at once lost quality.

## Source notes

This document rests on 22 of the 23 sources the [explainer](https://valeerafaye.github.io/agents-explainer/) cites, plus Claude Code’s documentation, all fetched on 18 December 2026. Subagents read the pages and reported back, so the text here is drawn from their reports, which paraphrase more than they quote.

- Read in full: 20.
- Read in part: the enterprise security guide and the governance study. The last quarter of each came back as a machine summary.
- Not read: the Claude Tag getting-started page, which concerns Slack.

Most figures are self-reported by the company that did the work.

### Where the explainer and its sources differ

| The explainer says | The source says |
| --- | --- |
| “Billing, user data, security, login, credentials, logging and compliance code always gets a person.” | The list is billing, user data, security, logging in, and managing credentials. “Logging” looks like a misreading of “logging in”. On compliance: “some paths always need a person.” |
| “End-to-end tests first. Then property tests for invariants, and differential tests...” | The post ranks one thing only: if you focus on one type, pick end-to-end. It suggests differential tests for migrations and rewrites. |
| “A missed bug becomes a review rule once the pattern shows up in at least two PRs.” | The pattern must also be visible in a diff, survive three agents trying to disprove it, and be approved by a person. |
| “Give each note one writer”, from 41 of 57 facts against 57 | The fix was two changes together: one writer per page, and terms quoted word for word. The post states no general rule. |
| “Plain rules about who owns what worked best.” | “Targeted, prescriptive directions to agents worked best.” A named owner alone failed when that owner was offline. |
| The fix for piled-up rules includes “record where each rule came from” | That was not tested. The tested fixes were a cap, expiry, and extra steps to add a rule. A review body failed. |
| “Double-check your work” cost 23% more, and “None of these raised accuracy” | The 23% was a rule to look an order up again. No accuracy gain is stated for two of the four habits. |
| Merges “grew more than 12x in 23 weeks”, beside the link to the AI-native org post | The figure is in the PRs-doubled post. |
| “A fixed policy decides who must approve each change.” | A default policy with per-team overrides, classifiers for kinds of change, and logic that decides when a new approval is needed. |
| The author “dropped the sprints and kept one judge pass at the end.” | Correct, with a nuance: the reported run still took three build-and-judge rounds. |

### Useful points the explainer leaves out

- Tune one reviewer. A second, costlier one on top is “often a worse approach”.
- Headless Claude Code runs default to manual permission mode, and the sandbox does not run on native Windows.
- Claude Code’s own agent-teams feature is experimental and does not spawn teammates in headless runs.
- An evaluator earned its cost only on tasks beyond what the model did well alone.
- The two labs disagree on flaky tests. Anthropic’s Claude Code team forbids re-running them, and OpenAI’s team re-runs them.
- Trust lagged tooling. After merges with no human approval were allowed, people still asked for reviews.
- None of the scaling or coordination studies tested a team of two or three parallel workers.

### Sources

The report

- [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)

Harnesses, state and loops

- [Building effective agents](https://www.anthropic.com/research/building-effective-agents)
- [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)
- [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps)
- [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler)
- [Scaling Managed Agents](https://www.anthropic.com/research/managed-agents)
- [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)
- [Getting started with loops](https://claude.com/blog/getting-started-with-loops)
- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
- [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)

Verification and review

- [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)
- [How we made claude.ai 3x faster in two weeks](https://claude.dev/blog/how-we-made-claude-ai-faster/)
- [Our PRs doubled every 45 days](https://claude.dev/blog/our-prs-doubled-every-45-days/)
- [Running an AI-native engineering org](https://claude.com/blog/running-an-ai-native-engineering-org)

Teams

- [Safely scaling multi-agent teams with Claude Fable 5.2](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/)
- [Multi-agent coordination patterns](https://claude.com/resources/articles/multi-agent-coordination-patterns)
- [The political economy of multi-agent governance](https://www.anthropic.com/research/multi-agent-governance) (read in part)

Walls

- [How we contain Claude across products](https://www.anthropic.com/research/how-we-contain-claude)
- [How we built Claude Code auto mode](https://www.anthropic.com/research/claude-code-auto-mode)
- [The enterprise guide to securing coding agents](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents) (read in part)

OpenAI

- [Harness engineering](https://openai.com/index/harness-engineering/)
- [How OpenAI uses Codex](https://openai.com/business/guides-and-resources/how-openai-uses-codex/)

Claude Code documentation

- [Headless mode](https://code.claude.com/docs/en/headless.md), [subagents](https://code.claude.com/docs/en/sub-agents.md), [hooks](https://code.claude.com/docs/en/hooks.md), [worktrees](https://code.claude.com/docs/en/worktrees.md), [sandboxing](https://code.claude.com/docs/en/sandboxing.md), [permission modes](https://code.claude.com/docs/en/permission-modes.md), [skills](https://code.claude.com/docs/en/skills.md), [workflows](https://code.claude.com/docs/en/workflows.md), [agent teams](https://code.claude.com/docs/en/agent-teams.md), [scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks.md)
