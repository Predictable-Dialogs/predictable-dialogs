---
name: list-tools
description: List or find tools on an agent, on an MCP server, or across the account.
---

# List tools

Use the `predictable-dialogs` MCP server. Clarify ambiguous names before listing tools for a specific destination.

- **Agent** — Resolve the agent with `get_agents` using `agentName` when needed. Agents currently support one skill. Call `list_tools_on_agent` once with the agent’s `id` as `agentId` and `skillIds[0]` as `skillId`. If no skill is attached, report that and stop. The result includes disabled tools.
- **MCP server** — Resolve the server with `get_mcp_servers` using `mcpServerName` when needed. Call `list_tools_on_mcp_server` with `mcpServerId`.
- **Account** — Call `list_tools`. While `hasMore` is true, increase `skip` by `take` and fetch the next page.

Report an empty result clearly. Include tool names, types and IDs in the list. Use `get_tool` with the selected `toolId` when saved configuration is requested.
