---
title: "Signals runs any research workflow. Ours is foresight"
summary: "Build a workflow from steps, choose the model for each one, and start from our foresight playbooks."
group: model
order: 1
---

# Signals runs any research workflow. Ours is foresight

We do foresight in [Signals](/signals), the research tool we build and use ourselves. Signals is a workflow builder: you put steps in order, choose the AI model and the instructions for each step, and decide what every result looks like. Our foresight approach is one way to set it up. It comes as playbooks that you can run as they are, change, or replace with your own.

## Build the workflow

A workflow is a list of steps. Each step does one job:

- generate signals
- merge near-duplicates
- find and verify sources
- score signals
- tag signals
- rewrite chosen fields
- write a longer text for a signal
- make an image for a signal
- group signals into frames
- write a report
- translate

Every step has its own model and its own instructions. A workflow runs over a whole scan, or over one signal from its own page. Guided mode walks a new user through the scan one step at a time. Advanced mode shows every workflow and every past run.

## Set the structure

The workspace decides what a result looks like, and every scan in it shares that structure:

- Categories and tags sort the signals.
- Scores are the measures each signal gets, such as impact or technology readiness level, each on its own scale.
- Frames group signals into a story, such as drivers of change or scenarios.
- Report types set the formats a report can take.

A playbook is a ready-made workspace: the structure plus the workflows. Ours include a horizon scan, a technology scan, an innovation radar, a risk radar, a competitive scan, a regulatory scan and an adjacency scan.

## Our foresight workflow

These are the steps our playbooks run, in this order.

### Brief

A scan starts with a briefing: the question, what is in scope, what is left out, and any limits. A chat assistant asks you questions and drafts the briefing. You edit it before anything runs.

### Scan

Several AI models answer the same briefing, each one on its own. Each model proposes signals: concrete developments that can be observed, sorted into the categories of the workspace. The [benchmark](https://signals.envisioning.com/benchmark) shows how each model performs.

### Merge

Different models often find the same development. The merge step joins near-duplicates into one signal and keeps the sources of each. Convergence counts how many signals were merged into one. A high count means several models found it. A low count means one model found it alone.

Signals with a high count are the expected ones. The surprises are usually among the signals that only one model found, so we read those closely. Any merge can be undone.

### Verify

A separate step looks for sources for every signal and judges each source: it supports the signal, contradicts it, is unrelated, or could not be opened. From its sources, a signal is marked verified or rejected. A person can override that judgment, and the override stays on the record.

### Score

Each signal gets the scores the workspace defines. A model gives the first score and its reasons. Experts then check the scores and correct them.

### Report and share

Signals writes reports from the signals, in the formats the workspace defines. The radar shows every signal by category and score. A shared link opens the radar to people without an account. Your AI assistant can read the same signals, sources and reports through the [Signals MCP server](/signals/agents). Signals can also translate the signals, reports and briefing into the languages the workspace sets.

### Update

Signals takes a snapshot before every workflow run, so each scan stays on record as it was. The next scan on the same briefing runs the same steps.
