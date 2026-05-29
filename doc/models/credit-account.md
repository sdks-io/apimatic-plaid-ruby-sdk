
# Credit Account

A credit card type account. Supported products for `credit` accounts are: Balance, Transactions, Identity, and Liabilities.

*This model accepts additional fields of type Object.*

## Structure

`CreditAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `credit_card` | `String` | Required | Bank-issued credit card |
| `paypal` | `String` | Required | PayPal-issued credit card |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "credit card": "credit card2",
  "paypal": "paypal4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

