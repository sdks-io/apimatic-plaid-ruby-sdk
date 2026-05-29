
# Document Metadata

An object representing metadata from the end user's uploaded document.

*This model accepts additional fields of type Object.*

## Structure

`DocumentMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | The name of the document. |
| `status` | `String` | Optional | The processing status of the document. |
| `doc_id` | `String` | Optional | An identifier of the document that is also present in the paystub response. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "status": "status6",
  "doc_id": "doc_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

