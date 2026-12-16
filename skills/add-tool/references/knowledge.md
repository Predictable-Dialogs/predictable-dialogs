# Knowledge Tool

Knowledge tools (`type: "file_search"`) let the agent search your documents. You can add one in two ways.

- **Existing vector stores.** Send their IDs in a JSON body to the tool creation endpoint above.

#### By uploading files
Uploading files via a MCP to create the knowledge tool is a 3 step process. We prepare for upload, upload files to get a source url and then use the url of the uploaded file to create the knowledge tool

1. Send a `prepare_upload` tool request with the file name and the contentType of the file to be uploaded. The response includes the S3 upload url, the signed form fields for that upload, and the signed download sourceUrl you’ll pass to the MCP tool in step 3. Both URLs expire after 10 minutes. The file must be between one byte and 20 MiB.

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

3. Finally we need to call the, `create_knowledge_tool`.  After S3 accepts the upload, call the MCP tool with `sourceUrl` returned by step 1. Pass that URL as the value of the input to the `create_knowledge_tool`. Predictable Dialogs creates the vector store and Knowledge tool for you.


## From existing vector stores

Supply one to twenty distinct Predictable Dialogs vector store IDs 

```json
{
  "type": "file_search",
  "label": "Returns policy",
  "assistantUseDescription": "Search the policy when a visitor asks about returns.",
  "vectorStoreIds": ["cmp0ss8n40005wlwnh9wi6u99"]
}
```
