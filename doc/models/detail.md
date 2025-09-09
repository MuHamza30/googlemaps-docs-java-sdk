
# Detail

## Structure

`Detail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `FieldViolations` | [`List<FieldViolation>`](../../doc/models/field-violation.md) | Required | - | List<FieldViolation> getFieldViolations() | setFieldViolations(List<FieldViolation> fieldViolations) |

## Example (as JSON)

```json
{
  "@type": "type.googleapis.com/google.rpc.BadRequest",
  "fieldViolations": [
    {
      "field": "cell_tower",
      "description": "Invalid value at 'cell_tower' (type.googleapis.com/maps_api.CellTower), \"foo\""
    }
  ]
}
```

