# API Action tool

## Create an API Action

Use `create_api_action_on_agent` for an agent skill or `create_api_action_on_mcp_server` for an MCP server.

An API Action calls an HTTP or HTTPS endpoint when the agent uses the tool. Send the common tool fields and the applicable fields below.

| Field | Type | Required on creation | Description |
| --- | --- | --- | --- |
| `method` | string | Yes | `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`. |
| `url` | string | Yes | An HTTP or HTTPS URL. Use `{placeholders}` for dynamic path values, such as `/orders/{orderId}`. For dynamic query values, use either a URL placeholder, such as `?limit={limit}`, or the `queryParams` field. Fixed query values such as `locale=en` are sent as written. |
| `auth` | object | No | Omit for no authentication. Otherwise, supply `type` and only the field required for that type below. See [Authentication examples](#authentication-examples). |
| `inputSchema` | object | No | Defines dynamic inputs. Omit it if the Action has no inputs. See [Describing inputs](#how-inputs-are-sent). |
| `queryParams` | string[] | No | Names of `inputSchema.properties` fields to send as query parameters without adding placeholders to the URL. For example, with URL `/orders`, `["limit"]` sends the `limit` field under the query key `limit`. You can omit `queryParams` for fields already referenced by URL query placeholders. |

| `auth` value | Result |
| --- | --- |
| `{ "type": "existing", "apiConnectionId": "..." }` | Uses a bearer connection from your organization. Its origin must match the URL. |
| `{ "type": "bearer", "token": "..." }` | Creates a bearer connection. |
| Omitted | Calls the endpoint without authentication. |

```json
{
  "type": "api_action",
  "toolDisplayName": "Get order status",
  "toolDescription": "Look up an order once the visitor provides the order ID and what details to include.",
  "method": "GET",
  "url": "https://example.com/orders/{orderId}?include={detail}&locale=en",
  "inputSchema": {
    "type": "object", /* Always set the type to object */
    "properties": {
      "orderId": {
        "type": "string",
        "description": "The order number shown on the receipt."
      },
      "detail": {
        "type": "string",
        "description": "The details the visitor wants to see, such as shipping or items."
      }
    },
    "required": ["detail"]
  }
}
```

## Update a saved API Action

| Destination | MCP tool | Required IDs |
| --- | --- | --- |
| Agent skill | `update_api_action_on_agent` | `agentId`, `skillId`, `toolId` |
| MCP server | `update_api_action_on_mcp_server` | `mcpServerId`, `toolId` |

Send the IDs and at least one changed field. Omit unchanged fields to preserve their values. The saved tool determines its type. Omit `type` and the read-only `toolName`.

- Update `toolDisplayName`, `toolDescription`, `method` or `url` individually as needed.
- Each supplied `inputSchema`, `queryParams` or `formFields` replaces that entire field. Merge edits into the saved value first. Use `queryParams: []` to clear explicit query selections.
- To switch `bodyFormat` to `multipart`, supply `formFields` and use POST, PUT or PATCH.
- Omit `auth` to keep authentication, supply a replacement to change it, or send `{"auth":{"type":"none"}}` to remove it. When changing an authenticated URL's origin, include compatible `auth` in the same update. MCP OAuth requires a profile linked to every attached server and an action with no skill attachments.

## Input schema

For both creation and updates, an optional `inputSchema` must use the JSON Schema keywords supported by Predictable Dialogs and have `"type": "object"` at the root.

Predictable Dialogs supports these keywords: type, properties, required, description, items, enum, and additionalProperties.

- Objects can contain nested objects and fields defined in properties. Use required to list mandatory fields. Field descriptions are required.
- Field types include strings, numbers, integers, booleans, objects, and arrays. Enums support string choices. Primitive fields and string enums can also be nullable.
- Arrays use a single items schema that applies to every element. For example, { "type": "array", "items": { "type": "string" } } describes an array of strings. Tuple-style arrays that assign different schemas to different positions are unsupported.
- To allow undeclared keys, set `"additionalProperties": true` on the root of `inputSchema` for extra top-level arguments or on a nested object for extra keys inside it. Extra keys accept any JSON value. Declared fields still follow their schemas. Only boolean values are supported. Omitting the keyword from a new or replacement schema defaults it to `false`.

Other JSON Schema keywords are rejected. Common examples include $ref and $defs for references, oneOf, anyOf, and allOf for combining schemas, and constraints such as pattern, minLength, minimum, and maximum.

## How inputs are sent

Add a field to `inputSchema.properties` for every value the agent supplies, whether it goes in the URL path, the query string, or the JSON body. Give each field a `type` and a `description` that tells the agent what value to provide. Path and query inputs must be top-level primitive fields.

Use a URL placeholder when the agent needs to supply a value that can change from one call to the next. For a dynamic path value, put the placeholder where the value belongs, as in `/orders/{orderId}`. For a dynamic query value, add a placeholder after `=`, as in `?include={detail}`, or leave it out of the URL and list the field in `queryParams`.

Use the name inside the braces as the field name in `inputSchema.properties`. In `/orders/{orderId}?include={detail}`, define `orderId` and `detail`. The Action puts `orderId` in the path and sends `detail` under the query key `include`. Leave fixed query values such as `locale=en` directly in the URL.

| Input | In the URL | Request configuration | Sent as | Required |
| --- | --- | --- | --- | --- |
| Path value | `/orders/{orderId}` | Define `orderId` in `inputSchema.properties`. | Path segment | Always `required` |
| Query value from a placeholder | `?include={detail}` | Define `detail` in `inputSchema.properties`. | `include=<value>` | Only if listed in `required` |
| Query value without a placeholder | None | Define `limit` in `inputSchema.properties` and set `queryParams` to `["limit"]`. | `?limit=10` if the agent supplies `10` | Only if listed in `required` |
| JSON body field | None | Define `note` in `inputSchema.properties`. | JSON body, including for `GET` and `DELETE` | Only if listed in `required` |
| Fixed query value | `?locale=en` | None | As written | N/A |

Values supplied by the agent that are outside the path and query inputs go in the JSON body.


### Examples

Use the common tool fields from the main example. Each snippet highlights the relevant schema fields and any additional configuration.

**Use a non-string path input.** For `/orders/{orderId}`, define the ID as an integer.

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "orderId": {
        "type": "integer",
        "description": "The order number shown on the receipt."
      }
    }
  }
}
```

**Limit the allowed values for an optional query input.** For `?include={detail}`, this schema allows `shipping` or `items`. The Action omits `include` when the agent supplies no value.

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "detail": {
        "type": "string",
        "description": "The extra details the visitor wants to see.",
        "enum": ["shipping", "items"]
      }
    }
  }
}
```

