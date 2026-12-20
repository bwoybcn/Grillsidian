# Grillsidian

**Learn by explaining.** Grillsidian is a plugin for Claude (Cowork in the Claude desktop app, and Claude Code) that turns learning into short grilling sessions. You explain a topic, Claude asks a few sharp questions and fills the gaps, and the session ends with a note in your Obsidian vault, **written in your own words**.

Most AI-plus-Obsidian setups produce huge vaults of notes nobody ever took in. Grillsidian does the opposite: a small, personal, well-linked vault that you actually remember, because you built every note yourself. Short reviews from memory keep it that way.

## What you get

| Command | What it does |
|---|---|
| `/grillsidian:setup` | Creates your vault (once) |
| `/grillsidian:grill <topic>` | A 10 to 20 minute session that ends in a saved note |
| `/grillsidian:regrill [note]` | A 5 minute review of a note from memory, then reschedules it |

Commands only run when you type them. They never start on their own, so they won't clash with other "grill" skills you may have installed.

In Obsidian you get three views in the `views` folder: **To explore** (topics that came up but you haven't grilled yet), **Due for review** and **Drafts**. No community plugins are needed: Grillsidian uses Obsidian's built-in Bases, Backlinks, Graph and Properties.

## Install

You need the [Claude desktop app](https://claude.com/download) with Cowork, and [Obsidian](https://obsidian.md/download) (free).

### In Cowork (no terminal)

1. In the Claude desktop app, go to **Customize → Plugins → Add → Add marketplace**.
2. Paste `bwoybcn/grillsidian` and add it.
3. Install the **grillsidian** plugin from that marketplace.
4. Create a **Cowork project** called **Grillsidian** and choose **Start from scratch** (a new folder), or an empty folder you already have.
5. Inside that project, run `/grillsidian:setup` and follow the steps. It will tell you how to open the folder in Obsidian.

Always run Grillsidian inside that same Cowork project, so Claude can reach your notes.

To get a new version, go back to the marketplace and press **Update**.

### In Claude Code

```
/plugin marketplace add bwoybcn/grillsidian
/plugin install grillsidian@grillsidian
```

Then run `/grillsidian:setup` from an empty folder (or give it a folder path when it asks).

## How a session goes

1. You say what you want to learn, and optionally share a source (upload it, give just a link, or nothing).
2. **You explain first.** Stuck? Try three bullets to a colleague, or your best guess. Wrong guesses are useful: they go in *What I got wrong first*.
3. Claude asks 2 or 3 probing questions. If you've got it, it moves straight to the write-up. If not, it teaches in short bursts and asks you to explain each part back.
4. When Claude corrects something, **you say the corrected version yourself**, and that's what goes in the note.
5. Claude shows you the note in full, plus the links it wants to make to your other notes. You reply **save**.

Your draft is saved as you go, so if you close the window you can pick it up again by running the same command.

Recalling from memory is meant to feel effortful. That effort is what makes you remember.

## Privacy

Anything you share in a session is sent to Claude and saved as a plain file in your vault's `sources` folder. **Don't share confidential or sensitive work material.** For anything you'd rather not copy, give just a link: Grillsidian records the address and copies nothing.

## Your vault

```
notes/            your grilled notes
sources/          documents you shared (hidden from the graph and search)
views/            To explore, Due for review, Drafts
.grillsidian/     settings, an index of your notes, and backups
```

Before Grillsidian adds a link to an older note, it copies that note into `.grillsidian/backup/`. It only ever adds one line under the older note's `## Connections` heading, so keep that heading in your notes.

Reviews come round after 7, 14, 30, 60 and 120 days. A good review moves a note up a step, a shaky one keeps it where it is, and a poor one moves it down one step.

## Repository layout

```
.claude-plugin/marketplace.json            the marketplace
plugins/grillsidian/.claude-plugin/plugin.json
plugins/grillsidian/skills/setup/          setup command and the files it writes
plugins/grillsidian/skills/grill/          grilling session
plugins/grillsidian/skills/regrill/        review from memory
TESTING.md                                 things to check in Obsidian
```

## Licence

MIT
