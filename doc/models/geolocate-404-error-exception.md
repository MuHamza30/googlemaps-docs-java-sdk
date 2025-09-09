
# Geolocate 404 Error Exception

## Structure

`Geolocate404ErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Error` | [`Error4`](../../doc/models/error-4.md) | Required | - | Error4 getError() | setError(Error4 error) |

## Example (as JSON)

```json
{
  "error": {
    "code": 404,
    "message": "Not Found",
    "errors": [
      {
        "message": "Not Found",
        "domain": "geolocation",
        "reason": "notFound"
      }
    ]
  }
}
```

