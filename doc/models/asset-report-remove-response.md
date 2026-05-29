
# Asset Report Remove Response

AssetReportRemoveResponse defines the response schema for `/asset_report/remove`

*This model accepts additional fields of type Object.*

## Structure

`AssetReportRemoveResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `removed` | `TrueClass \| FalseClass` | Required | `true` if the Asset Report was successfully removed. |
| `request_id` | `String` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "removed": false,
  "request_id": "request_id6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

