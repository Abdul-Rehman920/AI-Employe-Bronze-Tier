# AI Employee — Bronze Tier

## What is this?
A local AI Employee system that monitors your Inbox folder and 
automatically processes files using Claude Code.

## Setup (Already Done ✅)
- watchdog installed via: uv add watchdog
- Claude Code installed via: npm install -g @anthropic/claude-code

## How to Run

### Terminal 1 — Start File Watcher:
uv run filesystem_watcher.py

### Terminal 2 — Start Orchestrator:
uv run orchestrator.py

## How to Use
1. Drop any file into the Inbox folder
2. Watcher detects it automatically
3. Action file appears in Needs_Action folder
4. Orchestrator processes it every 60 seconds
5. Done! Check Dashboard.md for status

## Folder Structure
- Inbox/         → Drop your files here
- Needs_Action/  → Pending tasks appear here
- Plans/         → AI creates plans here
- Done/          → Completed tasks go here
- Logs/          → Daily activity logs

## View Dashboard
Open Dashboard.md in VS Code to see live status