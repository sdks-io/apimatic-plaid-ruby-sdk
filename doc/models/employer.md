
# Employer

Data about the employer.

*This model accepts additional fields of type Object.*

## Structure

`Employer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `employer_id` | `String` | Required | Plaid's unique identifier for the employer. |
| `name` | `String` | Required | The name of the employer |
| `address` | [`AddressDataNullable`](../../doc/models/address-data-nullable.md) | Required | - |
| `confidence_score` | `Float` | Required | A number from 0 to 1 indicating Plaid's level of confidence in the pairing between the employer and the institution (not yet implemented). |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "employer_id": "employer_id0",
  "name": "name6",
  "address": {
    "city": "city6",
    "region": "region2",
    "street": "street6",
    "postal_code": "postal_code8",
    "country": "country0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "confidence_score": 116.56,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

