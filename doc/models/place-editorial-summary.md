
# Place Editorial Summary

Contains a summary of the place. A summary is comprised of a textual overview, and also includes the language code for these if applicable. Summary text must be presented as-is and can not be modified or altered.

*This model accepts additional fields of type object.*

## Structure

`PlaceEditorialSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Overview` | `string` | Optional | A medium-length textual summary of the place. |
| `Language` | `string` | Optional | The language of the previous fields. May not always be present. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "overview": "overview0",
  "language": "language0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

