
# Prediction

## Structure

`Prediction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |
| `MatchedSubstrings` | [`List<MatchedSubstring>`](../../doc/models/matched-substring.md) | Required | - | List<MatchedSubstring> getMatchedSubstrings() | setMatchedSubstrings(List<MatchedSubstring> matchedSubstrings) |
| `StructuredFormatting` | [`StructuredFormatting`](../../doc/models/structured-formatting.md) | Required | - | StructuredFormatting getStructuredFormatting() | setStructuredFormatting(StructuredFormatting structuredFormatting) |
| `Terms` | [`List<Term>`](../../doc/models/term.md) | Required | - | List<Term> getTerms() | setTerms(List<Term> terms) |

## Example (as JSON)

```json
{
  "description": "pizza near Paris, France",
  "matched_substrings": [
    {
      "length": 5,
      "offset": 0
    },
    {
      "length": 3,
      "offset": 11
    }
  ],
  "structured_formatting": {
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
  },
  "terms": [
    {
      "offset": 0,
      "value": "pizza"
    },
    {
      "offset": 6,
      "value": "near"
    },
    {
      "offset": 11,
      "value": "Paris"
    },
    {
      "offset": 18,
      "value": "France"
    }
  ]
}
```

