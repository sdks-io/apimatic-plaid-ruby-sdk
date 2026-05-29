
# Address 1

The address of the employee.

*This model accepts additional fields of type Object.*

## Structure

`Address1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city` | `String` | Optional | The full city name. |
| `region` | `String` | Optional | The region or state<br>Example: `"NC"` |
| `street` | `String` | Optional | The full street address<br>Example: `"564 Main Street, APT 15"` |
| `postal_code` | `String` | Optional | 5 digit postal code. |
| `country` | `String` | Optional | The country of the address. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "city": "city2",
  "region": "region8",
  "street": "street2",
  "postal_code": "postal_code4",
  "country": "country6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

