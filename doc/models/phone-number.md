
# Phone Number

A phone number

*This model accepts additional fields of type Object.*

## Structure

`PhoneNumber`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | `String` | Required | The phone number. |
| `primary` | `TrueClass \| FalseClass` | Required | When `true`, identifies the phone number as the primary number on an account. |
| `type` | [`Type`](../../doc/models/type.md) | Required | The type of phone number. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "data": "data2",
  "primary": false,
  "type": "home",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

