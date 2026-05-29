
# Address Data 1

Data about the components comprising an address.

*This model accepts additional fields of type Object.*

## Structure

`AddressData1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city` | `String` | Optional | The full city name |
| `region` | `String` | Optional | The region or state<br>Example: `"NC"` |
| `street` | `String` | Optional | The full street address<br>Example: `"564 Main Street, APT 15"` |
| `postal_code` | `String` | Optional | The postal code |
| `country` | `String` | Optional | The ISO 3166-1 alpha-2 country code |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "city": "city4",
  "region": "region2",
  "street": "street6",
  "postal_code": "postal_code8",
  "country": "country0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

