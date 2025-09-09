
# Nearest Roads 400 Error Exception

## Structure

`NearestRoads400ErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Error` | [`Error16`](../../doc/models/error-16.md) | Required | - | Error16 getError() | setError(Error16 error) |

## Example (as JSON)

```json
{
  "error": {
    "code": 400,
    "message": "\"points\" is a required parameter.",
    "status": "INVALID_ARGUMENT"
  }
}
```

