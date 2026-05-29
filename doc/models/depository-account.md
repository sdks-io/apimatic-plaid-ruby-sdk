
# Depository Account

An account type holding cash, in which funds are deposited. Supported products for `depository` accounts are: Auth, Balance, Transactions, Identity, Payment Initiation, and Assets.

*This model accepts additional fields of type Object.*

## Structure

`DepositoryAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `checking` | `String` | Required | Checking account |
| `savings` | `String` | Required | Savings account |
| `hsa` | `String` | Required | Health Savings Account (US only) that can only hold cash |
| `cd` | `String` | Required | Certificate of deposit account |
| `money_market` | `String` | Required | Money market account |
| `paypal` | `String` | Required | PayPal depository account |
| `prepaid` | `String` | Required | Prepaid debit card |
| `cash_management` | `String` | Required | A cash management account, typically a cash account at a brokerage |
| `ebt` | `String` | Required | An Electronic Benefit Transfer (EBT) account, used by certain public assistance programs to distribute funds (US only) |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "checking": "checking2",
  "savings": "savings4",
  "hsa": "hsa2",
  "cd": "cd0",
  "money market": "money market8",
  "paypal": "paypal2",
  "prepaid": "prepaid8",
  "cash management": "cash management8",
  "ebt": "ebt0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

