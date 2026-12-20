# Knowledge Tool

Choose the operation and verify the destination before uploading. Replace example IDs, URLs and keys with actual values.
Use `create_knowledge_on_agent` for an agent skill or `create_knowledge_on_mcp_server` for an MCP server.
To see the knowledge files in an existing tools use `get_tool`
To add files to knowlede use `add_files_to_agent_knowledge` or `add_files_to_mcp_server_knowledge`

Create one Knowledge tool from 1–20 files, each between one byte and 20 MiB. Repeat the preparation and upload steps for each local file. For files already available at downloadable HTTPS URLs, go directly to creation.

## Prepare and upload files

Use existing downloadable HTTPS URLs directly. For each local file, follow these steps.

1. Call `prepare_upload` with both required inputs, `filename` and `contentType`. Use the file's MIME type for `contentType`, such as `text/plain` for `returns-policy.txt`. The response includes the S3 upload `url`, signed form `fields` and a signed download `sourceUrl`. Both URLs expire after 10 minutes.

2. Send a new multipart POST to the `url` returned in step 1. Add each entry in `fields` to the form using its original name and value, then add the local file as the last form field, named `file`. The file must be between one byte and 20 MiB.

Include the returned `Content-Type` form field exactly as provided. S3 rejects the upload if the field is missing.
You can use either a shell script or nodejs to do this. Here is a shell example. Use Bash, curl, and jq to send the signed fields along with the local file.

```
form_args=()
while IFS= read -r field; do
  form_args+=(--form-string "$field")
done < <(jq -r '.fields | to_entries[] | "\(.key)=\(.value)"' prepare.json)

curl --fail-with-body "$(jq -r '.url' prepare.json)" \
  "${form_args[@]}" \
  --form "file=@returns-policy.txt" &&
  jq -r '.sourceUrl' prepare.json
```

After all uploads succeed, collect the signed `sourceUrl` values and any direct HTTPS URLs into `sourceUrls`. Use an array even for one file.

Generate a unique `apiRequestKey` for each creation or append request using 1–128 ASCII letters, digits, periods, underscores or hyphens. Retry with the same key and inputs within five minutes of success to receive the original result.

## Create the Knowledge tool

Both creation tools require a nonblank `toolDisplayName` of up to 128 characters and a nonblank `toolDescription` explaining when to search these documents.

### Agent skill

Call `create_knowledge_on_agent` with the agent ID and its skill ID.

```json
{
  "agentId": "<agentId>",
  "skillId": "<skillId>",
  "toolDisplayName": "Returns policy",
  "toolDescription": "Search the returns policy for eligibility, deadlines and refund instructions.",
  "apiRequestKey": "returns-agent-001",
  "sourceUrls": ["https://files.example.com/returns.txt"]
}
```

### MCP server

Call `create_knowledge_on_mcp_server` with the destination server ID.

```json
{
  "mcpServerId": "<mcpServerId>",
  "toolDisplayName": "Returns and shipping",
  "toolDescription": "Search these documents for returns and shipping questions.",
  "apiRequestKey": "returns-server-001",
  "sourceUrls": [
    "https://files.example.com/returns.txt",
    "https://files.example.com/shipping.txt"
  ]
}
```

Report the returned tool ID and destination. Files may still be indexing after creation succeeds.

## Add files to an existing Knowledge tool

Verify the tool and its files with `get_tool`. Appending adds files to the knowledge tool. The tools can search the files after indexing, which takes about a minute.

Use the existing Knowledge `toolId`.

### Append on an agent skill

Call `add_files_to_agent_knowledge`.

```json
{
  "agentId": "<agentId>",
  "skillId": "<skillId>",
  "toolId": "<toolId>",
  "apiRequestKey": "returns-append-001",
  "sourceUrls": [
    "https://files.example.com/returns.txt",
    "https://files.example.com/refunds.txt"
  ]
}
```

### Append on an MCP server

Call `add_files_to_mcp_server_knowledge`.

```json
{
  "mcpServerId": "<mcpServerId>",
  "toolId": "<toolId>",
  "apiRequestKey": "shipping-append-001",
  "sourceUrls": ["https://files.example.com/shipping.txt"]
}
```

On `{"ok":true}`, report the existing tool ID and how many files were added. Indexing may still be in progress. If the API reports no connected Knowledge store or a missing tool, check the tool and attachment before retrying.

## View files

Call `get_tool` with the existing `toolId`. Its `files` array lists files across all connected stores, newest first. Use each file's `status` to report indexing progress.

## Remove files from an existing Knowledge tool

1. Call `get_tool` with the existing `toolId`. Verify the tool is `file_search` and belongs to the requested agent skill or MCP server.
2. Match the requested files against `files` and use each matching record's `id`. If a name matches several files, show their IDs and upload dates and ask which to remove. Resolve missing or ambiguous matches before deleting anything.
3. Show the selected filenames and IDs. Explain that every tool and assistant sharing the underlying vector store will lose access to those files. Removing the last file leaves the tool and empty store intact. Ask for confirmation unless the user has already confirmed these files with that impact understood.
4. Use the matching action below. Supply 1–20 distinct `fileIds` per request, always as an array. Replace the example IDs with the verified values.

### Remove files on an agent skill

Call `remove_files_from_agent_knowledge`.

```json
{
  "agentId": "<agentId>",
  "skillId": "<skillId>",
  "toolId": "<toolId>",
  "fileIds": ["<fileId>"]
}
```

### Remove files on an MCP server

Call `remove_files_from_mcp_server_knowledge`.

```json
{
  "mcpServerId": "<mcpServerId>",
  "toolId": "<toolId>",
  "fileIds": ["<firstFileId>", "<secondFileId>"]
}
```

### Verify removal

Check `ok` even on HTTP 200. Report `removedFileIds` and `failedFileIds` separately using the filenames from the original listing. Successful removals remain in effect. Retry only IDs in `failedFileIds`. A 404 means no files were removed by that request.

Call `get_tool` again to verify which files remain. Report any discrepancy before retrying.

## Update Knowledge metadata

1. Call `get_tool` with the existing `toolId`. Verify that the type is `file_search` and the requested agent and skill or MCP server match the saved attachments. Resolve any ambiguity before updating.
2. Send the required IDs and at least one changed field. Supply a nonblank `toolDisplayName` of up to 128 characters or a nonblank `toolDescription` explaining when to search the documents, or both. Omit unchanged fields. Use the separate file actions to manage documents.
3. Call `get_tool` again with the same `toolId`. Verify the requested changes and confirm that omitted metadata kept its saved value.

### Change only the display name on an agent skill

Call `update_knowledge_meta_on_agent` with `agentId`, `skillId` and `toolId` plus the change.

```json
{
  "agentId": "<agentId>",
  "skillId": "<skillId>",
  "toolId": "<toolId>",
  "toolDisplayName": "Refund policy"
}
```

### Change only the description on an MCP server

Call `update_knowledge_meta_on_mcp_server` with `mcpServerId` and `toolId` plus the change.

```json
{
  "mcpServerId": "<mcpServerId>",
  "toolId": "<toolId>",
  "toolDescription": "Search this knowledge base when customers ask about refunds, exchanges or cancellations."
}
```

### Change both fields together

Both actions accept both fields in one call. This example uses `update_knowledge_meta_on_agent`.

```json
{
  "agentId": "<agentId>",
  "skillId": "<skillId>",
  "toolId": "<toolId>",
  "toolDisplayName": "Refund policy",
  "toolDescription": "Search this knowledge base when customers ask about refunds, exchanges or cancellations."
}
```
