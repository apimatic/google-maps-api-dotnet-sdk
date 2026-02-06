
# Nearest Roads Error

*This model accepts additional fields of type object.*

## Structure

`NearestRoadsError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `double` | Required | This is the same as the HTTP status of the response. |
| `Message` | `string` | Required | A short description of the error. |
| `Status` | `string` | Required | An error such as `INVALID_ARGUMENT`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "code": 229.44,
  "message": "message6",
  "status": "status2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

