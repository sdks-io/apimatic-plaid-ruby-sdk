
# Payment Initiation Recipient Create Response

PaymentInitiationRecipientCreateResponse defines the response schema for `/payment_initation/recipient/create`

*This model accepts additional fields of type Object.*

## Structure

`PaymentInitiationRecipientCreateResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `recipient_id` | `String` | Required | A unique ID identifying the recipient |
| `request_id` | `String` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "recipient_id": "recipient_id4",
  "request_id": "request_id2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

