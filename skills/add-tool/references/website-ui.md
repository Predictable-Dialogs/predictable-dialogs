# Website UI tool

Use `create_website_ui_on_agent` to create a Website UI tool on an agent skill. Website UI tools cannot be attached to MCP servers.

1. Resolve the agent with `get_agents`. Use its `id` as `agentId` and `skillIds[0]` as `skillId`. If the agent has no skill, report that and stop.
2. Confirm which interaction the website handles and which payload fields it expects. The website must implement the behavior that responds to the payload.
3. Call `create_website_ui_on_agent` with all six required arguments shown below. Set `type` to `website_payload`. Supply a nonblank `toolDisplayName` of up to 128 characters and a nonblank `toolDescription` explaining when the agent should trigger the interaction.
4. Verify the returned agent and skill IDs. Report the new tool ID, callable name and any remaining website integration work.

## Describe the website payload

`inputSchema` must have `"type": "object"` at the root. Give each payload field a `description` that tells the agent what value to supply.

The supported keywords are `type`, `properties`, `required`, `description`, `items`, `enum`, and `additionalProperties`.

- **Objects** can contain nested objects and fields declared in `properties`. List mandatory fields in `required`.
- **Field types** include strings, numbers, integers, booleans, objects, and arrays. Enums support string choices. Primitive fields and string enums can also be nullable.
- **Arrays** use a single `items` schema that applies to every element. For example, `{ "type": "array", "items": { "type": "string" } }` describes an array of strings. Positional schemas that assign different types to different array elements are unsupported.
- **Extra properties** are disabled by default. Set `additionalProperties` to `true` on an object to allow undeclared keys with any JSON value. Only boolean values are supported for this setting.

The API rejects other JSON Schema keywords, including `$ref` and `$defs` for references, `oneOf`, `anyOf`, and `allOf` for combining schemas, and constraints such as `pattern`, `minLength`, `minimum`, and `maximum`.

## Example call to `create_website_ui_on_agent`

```json
{
  "agentId": "<agentId>",
  "skillId": "<skillId>",
  "type": "website_payload",
  "toolDisplayName": "Show product",
  "toolDescription": "Show the product selected by the visitor.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "productId": {
        "type": "string",
        "description": "The ID of the product the visitor selected."
      }
    },
    "required": ["productId"]
  }
}
```


## Update a saved Website UI tool

1. Call `get_tool` with the existing `toolId`. Verify that `type` is `website_payload`, `agentIds` includes the selected agent and `skillId` matches its skill. Resolve any mismatch before continuing.
2. Call `update_website_ui_on_agent` with `agentId`, `skillId`, `toolId` and at least one changed field. You can change `toolDisplayName` (nonblank, up to 128 characters), `toolDescription` (nonblank) or `inputSchema`. Omit unchanged fields and the top-level `type`.
3. Call `get_tool` again with the same `toolId`. Verify the requested changes and confirm that the fields to keep are intact.

### Change only the description

```json
{
  "agentId": "<agentId>",
  "skillId": "<skillId>",
  "toolId": "<toolId>",
  "toolDescription": "Display the selected product when a visitor asks to see its details."
}
```

### Modify the payload schema

Supplying `inputSchema` replaces the entire saved schema. Start with the schema returned by `get_tool`, merge the requested changes and send the complete result. Preserve the existing field descriptions, required fields and nested definitions unless the user asks to change them.

This example adds an optional `variantId` to the product example above and keeps `productId` required.

```json
{
  "agentId": "<agentId>",
  "skillId": "<skillId>",
  "toolId": "<toolId>",
  "inputSchema": {
    "type": "object",
    "properties": {
      "productId": {
        "type": "string",
        "description": "The ID of the product the visitor selected."
      },
      "variantId": {
        "type": "string",
        "description": "The ID of the selected variant, if the visitor chose one."
      }
    },
    "required": ["productId"]
  }
}
```
