# Main-Repo

## Agent command center

`command-center/index.html` is a futuristic operations floor for running AI agents and Claude Code sessions from one place.

- **The floor:** each crew sits at a desk that glows with what it's doing (typing when busy, dim when idle, grey when offline).
- **Floor manager:** a chat you talk to directly. It creates tasks, assigns them to agents, groups them into workstreams and moves them along. It accepts voice input.
- **Active work:** a newest-first feed of running and review tasks, with a recycling bin for finished ones.
- **Edit layout:** press Edit layout, then drag any panel (status bar, the floor, active work, token usage, floor manager) by its handle into the top strip, main area, right column, below the floor, or the bottom window. The layout is saved on that device; Reset to default restores it.
- **Full access to Claude:** in the installed desktop app, one button gives the floor manager full access to Claude Code on that computer. Every request runs as a real Claude Code session, and local sessions stay synced in the background.

### Running it

The page is published as a Claude artifact and is built for the artifact runtime:

- In a browser on claude.ai, the board, floor manager and prompt library work and sync across devices.
- Installed as an app from the Claude desktop app (**Install as app**), it also gets full access to Claude Code on that computer: launching and continuing sessions, reading slash commands and subagents, and notifications. Claude Code must be installed and the `claude` command must work in a terminal.
- Opened as a plain local file, it falls back to saving the board in that browser only, with no floor manager or Claude Code features.

To update the live page after editing this file, republish it to the artifact.
