
# Place Prediction

## Structure

`PlacePrediction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Place` | `String` | Required | - | String getPlace() | setPlace(String place) |
| `PlaceId` | `String` | Required | - | String getPlaceId() | setPlaceId(String placeId) |
| `Text` | [`Text`](../../doc/models/text.md) | Required | - | Text getText() | setText(Text text) |
| `StructuredFormat` | [`StructuredFormat1`](../../doc/models/structured-format-1.md) | Required | - | StructuredFormat1 getStructuredFormat() | setStructuredFormat(StructuredFormat1 structuredFormat) |
| `Types` | `List<String>` | Required | - | List<String> getTypes() | setTypes(List<String> types) |

## Example (as JSON)

```json
{
  "place": "places/ChIJDXnVx4NZwokRv595PRboTQk",
  "placeId": "ChIJDXnVx4NZwokRv595PRboTQk",
  "text": {
    "text": "PizzArte, West 55th Street, New York, NY, USA",
    "matches": [
      {
        "endOffset": 5
      }
    ]
  },
  "structuredFormat": {
    "mainText": {
      "text": "PizzArte",
      "matches": [
        {
          "endOffset": 5
        }
      ]
    },
    "secondaryText": {
      "text": "West 55th Street, New York, NY, USA"
    }
  },
  "types": [
    "point_of_interest",
    "italian_restaurant",
    "food",
    "establishment",
    "restaurant",
    "pizza_restaurant"
  ]
}
```

