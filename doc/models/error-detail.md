
# Error Detail

*This model accepts additional fields of type object.*

## Structure

`ErrorDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MType` | `string` | Optional | The type of error. |
| `Message` | `string` | Optional | A short description of the error. |
| `Reason` | `string` | Optional | A reason for the error. |
| `Domain` | `string` | Optional | The domain in which the error occurred. |
| `Metadata` | `object` | Optional | Additional metadata about the error. |
| `FieldViolations` | [`List<FieldViolation>`](../../doc/models/field-violation.md) | Optional | A list of field violations. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "message": "API key not valid. Please pass a valid API key.",
  "domain": "global",
  "reason": "badRequest",
  "@type": "@type6",
  "metadata": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

