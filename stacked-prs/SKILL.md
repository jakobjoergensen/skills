---
name: stacked-prs
description: Use when a task is a big feature that should be reviewed as a stack of PRs, or when changing, reviewing or responding on an existing stack. Factory policy layered on the gh-stack skill; defers to it for every command.
---

# Stacked PRs (factory policy)

Stacks exist only to make review easier and more transparent. They are not a delivery plan. `gh-stack` documents the commands; this skill sets the rules.

## When
Use a stack when the change is large enough that one diff is hard to review (several concerns, many files). Small changes get one PR. When unsure, one PR.

## Decide before coding
Decide whether to stack after reading the spec and the code, and before editing any file. Write the decision down:
- one PR, or a stack, and why;
- for a stack, the layers from bottom to top, each with its branch name and the files it owns.

Create the bottom layer from the trunk with `gh stack init --base <trunk> <branch>` before the first edit. If the plan turns out wrong, change it, and record why.

## Rules
1. **One layer per file.** A file appears in exactly one layer. No file is edited in two layers.
2. **Only exception:** a method that a lower layer genuinely needs in order to compile gets a `throw new NotImplementedException();` body there, and the layer that owns the file fills it in. Use this sparingly; first try moving files so it isn't needed.
3. **Layer by concern, bottom up:** e.g. domain and its tests, then application and ports, then adapters and persistence, then entry points and wiring. A dependency lives in the same or a lower layer (gh-stack rule).
4. **Each layer builds and passes `verify`** on its own, apart from the stubs in rule 2.
5. **Reshuffle freely.** Move files between layers and rebase whenever it makes the review clearer. Final shape matters, history does not. Once a layer's PR is open, keep its branch name: a layer that is renamed or dropped has its PR closed, review discussion included. There is no non-interactive reorder: `gh stack unstack`, then `gh stack init` with the branches in the new order.
6. **All layers merge together,** never one at a time. All PRs are squash merged.
7. **Describe each layer** in `/artifacts/pull-requests/<branch>.md`, which becomes its PR: the title line, then what it contains, what it relies on below, what the layer above adds. The Implementer role gives the format.
8. **Name each layer for its work.** A layer is one coherent piece of work, with its own branch and PR, and both names say what that piece is.
9. **Branch names start with the issue ID.** Each layer's branch, the bottom one included, starts with the Linear issue ID in lowercase and a dash, then says what the layer does: `pul-12-add-the-persistence`. This replaces the `<topic>/<concern>` naming the `gh-stack` skill suggests. That is how Linear's GitHub integration links every layer to the issue, and the orchestrator refuses a layer whose name doesn't start that way. PR titles and commit messages don't include the ID. No layer uses the task's own branch.

## Who does what
- **Implementer / PR responder:** create and rearrange branches and commits locally with the non-interactive gh-stack commands. Never `gh stack modify`. Never push, submit or merge.
- **Orchestrator:** pushes every layer, opens or updates one PR per layer from its description (rule 7), and links them with `gh stack link`. A layer you no longer leave has its PR closed as not meant to be merged. Once the whole stack is approved and green, it runs `gh stack merge <target> --yes --squash`. Exit code 9 means stacked PRs are not enabled on the repo: it stops and tells the human.
- **Architect and Reviewer:** review the whole stack as one change, and flag any file touched in two layers, any stub left behind, and any layer that does not build.
