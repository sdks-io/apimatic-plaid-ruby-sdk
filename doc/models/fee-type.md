
# Fee Type

Fees on the account, e.g. commission, bookkeeping, options-related.

*This model accepts additional fields of type Object.*

## Structure

`FeeType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_fee` | `String` | Optional | Fees paid for account maintenance |
| `adjustment` | `String` | Optional | Increase or decrease in quantity of item |
| `dividend` | `String` | Optional | Inflow of cash from a dividend |
| `interest` | `String` | Optional | Inflow of cash from interest |
| `interest_receivable` | `String` | Optional | Inflow of cash from interest receivable |
| `long_term_capital_gain` | `String` | Optional | Long-term capital gain received as cash |
| `legal_fee` | `String` | Optional | Fees paid for legal charges or services |
| `management_fee` | `String` | Optional | Fees paid for investment management of a mutual fund or other pooled investment vehicle |
| `margin_expense` | `String` | Optional | Fees paid for maintaining margin debt |
| `non_qualified_dividend` | `String` | Optional | Inflow of cash from a non-qualified dividend |
| `non_resident_tax` | `String` | Optional | Taxes paid on behalf of the investor for non-residency in investment jurisdiction |
| `qualified_dividend` | `String` | Optional | Inflow of cash from a qualified dividend |
| `return_of_principal` | `String` | Optional | Repayment of loan principal |
| `short_term_capital_gain` | `String` | Optional | Short-term capital gain received as cash |
| `stock_distribution` | `String` | Optional | Inflow of stock from a distribution |
| `tax` | `String` | Optional | Taxes paid on behalf of the investor |
| `tax_withheld` | `String` | Optional | Taxes withheld on behalf of the customer |
| `transfer_fee` | `String` | Optional | Fees incurred for transfer of a holding or account |
| `trust_fee` | `String` | Optional | Fees related to adminstration of a trust account |
| `unqualified_gain` | `String` | Optional | Unqualified capital gain received as cash |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "account fee": "account fee4",
  "adjustment": "adjustment4",
  "dividend": "dividend4",
  "interest": "interest0",
  "interest receivable": "interest receivable0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

