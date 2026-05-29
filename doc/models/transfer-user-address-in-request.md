
# Transfer User Address in Request

The address associated with the account holder.

*This model accepts additional fields of type Object.*

## Structure

`TransferUserAddressInRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `street` | `String` | Optional | The street number and name (i.e., "100 Market St."). |
| `city` | `String` | Optional | Ex. "San Francisco" |
| `region` | `String` | Optional | The state or province (e.g., "California"). |
| `postal_code` | `String` | Optional | The postal code (e.g., "94103"). |
| `country` | `String` | Optional | A two-letter country code (e.g., "US"). |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "street": "street0",
  "city": "city0",
  "region": "region6",
  "postal_code": "postal_code2",
  "country": "country4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

