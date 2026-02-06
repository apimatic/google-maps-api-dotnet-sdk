
# Time Zone Text Value Object

An object containing Unix time, a time zone, and its formatted text representation.

*This model accepts additional fields of type object.*

## Structure

`TimeZoneTextValueObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Text` | `string` | Required | The time specified as a string in the time zone. |
| `MValue` | `double` | Required | The time specified as Unix time, or seconds since midnight, January 1, 1970 UTC. |
| `TimeZone` | `string` | Required | Contains the time zone. The value is the name of the time zone as defined in the [IANA Time Zone Database](http://www.iana.org/time-zones), e.g. "America/New_York". |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "text": "text6",
  "value": 199.08,
  "time_zone": "time_zone8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

