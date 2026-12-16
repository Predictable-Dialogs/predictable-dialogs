# Website UI tool

### Describing inputs with `inputSchema`

API Actions and Website UI tools use `inputSchema` to describe the values the agent supplies. Knowledge tools use vector store IDs or uploaded files and have no `inputSchema`. The schema must have `"type": "object"` at the root. **Field descriptions are required.** Use each field's `description` to tell the agent what value to supply.

The supported keywords are `type`, `properties`, `required`, `description`, `items`, `enum`, and `additionalProperties`.

- **Objects** can contain nested objects and fields declared in `properties`. List mandatory fields in `required`.
- **Field types** include strings, numbers, integers, booleans, objects, and arrays. Enums support string choices. Primitive fields and string enums can also be nullable.
- **Arrays** use a single `items` schema that applies to every element. For example, `{ "type": "array", "items": { "type": "string" } }` describes an array of strings. Positional schemas that assign different types to different array elements are unsupported.
- **Extra properties** are disabled in the resulting schema. The parser accepts a boolean `additionalProperties` and normalizes it to `false`. A schema as the value of `additionalProperties` is unsupported.

The API rejects other JSON Schema keywords, including `$ref` and `$defs` for references, `oneOf`, `anyOf`, and `allOf` for combining schemas, and constraints such as `pattern`, `minLength`, `minimum`, and `maximum`.

Describe the payload sent to your website with inputSchema. This field is required for Website UI tools.

```json
{
  "type": "website_payload",
  "label": "Show product",
  "assistantUseDescription": "Show the product selected by the visitor.",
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

