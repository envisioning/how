# Agents need structure before they need prompts

You give an AI agent a careful prompt and still get poor work back. Often the prompt is not the problem. The agent does not know who owns the work, what it may change, how to check it, or when it is done. So every repository we run says those things in writing, and agents work on the same record as people.

We call this machinery the factory. It builds, checks, and ships our software and research repositories, with humans and AI agents working on the same ledger. It is the operational part of `envisioning/how`. Our private operational repository holds live repo maps, internal seams, and run schedules. The public architecture, rules, and installable skills live here in `factory/` and `skills/`.

## How the factory runs

1. **Lanes govern autonomy.** Each repository declares its owner, lane, verify command, deploy target, and restricted paths at the top of `AGENTS.md`. See [Every piece of work has one owner](../handbook/lanes-and-seams.md).
2. **One tracker for intake.** Tasks, issues, and research updates come in through explicit lifecycle labels (`needs-triage`, `ready-for-agent`, `ready-for-human`, `needs-decision`, `blocked`).
3. **Scheduled runs and human gates.** A lane can turn on scheduled runs that triage, implement, run quality gates and leave a morning report. Most lanes run on request. In human-gated lanes, agents open pull requests and never merge or deploy.
4. **Agents join as teammates.** In Starlings, an agent is not a sidebar chatbot. It joins as a workspace member, gets scoped tokens (optionally limited to one subtree), and writes under both the owning human's name and the agent's name.
5. **Exit tests close milestones.** A milestone is done when a person runs its one-sentence exit test against the live system and sees that it works.

## Code is part of delivery

Traditional research institutes and consultancies ship slide decks and PDFs. We work data first: code, schemas and structured data are the delivery, and a PDF or a deck is one view of that data. Clients still ask for documents, often to persuade colleagues who never saw the live tool, and we make them. They come out of the data, not instead of it.

When we study emerging technology or institutional adaptive capacity, we do not ship a one-off report that goes stale the week it is sent. We ship a live research surface: queryable datasets, open visual grammars, MCP endpoints, multi-model panels (`Vox Silici`), and public forecast-grading ledgers (`Hindsight`).

## Build the thin, exact tool

Most small teams work inside heavy SaaS built for 500-person enterprises. Our default is the opposite: **when an off-the-shelf tool fights how we work, build the thin 20% we actually need on top of our own data.** We do it all the time: see [We build the tools we need, all the time](../handbook/build-our-own-tools.md).

Examples from our stack:
- **Docs:** Everything Envisioning knows in one database-backed corpus. Humans and agents write to it through an API or CLI. It has local Markdown mirrors for Obsidian and no per-folder permission walls.
- **Keep:** A zero-knowledge client credential vault, built so that leaving a shared password manager is not a downgrade. The server cannot read a secret. There is deliberately no browser extension, so there is no second trusted computing base.
- **Core:** A minimal, open-source-first CRM (`Organizations`, `Contacts`, `Projects`, `Offers`, `Services`) designed for coding agents to extend directly.
- **Hindsight:** A public record of 28,000+ dated forecasts (including our own 2011-2014 posters) graded against what actually happened, with full provenance.
- **[Starlings](https://starlings.work):** The workspace we run on, built as a separate company with Envisioning as its first customer. Humans and AI agents share the same live record: calls, chat, tasks, documents, and decisions filed by subject.
