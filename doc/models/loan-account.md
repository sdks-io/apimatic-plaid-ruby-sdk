
# Loan Account

A loan type account. Supported products for `loan` accounts are: Balance, Liabilities, and Transactions.

*This model accepts additional fields of type Object.*

## Structure

`LoanAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `auto` | `String` | Required | Auto loan |
| `business` | `String` | Required | Business loan |
| `commercial` | `String` | Required | Commercial loan |
| `construction` | `String` | Required | Construction loan |
| `consumer` | `String` | Required | Consumer loan |
| `home_equity` | `String` | Required | Home Equity Line of Credit (HELOC) |
| `loan` | `String` | Required | General loan |
| `mortgage` | `String` | Required | Mortgage loan |
| `overdraft` | `String` | Required | Pre-approved overdraft account, usually tied to a checking account |
| `line_of_credit` | `String` | Required | Pre-approved line of credit |
| `student` | `String` | Required | Student loan |
| `other` | `String` | Required | Other loan type or unknown loan type |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "auto": "auto2",
  "business": "business4",
  "commercial": "commercial2",
  "construction": "construction2",
  "consumer": "consumer8",
  "home equity": "home equity4",
  "loan": "loan4",
  "mortgage": "mortgage2",
  "overdraft": "overdraft2",
  "line of credit": "line of credit0",
  "student": "student6",
  "other": "other8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

