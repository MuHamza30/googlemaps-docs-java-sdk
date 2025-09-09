
# Verdict

## Structure

`Verdict`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InputGranularity` | `String` | Required | - | String getInputGranularity() | setInputGranularity(String inputGranularity) |
| `ValidationGranularity` | `String` | Required | - | String getValidationGranularity() | setValidationGranularity(String validationGranularity) |
| `GeocodeGranularity` | `String` | Required | - | String getGeocodeGranularity() | setGeocodeGranularity(String geocodeGranularity) |
| `AddressComplete` | `boolean` | Required | - | boolean getAddressComplete() | setAddressComplete(boolean addressComplete) |
| `HasInferredComponents` | `boolean` | Required | - | boolean getHasInferredComponents() | setHasInferredComponents(boolean hasInferredComponents) |

## Example (as JSON)

```json
{
  "inputGranularity": "PREMISE",
  "validationGranularity": "PREMISE",
  "geocodeGranularity": "PREMISE",
  "addressComplete": true,
  "hasInferredComponents": true
}
```

