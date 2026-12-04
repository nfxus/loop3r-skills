---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

## LOOP3R

This section is added by the `loop3r-skills` fork. LOOP3R shows each round as cards, reading it from a file instead of from your terminal output.

### Write each round to a file

Write every round to `.loop3r/rounds/<NN>.md` at the project root, in place of printing it: LOOP3R shows the file as cards, so a round printed too shows twice. In the terminal write only one line, `Round <n> is ready: <count> questions, in .loop3r/rounds/<NN>.md.`, with at most a sentence before it on facts you found that the questions rest on. `<NN>` is the round's number in this project, two digits, starting at `01`: one more than the highest number already in `.loop3r/rounds/` (create the folder if it is missing). Rounds keep counting across grilling sessions; a new session never starts again at `01` or writes over an earlier round's file.

The file is a `# Round <n>` heading, then the round in the "Questions for the owner" format of LOOP3R's mockups:

- `<b>Questions for the owner</b>` on its own line, then one `<ol>` with one `<li>` per question, in the order you printed them, so item 1 is Q1.
- Each `<li>` starts with the title in `<b>...</b>`, then your recommended answer in `<span class="sug">Suggestion: ...</span>`, then the body. Every question has all three, or LOOP3R cannot show the round as cards.
- Everything else is plain text on one line per question: no other tags, no blank lines inside a `<li>`, multiple choices written inline as (a), (b), (c). Write `&`, `<` and `>` in your text as `&amp;`, `&lt;` and `&gt;`.

### Read the answers from the file

When the user says the answers are in the file (LOOP3R types a line such as `Round 3: answers in .loop3r/rounds/03.md.`), read that file. LOOP3R has added an `<b>Owner answers (date)</b>` list after the questions, one per day the owner answered; when two lists answer the same question, the later one wins. Each item names a question by its number in the round:

- `<b>2. Accepted</b>` (or a range, `<b>2 to 4. Accepted</b>`): the suggestion is the answer.
- `<b>2. Changed:</b> ...`: the owner's own answer, which replaces your suggestion.
- `<b>3. Later:</b> ...`: not decided. The question stays on the frontier: ask it again in a later round, in a new file with a new number.
- `<b>Accept All Suggestions.</b>`: every question in the round is accepted.
- `<b>Accept All Other.</b>`: every question the same list does not name is accepted.
- `<b>Owner suggestion:</b> ...`: a note from the owner about the round as a whole; weigh it like any answer.

A question no list names is unanswered: silence is never agreement, so it stays open like a Later one. The user may still answer in the terminal instead; then their message is the answer, as without LOOP3R.

### Worked example

The third round of a project, as written to `.loop3r/rounds/03.md`:

```html
# Round 3

<b>Questions for the owner</b>
<ol>
<li><b>Is the theme a personal setting?</b> <span class="sug">Suggestion: yes, personal, not per project.</span> A personal setting follows the owner into every project. A project setting lives in `loop3r.toml` and is shared through git with everyone who opens the project.</li>
<li><b>Does the first start follow the system theme?</b> <span class="sug">Suggestion: yes, follow the system theme.</span> The choices are (a) follow the system theme, (b) always start light, (c) always start dark.</li>
<li><b>Do mockups keep their own colours?</b> <span class="sug">Suggestion: yes, a mockup is never recoloured.</span> A mockup is styled by whoever wrote it. Recolouring it could hide what it shows, such as a &lt;canvas&gt; drawn for a dark background.</li>
</ol>
```

After the owner answers, LOOP3R adds this below the list and types `Round 3: answers in .loop3r/rounds/03.md.`:

```html
<b>Owner answers (2026-11-28)</b>
<ol>
<li><b>2. Changed:</b> No, always start dark.</li>
<li><b>3. Later:</b> asked to be asked again later.</li>
<li><b>Accept All Other.</b></li>
</ol>
```

Read: Q1 accepted (personal setting), Q2 changed (always start dark), Q3 still open, so it comes back in round 4, written to `.loop3r/rounds/04.md`.
