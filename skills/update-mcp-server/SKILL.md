---
name: update-mcp-server
description: Rename, enable or disable a Predictable Dialogs MCP server, change its endpoint, or switch its access mode between OAuth, access token and public access.
---

# Identify the server and changes

Use `get_mcp_servers` on the `predictable-dialogs` MCP server. Supply `mcpServerName` when a title is available. Names are partial matches. Match any supplied ID exactly. If several servers match, ask the user to choose by title, ID and endpoint. Stop if the target cannot be identified.

Compare the requested changes with the saved settings. If all requested values already match, report that and skip the update.

| Input | How to use it |
| --- | --- |
| `title` | Nonblank display name up to 128 characters. Renaming alone leaves the endpoint unchanged. |
| `enabled` | Send the boolean `true` to enable access or `false` to stop client access while keeping the server and its tools. |
| `endpointSuffix` | Compare with the part of `endpoint` after `/mcp/`. Send only the unique suffix, 1–64 letters, digits, underscores or hyphens, starting with a letter or digit. |
| `access` | Use `OAUTH`, `ACCESS_TOKEN` or `PUBLIC`. |

# Check access requirements

- `PUBLIC` lets anyone with the URL connect. Explain this exposure when making a server public or enabling a public server.
- `ACCESS_TOKEN` requires a token from the same account. Never include a token in the update.
- `OAUTH` requires a configured server profile. Switching away clears the profile selection. To switch back, first select a server profile in the dashboard's Access settings.

Before leaving OAuth, call `list_tools_on_mcp_server` with the server ID and inspect attached API Actions with `get_tool`. Flag actions with `auth.type` equal to `mcp_oauth`. The list includes disabled tools and may omit enablement status. Only enabled dependencies block the switch. If the server rejects the change, explain which tools need to be disabled, removed or reconfigured. Do not change those tools automatically.

# Confirm disruptive changes

Renaming or enabling alone needs no additional confirmation. Disabling the server, changing its endpoint or switching access modes revokes existing OAuth grants. Show the server title and ID, the proposed changes and their impact. Explain that clients need the new URL after an endpoint change. Obtain explicit confirmation for these disruptive changes.

If the target is PD MCP itself or the server hosting the current connection, explicitly warn that a disruptive update may disconnect the plugin and prevent verification. Require acknowledgement of that consequence. If the user already confirmed the same target, changes and applicable consequences, proceed without asking again.

# Update and verify

Call `update_mcp_server` with the selected `id` as `mcpServerId` and only the changed fields. Include at least one change. Preserve an explicit `enabled: false` and omit unchanged fields.

Verify the returned ID and settings against the request. Report the resulting title, endpoint, enabled status and access mode. If the suffix is taken, ask for another. If the connection drops or the result is unclear, recheck the ID with `get_mcp_servers` using the new title if applicable. Report any uncertainty before retrying.
