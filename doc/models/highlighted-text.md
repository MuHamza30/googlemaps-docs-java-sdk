
# Highlighted Text

## Structure

`HighlightedText`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Text` | `String` | Required | - | String getText() | setText(String text) |
| `HighlightedTextRanges` | [`List<HighlightedTextRange>`](../../doc/models/highlighted-text-range.md) | Optional | - | List<HighlightedTextRange> getHighlightedTextRanges() | setHighlightedTextRanges(List<HighlightedTextRange> highlightedTextRanges) |

## Example (as JSON)

```json
{
  "text": "\"Although it's kinda spicy.\"",
  "highlightedTextRanges": [
    {
      "startIndex": 21,
      "endIndex": 26
    }
  ]
}
```

