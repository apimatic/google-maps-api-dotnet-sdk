
# Directions Traffic Speed Entry

*This model accepts additional fields of type object.*

## Structure

`DirectionsTrafficSpeedEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SpeedCategory` | `string` | Required | The current traffic/speed conditions on this portion of a path. |
| `OffsetMeters` | `double` | Required | The offset along the path (in meters) up to which this speed category is valid. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "speed_category": "speed_category6",
  "offset_meters": 251.06,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

