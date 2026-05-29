
# Personal Finance Category 2

*This model accepts additional fields of type Object.*

## Structure

`PersonalFinanceCategory2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `primary` | `String` | Required | A high level category that communicates the broad category of the transaction. |
| `detailed` | `String` | Required | Provides additional granularity to the primary categorization. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "primary": "primary6",
  "detailed": "detailed6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

