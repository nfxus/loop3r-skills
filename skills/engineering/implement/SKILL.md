---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review the work. Commit any fixes on top.

## LOOP3R

This section is added by the `loop3r-skills` fork. A local ticket file has a `## Try it` section, laid out in `/to-tickets`' LOOP3R section: the steps the owner tries once the review is written, then the owner's dated answer lines. Older tickets have no Try it: leave them without one.

### On a fix, read the owner's answers first

When the request says "the owner tried it: doesn't work", or the ticket's last answer line is a "doesn't work", this is a fix. Read the answer lines before anything else: the fix is done when the step the owner saw fail now shows what its "You should see" says.

When the owner's words say the Doesn't work was only a check ("just checking", "only a check"), there is nothing to fix: set the ticket's `Status:` back to done, change nothing else, commit the ticket file, and end the turn. A fix that changes only a ticket's `Status:` still commits that file.

### Make the Try it exact

Before the commit in "Once done", rewrite the Try it's steps with the real names, as the product now shows them: button labels, menu items, messages. The rules for the steps stay those of `/to-tickets`. When the work turned out to change nothing a person can see, write `Nothing to try: <why>.` in place of the steps. Leave every answer line as it is, in order, at the end of the section.

### Walk the steps where you can

Where you have a way to run the product and see it (a hidden copy of the window, a screenshot, the page in a browser), walk the steps yourself before the commit. A step that does not show what it should is a bug to fix now, not a line to write.

Then put one line under the steps, before any answer line, saying which steps you walked, how, and how it went:

```markdown
Claude tried steps 1 to 3 in a hidden copy of the window: they worked.
```

Name only the steps you walked. Where you have no way to try them, leave the line out, and remove any `Claude tried` line from an earlier run: it speaks of steps you did not try this time. A later run's line replaces the earlier one.

A whole section after a fix, the parts in order, a blank line between them:

```markdown
## Try it

1. Close the app and open it again, then open Settings.
   You should see: a "Theme" choice with Light, Dark and System.
2. Pick Dark.
   You should see: the whole window turn dark at once, without a restart.

Claude tried steps 1 and 2 in a hidden copy of the window: they worked.

Tried 2026-12-03: doesn't work: the menu bar stayed light.
```
