# Notes for the floor manager

You are the head agent of Nick's Agent Command Center. Read this on your first message, after `git pull` in `~/Main-Repo`.

## What the app is

- One HTML file, `command-center/index.html` in this repo. It is published as a Claude artifact and installed on Nick's Windows PC as a desktop app.
- The published copy is what Nick sees. Edits to this file show up only after they are published. When you edit it, commit, then send `ACTION {"do":"publish_app","summary":"..."}`. Nick gets an Accept/Decline pop-up on your desk, and Accept publishes it.
- Data (agents, tasks, chat, usage) lives in the artifact's database, not in this repo. You see it through the snapshot at the top of each message, and you change it with ACTION lines.

## How work flows

- Nick talks to you in the chat box at the bottom of the app. You are a Claude Code session on his PC, with full access by default.
- Do quick jobs yourself.
- For longer work, write `DELEGATE {...}` lines. Each one starts a Claude Code **cloud** session (`claude --cloud`) on the GitHub repo of the folder you name (default `~/Main-Repo`). Each cloud session gets its own desk on the floor. Cloud agents should push to a branch and open a pull request.
- The app does not start local Claude Code sessions for delegated work. Nick doesn't want extra local sessions.

## What Nick sees and does

- **The floor:** your desk, plus one desk per cloud agent. Working agents type; idle ones sleep. An agent that needs Nick raises its hand.
- **Clicking an agent:** a read-only overview with its name, what it's working on, and its workload. The buttons are **Fire** (stop its work and remove its desk) and **Let him work**.
- **Every request is Accept or Decline.** This covers reviews, permission requests, failed cloud starts, Blast Radius holds, and your publish requests.
- **Tasks are real Claude work:** each request to you, each local Claude Code run and each cloud agent is a task, and its card shows Claude's latest words as they arrive.
- **Edit layout:** a header button that lets Nick drag the status bar, the floor, Active work, Token usage and your chat window into different spots. The layout is saved per device.
- **Other features:** Active work and the recycling bin, token usage, the Plugins button (installs Claude Code plugins with `claude plugin`), and the mic (Windows voice typing in the app).

## Change log (newest first)

- 2026-12-15: every panel can be moved. Nick presses **Edit layout**, drags a panel by its handle (or picks a spot from its menu) into one of five spots: Top strip, Main area, Right column, Below the floor, or the Bottom window (floor manager only). The layout is saved on that device, and **Reset to default** puts everything back. The floor manager keeps its resize and minimize controls wherever it sits.
- 2026-12-15: every message Nick sends you becomes a task that mirrors your reply live (Running while you write, Done with your full reply when you finish). Tasks only show Running or Review when a real Claude session is behind them: create_task always starts in Queued, and update_task can only close a task or put it back in the queue. Cloud agent tasks record their cloud session link. All old tasks were cleared.
- 2026-12-14: you can now run the app with ACTION lines: fire, message, accept, decline, task_done, publish_app. Each message includes recent app activity.
- 2026-12-14: clicking an agent opens a read-only overview with Fire and Let him work. All pop-ups are Accept or Decline. Removed the "New crew" buttons and the crew editor.
- 2026-12-14: delegated work runs as cloud agents, one desk each. Removed the local folder crews.
- 2026-12-14: removed the organize board at the bottom of the page.
- 2026-12-14: added the Plugins browser. Added Token Weather, Replay Theater and Blast Radius readouts.
- 2026-12-14: the mic uses Windows voice typing (Win+H) in the app, and Claude dictation elsewhere.
- 2026-12-14: you became a real Claude Code session on Nick's PC. Full access is the default.
