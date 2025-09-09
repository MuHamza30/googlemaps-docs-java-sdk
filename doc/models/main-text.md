
# Main Text

## Structure

`MainText`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Text` | `String` | Required | - | String getText() | setText(String text) |
| `Matches` | [`List<Match>`](../../doc/models/match.md) | Required | - | List<Match> getMatches() | setMatches(List<Match> matches) |

## Example (as JSON)

```json
{
  "text": "pizza",
  "matches": [
    {
      "endOffset": 5
    }
  ]
}
```

