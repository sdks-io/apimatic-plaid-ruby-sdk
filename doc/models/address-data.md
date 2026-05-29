
# Address Data

Data about the components comprising an address.

*This model accepts additional fields of type Object.*

## Structure

`AddressData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city` | `String` | Required | The full city name |
| `region` | `String` | Required | The region or state<br>Example: `"NC"` |
| `street` | `String` | Required | The full street address<br>Example: `"564 Main Street, APT 15"` |
| `postal_code` | `String` | Required | The postal code |
| `country` | `String` | Required | The ISO 3166-1 alpha-2 country code |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "city": "city4",
  "region": "region0",
  "street": "street4",
  "postal_code": "postal_code6",
  "country": "country8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

