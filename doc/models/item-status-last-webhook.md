
# Item Status Last Webhook

Information about the last webhook fired for the Item.

*This model accepts additional fields of type Object.*

## Structure

`ItemStatusLastWebhook`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sent_at` | `DateTime` | Optional | [ISO 8601](https://wikipedia.org/wiki/ISO_8601) timestamp of when the webhook was fired. |
| `code_sent` | `String` | Optional | The last webhook code sent. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "sent_at": "2016-03-13T12:52:32.123Z",
  "code_sent": "code_sent0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

