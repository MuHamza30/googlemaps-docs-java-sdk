
# Error 5

## Structure

`Error5`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Message` | `String` | Required | - | String getMessage() | setMessage(String message) |
| `Domain` | `String` | Required | - | String getDomain() | setDomain(String domain) |
| `Reason` | `String` | Required | - | String getReason() | setReason(String reason) |

## Example (as JSON)

```json
{
  "message": "Not Found",
  "domain": "geolocation",
  "reason": "notFound"
}
```

