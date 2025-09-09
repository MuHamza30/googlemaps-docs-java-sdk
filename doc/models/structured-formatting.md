
# Structured Formatting

## Structure

`StructuredFormatting`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MainText` | `String` | Required | - | String getMainText() | setMainText(String mainText) |
| `MainTextMatchedSubstrings` | [`List<MainTextMatchedSubstring>`](../../doc/models/main-text-matched-substring.md) | Required | - | List<MainTextMatchedSubstring> getMainTextMatchedSubstrings() | setMainTextMatchedSubstrings(List<MainTextMatchedSubstring> mainTextMatchedSubstrings) |
| `SecondaryText` | `String` | Required | - | String getSecondaryText() | setSecondaryText(String secondaryText) |
| `SecondaryTextMatchedSubstrings` | [`List<SecondaryTextMatchedSubstring>`](../../doc/models/secondary-text-matched-substring.md) | Required | - | List<SecondaryTextMatchedSubstring> getSecondaryTextMatchedSubstrings() | setSecondaryTextMatchedSubstrings(List<SecondaryTextMatchedSubstring> secondaryTextMatchedSubstrings) |

## Example (as JSON)

```json
{
  "main_text": "pizza",
  "main_text_matched_substrings": [
    {
      "length": 5,
      "offset": 0
    }
  ],
  "secondary_text": "near Paris, France",
  "secondary_text_matched_substrings": [
    {
      "length": 3,
      "offset": 5
    }
  ]
}
```

