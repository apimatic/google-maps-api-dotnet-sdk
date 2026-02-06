
# Geolocation Request

The request body must be formatted as JSON. The following fields are supported, and all fields are optional.

*This model accepts additional fields of type object.*

## Structure

`GeolocationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HomeMobileCountryCode` | `int?` | Optional | The cell tower's Mobile Country Code (MCC). |
| `HomeMobileNetworkCode` | `int?` | Optional | The cell tower's Mobile Network Code. This is the MNC for GSM and WCDMA; CDMA uses the System ID (SID). |
| `RadioType` | `string` | Optional | The mobile radio type. Supported values are lte, gsm, cdma, and wcdma. While this field is optional, it should be included if a value is available, for more accurate results. |
| `Carrier` | `string` | Optional | The carrier name. |
| `ConsiderIp` | `string` | Optional | Specifies whether to fall back to IP geolocation if wifi and cell tower signals are not available. Defaults to true. Set considerIp to false to disable fall back. |
| `CellTowers` | [`List<CellTower>`](../../doc/models/cell-tower.md) | Optional | The request body's cellTowers array contains zero or more cell tower objects. |
| `WifiAccessPoints` | [`List<WiFiAccessPoint>`](../../doc/models/wi-fi-access-point.md) | Optional | An array of two or more WiFi access point objects. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "homeMobileCountryCode": 172,
  "homeMobileNetworkCode": 120,
  "radioType": "radioType6",
  "carrier": "carrier4",
  "considerIp": "considerIp6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

