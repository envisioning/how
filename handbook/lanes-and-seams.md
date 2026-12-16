# Lanes, seams, and the floor

High trust does not mean ambiguous ownership. When we dropped "ownerless" and Holacracy, we replaced them with a simpler structure: **lanes**, **seams**, and a tiny **floor**.

## Lanes

Every repository and major area of work belongs to one explicit **lane**: a co-owner or functional lead (for example: research and strategy, platform engineering, or design and client delivery).

A lane answers two questions at once:
1. **Who decides here?**
2. **What may an agent do here?**

Each lane chooses its own internal habits: CI shape, changelog format, ADR style, merge rights, and whether it runs an automated software factory at all.

- In a lane that runs a full factory, agents can triage, build, verify, merge, and deploy within explicit guardrails.
- In a lane that prefers human merge control, agents follow that repo's `AGENTS.md`, open pull requests, and never merge or deploy client work.

No owner imposes a preferred workflow on another owner's lane. Autonomy scales because the boundaries are explicit.

## Seams

A **seam** is any boundary where one lane's work is read by another lane's repository: an API contract, a shared package, a research data format, or design tokens.

Every seam follows three rules:
1. **The provider owns the seam.**
2. **Breaking a known reader is a breaking change**, even when the provider's own tests pass.
3. **Changes are additive first.** Remove or rename a field only after every reader has migrated.

We list every shared seam in one place. A pull request that touches a seam names the readers it checked.

## The floor

Everything else is per lane, except a tiny **floor** that every active repository keeps:

- **No credentials in Git.** Secrets live in environment stores or zero-knowledge vaults ([Keep](../factory/overview.md)), never in commits.
- **Automated secrets scanning** on every pull request.
- **A clear `AGENTS.md`** at the top of the repo naming the owner, lane, verify command, deploy target, and paths agents must not touch (with `CLAUDE.md` pointing to `@AGENTS.md`).
- **A security contact.**

## Needed twice

We do not invent process in advance.

- A proven shared rule lives in one place, and repos link to it. We never copy it into ten repos where the copies drift apart.
- A new practice stays a **candidate** until a real run needs it twice. Only then does it graduate into a standard.
- When a human corrects a draft or an agent's output, we write the correction as a one-line rule in the standard it belongs to, so the next run does not repeat the mistake.
