---
name: delete-tool
description: Delete or detach an API Action or Knowledge tool from a Predictable Dialogs agent skill or MCP server, or remove a Website UI tool from an agent skill.
---

# Find the tool and destination

Use the `predictable-dialogs` MCP server. For requests to remove individual Knowledge files, follow [update-tool](../update-tool/SKILL.md#remove-files-from-existing-knowledge) instead.

If the user supplies a `toolId`, call `get_tool` directly. Otherwise, find the tool by display name or callable name using the [list-tools skill](../list-tools/SKILL.md), then call `get_tool` with its ID.

- For an agent, resolve its name with `get_agents` if needed. Verify that `agentIds` includes the selected agent and that `skillId` matches its `skillIds[0]`. Stop if the agent has no skill.
- For an MCP server, resolve its name with `get_mcp_servers` if needed. Verify that `mcpServerIds` includes the selected server. Website UI tools support agent skills only.

If the tool or attachment is missing, stop and report it. If several tools or destinations match, ask the user to choose before continuing.

# Confirm the impact

Identify the tool by name, type and ID, and name the exact agent or server that will lose the attachment. Explain which outcome applies.

- If another agent or server still uses the tool, the tool remains available there.
- Removing the last attachment deletes the tool.

Obtain explicit confirmation for this tool, destination and impact before calling the deletion action. If the user already confirmed those details, proceed without asking again.

# Delete and verify

Call only the action for the confirmed destination. Supply the path IDs below with no request body.

| Destination | Action | Required inputs | Verify with |
| --- | --- | --- | --- |
| Agent skill | `delete_tool_from_agent` | `agentId`, `skillId`, `toolId` | `list_tools_on_agent` with `agentId` and `skillId` |
| MCP server | `delete_tool_from_mcp_server` | `mcpServerId`, `toolId` | `list_tools_on_mcp_server` with `mcpServerId` |

Check for `{"ok":true}` and verify that the destination's tool list no longer contains the selected ID. Report the tool and destination removed. If the result is unclear, recheck the attachment and report any discrepancy before retrying.
