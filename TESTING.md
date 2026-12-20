# Testing Grillsidian v0.1.0

Things that can only be checked by hand, in Cowork and Obsidian. Tick them off before sharing with colleagues.

## 1. Install and commands (Cowork)

- [ ] Add the marketplace (`bwoybcn/grillsidian`) and install the plugin with no errors.
- [ ] Typing `/` in a Cowork project shows `grillsidian:setup`, `grillsidian:grill` and `grillsidian:regrill`.
- [ ] `grillsidian:grill` shows the hint `<topic>`, and `grillsidian:regrill` shows `[note]`.
- [ ] Saying "grill me on X" in a normal chat does **not** start a Grillsidian session (the commands are explicit-only). Matt Pocock's grill skills still work as before.
- [ ] The topic typed after `/grillsidian:grill` reaches the session (Claude names it straight away).

## 2. Setup

- [ ] Setup in a new Cowork project with an empty folder creates `notes/`, `sources/`, `views/`, `.grillsidian/` and `.obsidian/`, with no errors.
- [ ] Running setup a second time stops with "already a Grillsidian vault" and changes nothing.
- [ ] Setup in a Cowork project with no folder tells you how to make one.

## 3. Obsidian settings survive the first open

Open the vault in Obsidian, close it again, then look at the files:
- [ ] `.obsidian/app.json` still has `"userIgnoreFilters": ["sources/"]`.
- [ ] `.obsidian/graph.json` still has `"search": "-path:sources"` and `"showAttachments": false`.
- [ ] `.obsidian/types.json` still has the Grillsidian property types. In Obsidian, *Settings → Properties* (or the All properties pane) shows `next_regrill` as a date.
- [ ] Bases is on (*Settings → Core plugins → Bases*). It's on by default in recent Obsidian versions.

## 4. Views

- [ ] **Welcome to Grillsidian** opens and its properties show correctly (no red errors).
- [ ] `views/Drafts.base` opens as a table. During a session, the draft appears there.
- [ ] `views/Due for review.base` opens. To check the filter, change the welcome note's `next_regrill` to yesterday: it should appear in **Due for review**, with **Days overdue** = 1. Change it back after.
- [ ] `views/To explore.base` shows the welcome note.
- [ ] **The big one:** the **Not explored yet** column (`open_questions.filter(!value.asFile())`) lists *Spaced review* and *The generation effect*. Then create an empty note `notes/Spaced review.md`: it should drop out of the column while **All topics to explore** still shows both. Delete the test note after.
  - If the column is blank or shows an error, the formula doesn't work on text lists. Try replacing it in the `.base` file with `open_questions.filter(!link(value).asFile())` and tell Claude which one worked. Whatever happens, `/grillsidian:grill` with no topic lists the unexplored topics in chat.
- [ ] `!open_questions.isEmpty()` in **To explore** hides notes that have no topics to explore.

## 5. Graph

- [ ] After a session with an uploaded source, the file is in `sources/` but does **not** show as a dot in the graph, in search, or in link suggestions.
- [ ] The source link in the note's properties still opens the file.
- [ ] Topics to explore show as faint (unresolved) dots in the graph. If you'd rather hide them, turn on *Hide unresolved* in the graph settings.

## 6. A full session

- [ ] A session takes 20 minutes or less.
- [ ] Claude makes you explain first, and asks for one sentence if you say "just save it" too early.
- [ ] When Claude corrects you, it asks you to say the corrected version, and only your version goes in *In my words*.
- [ ] Before saving, Claude shows *In my words* and *Example* in full, the corrections and the proposed links.
- [ ] Edit the draft in Obsidian before saying **save**: your edit survives.
- [ ] Close the window mid-session, then run the same command again: Claude offers to carry on from the draft.
- [ ] After a second session, the older linked note gets one new line under `## Connections`, and a copy appears in `.grillsidian/backup/`. Nothing else in the older note changes.
- [ ] `.grillsidian/index.md` gets one line per saved note.

## 7. Review

- [ ] `/grillsidian:regrill` picks the most overdue note and doesn't show it before you explain.
- [ ] After the review, only the dates, counts and confidence scores change, plus at most one line in *What I got wrong first*.
- [ ] Good moves 7 → 14 days, Shaky stays, Poor moves down one step (never below 7).

## 8. Claude Code

- [ ] Everything in sections 1, 2 and 6 also works in Claude Code (`claude plugin validate .` passes).
