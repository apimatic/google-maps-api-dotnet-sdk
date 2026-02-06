
# Directions Transit Agency

*This model accepts additional fields of type object.*

## Structure

`DirectionsTransitAgency`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | The name of this transit agency. |
| `Phone` | `string` | Optional | The transit agency's phone number. |
| `Url` | `string` | Optional | The transit agency's URL. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "phone": "phone4",
  "url": "url8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

