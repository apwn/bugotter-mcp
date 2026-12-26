---
name: bugotter-triage
description: Use when the user asks which of their apps need attention, what broke today, whether a site is down, or wants to dig into a BugOtter incident or error. Finds the apps that need them, then drills into the one incident or error that matters most.
---

# Which of my apps need me today?

Uses the BugOtter MCP server (https://bugotter.com/api/mcp). Read-only unless the user asks for a change.

## 1. Find what needs a look

Call `needs_attention`. It returns only the apps that are down, erroring or otherwise need a look, worst first. If it comes back empty, say so in one line ("All N apps are fine") and stop. Don't list healthy apps.

If the user hasn't used BugOtter in this chat yet, `get_overview` gives the account at a glance (plan, apps down, open errors, revenue) and which tool fits each job.

## 2. Drill into the worst one

Pick the top item and open it with the matching tool:

- An app is down or an incident is open: `get_incident`. It has the timeline, the failing check and the status page state.
- A code error: `get_error`. It has the stack trace, how many people hit it, and the release it started in.
- Anything else: `get_issue`.

If a deploy went out just before it started, `get_deploy_check` tells you whether that deploy is the likely cause.

## 3. Report back

Keep it short and plain:

1. One line per app that needs attention: the app, what's wrong, since when.
2. For the one you drilled into: what happened, how many people it affects, the likely cause, and the next step.
3. If the user has the code open, offer to fix the error. Once the fix ships, `verify_fix` confirms it stopped.

## Changes need a yes

Don't resolve, snooze, post a status update or add a note unless the user asks for it. Those tools change the account, and the client will ask the user to confirm.
