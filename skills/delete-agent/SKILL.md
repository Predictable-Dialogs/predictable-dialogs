---
name: delete-agent
description: Permanently delete a agent. Use when the user wants to remove the entire agent.
---

# Identify the agent

Use the `predictable-dialogs` MCP server. For removal of just one tool, follow [delete-tool](../delete-tool/SKILL.md).

Call `get_agents` with `agentName` when a name is available. Names are partial matches. If the user supplies an ID, match it exactly against the results. If the agent is missing, stop and report it. If the target is ambiguous, ask the user to choose by name and ID.

# Confirm deletion

Show the selected agent's name, ID and attached skill IDs, including when there are none. Explain that deletion permanently removes the agent and its bot. Cleanup can also remove attached skills, tools, assistants used only by that bot and unreferenced Knowledge stores and files.

Obtain explicit confirmation for this agent and impact. If the user has already confirmed both, proceed without asking again.

# Delete and verify

Call `delete_agent` with only `agentId` set to the confirmed agent's `id`. No skill ID or request body is needed.

Check for `{"ok":true}`. Repeat `get_agents` with the original agent name and verify that the confirmed ID is absent. Report the outcome by name and ID. If the response is unclear or the listing is incomplete, report what you could verify before considering a retry.
