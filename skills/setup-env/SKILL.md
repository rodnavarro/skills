---
name: setup-env
description: Sets up a multi-agent workspace on this computer in one go. It installs Claude Code and an agent runner (today herdr), adds the status line, and opens a workspace with two agents, a coordinator and a researcher, each in its own tab and folder. It can also add more agents (crew members) as tabs. Use when someone asks to set up their agent environment or workspace, to "install the herdr workspace from github.com/rodnavarro/skills", to follow this repository's README, to add a crew member or agent tab, or sends the book's Day 30 page (rodnavarro.com/tsa/p30).
---

# Set up the agent environment

This skill gives the person a workspace where several Claude Code agents work side by side:

- **coordinator**: the one they talk to. It plans the work and hands jobs to the others.
- **researcher**: it reads, searches and reports back, without changing anything.

Each agent has its own folder under `~/agents`, with its role in a `CLAUDE.md` that the person can edit in plain words.

The person is probably not an engineer. Do every step yourself, talk in plain words, and say at the end what works and what they must do next.

## The runner

A runner is the program that shows all the agents on one screen, each in a tab, with a status for each (working, waiting, done).

Today the only runner is **herdr** (herdr.dev). Use it, and do not ask.
When this skill offers more than one runner, ask the person which one to use, in one question, with the recommended one first.

## Steps

1. **Check where you run.** You must be a coding agent (Claude Code, Codex or similar) in a folder on the person's computer. If you are a regular chat, stop and tell them to open Claude Code or Codex and send the request there.
2. **Run the installer** for the operating system. It does all of the setup, and it skips each step that is already done. It deletes nothing, and it backs up each file it changes (`*.bak-<date>`).
   - Windows (PowerShell):
     `powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/rodnavarro/skills/main/install.ps1 | iex"`
   - macOS and Linux:
     `curl -fsSL https://raw.githubusercontent.com/rodnavarro/skills/main/install.sh | bash`

   The installer:
   1. installs Claude Code and herdr, if they are missing;
   2. sets herdr's theme (only if the person has not picked one);
   3. adds the Claude Code status line (context used, usage limits, model, git branch);
   4. creates the herdr workspace `main` with the tabs `coordinator` and `researcher`, each starting Claude Code in its folder.

   If a step fails, read its message, fix the cause, and run the installer again. Running it again is safe.

   The status line needs Node.js on macOS and Linux. The installer installs it when it is missing (on Linux in `~/.local`, with no password). It cannot do this on a Mac without Homebrew: if it says it skipped the status line, follow the `set-status-bar` skill (`skills/set-status-bar/SKILL.md` in this repository) to the end, which installs Node.js and then the status line. Windows needs no Node.js for it.
3. **Check the result.**
   - `herdr --version` and `claude --version` both answer. On Windows, a new install may not be on this terminal's PATH yet: then use the full path the installer printed.
   - `herdr workspace list` shows `main`, and `herdr tab list --workspace <its id>` shows `coordinator` and `researcher`.
   - `~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`) has a `statusLine`.
4. **Add crew members, if the person asked for any** (for example the book's Day 30 "Monday digest"). For each one:
   1. Pick a short folder name (for example `monday-digest`) and create `~/agents/<name>/CLAUDE.md`. Write its role there in plain words: its job, what it reads, what it gives back and to whom, and when it works (for example "every Monday at 7 a.m."). Add: "Before you send, post, pay or delete anything, ask the coordinator."
   2. Add the tab: `herdr tab create --workspace <main id> --label "<Name>" --cwd <its folder>`.
   3. Start Claude Code in its pane with the same command the installer uses for the other tabs. That command drops the markers of the agent that runs the installer, so each tab has colors and saves its transcripts: on Windows `$StartClaude` in `install.ps1`, on macOS and Linux `START_CLAUDE` in `install.sh`.
   4. Tell the coordinator, in its `CLAUDE.md`, that this crew member exists and what it does.
5. **Tell the person what to do next**, in a few lines:
   - Type `herdr` in a terminal to open the workspace.
   - The first time, each tab asks whether they trust its folder: choose **Yes**. Sign in to Claude when it asks.
   - Talk to the coordinator. It hands jobs to the other tabs.
   - The agents work only while the computer is on and herdr is open.

## Options

- `SETUP_ENV_SESSION=<name>`: puts the workspace in a separate herdr session (open it with `herdr session attach <name>`).
- `SETUP_ENV_AGENTS_DIR=<folder>`: puts the agents' folders somewhere other than `~/agents`.
- `CLAUDE_CONFIG_DIR=<folder>`: Claude Code's settings in another folder. A Claude alias (the `claude-aliases` skill) does this for you, one command per account.

## If the tabs show in black and white, or say "Transcript saving is off"

A herdr server that an agent started gives every pane that agent's session markers. The installer removes them, but a herdr server that was already running keeps them. Tell the person to run `herdr server stop` in their own terminal (not through you), then `herdr` again. This closes every tab.

## Undo

Close the workspace in herdr and delete `~/agents`. Put back any `*.bak-<date>` file the installer made. To remove the status line, see the `set-status-bar` skill.
