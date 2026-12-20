---
name: update-tool
description: Add files to an existing Knowledge tool or update an API Action's endpoint, authentication or input schema on a Predictable Dialogs agent skill or MCP server.
---

# Find the saved tool

Use the `predictable-dialogs` MCP server. If the user supplies a `toolId`, go directly to `get_tool`. Otherwise, find the tool by its display name or callable name.

- For a named MCP server, resolve its ID with `get_mcp_servers` and call `list_tools_on_mcp_server` with `mcpServerId`.
- For a named agent, use `get_agents` to resolve the agent. Call `list_tools_on_agent` once with its `id` as `agentId` and `skillIds[0]` as `skillId`. If no skill is attached, report that and stop.
- For an account-wide search, call `list_tools`. Follow `hasMore` by increasing `skip` by `take`.

Ask the user to choose if the target is ambiguous. Use the `get_tool` result to verify the saved type and attachment before editing or preparing uploads. Match the requested agent and skill against `agentIds` and `skillId`, or the server against `mcpServerIds`. If the attachment is unclear, resolve it before continuing.

## Add files to existing Knowledge

For `file_search`, follow [Add files to an existing Knowledge tool](../add-tool/references/knowledge.md#add-files-to-an-existing-knowledge-tool). Use the existing `toolId` and the verified attachment. If the tool is missing or has a different type, stop and explain the mismatch. Never create a new tool as a fallback for an append request.

# Update the saved action

For `api_action`, changes affect every attachment. If the user wants a change limited to one attachment of a shared action, explain this before editing.

1. Read [Update a saved API Action](../add-tool/references/api-action.md#update-a-saved-api-action) to choose the update tool and required IDs for the destination.
2. Start with the configuration returned by `get_tool`. Merge the requested edits into any fields that the update replaces in full.
3. Call the selected update tool with the required IDs and only the changed fields.
4. Call `get_tool` again with the same `toolId` to verify the saved configuration and report the changes.

# Remove files from existing Knowledge

For a file removal request, verify that the saved tool type is `file_search` and the requested attachment matches. Follow [Remove files from an existing Knowledge tool](../add-tool/references/knowledge.md#remove-files-from-an-existing-knowledge-tool) to identify the files, confirm the impact and call the removal action for that attachment.

# Update a Website UI tool on an agent

For `website_payload`, verify the agent skill attachment with `get_tool`. Follow [Update a saved Website UI tool](../add-tool/references/website-ui.md#update-a-saved-website-ui-tool) to call `update_website_ui_on_agent` and verify the result. Website UI tools are supported only on agent skills.

# Update Knowledge metadata

For a request to rename a `file_search` tool or change its description, follow [Update Knowledge metadata](../add-tool/references/knowledge.md#update-knowledge-metadata). Use `update_knowledge_meta_on_agent` for an agent skill or `update_knowledge_meta_on_mcp_server` for an MCP server.
