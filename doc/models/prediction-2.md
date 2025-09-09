
# Prediction 2

## Structure

`Prediction2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |
| `MatchedSubstrings` | [`List<MatchedSubstring>`](../../doc/models/matched-substring.md) | Required | - | List<MatchedSubstring> getMatchedSubstrings() | setMatchedSubstrings(List<MatchedSubstring> matchedSubstrings) |
| `PlaceId` | `String` | Required | - | String getPlaceId() | setPlaceId(String placeId) |
| `Reference` | `String` | Required | - | String getReference() | setReference(String reference) |
| `StructuredFormatting` | [`StructuredFormatting2`](../../doc/models/structured-formatting-2.md) | Required | - | StructuredFormatting2 getStructuredFormatting() | setStructuredFormatting(StructuredFormatting2 structuredFormatting) |
| `Terms` | [`List<Term>`](../../doc/models/term.md) | Required | - | List<Term> getTerms() | setTerms(List<Term> terms) |
| `Types` | `List<String>` | Required | - | List<String> getTypes() | setTypes(List<String> types) |

## Example (as JSON)

```json
{
  "description": "Paris, France",
  "matched_substrings": [
    {
      "length": 5,
      "offset": 0
    }
  ],
  "place_id": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
  "reference": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
  "structured_formatting": {
    "main_text": "Paris",
    "main_text_matched_substrings": [
      {
        "length": 5,
        "offset": 0
      }
    ],
    "secondary_text": "France"
  },
  "terms": [
    {
      "offset": 0,
      "value": "Paris"
    },
    {
      "offset": 7,
      "value": "France"
    }
  ],
  "types": [
    "locality",
    "political",
    "geocode"
  ]
}
```

