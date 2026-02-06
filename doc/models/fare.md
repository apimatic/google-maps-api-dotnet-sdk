
# Fare

The total fare for the route.

```
{
  "currency" : "USD",
  "value" : 6,
  "text" : "$6.00"
}
```

*This model accepts additional fields of type object.*

## Structure

`Fare`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Required | An [ISO 4217 currency code](https://en.wikipedia.org/wiki/ISO_4217) indicating the currency that the amount is expressed in. |
| `MValue` | `double` | Required | The total fare amount, in the currency specified. |
| `Text` | `string` | Required | The total fare amount, formatted in the requested language. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "currency": "USD",
  "value": 233.4,
  "text": "$6.00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

