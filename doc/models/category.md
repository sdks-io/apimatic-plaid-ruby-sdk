
# Category

Information describing a transaction category

*This model accepts additional fields of type Object.*

## Structure

`Category`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `category_id` | `String` | Required | An identifying number for the category. `category_id` is a Plaid-specific identifier and does not necessarily correspond to merchant category codes. |
| `group` | `String` | Required | `place` for physical transactions or `special` for other transactions such as bank charges. |
| `hierarchy` | `Array[String]` | Required | A hierarchical array of the categories to which this `category_id` belongs. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "category_id": "category_id0",
  "group": "group6",
  "hierarchy": [
    "hierarchy4",
    "hierarchy5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

