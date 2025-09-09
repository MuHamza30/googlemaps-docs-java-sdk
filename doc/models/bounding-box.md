
# Bounding Box

## Structure

`BoundingBox`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sw` | [`Location`](../../doc/models/location.md) | Required | - | Location getSw() | setSw(Location sw) |
| `Ne` | [`Location`](../../doc/models/location.md) | Required | - | Location getNe() | setNe(Location ne) |

## Example (as JSON)

```json
{
  "sw": {
    "latitude": 40.7480842,
    "longitude": -73.9854016
  },
  "ne": {
    "latitude": 40.7484383,
    "longitude": -73.985073
  }
}
```

