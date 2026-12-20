---
name: update-agent
description: Rename an existing Predictable Dialogs agent or update its agent instructions, personality, tone, skill instructions, tasks, or workflows.
---

# Find the agent

Use the `predictable_dialogs` MCP server. Call `get_agents` with `agentName` set to the current name. Search matches partial names. Prefer a unique exact match and ask the user to choose if the target is ambiguous. Use the matched agent's `id` as `agentId`.

Only a named search returns instruction text. If given only an ID, look up the current name with `get_agents`, then search by name and match the ID before editing instructions.

# Prepare the changes

Read the returned instructions together and follow the user's explicit choice of where to make edits.

- `name` changes the display name and must be nonblank.
- `agentInstructions` usually defines personality and tone. It requires an active AI resource.
- `skillInstructions` usually defines tasks and workflows. It is returned and editable only when `skillIds` contains exactly one ID. Use Markdown up to 20,000 characters. Whitespace alone is invalid.

Each instruction field replaces its entire previous value. Merge partial edits into the current text, preserving unrelated instructions. Send `""` only when the user asks to clear that field. If a required instruction field is missing, explain the blocker instead of treating it as empty.

# Apply the update

Call `update_agent` once with `agentId` and only the fields being changed. Combine a rename and instruction changes in the same call when requested. Omit unchanged fields.

Confirm the changes from the response. If validation fails, none of the changes are saved. If a required MCP tool is unavailable, report its name.
