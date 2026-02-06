
# Latitude Longitude Literal

An object describing a specific location with Latitude and Longitude in decimal degrees.

*This model accepts additional fields of type object.*

## Structure

`LatitudeLongitudeLiteral`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Latitude` | `double` | Required | Latitude in decimal degrees |
| `Longitude` | `double` | Required | Longitude in decimal degrees |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "latitude": 92.4,
  "longitude": 161.4,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

