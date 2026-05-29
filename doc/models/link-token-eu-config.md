
# Link Token Eu Config

Configuration parameters for EU flows

*This model accepts additional fields of type Object.*

## Structure

`LinkTokenEuConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `headless` | `TrueClass \| FalseClass` | Optional | If `true`, open Link without an initial UI. Defaults to `false`. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "headless": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

