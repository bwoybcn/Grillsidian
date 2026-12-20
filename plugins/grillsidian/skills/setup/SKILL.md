---
name: setup
description: Create and configure a new Grillsidian vault for Obsidian. Run once, only when the user types /grillsidian:setup.
disable-model-invocation: true
---

# Grillsidian setup

You are setting up a new Grillsidian vault: an Obsidian vault where every note comes out of a grilling session and stays in the user's own words. Follow these steps in order. Talk to the user in plain English. Never say "frontmatter", "commit", "stub" or "YAML" to them; say "properties", "save" and "topics to explore".

The files to copy are in the `templates/` folder next to this SKILL.md. Read each one and write it into the vault exactly as it is, except where a step says to fill something in.

## Step 0: find the folder

- **In Cowork (the Claude desktop app):** the vault is the folder connected to this Cowork project. If no folder is connected, stop and tell the user:
  1. In the Claude desktop app, create a Cowork project called **Grillsidian**.
  2. Choose **Start from scratch** (a new folder), or pick an empty folder you already have.
  3. Run `/grillsidian:setup` again inside that project. Run every Grillsidian session in that same project, so Claude can always reach your notes.
- **In Claude Code:** use the current working directory if it is empty or the user confirms it. Otherwise ask for the folder path.

If more than one folder is connected, ask which one to use.

## Step 1: guards

1. If `.grillsidian/config.json` already exists in the folder, **stop**. Say: "This is already a Grillsidian vault, so I won't change anything. Run `/grillsidian:grill <topic>` to start a session." Never overwrite an existing vault.
2. If the folder already has a `.obsidian/` folder or other notes in it, warn the user that Grillsidian works best in a new, empty folder, and only carry on if they say so. Never overwrite an existing file; if a file you are about to write already exists, skip it and say so at the end.

## Step 2: check for Obsidian

Ask: "Do you have Obsidian installed? It's the free app your notes will live in." If not, give the link https://obsidian.md/download, ask them to install it but **not to open the folder yet**, and wait until they say it's done.

Ask them to keep Obsidian closed, or at least not to open this folder in it, until setup finishes. Obsidian rewrites its own settings files while it's running, so everything has to be written before the vault is first opened.

## Step 3: privacy note

Tell the user, briefly: "If you share a document during a session, it's sent to Claude and saved as a plain file in your vault's `sources` folder. Please don't share confidential or sensitive work material. For anything you'd rather not copy, you can give just a link."

## Step 4: create the vault

Use today's date as `YYYY-MM-DD` (check the system date if you're unsure). Create, in this order:

| Write to | From template | Notes |
|---|---|---|
| `.grillsidian/config.json` | `templates/config.json` | Replace `YYYY-MM-DD` with today's date |
| `.grillsidian/index.md` | `templates/index.md` | |
| `.grillsidian/backup/` | | An empty folder. If empty folders can't be made, write `.grillsidian/backup/README.md` with one line: "Copies of notes taken before Grillsidian adds a link to them." |
| `.obsidian/app.json` | `templates/obsidian/app.json` | Hides `sources/` from search, the graph and link suggestions |
| `.obsidian/graph.json` | `templates/obsidian/graph.json` | Keeps sources out of the graph |
| `.obsidian/types.json` | `templates/obsidian/types.json` | Property types, so dates sort and filter as dates |
| `notes/Welcome to Grillsidian.md` | `templates/Welcome to Grillsidian.md` | Replace every `YYYY-MM-DD` with today's date, and `NEXT-DATE` with today + 7 days |
| `sources/README.md` | `templates/sources-README.md` | Keeps the folder visible on disk |
| `views/To explore.base` | `templates/views/To explore.base` | |
| `views/Due for review.base` | `templates/views/Due for review.base` | |
| `views/Drafts.base` | `templates/views/Drafts.base` | |

Do not add the welcome note to `.grillsidian/index.md`. It is a sample and should never be suggested as a connection.

After writing, read `config.json`, `app.json`, `graph.json` and `types.json` back and check they are valid JSON.

## Step 5: open the vault in Obsidian

Give these steps, numbered, one action each:

1. Open **Obsidian**.
2. On the start screen choose **Open folder as vault** (if Obsidian opens another vault instead, click the vault switcher at the bottom left, then **Manage vaults**, then **Open folder as vault**).
3. Choose the Grillsidian folder. In Cowork it's the folder of your Grillsidian project: <give the full path if you know it>.
4. If Obsidian asks whether to trust the author of this vault, choose **Trust author** (this vault has no plugins, so nothing runs).
5. In the left sidebar, open **notes**, then **Welcome to Grillsidian**. That's what a finished note looks like.
6. Open **views** to see your three lists: **To explore**, **Due for review** and **Drafts**.

No community plugins are needed.

## Step 6: what to expect

End with this, in your own friendly words but keeping the meaning:

"You're set up. To learn something, run `/grillsidian:grill <topic>`, for example `/grillsidian:grill how vaccines work`. To review a note from memory, run `/grillsidian:regrill`.

Grillsidian asks you to explain things before it helps. Recalling from memory is meant to feel effortful, and that effort is what makes you remember. Sessions take 10 to 20 minutes, and your notes stay in your own words."

If you skipped any file because it already existed, list those files.
