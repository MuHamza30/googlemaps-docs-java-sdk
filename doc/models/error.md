
# Error

## Structure

`Error`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `int` | Required | - | int getCode() | setCode(int code) |
| `Message` | `String` | Required | - | String getMessage() | setMessage(String message) |
| `Errors` | [`List<Error1>`](../../doc/models/error-1.md) | Required | - | List<Error1> getErrors() | setErrors(List<Error1> errors) |
| `Status` | `String` | Required | - | String getStatus() | setStatus(String status) |
| `Details` | [`List<Detail>`](../../doc/models/detail.md) | Required | - | List<Detail> getDetails() | setDetails(List<Detail> details) |

## Example (as JSON)

```json
{
  "code": 400,
  "message": "Invalid value at 'cell_tower' (type.googleapis.com/maps_api.CellTower), \"foo\"",
  "errors": [
    {
      "message": "Invalid value at 'cell_tower' (type.googleapis.com/maps_api.CellTower), \"foo\"",
      "reason": "invalid"
    }
  ],
  "status": "INVALID_ARGUMENT",
  "details": [
    {
      "@type": "type.googleapis.com/google.rpc.BadRequest",
      "fieldViolations": [
        {
          "field": "cell_tower",
          "description": "Invalid value at 'cell_tower' (type.googleapis.com/maps_api.CellTower), \"foo\""
        }
      ]
    }
  ]
}
```

