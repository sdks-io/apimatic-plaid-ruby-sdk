
# Numbers Eft Nullable

*This model accepts additional fields of type Object.*

## Structure

`NumbersEftNullable`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Required | The Plaid account ID associated with the account numbers |
| `account` | `String` | Required | The EFT account number for the account |
| `institution` | `String` | Required | The EFT institution number for the account |
| `branch` | `String` | Required | The EFT branch number for the account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "account_id": "account_id0",
  "account": "account8",
  "institution": "institution8",
  "branch": "branch4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

