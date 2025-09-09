
# Geometry 2

## Structure

`Geometry2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Location` | [`Northeast`](../../doc/models/northeast.md) | Required | - | Northeast getLocation() | setLocation(Northeast location) |
| `Viewport` | [`Viewport`](../../doc/models/viewport.md) | Required | - | Viewport getViewport() | setViewport(Viewport viewport) |

## Example (as JSON)

```json
{
  "location": {
    "lat": -33.866489,
    "lng": 151.1958561
  },
  "viewport": {
    "northeast": {
      "lat": -33.8655112697085,
      "lng": 151.1971156302915
    },
    "southwest": {
      "lat": -33.86820923029149,
      "lng": 151.1944176697085
    }
  }
}
```

