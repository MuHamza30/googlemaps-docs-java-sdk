
# Field Violation

## Structure

`FieldViolation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Field` | `String` | Required | - | String getField() | setField(String field) |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |

## Example (as JSON)

```json
{
  "field": "cell_tower",
  "description": "Invalid value at 'cell_tower' (type.googleapis.com/maps_api.CellTower), \"foo\""
}
```

