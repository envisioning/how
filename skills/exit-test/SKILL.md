---
name: exit-test
description: Write a concrete, one-sentence observable exit test for a milestone or deliverable instead of vague completion criteria or velocity metrics.
---

# Exit Test

Use this skill when defining a milestone, feature spec, or project deliverable.

## What makes a valid exit test

An exit test is a single observable hand-test a human can run against the live system to prove the milestone is done.

A valid exit test:
- Names the **actor** (who runs the test) and the **surface** (which live page, CLI, API, or artifact they open).
- Describes a **concrete action** and the **exact observable proof** that succeeds or fails.
- Contains **zero vague adjectives** ("better", "seamless", "improved", "robust").
- Can be verified in under five minutes without reading code or consulting a dashboard of story points.

## Pattern

> `<Actor> opens <live surface>, does <specific action>, and observes <verifiable result with provenance/evidence>.`

## Example

- **Weak:** "Improve research page conversion and add citations."
- **Strong:** "A reader opens a vocabulary term from search, clicks through to its canonical technology page and briefing page without hitting a dead end, and every evidence line links to a dated source."
