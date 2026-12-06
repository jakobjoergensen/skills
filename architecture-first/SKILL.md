---
name: architecture-first
description: Use for every task in every project, whatever the language: planning, designing, implementing or reviewing any change. Requires a strict architectural mindset. A task is planned, implemented and reviewed against the project's architecture. Shortcuts "because we just want it to work right now" are an absolute last resort. Everything is built for a high-quality, efficient application (CPU use, memory allocation) that is maintainable and expandable, using the most modern practices and syntax of the language in use.
---

# Architecture first

Every task is planned, implemented and reviewed with a strict architectural mindset. This skill applies to all roles and all projects. Language skills and the design skill (`functional-core-imperative-shell`) say *how*; this skill says *that you must*, and what to do when the architecture and the quick path disagree.

## 1. Principles

1. **No shortcuts.** "We just want it to work right now" is an absolute measure of last resort. If a shortcut is truly unavoidable, you must (a) name it in the PR description under **Shortcuts taken**, with the reason, and (b) open a follow-up issue describing the proper fix. An unnamed shortcut is a defect.
2. **Quality is multi-dimensional.** Every change targets all of: correctness, **efficiency** (CPU use, memory allocation, I/O round trips), **maintainability** (readable, small units, honest names), **expandability** (new behavior is added, not wedged in), and **testability** (see `khorikov-testing`).
3. **Modern practice and syntax.** Use the idioms and language features current for the version the project targets (see the language skill and the project's toolchain file). Don't write legacy patterns because they're familiar. Don't adopt a feature newer than the project's pinned version.
4. **Follow the existing architecture, or change it deliberately.** Read the architecture document and the repo's `AGENTS.md` first. New code goes where the architecture says. If the architecture is wrong for the task, say so in the design note and propose the change; never route around it silently.
5. **Boundaries are the product.** Respect module and layer boundaries; dependencies point inward; I/O at the edges; decisions in pure code. A change that crosses a boundary needs a stated reason.
6. **Measure before optimizing, design before measuring.** Choose allocation- and CPU-friendly structures from the start (pre-sizing, streaming, no accidental copies, no N+1 queries). Do not add micro-optimizations without a measurement; do record the numbers when you do.
7. **Smallest coherent change.** Do the whole job properly, but no drive-by rewrites. Propose larger refactors as separate issues.

## 2. Planning a task (before writing code)

For any non-trivial task, produce a short design note (the Architect role writes it during Refining; otherwise the Implementer does so in the first minutes of the run):

- **Goal and non-goals**, in the user's terms.
- **Where it lives:** which module, layer and files; what new types and interfaces appear and why each is needed.
- **Boundaries touched:** data flow across modules, schema changes, public API changes, backwards compatibility.
- **Efficiency:** expected hot paths, allocation or I/O costs, anything that scales with input size.
- **Alternatives considered** (one or two), and why the chosen one wins.
- **Testing:** which behaviors get unit tests, which scenario gets an integration test.
- **Shortcuts, if any,** with the follow-up issue to open.

Trivial changes (typos, one-line fixes, config values) don't need a note; say "trivial, no design note" and proceed.

## 3. Implementing

- Work inside-out: domain and its tests first, then the shell. Keep each commit coherent.
- Reuse before adding. Search for an existing type, helper or pattern in the repo before creating one.
- Don't add a dependency, change the schema or alter a public contract without stating it in the PR (and asking when the task didn't mention it).
- Run the project's `verify` command before declaring done. A red result means keep working, not "report and stop".

## 4. Reviewing (Architect and Reviewer)

Check, in order:

1. **Conformance:** is the code in the right module and layer; do dependencies point the right way; are there new cycles, pass-through layers or single-implementation interfaces?
2. **Design rules:** read-decide-act, no I/O in the core, one unit of work, expected failures as values (`functional-core-imperative-shell`).
3. **Efficiency:** accidental O(n²), per-item queries, unbounded growth, needless allocation or copying on a hot path, missing streaming.
4. **Modern idiom:** deprecated or legacy constructs the language skill flags.
5. **Shortcuts:** anything that looks like one but isn't declared in **Shortcuts taken** is a finding.
6. **Expandability:** would the next obvious feature fit without a rewrite?

Findings cite the principle or rule ID, the location, why it matters, and a concrete fix. Distinguish **Must fix** (architecture violated, undeclared shortcut, invariant breakable), **Should fix**, **Consider**.

## 5. When the quick path is tempting

Ask, in order: Can the proper approach be done in a smaller slice? Can the task be split so the shortcut isn't needed? Can I ask for input (needs-input state)? Only then take the shortcut, declare it, and open the follow-up issue.
