
# Transfer User in Response

The legal name and other information for the account holder.

*This model accepts additional fields of type Object.*

## Structure

`TransferUserInResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `legal_name` | `String` | Required | The user's legal name. |
| `phone_number` | `String` | Required | The user's phone number. |
| `email_address` | `String` | Required | The user's email address. |
| `address` | [`TransferUserAddressInResponse`](../../doc/models/transfer-user-address-in-response.md) | Required | The address associated with the account holder. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "legal_name": "legal_name2",
  "phone_number": "phone_number2",
  "email_address": "email_address2",
  "address": {
    "street": "street6",
    "city": "city6",
    "region": "region2",
    "postal_code": "postal_code8",
    "country": "country0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

