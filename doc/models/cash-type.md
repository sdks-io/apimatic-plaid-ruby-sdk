
# Cash Type

Activity that modifies a cash position

*This model accepts additional fields of type Object.*

## Structure

`CashType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_fee` | `String` | Optional | Fees paid for account maintenance |
| `contribution` | `String` | Optional | Inflow of assets into a tax-advantaged account |
| `deposit` | `String` | Optional | Inflow of cash into an account |
| `dividend` | `String` | Optional | Inflow of cash from a dividend |
| `stock_distribution` | `String` | Optional | Inflow of stock from a distribution |
| `interest` | `String` | Optional | Inflow of cash from interest |
| `legal_fee` | `String` | Optional | Fees paid for legal charges or services |
| `long_term_capital_gain` | `String` | Optional | Long-term capital gain received as cash |
| `management_fee` | `String` | Optional | Fees paid for investment management of a mutual fund or other pooled investment vehicle |
| `margin_expense` | `String` | Optional | Fees paid for maintaining margin debt |
| `non_qualified_dividend` | `String` | Optional | Inflow of cash from a non-qualified dividend |
| `non_resident_tax` | `String` | Optional | Taxes paid on behalf of the investor for non-residency in investment jurisdiction |
| `pending_credit` | `String` | Optional | Pending inflow of cash |
| `pending_debit` | `String` | Optional | Pending outflow of cash |
| `qualified_dividend` | `String` | Optional | Inflow of cash from a qualified dividend |
| `short_term_capital_gain` | `String` | Optional | Short-term capital gain received as cash |
| `tax` | `String` | Optional | Taxes paid on behalf of the investor |
| `tax_withheld` | `String` | Optional | Taxes withheld on behalf of the customer |
| `transfer_fee` | `String` | Optional | Fees incurred for transfer of a holding or account |
| `trust_fee` | `String` | Optional | Fees related to adminstration of a trust account |
| `unqualified_gain` | `String` | Optional | Unqualified capital gain received as cash |
| `withdrawal` | `String` | Optional | Outflow of cash from an account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "account fee": "account fee6",
  "contribution": "contribution0",
  "deposit": "deposit6",
  "dividend": "dividend6",
  "stock distribution": "stock distribution2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

