
# Lat Lng Literal

An object describing a specific location with Latitude and Longitude in decimal degrees.

*This model accepts additional fields of type object.*

## Structure

`LatLngLiteral`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Lat` | `double` | Required | Latitude in decimal degrees |
| `Lng` | `double` | Required | Longitude in decimal degrees |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "lat": 174.02,
  "lng": 6.56,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

