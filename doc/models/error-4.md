
# Error 4

## Structure

`Error4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `int` | Required | - | int getCode() | setCode(int code) |
| `Message` | `String` | Required | - | String getMessage() | setMessage(String message) |
| `Errors` | [`List<Error5>`](../../doc/models/error-5.md) | Required | - | List<Error5> getErrors() | setErrors(List<Error5> errors) |

## Example (as JSON)

```json
{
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
```

