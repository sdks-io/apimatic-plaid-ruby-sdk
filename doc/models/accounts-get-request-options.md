
# Accounts Get Request Options

An optional object to filter `/accounts/get` results.

*This model accepts additional fields of type Object.*

## Structure

`AccountsGetRequestOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_ids` | `Array[String]` | Optional | An array of `account_ids` to retrieve for the Account. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "account_ids": [
    "account_ids7",
    "account_ids8",
    "account_ids9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