**Add a query input without a placeholder.** For `/orders`, send `limit` as a query value using `queryParams`.

```json
{
  "queryParams": ["limit"],
  "inputSchema": {
    "type": "object",
    "properties": {
      "limit": {
        "type": "integer",
        "description": "The maximum number of orders to return."
      }
    }
  }
}
```

**Send a JSON body.** For a `POST` to `/orders/{orderId}/notes`, send `note` in the JSON body.

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "orderId": {
        "type": "string",
        "description": "The order number shown on the receipt."
      },
      "note": {
        "type": "string",
        "description": "The note the visitor wants to add to the order."
      }
    },
    "required": ["note"]
  }
}
```

## Authentication examples

**No authentication.** Omit `auth` on creation. To remove saved authentication on update, send `{"auth":{"type":"none"}}`.

**Create a bearer connection.** 

```json
{
  //other properties
  "auth": {
    "type": "bearer",
    "token": "your-destination-api-token"
  }
}
```

**Reuse a bearer connection.** Supply the connection ID.

```json
{
  //other properties
  "auth": {
    "type": "existing",
    "apiConnectionId": "cmp0ss8n40005wlwnh9wi6u93"
  }
}
```

**Use an OAuth profile.** Supply the OAuth profile id

Use `list_oauth_profiles` mcp tool to get the oauthProfileId for the Predictable Dialogs OAuth profile.

```json
{
  //other properties
  "auth": {
    "type": "mcp_oauth",
    "oauthProfileId": "cmp0ss8n40005wlwnh9wi6u93"
  }
}
```
