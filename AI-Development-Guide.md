# AI development guide

This page is for anyone contributing to demplan with the help of an AI agent. AI-assisted
contributions are welcome, and the maintainer uses AI tools too.

The project requires that **a person takes part in every contribution and shows how**: every
contribution carries the decisions behind it, in writing. AI-generated code submitted without
that decision context is not accepted, however good it looks.

- [Why the rule exists](#why-the-rule-exists)
- [What every contribution must include](#what-every-contribution-must-include): a decision
  record and evidence for claims about sources
- [What gets a contribution rejected](#what-gets-a-contribution-rejected)
- [Setting up an AI agent in this repository](#setting-up-an-ai-agent-in-this-repository):
  `AGENTS.md`, the two manuals, the hooks
- [A workflow that works](#a-workflow-that-works): six steps from design to pull request

## Why the rule exists

In democratic planning research, a wrong result does not announce itself. A coordination
procedure with a bug converges to a plan that looks reasonable, passes every structural check, and
ends up in a paper.

The reproduction work behind this library found how easily this happens in the published
literature. The published round counts come from a price-update rule that differs from the rule
printed in the book in two details: which round's imbalance multiplies the step, and a floor of
0.001 on the step. With the printed rule, the first five experiments converge one or two rounds
early.

AI tools make plausible code cheap to produce. They do not make it cheap to review, and they do not
take responsibility for what the code claims. Academic rigour needs someone who answers for the
change, chose between the alternatives, and showed with tests and runs that the result holds.
The decision record is how that person shows their work, so a reviewer can check the reasoning
instead of reconstructing it.

## What every contribution must include

Two things: a decision record, and evidence for every claim about a source.

**A decision record** for any change to behaviour, to a data model field, or to a rule in
`docs/spec.md`, in `docs/decisions/`. The format is in
[CONTRIBUTING.md](https://github.com/enshulv/demplan/blob/master/CONTRIBUTING.md#decision-records):
the decision, why, the alternatives rejected and why each lost, how to apply it, and a "Human in
the loop" section:

- **Decided by**: your GitHub handle. The person, not the tool.
- **AI assistance**: which tool helped with which parts: code, tests, analysis, text.
- **Verified by me**: the commands you ran and their results, the outputs you inspected, the cases
  you checked by hand.
- **Not verified**: anything you did not check yourself. An honest entry here counts in the
  contribution's favour.

Changes that need no decision record (a typo, formatting, a refactor with identical results) still
fill in the "Human in the loop" section of the pull request template.

**Evidence for every claim about a source.** If the contribution states anything about published
work, data or another implementation, give the original's location and a short quotation. If you
do not have the original, say so; the claim will not be merged without it.

## What gets a contribution rejected

Any one of these:

- Code without the decision context above
- "AI assistance: none" when there was some
- Tests that pass whether or not the code is correct, such as expected values copied from the
  implementation's own output
- Numbers that were not produced by a run, or that come without the command
- Citations or claims about sources that nobody checked against the original
- Answers to review questions that point at who wrote the code instead of at evidence (a test, a
  run)

## Setting up an AI agent in this repository

The repository is prepared for agents:

- **[`AGENTS.md`](https://github.com/enshulv/demplan/blob/master/AGENTS.md)** at the root lists
  the rules that apply to every task and points to two manuals.
- **Two manuals**, written as Claude Code skills and readable by any agent:
  - `.claude/skills/demplan-usage/SKILL.md`: using the library for research
  - `.claude/skills/demplan-development/SKILL.md`: changing the library, including the workflow
    and the citation check
- **Project hooks** in `.claude/settings.json`, loaded automatically by Claude Code:
  - before a commit, `tools/check_repo.py` runs and blocks the commit on any failure;
    `--no-verify` and force-pushing are blocked
  - when an edit adds something that looks like a citation to a Markdown file, the agent is
    reminded to check it against the original and to ask you for the source if it does not have it
- **CI** runs the same repository checks, rustfmt, Clippy and both test suites on Linux, Windows
  and macOS for every push and pull request.

With another agent, point it at `AGENTS.md` first.

## A workflow that works

1. **You decide, the agent drafts.** Settle the design with the agent before it writes code, and
   record the choices. When the agent proposes an option that touches the data model or builds in
   an economic assumption, that is your decision, not the agent's.
2. **Contract, then tests, then code.** Have the agent write the behavioural contract and the tests
   first, and read the tests yourself: they are the claim the code will be held to.
3. **Make the tests fail on purpose.** Break the implementation where a key test should catch it
   and watch the test go red. An agent can do the mechanics; you check that the right things break.
4. **Review in a fresh session.** Ask a new agent session, with no access to the first one's
   reasoning, to review the change adversarially: tests first, then code, every finding backed by a
   run. The development manual describes what it must deliver.
5. **Check every source.** Before you open the pull request, go through each claim about published
   work and confirm it against the original yourself.
6. **Write the "Human in the loop" section last**, from what you actually did.

## Questions

Open an [issue](https://github.com/enshulv/demplan/issues) if a rule here is unclear or seems to
get in the way of legitimate work. The rules exist to protect results, and they can be improved.
