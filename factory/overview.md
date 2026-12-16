# The Envisioning factory

The factory is the operational subset of `envisioning/how`: the machinery that builds, checks, and ships our software and research repositories, with humans and AI agents working on the same ledger. Our private operational repository holds live repo maps, internal seams, and run schedules. The public architecture, rules, and installable skills live here in `factory/` and `skills/`.

## Code is part of delivery

Traditional research institutes and consultancies ship slide decks and PDFs. We work data first: code, schemas and structured data are the delivery, and a PDF or a deck is one view of that data. Clients still ask for documents, often to persuade colleagues who never saw the live tool, and we make them. They come out of the data, not instead of it.

When we study emerging technology or institutional adaptive capacity, we do not ship a one-off report that goes stale the week it is sent. We ship a live research surface: queryable datasets, open visual grammars, MCP endpoints, multi-model panels (`Vox Silici`), and public forecast-grading ledgers (`Hindsight`).

## Build the thin, exact tool

Most small teams work inside heavy SaaS built for 500-person enterprises. Our default is the opposite: **when an off-the-shelf tool fights how we work, build the thin 20% we actually need on top of our own data.**

Examples across our stack:
- **Docs:** Everything Envisioning knows in one database-backed corpus, writable by humans and agents via API or CLI, with local Markdown mirrors for Obsidian and zero per-folder permission walls.
- **Keep:** A zero-knowledge client credential vault built so leaving a shared password manager is not a downgrade. The server cannot read a secret, and there is deliberately no browser extension (avoiding a second trusted computing base).
- **Core:** A minimalist, open-source-first CRM (`Organizations`, `Contacts`, `Projects`, `Offers`, `Services`) designed to be extended directly by coding agents.
- **Hindsight:** A public record of 28,000+ dated forecasts (including our own 2011-2014 posters) graded against what actually happened, with full provenance.
- **[Starlings](https://starlings.work):** The workspace we run on, built as a separate company with Envisioning as its first customer. Humans and AI agents share the same live record: calls, chat, tasks, documents, and decisions filed by subject.

## How the factory runs

1. **Lanes govern autonomy.** Each repository declares its owner, lane, verify command, deploy target, and restricted paths at the top of `AGENTS.md`.
2. **One tracker for intake.** Tasks, issues, and research updates enter through explicit lifecycle labels (`needs-triage`, `ready-for-agent`, `ready-for-human`, `needs-decision`, `blocked`).
3. **Scheduled runs and human gates.** A lane can turn on scheduled runs that triage, implement, run quality gates and leave a morning report. Most lanes run on request. In human-gated lanes, agents open pull requests and never merge or deploy.
4. **Agents enroll as teammates.** In Starlings, an agent is not a sidebar chatbot. It enrolls as a workspace member, receives scoped tokens (optionally confined to one subtree), and writes with attribution to both the owning human and the agent name.
5. **Exit tests close milestones.** A milestone is done when a human runs its single-sentence exit test against the live system and verifies it works.
