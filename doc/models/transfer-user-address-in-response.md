
# Transfer User Address in Response

The address associated with the account holder.

*This model accepts additional fields of type Object.*

## Structure

`TransferUserAddressInResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `street` | `String` | Required | The street number and name (i.e., "100 Market St."). |
| `city` | `String` | Required | Ex. "San Francisco" |
| `region` | `String` | Required | The state or province (e.g., "California"). |
| `postal_code` | `String` | Required | The postal code (e.g., "94103"). |
| `country` | `String` | Required | A two-letter country code (e.g., "US"). |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "street": "street8",
  "city": "city2",
  "region": "region4",
  "postal_code": "postal_code0",
  "country": "country2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

