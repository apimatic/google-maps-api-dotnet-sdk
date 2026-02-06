
# Place Autocomplete Matched Substring

*This model accepts additional fields of type object.*

## Structure

`PlaceAutocompleteMatchedSubstring`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Length` | `double` | Required | Length of the matched substring in the prediction result text. |
| `Offset` | `double` | Required | Start location of the matched substring in the prediction result text. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "length": 32.78,
  "offset": 119.32,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

