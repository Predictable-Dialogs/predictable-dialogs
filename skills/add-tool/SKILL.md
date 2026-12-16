---
name: add-tool
description: Add a Tool to a skill which is connected to an agent
---

# Prerequisites
This skill requires the `predictable-dialogs` MCP server. If its tools are unavailable, instruct the user to add the `predictable-dialogs` MCP.

Choose the tool that fits what the agent needs to do.

| Tool | `type` | Use it to | How to add it |
| --- | --- | --- | --- |
| [Knowledge](#knowledge) | `file_search` | Let the agent search your documents. | Send existing vector store IDs in a JSON body or upload files. |
| [API Action](#api-action) | `api_action` | Let the agent call an HTTP or HTTPS endpoint. | Send a JSON body. |
| [Website UI](#website-ui) | `website_payload` | Send structured data to your website. | Send a JSON body. |

Every JSON tool request includes these fields.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | Yes | `file_search`, `api_action`, or `website_payload`. |
| `label` | string | Yes | The tool name, up to 128 characters. |
| `assistantUseDescription` | string | Yes for JSON requests. Optional for multipart uploads. | Explains when the agent should use the tool. |


# Workflow

1. Identify which tool type the user wants to add: API Action, Knowledge, or Website UI.
2. If the tool type is unclear, ask the user which one they want.
3. Read the matching reference before configuring the tool:
   - API Action: [`references/api-action.md`](references/api-action.md)
   - Knowledge: [`references/knowledge.md`](references/knowledge.md)
   - Website UI: [`references/website-ui.md`](references/website-ui.md)
4. Collect any required details that the user has not provided. Do not guess endpoint URLs, credentials, knowledge sources, or UI payload requirements.
5. Follow the selected reference to call the appropriate `predictable-dialogs` MCP tool and attach the new tool to the requested skill or agent.
6. Report what was added and identify any details that still need configuration.

