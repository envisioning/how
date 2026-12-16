---
title: "Every scan runs the same steps, in Signals"
summary: "Brief, scan with several AI models, merge, check the sources, score, report and share."
group: model
order: 1
---

# Every scan runs the same steps, in Signals

We do foresight in [Signals](/signals), the research tool we build and use ourselves. Our own research, client projects and Instruments all go through the same steps.

## Brief

A scan starts with a briefing: the question, what is in scope, what is left out, and any limits. A chat assistant asks you questions and drafts the briefing. You edit it before anything runs.

The workspace sets the structure that every scan in it shares: the categories, the tags and the scores each signal gets. A playbook gives a first structure to start from, such as a horizon scan, a technology scan or a risk radar.

## Scan

Several AI models answer the same briefing, each one on its own. Each model proposes signals: concrete developments that can be observed, sorted into the categories of the workspace. The workspace decides which models run. The [benchmark](https://signals.envisioning.com/benchmark) shows how each model performs.

## Merge

Different models often find the same development. A merge step joins near-duplicates into one signal and keeps the sources of each. Convergence counts how many signals were merged into one. A high count means several models found it. A low count means one model found it alone.

Signals with a high count are the expected ones. The surprises are usually among the signals that only one model found, so we read those closely. Any merge can be undone.

## Verify

A separate step looks for sources for every signal and judges each source: it supports the signal, contradicts it, is unrelated, or could not be opened. From its sources, a signal is marked verified or rejected. A person can override that judgment, and the override stays on the record.

## Score

Each signal gets the scores the workspace defines, such as impact, technology readiness level or investment level. A model gives the first score and its reasons. Experts then check the scores and correct them.

## Report and share

Signals writes reports from the signals, in the formats the workspace defines. The radar shows every signal by category and score. A shared link opens the radar to people without an account. Your AI assistant can read the same signals, sources and reports through the [Signals MCP server](/signals/agents).

Signals can also translate the signals, reports and briefing into the languages the workspace sets.

## Update

A snapshot keeps each scan as it was. The next scan on the same briefing runs the same steps.
