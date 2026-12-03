---
name: browser-tab-cleanup
description: Use when working in a shared browser through MCP or a browser connector to reuse and close temporary agent tabs. Also handles requests to clean up tabs from completed agent tasks while preserving the user's tabs and ongoing work.
---

# Browser tab cleanup

A temporary tab can close as soon as its job is finished. Keep a page open when the user asked to see it, needs it for a handoff, or has taken over the tab.

## During a browser task

1. Use the requested browser, profile and window. Before opening tabs, note the existing tab IDs. Reuse a suitable tab you created for this task. A pre-existing tab you read, navigate or claim keeps its original ownership.
2. Track the ID returned when you open a tab. For a popup, associate the new ID with the click or opener that created it. Keep this record in task context. A tab first seen after a click could also belong to a concurrent task.
3. Close each confirmed temporary tab after its last use. At task end, including after a failed check, review any tabs still on your list. Preserve tabs with unsaved input, uploads, pending downloads, authentication or approval in progress, or an unfinished operation. Leave a requested result open using the connector's keep-open or handoff feature when one exists.

## Cleaning up earlier tasks

Use this mode when the user asks to clean up old agent tabs. First inspect the open tab list in the specified profile. For each candidate, establish both who **created this particular tab** and whether **the work that needed it has finished**.

- Prefer a create-tab receipt with a matching tab ID, or a task-owned window/group associated with the exact opening action. Correlate with a final task result, completed browser check or an explicit release. A running chat may have finished an earlier check and started a new one. Check which tabs it currently needs.
- A familiar URL, a generic automation group, an old timestamp, an empty page or an idle chat provides a clue. None proves ownership or completion on its own. When two tabs show the same page, track their separate identities.
- Use task records narrowly. Search for the candidate ID and the relevant browser action. Extract only the fields needed for attribution. Avoid printing raw conversations, private URLs, form contents or credentials.
- Preserve tabs with ambiguous ownership, changed purpose or uncertain save state. If no tabs qualify, report that outcome.

## Closing and verification

Re-read the live tab list immediately before closing. Match the browser, window, tab ID and expected page. For connectors that close by index, rebuild the ID-to-index mapping before **each** close. If the connector exposes only positions and two entries cannot be distinguished, leave both open. Use the single-tab close action. Dismiss any prompt to discard unsaved work and keep that tab open.

After closing, read the list again and verify which of the selected IDs disappeared and which protected tabs are still present. If a call times out, check the current list before retrying. Report the verified count and any tabs left for ongoing work or uncertain ownership. If a connector cannot list or close tabs in the requested profile, identify that limitation.
