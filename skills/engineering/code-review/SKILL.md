---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standards?) and Spec (does the code match what the originating issue/spec asked for?). Runs both reviews in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Two-axis review of the changes since a fixed point the user supplies:

- **Standards**: does the code conform to this repo's documented coding standards?
- **Spec**: does the code faithfully implement the originating issue / spec?

Both axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

The diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`). List the commits with `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside two parallel sub-agents.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), fetched via the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Spawn both sub-agents in parallel

Issue both sub-agent calls together, in the foreground, and aggregate the reports they return.

**Standards sub-agent prompt** should include:

- Both diff commands and the commit list.
- The list of standards-source files you found in step 3, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); and (b) any baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces. Under 400 words."

**Spec sub-agent prompt** should include:

- Both diff commands and the commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

### 5. Aggregate

Present the two reports under `## Standards` and `## Spec` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the two axes are deliberately separate (see _Why two axes_).

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.

## LOOP3R

This section is added by the `loop3r-skills` fork. LOOP3R shows the review in a pane, reading it from a file instead of from your terminal output.

### Write the report to a file

When the spec source from step 2 is a ticket file, `.scratch/<feature>/issues/<ticket>.md`, also write the report to `.scratch/<feature>/reviews/<ticket>.md` (create the folder if it is missing), then print it as in step 5. `<ticket>` is the ticket file's name without `.md`, so `.scratch/dark-mode/issues/02-theme-setting.md` is reviewed in `.scratch/dark-mode/reviews/02-theme-setting.md`. A later review of the same ticket replaces the file. When the spec source is not a ticket file, print the report only, and say that no review file was written.

The file has these parts, in this order:

- A `# Review: <ticket>` heading, then one line naming the fixed point, the number of commits and the ticket file.
- `## Standards`: the Standards report, as in step 5.
- `## Spec`: the Spec report, as in step 5. When the Spec sub-agent was skipped, leave this section out.
- `## Summary`: the one-line summary from step 5, in the form below.

These are the only `##` headings: demote any heading inside a report to `###` or lower.

The summary line is the two axes, Standards first, joined by ` | `:

- `Standards: <n> findings, worst: <the worst finding in a few words>`, with `1 finding` for one and `0 findings` with no `worst` part for none.
- `Spec: <n> findings, worst: <...>` in the same form, or `Spec: skipped, no spec available` when there was no spec.

Count every finding a report lists, hard violations and judgement calls alike. Keep `|` out of the worst-finding text. Print the same line as the summary in the terminal, so the terminal and the file agree.

### Worked example

A review of ticket `.scratch/dark-mode/issues/02-theme-setting.md`, as written to `.scratch/dark-mode/reviews/02-theme-setting.md`:

```markdown
# Review: 02-theme-setting

Fixed point: `main` (`3f2a9c1`), 3 commits. Ticket: `.scratch/dark-mode/issues/02-theme-setting.md`.

## Standards

1. **Hard**, `src/theme.rs:41`: `load_theme` unwraps the settings file. `CONTRIBUTING.md` says "No `unwrap` outside tests."
2. **Judgement call**, possible Primitive Obsession, `src/theme.rs:12`: the theme travels as a `String` (`"dark"`, `"light"`, `"system"`); a small `Theme` enum would name the three values.

## Spec

1. **Looks wrong**: "The first start is always dark." `first_start` follows the system theme instead.

## Summary

Standards: 2 findings, worst: `load_theme` unwraps the settings file | Spec: 1 finding, worst: the first start follows the system theme, not dark
```

### Check the Try it

When the spec source is a ticket file with a `## Try it` section (see `/to-tickets`), add to the Spec sub-agent's brief: "Also check the ticket's Try it section, in the words of someone who has never seen the code: (d) a step with code words, a terminal command, a file path, or a function or test name; more than five steps; or a step with no `You should see` line; (e) a step the diff does not make true: a name it does not put on the screen, or a result it does not produce; (f) a `Nothing to try` whose why does not hold for this diff; (g) a step that sends a ticket back, starts a Session or writes to a ticket, tried anywhere but a throwaway project made for it (the project's fixture for it, when it has one); (h) a step that needs something under way first, such as Claude working, and does not begin with what the owner should see before acting ('Wait until ... shows ...'). Quote the step for each." Each of these is a Spec finding and counts in the summary. A ticket with no Try it section is an older ticket: skip this check and say nothing about it.
