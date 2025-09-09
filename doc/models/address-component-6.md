
# Address Component 6

## Structure

`AddressComponent6`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LongText` | `String` | Required | - | String getLongText() | setLongText(String longText) |
| `ShortText` | `String` | Required | - | String getShortText() | setShortText(String shortText) |
| `Types` | `List<String>` | Required | - | List<String> getTypes() | setTypes(List<String> types) |
| `LanguageCode` | `String` | Required | - | String getLanguageCode() | setLanguageCode(String languageCode) |

## Example (as JSON)

```json
{
  "longText": "Avenue Gustave Eiffel",
  "shortText": "Av. Gustave Eiffel",
  "types": [
    "route"
  ],
  "languageCode": "fr"
}
```

