
# Text Value Object

An object containing a numeric value and its formatted text representation.

*This model accepts additional fields of type object.*

## Structure

`TextValueObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Text` | `string` | Required | String value. |
| `MValue` | `double` | Required | Numeric value. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "text": "text6",
  "value": 40.06,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

