
# Transaction Override

Data to populate as test transaction data. If not specified, random transactions will be generated instead.

*This model accepts additional fields of type Object.*

## Structure

`TransactionOverride`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `date_transacted` | `Date` | Required | The date of the transaction, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) (YYYY-MM-DD) format. Transaction dates in the past or present will result in posted transactions; transaction dates in the future will result in pending transactions. Transactions in Sandbox will move from pending to posted once their transaction date has been reached. |
| `date_posted` | `Date` | Required | The date the transaction posted, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) (YYYY-MM-DD) format |
| `amount` | `Float` | Required | The transaction amount. Can be negative. |
| `description` | `String` | Required | The transaction description. |
| `currency` | `String` | Optional | The ISO-4217 format currency code for the transaction. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "date_transacted": "2016-03-13",
  "date_posted": "2016-03-13",
  "amount": 77.84,
  "description": "description2",
  "currency": "currency2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

