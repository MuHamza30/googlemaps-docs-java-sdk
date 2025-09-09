
# M404 NOTFOUND1

## Structure

`M404NOTFOUND1`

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

