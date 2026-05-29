
# Sandbox Bank Transfer Fire Webhook Response

Defines the response schema for `/sandbox/bank_transfer/fire_webhook`

*This model accepts additional fields of type Object.*

## Structure

`SandboxBankTransferFireWebhookResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `request_id` | `String` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "request_id": "request_id4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

