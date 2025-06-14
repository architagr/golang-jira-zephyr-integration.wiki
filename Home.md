## 🚨 The Problem Statement
Modern development teams are increasingly embracing **TDD (Test-Driven Development)** and developer-owned quality, especially in setups where there’s **no dedicated QA team**. While this shift brings agility, it also introduces a new kind of silent risk: **missing or misaligned tests** for features or bug fixes.

Let’s be honest — we’ve all seen (or written 😅) a pull request that _“accidentally forgot the tests”_ because:

- The deadline was near.
- The reviewer skimmed through the test diff.
- Or, no one remembered which test was tied to which Jira ticket.

Without a strong test-review culture (which isn’t always realistic), it's easy for critical test coverage to quietly drift or decay. Test additions, deletions, and updates go unnoticed, and the next person to join the team is left wondering, “Wait, are we even testing this?”


***

## 🤔 Why Are We Doing This?

To bridge the gap between test implementation and feature traceability.

We want to:

- **Make testing more transparent** — without asking developers to do extra work.
- **Connect tests to stories** — so anyone can see what’s tested (or not) for each Jira ticket.
- **Make test coverage reviewable** — not by reading the code, but by looking at a neatly attached test report on Jira.

We're not just writing tests — we're turning them into **living documentation** and a **source of truth** for BAs, reviewers, and future devs.


***

## 😤 What Problem Sparked This Project?

It all started with a very familiar scenario:

> A developer closes a story, code looks good, PR is merged. But a week later... 🧨 an edge case fails in prod.
> On investigation, we realize: “Ah... we thought we had a test for that. Turns out, no one wrote it.”

We’ve experienced:

- Jira stories saying “tests added,” but there's no easy way to verify it.
- Test cases being renamed or deleted without traceability.
- No central way to audit test coverage per story — unless someone digs through `git diff`, `grep`, and hopes for the best.

This manual effort isn’t scalable, especially in fast-paced teams.


***

## 🎯 What Outcome Are We Aiming For?

We’re building a developer-first test automation framework in Go that:

- Runs test cases through GitHub Actions
- Captures all test additions, deletions, or updates
- Links those changes directly to the Jira story being worked on
- Pushes a test diff report as a comment or attachment to the Jira issue

Think of it as a "Swagger for tests" — but purely backend-driven, and tightly integrated with your dev flow.

This makes it easy for:

- Reviewers to check what tests were written
- BAs/QAs to validate coverage against acceptance criteria
- New team members to understand system behavior — right from the test suite

No UI, no new platform — just context-rich test metadata, automatically tied to your stories.


***

## 🔍 Where Did We See the Gap?

Despite all our GitHub workflows, coverage tools, and good intentions:

- There's **no automated system** that maps tests to the Jira story they belong to.
- There’s **no visibility for non-engineers** (like BAs or PMs) to confirm: “Yes, this story was properly tested.”
- There’s **no historical trace** of which tests changed with which ticket (unless you grep Git logs and pray).

So, this tool aims to answer:

> “What tests were written (or deleted) when we implemented this story — and do they make sense?”

By automating that answer, we raise the bar on quality, traceability, and peace of mind — without overburdening developers.