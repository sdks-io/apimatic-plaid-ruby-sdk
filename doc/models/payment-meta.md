
# Payment Meta

Transaction information specific to inter-bank transfers. If the transaction was not an inter-bank transfer, all fields will be `null`.

If the `transactions` object was returned by a Transactions endpoint such as `/transactions/get`, the `payment_meta` key will always appear, but no data elements are guaranteed. If the `transactions` object was returned by an Assets endpoint such as `/asset_report/get/` or `/asset_report/pdf/get`, this field will only appear in an Asset Report with Insights.

*This model accepts additional fields of type Object.*

## Structure

`PaymentMeta`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reference_number` | `String` | Required | The transaction reference number supplied by the financial institution. |
| `ppd_id` | `String` | Required | The ACH PPD ID for the payer. |
| `payee` | `String` | Required | For transfers, the party that is receiving the transaction. |
| `by_order_of` | `String` | Required | The party initiating a wire transfer. Will be `null` if the transaction is not a wire transfer. |
| `payer` | `String` | Required | For transfers, the party that is paying the transaction. |
| `payment_method` | `String` | Required | The type of transfer, e.g. 'ACH' |
| `payment_processor` | `String` | Required | The name of the payment processor |
| `reason` | `String` | Required | The payer-supplied description of the transfer. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "reference_number": "reference_number8",
  "ppd_id": "ppd_id2",
  "payee": "payee8",
  "by_order_of": "by_order_of4",
  "payer": "payer6",
  "payment_method": "payment_method2",
  "payment_processor": "payment_processor2",
  "reason": "reason8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

