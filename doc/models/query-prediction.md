
# Query Prediction

## Structure

`QueryPrediction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Text` | [`Text`](../../doc/models/text.md) | Required | - | Text getText() | setText(Text text) |
| `StructuredFormat` | [`StructuredFormat`](../../doc/models/structured-format.md) | Required | - | StructuredFormat getStructuredFormat() | setStructuredFormat(StructuredFormat structuredFormat) |

## Example (as JSON)

```json
{
  "text": {
    "text": "pizza",
    "matches": [
      {
        "endOffset": 5
      }
    ]
  },
  "structuredFormat": {
    "mainText": {
      "text": "pizza",
      "matches": [
        {
          "endOffset": 5
        }
      ]
    }
  }
}
```

