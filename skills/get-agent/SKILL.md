---
name: get-agent
description: Get all agents or a specific agent by name. Returns the agent information including agent id and skill id connected to the agent.
---

# Prerequisites
This skill requires the `predictable_dialogs` MCP server. If its tools are unavailable, instruct the user to add the `predictable_dialogs` MCP.

# Find an agent

Use `get_agents` on the `predictable-dialogs` MCP server. Pass `agentName` for a case-insensitive partial name search. Omit it to list agents. Report no matches or ask the user to choose if several agents match a specific request. Fetch all agents only if necessary, always prefer to fetch only the specific agent by its agent name.


Agents currently support one skill. For the selected agent, use `id` as `agentId` and the single ID in the `skillIds` array as `skillId` (`skillIds[0]`). If the array is empty, report that the agent has no attached skill and skip requests that require one.
