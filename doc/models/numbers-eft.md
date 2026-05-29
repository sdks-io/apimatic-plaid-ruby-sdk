
# Numbers Eft

Identifying information for transferring money to or from a Canadian bank account via EFT.

*This model accepts additional fields of type Object.*

## Structure

`NumbersEft`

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
  "account_id": "account_id8",
  "account": "account6",
  "institution": "institution6",
  "branch": "branch2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

