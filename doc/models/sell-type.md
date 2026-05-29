
# Sell Type

Selling an investment

*This model accepts additional fields of type Object.*

## Structure

`SellType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `distribution` | `String` | Optional | Outflow of assets from a tax-advantaged account |
| `exercise` | `String` | Optional | Exercise of an option or warrant contract |
| `sell` | `String` | Optional | Sell to close or decrease an existing holding |
| `sell_short` | `String` | Optional | Sell to open a short position |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "distribution": "distribution8",
  "exercise": "exercise0",
  "sell": "sell0",
  "sell short": "sell short0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

