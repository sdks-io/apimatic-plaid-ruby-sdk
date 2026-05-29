
# Institutions Search Account Filter

*This model accepts additional fields of type Object.*

## Structure

`InstitutionsSearchAccountFilter`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loan` | [`Array[AccountSubtype]`](../../doc/models/account-subtype.md) | Optional | - |
| `depository` | [`Array[AccountSubtype]`](../../doc/models/account-subtype.md) | Optional | - |
| `credit` | [`Array[AccountSubtype]`](../../doc/models/account-subtype.md) | Optional | - |
| `investment` | [`Array[AccountSubtype]`](../../doc/models/account-subtype.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "loan": [
    "cd",
    "paypal"
  ],
  "depository": [
    "retirement",
    "roth",
    "roth 401k"
  ],
  "credit": [
    "rrsp",
    "sep ira"
  ],
  "investment": [
    "construction"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

