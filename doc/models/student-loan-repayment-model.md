
# Student Loan Repayment Model

Student loan repayment information used to configure Sandbox test data for the Liabilities product

*This model accepts additional fields of type Object.*

## Structure

`StudentLoanRepaymentModel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Required | The only currently supported value for this field is `standard`. |
| `non_repayment_months` | `Float` | Required | Configures the number of months before repayment starts. |
| `repayment_months` | `Float` | Required | Configures the number of months of repayments before the loan is paid off. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "type4",
  "non_repayment_months": 95.52,
  "repayment_months": 162.18,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

