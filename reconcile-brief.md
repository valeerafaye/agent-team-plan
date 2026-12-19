# Brief: reconcile the build plan with what already exists

You are helping one engineer move from a hand-run batch pipeline of agents to a small agent team that needs far less of their review time. Three documents are in front of you. This session turns them into one plan that fits the system as it actually is.

## What you have

- `north-star.md`: the target design and the reasons for it.
- `build-plan.md`: a build order of 7 milestones, 14 epics and 82 tasks, each with a "Done when" test.
- `<path to the summary>`: an account of what exists on this machine today. It covers the prompts, tools and lessons of the current pipeline, and the work in progress on a board, an event database and a scheduler.

How far to trust each:

- **The two plan documents were written without sight of this machine or its repos.** Their reasoning was checked against published sources, listed in the north star's source notes. Their assumptions about this environment were not checked at all. Their numbers are starting bars, and a few rules are marked as the plan's own and untested.
- **The summary is another agent's report.** It was written by an Opus 5.5 session from the files here, so it can have gaps and errors. The files themselves are on this machine. Where a decision hinges on a claim in the summary, open the file and check it.

## What the session is for

The build plan is generic and the summary is specific, and neither can be executed alone. The plan does not know what is already built. The existing work was not built to the north star's rules. The engineer needs one plan they can start executing tomorrow, with agents running on Opus 5.5 and nothing in it that the real system contradicts.

The output is a reconciliation and not a merge. A document that keeps everything from all three inputs would be longer and less usable than any of them.

## What to produce

In priority order, in case the session runs short:

1. **A reconciled build plan.** It keeps the milestones, epics and task IDs of `build-plan.md`, so earlier references still resolve. Each task gets a status: already done (name the file that shows it), partly done (say what remains), not started, or not applicable here (say why). A task the real system makes necessary gets a new ID at the end of its epic. A dropped task stays listed with its reason. Generic wording is replaced with the real names of repos, commands, tools and paths. This is the one document the engineer works from, so bring across whatever tasks depend on, such as the card format and the four rules. The north star stays the reference for reasons and sources.
2. **The harvest verdicts.** Epic 0B's table filled in for the real assets: each prompt, lesson file, tool and script, with its verdict from the plan's reuse table. For each lesson, say where it goes.
3. **Where you disagree.** Anything in the two plan documents that is wrong for this environment, or that you would do differently, with the reason and what you would do instead. The engineer wants this. The documents were written blind, and you can see what their author could not.
4. **Open questions.** Those only the engineer can answer, each with the default you assumed. The build plan's section "Decisions only you can make" lists eight. Answer the ones the summary settles.
5. **The first cards.** The tasks that can start right away, written as full cards in the north star's format, ready to hand to an Opus 5.5 session.

## What holds, and what is open

Treat these four as fixed unless you find a concrete reason they cannot work here. If you do, write it under "Where you disagree" and do not work around it quietly.

- The north star's four rules.
- The order: review time falls first, in milestones 0 to 2, before autonomy grows in milestones 3 to 6.
- Every task keeps a test for "done" that something other than the worker can run.
- The reuse rule: knowledge about the repos and the engineer's standards is carried over, and orchestration code and state formats are rebuilt.

Everything else is open: task wording and size, the numbers in exit tests, which tasks exist, and the choice of stack.

The pull to watch for is toward keeping existing work because it exists. Existing code earns its place by passing the same test a new piece would have to pass.

## How to work

- **The engineer is present.** Ask the questions that block you in one batch near the start. For anything else, choose the default, record it under open questions, and keep going.
- **This session reads and writes documents.** It changes no code and no configuration, and it publishes nothing.
- **Write for two readers.** One is the engineer. The other is a later Opus 5.5 session that will see a single card and none of this context, so each task must stand on its own.
- **Keep it as short as the content allows.** Where a part of the build plan needs no change, say so in a line and do not restate it.

## Done

The session is done when three things are true. The engineer could hand the first cards to the pipeline without reopening `north-star.md`, `build-plan.md` or the summary. Every task in the reconciled plan has a status. Each disagreement and open question is written down, not settled silently.
