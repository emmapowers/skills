---
name: plan-doc
description: Format for planning and design docs. Use when writing or updating a plan or design doc.
---

# Plan doc format

Before drafting, read the other plans in the repo and match their formatting.

## Scope and sources

- Match each section's detail to how far we've discussed it. Undiscussed areas stay brief.
- Track where each decision came from: me, you, or another branch. Work that exists only in a prototype or another branch is a source, not a decision.
- Mark statuses where they apply: **assumed** (we might change our minds), **tentative**, **open**.

## Structure

- One document, even when it gets large.
- Linked table of contents, subsections included. Every cross-reference links to its section.
- IDs for open questions, investigations and similar tracked items.
- Phases first, then design details, written in phase order.
- A phase that hasn't been designed yet says so at its start.
- Open questions live in the main body, numbered by phase (phase 1 starts at 1). Remove answered ones as we go; renumber once the doc is ready.
- Related supporting material goes in appendices.

## Writing

- Write for a **cold reader**: an engineer on the team who knows the product and codebase but not this discussion. Explain each thing before anything refers to it.
- Give each section enough detail to judge the design; finer details can stay in the source docs.

## Diagrams

- An SVG for each major section or concept, more than one where it helps.
- Let the layout show the design; keep the text inside boxes short.
- Render each to PNG and check every line lands where it should, then show it in chat.
