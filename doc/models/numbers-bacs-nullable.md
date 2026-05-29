
# Numbers Bacs Nullable

*This model accepts additional fields of type Object.*

## Structure

`NumbersBacsNullable`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Required | The Plaid account ID associated with the account numbers |
| `account` | `String` | Required | The BACS account number for the account |
| `sort_code` | `String` | Required | The BACS sort code for the account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "account_id": "account_id8",
  "account": "account6",
  "sort_code": "sort_code6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

