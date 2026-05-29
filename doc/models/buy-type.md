
# Buy Type

Buying an investment

*This model accepts additional fields of type Object.*

## Structure

`BuyType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assignment` | `String` | Optional | Assignment of short option holding |
| `contribution` | `String` | Optional | Inflow of assets into a tax-advantaged account |
| `buy` | `String` | Optional | Purchase to open or increase a position |
| `buy_to_cover` | `String` | Optional | Purchase to close a short position |
| `dividend_reinvestment` | `String` | Optional | Purchase using proceeds from a cash dividend |
| `interest_reinvestment` | `String` | Optional | Purchase using proceeds from a cash interest payment |
| `long_term_capital_gain_reinvestment` | `String` | Optional | Purchase using long-term capital gain cash proceeds |
| `short_term_capital_gain_reinvestment` | `String` | Optional | Purchase using short-term capital gain cash proceeds |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "assignment": "assignment8",
  "contribution": "contribution2",
  "buy": "buy6",
  "buy to cover": "buy to cover8",
  "dividend reinvestment": "dividend reinvestment2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

