
# Structured Formatting 2

## Structure

`StructuredFormatting2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MainText` | `String` | Required | - | String getMainText() | setMainText(String mainText) |
| `MainTextMatchedSubstrings` | [`List<MainTextMatchedSubstring>`](../../doc/models/main-text-matched-substring.md) | Required | - | List<MainTextMatchedSubstring> getMainTextMatchedSubstrings() | setMainTextMatchedSubstrings(List<MainTextMatchedSubstring> mainTextMatchedSubstrings) |
| `SecondaryText` | `String` | Required | - | String getSecondaryText() | setSecondaryText(String secondaryText) |

## Example (as JSON)

```json
{
  "main_text": "Paris",
  "main_text_matched_substrings": [
    {
      "length": 5,
      "offset": 0
    }
  ],
  "secondary_text": "France"
}
```

