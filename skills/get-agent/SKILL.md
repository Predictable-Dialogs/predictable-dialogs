---
name: get-agent
description: Get all agents or a specific agent by name. Returns the agent information including agent id and skill id connected to the agent.
---

# Prerequisites
This skill requires the `predictable_dialogs` MCP server. If its tools are unavailable, instruct the user to add the `predictable_dialogs` MCP.

Fetch all agents only if necessary, always prefer to fetch only the specific agent by its agent name.

# Workflow
1. To get the details of an agent, use the optional agentName parameter to search by agent name. The search matches any part of the name regardless of capitalization and trims surrounding whitespace. If there are no matches, the response returns 200 OK with an empty data array. Omit name to list all agents. A blank or repeated name returns 400 Bad Request.
2. Call the `get_agents` tool from `predictable_dialogs` to get all agents. 
