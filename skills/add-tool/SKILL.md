---
name: add-tool
description: Create API Action or Knowledge tools on an agent skill or MCP server in Predictable Dialogs. Add Website UI tools to agent skills.
---

# Prerequisites
This skill requires the `predictable-dialogs` MCP server. If its tools are unavailable, instruct the user to add the `predictable-dialogs` MCP.

# Choose the destination

Resolve the destination from the request or ask if unclear. For an agent, call `get_agents` and use the matched agent’s `id` as `agentId` and `skillIds[0]` as `skillId`. Agents currently support one skill. If none is attached, report that and stop before uploading files or creating a tool.

For an MCP server, call `get_mcp_servers` with `mcpServerName` when the user provides a name. Omit `mcpServerName` to list all servers.

- Use the matched server's `id` as `mcpServerId`.
- If several servers match and the target is unclear, show their titles and endpoints and ask the user to choose.
- If no servers match, ask the user to clarify the name. If the unfiltered list is empty, report that no servers are available and stop.

Check that the selected creation tool is available before preparing uploads. If a required tool is missing, report its name and stop.

| Type | Agent skill | MCP server |
| --- | --- | --- |
| API Action | `create_api_action_on_agent` | `create_api_action_on_mcp_server` |
| Knowledge | `create_knowledge_on_agent` | `create_knowledge_on_mcp_server` |
| Website UI | `create_website_ui_on_agent` | Unsupported. Explain that Website UI requires an agent skill and stop. |

# Choose the tool

| Tool | `type` | Use it to | How to add it |
| --- | --- | --- | --- |
| [Knowledge](#knowledge) | `file_search` | Let the agent search your documents. | Upload files. |
| [API Action](#api-action) | `api_action` | Let the agent call an HTTP or HTTPS endpoint. | Send a JSON body. |
| [Website UI](references/website-ui.md) | `website_payload` | Send structured data to your website. | Supply `agentId`, `skillId`, `inputSchema` and the common fields below. |

For Knowledge, supply `agentId` and `skillId` for an agent skill or `mcpServerId` for an MCP server. Both tools require a nonblank `toolDisplayName` (up to 128 characters), a nonblank `toolDescription`, `apiRequestKey` and `sourceUrls` (an array even for one file).

For API Action and Website UI requests, use these fields.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | Yes | `api_action` or `website_payload`. |
| `toolDisplayName` | string | Yes | Nonblank display label, up to 128 characters. |
| `toolDescription` | string | Yes | Explains when the agent should use the tool. |


# Workflow

1. Identify which tool type the user wants to add: API Action, Knowledge, or Website UI.
2. If the tool type is unclear, ask the user which one they want.
3. Read the matching reference before configuring the tool:
   - API Action: [`references/api-action.md`](references/api-action.md)
   - Knowledge: [`references/knowledge.md`](references/knowledge.md)
   - Website UI: [`references/website-ui.md`](references/website-ui.md)
4. Collect any required details that the user has not provided. Do not guess endpoint URLs, credentials, knowledge sources, or UI payload requirements.
5. Use the selected reference to configure the creation call for the chosen destination.
6. Confirm the returned destination (`mcpServerId` or `agentId` and `skillId`) and report the created tool ID and any remaining configuration.

