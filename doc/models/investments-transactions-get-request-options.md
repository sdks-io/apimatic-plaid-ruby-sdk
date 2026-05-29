
# Investments Transactions Get Request Options

An optional object to filter `/investments/transactions/get` results. If provided, must be non-`null`.

*This model accepts additional fields of type Object.*

## Structure

`InvestmentsTransactionsGetRequestOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_ids` | `Array[String]` | Optional | An array of `account_ids` to retrieve for the Item. |
| `count` | `Integer` | Optional | The number of transactions to fetch.<br><br>**Default**: `100`<br><br>**Constraints**: `>= 1`, `<= 500` |
| `offset` | `Integer` | Optional | The number of transactions to skip when fetching transaction history<br><br>**Default**: `0`<br><br>**Constraints**: `>= 0` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "count": 100,
  "offset": 0,
  "account_ids": [
    "account_ids7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

