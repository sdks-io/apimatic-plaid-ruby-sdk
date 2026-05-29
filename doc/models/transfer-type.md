
# Transfer Type

Activity that modifies a position, but not through buy/sell activity e.g. options exercise, portfolio transfer

*This model accepts additional fields of type Object.*

## Structure

`TransferType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assignment` | `String` | Optional | Assignment of short option holding |
| `adjustment` | `String` | Optional | Increase or decrease in quantity of item |
| `exercise` | `String` | Optional | Exercise of an option or warrant contract |
| `expire` | `String` | Optional | Expiration of an option or warrant contract |
| `merger` | `String` | Optional | Stock exchanged at a pre-defined ratio as part of a merger between companies |
| `spin_off` | `String` | Optional | Inflow of stock from spin-off transaction of an existing holding |
| `split` | `String` | Optional | Inflow of stock from a forward split of an existing holding |
| `transfer` | `String` | Optional | Movement of assets into or out of an account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "assignment": "assignment8",
  "adjustment": "adjustment6",
  "exercise": "exercise4",
  "expire": "expire4",
  "merger": "merger2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

