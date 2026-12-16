# AGENTS.md

- **Owner:** Research & Strategy lane
- **Lane:** Public handbook & operating repository (`envisioning/how`)
- **Gate:** Manual review + privacy boundary check (no build step; pure Markdown)
- **Deploy target:** Public Git repository (future source for `envisioning.com/how`)
- **Do not touch:** `LICENSE.md` without explicit approval

## Purpose

`envisioning/how` is Envisioning's public repository of how we work. It is the superset of our operating philosophy: `envisioning/factory` is the operational subset for software repos, while `how` explains the whole institute (philosophy, dated essays, factory architecture, installable agent skills, and the foresight method).

The repository has two halves. **How we run the company:** `handbook/`, `journal/`, `factory/`, `skills/`. **How we do foresight:** `method/foresight.md`, one page (mz, 2026-12-16: one page only). It leads with Signals as a workflow builder (mz, 2026-12-16: "we have a workflow builder/harness with a foresight approach, not that we're inflexible"): the steps a workflow can use, the structure a workspace sets, the playbooks. Then our foresight workflow step by step (brief, scan, merge, verify, score, report and share, update), each step with its own diagram, in the tool's own words. It says nothing about methods we do not run. When Signals changes a step, this page changes with it. Frontmatter: `title`, `summary` (the card line), `group: model`, `order`. envisioning.com/how renders it at `/how/method/foresight`, with its diagram in `method-visuals.tsx`. Every claim matches the Signals code (envisioning/signals-ai, `CONTEXT.md` and the playbooks) or a recorded meeting, with no client names. A removed or renamed chapter needs a permanent redirect in envisioning.com `next.config.mjs`.

## Voice and style

- **Plain international English.** Internal context, transcripts, and notes often arrive in Brazilian Portuguese (`pt-BR`). Translate intent cleanly into plain, direct international English.
- **Short sentences. Concrete examples.** Avoid corporate jargon, startup clichés, and AI hype.
- **No em dashes.** Never use em dashes (Unicode U+2014) in prose. Use periods, commas, colons, or parentheses instead.
- **Envisioning first, Starlings after.** Lead with Envisioning's own operating philosophy and habits. Starlings is a separate product that grew out of them and should never be the centerpiece or punchline of an Envisioning component.
- **Name what you count.** Never state a count (e.g. "5 org models" or "4 facets") without listing the exact items in the same place.
- **Institutional `we`** in `README.md`, `handbook/`, `factory/`, and `method/`.
- **Signed by author** (e.g. `MZ`) in `journal/` posts.
- **Real patterns only.** Never invent fake company examples. When citing Envisioning's own tools (`Starlings`, `Docs`, `Keep`, `Core`, `Hindsight`, `Signals`, `Vox Silici`), describe what actually exists.
- **Keep factory links institutional and public.** `envisioning/how` (`factory/` and `skills/`) owns the public factory architecture and installable practices. Our private operational repo holds live repo maps, internal seams, and schedules. Never link public pages here to personal repositories (such as `michellzappa/factory`) or to private repos that return 404 to outside readers.

## Privacy floor (strict)

This repository is designed to be public. Never commit:

- **Individual partner names** in `handbook/` or `factory/`: refer to roles and lanes (e.g. *research lane*, *platform lane*, *design and delivery lane*). Signed `journal/` posts may carry the author's initials or public name.
- **Client names, prospect names, or private project details** unless explicitly public on `envisioning.com`.
- **Revenue targets, pricing internals, or financial figures.**
- **Internal hostnames, machine names, private URLs, tokens, or credentials.**
- **Unconsented private transcripts, emails, or Slack messages.**
- **Relationships still being negotiated.** Do not publish equity plans, partner tiers, role names or partner economics while the people involved are still agreeing them. Before you change what a page says about partners or ownership, check the latest internal agreement (meeting notes in Granola or Starlings) and say nothing public that contradicts it.

## Words for people

- **Co-owners** are the people who own and run Envisioning. **Partners** are people and organizations outside the ownership who work with us. Never use one word for both.
- Partnership is not one tier. Do not describe all partners as tool users or as transactional.

## Promotion rule

- Explore new ideas in `journal/`.
- Move a practice to `handbook/` only after it has been needed twice in real work.
- Extract a `skills/<name>/SKILL.md` when a practice is repeatable by an agent.
