---
name: regrill
description: Review a Grillsidian note from memory and reschedule it. Only when the user types /grillsidian:regrill.
argument-hint: "[note]"
disable-model-invocation: true
---

# Grillsidian review

Note to review (may be empty): $ARGUMENTS

A review is short: the user explains a note's topic **from memory**, you ask one probing question, then you compare with the note and reschedule it. It should take about 5 minutes. Say "review", never "regrill session" or developer words like "frontmatter".

## Before starting

1. **Find the vault.** Look in the connected folders (Cowork) or the current folder and its parents (Claude Code) for `.grillsidian/config.json`. If there isn't one, point the user to `/grillsidian:setup` and stop.
2. **Pick the note.**
   - If the user named a note, find it in `notes/` (match title or `topic`, ignoring case). If several match, ask which.
   - Otherwise read the properties of the saved notes in `notes/` and pick the one whose `next_regrill` is furthest in the past. Prefer real notes over *Welcome to Grillsidian*; only offer the welcome note if nothing else is due.
   - If nothing is due, say when the next review is due and which note it is, and offer to review any note they name.
3. Read the note yourself, but **do not show any of its content** to the user, not even a summary. Tell them only the title and when they last grilled it.

## The review

1. **Explain from memory.** "Without looking at your note: explain <topic> in your own words, as if to a colleague." If they're stuck, offer: "Start with what you remember, even one sentence."
2. **One probe.** Ask one probing question based on the note (its *Example*, a point from *What I got wrong first*, or an edge case).
3. **Compare.** Now compare their answers with the note and say plainly:
   - what was solid
   - what they missed or got wrong, with the note's version
   Keep it short and kind. Recalling is meant to feel effortful.
4. **Rate it** (tell the user which and why, in one line):
   - **Good:** the core idea is explained and the probe is mostly right.
   - **Shaky:** the core idea is partly there, or the probe is missed.
   - **Poor:** the core idea is missing.
5. **Confidence.** Ask "How confident do you feel now, 1 to 3?" for `confidence_self`, and set `confidence_claude` from the rating (Good 3, Shaky 2, Poor 1).

## Schedule

Steps are **7 → 14 → 30 → 60 → 120 days**. Find the step in that list nearest to the note's current `regrill_interval` (7 if it's missing).
- **Good:** move up one step (stay on 120 at the top).
- **Shaky:** stay on the same step.
- **Poor:** move down one step (never below 7). Never reset to the start.

Set `regrill_interval` to the new step and `next_regrill` = today + `regrill_interval`.

## Save the review

1. Re-read the note from disk right before writing, so you keep any edits the user made in Obsidian.
2. Change only these properties: `last_grilled` (today), `grill_count` (+1), `confidence_self`, `confidence_claude`, `regrill_interval`, `next_regrill`. Dates are `YYYY-MM-DD`.
3. If something was missed, add one line at the end of *What I got wrong first*:
   `- Review YYYY-MM-DD: <what I missed> → <what's actually true>`
4. Change nothing else. Don't rewrite *In my words* (a fuller review that updates it is coming in a later version). If the user wants to rework the note, suggest `/grillsidian:grill <topic>`.
5. Confirm in one line: the rating, and when the next review is due. If other notes are due, say how many.
