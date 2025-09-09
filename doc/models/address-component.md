
# Address Component

## Structure

`AddressComponent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ComponentName` | [`ComponentName`](../../doc/models/component-name.md) | Required | - | ComponentName getComponentName() | setComponentName(ComponentName componentName) |
| `ComponentType` | `String` | Required | - | String getComponentType() | setComponentType(String componentType) |
| `ConfirmationLevel` | `String` | Required | - | String getConfirmationLevel() | setConfirmationLevel(String confirmationLevel) |
| `Inferred` | `Boolean` | Optional | - | Boolean getInferred() | setInferred(Boolean inferred) |

## Example (as JSON)

```json
{
  "componentName": {
    "text": "1600",
    "languageCode": "languageCode8"
  },
  "componentType": "street_number",
  "confirmationLevel": "CONFIRMED",
  "inferred": false
}
```

