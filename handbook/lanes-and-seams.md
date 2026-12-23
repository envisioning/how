# Every piece of work has one owner

"Who decides this?" If people have to ask, the team is slower than it looks. So every piece of work has one owner. The owner decides, and also says what an AI agent may do there. Where two people's work meets, a change is announced before it lands. A few rules apply to everyone, with no exceptions.

We call these lanes, seams and the floor.

High trust does not mean that nobody owns anything. We learned that the long way, and the story is in [We tried every org fad](what-we-tried.md).

## Lanes

Every repository and major area of work belongs to one **lane**. A lane has one owner: a co-owner or a functional lead (for example research and strategy, platform engineering, or design and client delivery).

A lane answers two questions at once:
1. **Who decides here?**
2. **What may an agent do here?**

Each lane chooses its own habits: CI shape, changelog format, ADR style, merge rights, and whether it runs an automated software factory at all.

- In a lane that runs a full factory, agents triage, build, verify, merge and deploy inside explicit reversibility tiers: Tier 0 (reversible internal work, autonomous), Tier 1 (reversible visible work, ship and log with an independent check and a 7-day overrule window), and Tier 2 (irreversible choices, pricing, security, privacy or external commitments, human approval required).
- In a lane that keeps merges in human hands, agents follow that repo's `AGENTS.md`, open pull requests, and never merge or deploy client work.

No owner forces a preferred workflow on another owner's lane. Autonomy grows because the boundaries are written down.

## Seams

A **seam** is any boundary where one lane's work is read by another lane's repository: an API contract, a shared package, a research data format, or design tokens.

Every seam follows three rules:
1. **The provider owns the seam.**
2. **Breaking a known reader is a breaking change**, even when the provider's own tests pass.
3. **Changes are additive first.** Remove or rename a field only after every reader has moved to the new one.

We list every shared seam in one place. A pull request that touches a seam names the readers it checked.

## The floor

Everything else is up to each lane. The exception is a small **floor** that every active repository keeps:

- **No credentials in Git.** Secrets live in environment stores or zero-knowledge vaults ([Keep](../factory/overview.md)), never in commits.
- **Automated secret scanning** on every pull request.
- **A clear `AGENTS.md`** at the top of the repo. It names the owner, lane, verify command, deploy target, and paths agents must not touch (with `CLAUDE.md` pointing to `@AGENTS.md`).
- **A security contact.**

## Needed twice

We do not invent process in advance.

- A proven shared rule lives in one place, and repos link to it. We never copy it into ten repos where the copies drift apart.
- A new practice stays a **candidate** until real work needs it twice. Only then does it become a standard.
- When a person corrects a draft or an agent's output, we write the correction as a one-line rule in the standard it belongs to. The next run does not repeat the mistake.

More in [Don't write a rule until you need it twice](../skills/needed-twice/SKILL.md).
