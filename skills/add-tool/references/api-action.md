# API Action tool

When we need to add an API Action tool to the Skill/Agent we call the `create_api_action` tool from `predictable-dialogs` mcp.

An API Action calls an HTTP or HTTPS endpoint when the agent uses the tool. Send the common tool fields and the applicable fields below.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `method` | string | Yes | `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`. |
| `url` | string | Yes | An HTTP or HTTPS URL. Use `{placeholders}` for dynamic path values, such as `/orders/{orderId}`. For dynamic query values, use either a URL placeholder, such as `?limit={limit}`, or the `queryParams` field. Fixed query values such as `locale=en` are sent as written. |
| `auth` | object | No | Chooses how the Action authenticates to the endpoint. |
| `inputSchema` | object | No | Defines dynamic inputs. Omit it if the Action has no inputs. See [Describing inputs](#describing-inputs-with-inputschema). |
| `queryParams` | string[] | No | Names of `inputSchema.properties` fields to send as query parameters without adding placeholders to the URL. For example, with URL `/orders`, `["limit"]` sends the `limit` field under the query key `limit`. You can omit `queryParams` for fields already referenced by URL query placeholders. |

| `auth` value | Result |
| --- | --- |
| `{ "type": "existing", "apiConnectionId": "..." }` | Uses a bearer connection from your organization. Its origin must match the URL. |
| `{ "type": "bearer", "token": "..." }` | Creates a bearer connection. |
| Omitted | Calls the endpoint without authentication. |

```json
{
  "type": "api_action",
  "label": "Get order status",
  "assistantUseDescription": "Look up an order once the visitor provides the order ID and what details to include.",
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

The `create_api_action` tool takes an optional inputSchema, when supplied it must be a Supported JSON Schema Object with "type": "object" at the root. “Supported” refers to what Predictable Dialogs can process inside that schema. 

Predictable Dialogs supports these keywords: type, properties, required, description, items, enum, and additionalProperties.

- Objects can contain nested objects and fields defined in properties. Use required to list mandatory fields. Field descriptions are required.
- Field types include strings, numbers, integers, booleans, objects, and arrays. Enums support string choices. Primitive fields and string enums can also be nullable.
- Arrays use a single items schema that applies to every element. For example, { "type": "array", "items": { "type": "string" } } describes an array of strings. Tuple-style arrays that assign different schemas to different positions are unsupported.
- Extra properties are disabled by default. To allow undeclared keys, set "additionalProperties": true on the relevant object in inputSchema when creating the tool. Set it on the root schema to allow extra top-level arguments, or on a nested object’s schema to allow extra keys inside that object. Extra keys can have any JSON value, and declared fields still follow their schemas. The API uses false when the keyword is omitted and supports only boolean values for additionalProperties.

Other JSON Schema keywords are rejected. Common examples include $ref and $defs for references, oneOf, anyOf, and allOf for combining schemas, and constraints such as pattern, minLength, minimum, and maximum.

#### How inputs are sent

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


#### Examples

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
