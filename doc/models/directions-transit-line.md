
# Directions Transit Line

*This model accepts additional fields of type object.*

## Structure

`DirectionsTransitLine`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Agencies` | [`List<DirectionsTransitAgency>`](../../doc/models/directions-transit-agency.md) | Required | The transit agency (or agencies) that operates this transit line. |
| `Color` | `string` | Optional | The color commonly used in signage for this line. |
| `Name` | `string` | Required | The full name of this transit line, e.g. "8 Avenue Local". |
| `ShortName` | `string` | Optional | The short name of this transit line. This will normally be a line number, such as "M7" or "355". |
| `TextColor` | `string` | Optional | The color commonly used in signage for this line. |
| `Url` | `string` | Optional | Contains the URL for this transit line as provided by the transit agency. |
| `Icon` | `string` | Optional | Contains the URL for the icon associated with this line. |
| `Vehicle` | [`DirectionsTransitVehicle`](../../doc/models/directions-transit-vehicle.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "agencies": [
    {
      "name": "name8",
      "phone": "phone2",
      "url": "url2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "color": "#ce8e00",
  "name": "name0",
  "text_color": "#121212",
  "short_name": "short_name8",
  "url": "url4",
  "icon": "icon2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

