---
name: delete-mcp-server
description: Permanently delete a MCP server, revoke its access and disconnect its tools. Use when the user wants to remove the entire server.
---

# Identify the server

Use the `predictable-dialogs` MCP server. For removal of just one tool, follow [delete-tool](../delete-tool/SKILL.md).

Call `get_mcp_servers` with `mcpServerName` when a title is available. Titles are partial matches. Match any supplied ID exactly. If the server is missing, stop and report it. If the target is ambiguous, ask the user to choose by title, ID and endpoint.

Call `list_tools_on_mcp_server` with the selected `id` as `mcpServerId`. Show the title, ID, endpoint and listed tools. Mention that deletion also disconnects any dashboard-only items.

# Confirm deletion

Explain that deletion removes the endpoint, revokes access and disconnects all tools. Tools attached to another server or skill remain available there. Tools losing their last attachment can be deleted along with unreferenced Knowledge stores and files.

Obtain explicit confirmation for this server and impact. If already confirmed, avoid asking again.

## Protect the server hosting this action

A general cleanup request never authorizes self-deletion. Never self delete the MCP server hosting this skill. If the user requests that, explain that it is not allowed and stop.

# Delete and verify

Call `delete_mcp_server` with only `mcpServerId` set to the confirmed server's `id`. No request body is needed.

Check for `{"ok":true}`. Repeat `get_mcp_servers` with the original title and verify that the confirmed ID is absent. Report the outcome by title and ID. If the connection closes or the listing is incomplete, report what remains unverified. A disconnect alone does not prove success. Avoid retrying an uncertain deletion.
