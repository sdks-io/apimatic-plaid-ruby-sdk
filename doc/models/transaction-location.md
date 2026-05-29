
# Transaction Location

A representation of where a transaction took place

*This model accepts additional fields of type Object.*

## Structure

`TransactionLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address` | `String` | Required | The street address where the transaction occurred. |
| `city` | `String` | Required | The city where the transaction occurred. |
| `region` | `String` | Required | The region or state where the transaction occurred. |
| `postal_code` | `String` | Required | The postal code where the transaction occurred. |
| `country` | `String` | Required | The ISO 3166-1 alpha-2 country code where the transaction occurred. |
| `lat` | `Float` | Required | The latitude where the transaction occurred. |
| `lon` | `Float` | Required | The longitude where the transaction occurred. |
| `store_number` | `String` | Required | The merchant defined store number where the transaction occurred. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "address": "address8",
  "city": "city8",
  "region": "region8",
  "postal_code": "postal_code4",
  "country": "country6",
  "lat": 198.3,
  "lon": 224.6,
  "store_number": "store_number8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

