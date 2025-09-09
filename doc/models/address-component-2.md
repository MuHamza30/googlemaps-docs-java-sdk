
# Address Component 2

## Structure

`AddressComponent2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LongName` | `String` | Required | - | String getLongName() | setLongName(String longName) |
| `ShortName` | `String` | Required | - | String getShortName() | setShortName(String shortName) |
| `Types` | `List<String>` | Required | - | List<String> getTypes() | setTypes(List<String> types) |

## Example (as JSON)

```json
{
  "long_name": "High Street",
  "short_name": "High St",
  "types": [
    "route"
  ]
}
```

