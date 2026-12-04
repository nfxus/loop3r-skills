---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker).
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown.

### 5. Publish the tickets to the configured tracker

Publish the approved tickets. **How** depends on the tracker `/setup-matt-pocock-skills` configured; the tickets are the same either way, only the shape of the blocking edges changes:

- **Local files** → write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first). Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below: one ticket per file, never a single combined file.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. If the source was an existing issue, make each ticket its sub-issue (tracker doc's operation). Apply the `ready-for-agent` triage label unless instructed otherwise; the tickets are agent-grabbable by construction.

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Status:** ready-for-agent

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</local-ticket-template>

<issue-template>

## Parent (optional)

The parent issue's title followed by its reference on the tracker.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Omit this section when blockers were set as native edges.

</issue-template>

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## LOOP3R

This section is added by the `loop3r-skills` fork. Once a ticket's review is written, LOOP3R shows the owner the ticket's **Try it** as a card, and the owner answers Works or Doesn't work.

### Give each ticket a Try it

Every local ticket file gets a `## Try it` section after its acceptance criteria, and before `## Comments` when the file has one. It is the target the work aims at: `/implement` makes it exact once the work is done. In step 4, show each ticket's Try it with its other parts.

The section holds one of two things:

- **Steps**: a numbered list of one to five steps, each one thing to do in the product, with `You should see: <what>` on its own line under it, indented three spaces.
- **Nothing to try**: one line, `Nothing to try: <why>.`, for a ticket that changes nothing a person can see or do (a refactor, a change to tests only, a build script). LOOP3R shows no card for it.

Others add to the section later, each part after a blank line: `/implement` puts one `Claude tried` line under the steps when it walked them, and LOOP3R adds the owner's answers at the end, one dated line each, `Tried <YYYY-MM-DD>: works.` or `Tried <YYYY-MM-DD>: doesn't work: <the owner's words>.` The last answer line is the ticket's state. Write neither when drafting.

The rules for the steps:

- Plain words, in the words of the product being built: what is on the screen, what to press, what to type. No code words, terminal commands, file paths, or function or test names. Someone who has never seen the code can follow them.
- One to five steps. A ticket that needs more is too big, or its Try it covers only the part a person sees.
- When the new version has to be started before it can be seen, the first step says how, in the product's own terms ("Close the app and open it again", "Press Run").
- Each "You should see" names what appears, not that it works: "You should see: the list sorted by date, newest first", never "You should see: it works".
- A step that sends a ticket back, starts a Session or writes to a ticket is tried in a throwaway project made for it (the project's fixture for it, when it has one), and the step says so. The Feature's own tickets stay as they are.
- A step that needs something under way first, such as Claude working, begins with what the owner should see before acting: "Wait until the window shows Claude working, then ...".

The Try it is the owner's check: the acceptance criteria hold what the work itself must pass (tests, the gate), and none of them asks the owner to look at something by hand, such as "the owner checks the live window".

A ticket file's Try it, with steps:

```markdown
## Try it

1. Close the app and open it again, then open Settings.
   You should see: a "Theme" choice with Light, Dark and System.
2. Pick Dark.
   You should see: the whole window turn dark at once, without a restart.
```

And with nothing to try:

```markdown
## Try it

Nothing to try: the settings file is read by one function now, and the app looks and works as before.
```
