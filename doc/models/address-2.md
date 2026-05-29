
# Address 2

*This model accepts additional fields of type Object.*

## Structure

`Address2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city` | `String` | Optional | The full city name. |
| `street` | `String` | Optional | The listed street address. |
| `line_1` | `String` | Optional | Street address line 1. |
| `line_2` | `String` | Optional | Street address line 2. |
| `postal_code` | `String` | Optional | 5 digit postal code. |
| `region` | `String` | Optional | The region or state<br>Example: `"NC"` |
| `state_code` | `String` | Optional | The region or state<br>Example: `"NC"` |
| `country` | `String` | Optional | The country of the address. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "city": "city0",
  "street": "street0",
  "line1": "line12",
  "line2": "line24",
  "postal_code": "postal_code2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

