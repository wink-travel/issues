---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
The product or service the report concerns.
<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**
- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** Public issue tracker for Wink products and services. There is no code in this repository.

**Verify with:**
- Not applicable

**Constraints for this repository:**
- This tracker is public: never include customer data, credentials or internal details.
- Use this template for triage and tracking tasks (e.g. consolidate duplicates, route to the right repository). Bug reports and feature requests have their own templates.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
