
# Justification

## Structure

`Justification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ReviewJustification` | [`ReviewJustification`](../../doc/models/review-justification.md) | Optional | - | ReviewJustification getReviewJustification() | setReviewJustification(ReviewJustification reviewJustification) |
| `BusinessAvailabilityAttributesJustification` | [`BusinessAvailabilityAttributesJustification`](../../doc/models/business-availability-attributes-justification.md) | Optional | - | BusinessAvailabilityAttributesJustification getBusinessAvailabilityAttributesJustification() | setBusinessAvailabilityAttributesJustification(BusinessAvailabilityAttributesJustification businessAvailabilityAttributesJustification) |

## Example (as JSON)

```json
{
  "reviewJustification": {
    "highlightedText": {
      "text": "\"Although it's kinda spicy.\"",
      "highlightedTextRanges": [
        {
          "startIndex": 21,
          "endIndex": 26
        }
      ]
    },
    "review": {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChdDSUhNMG9nS0VJQ0FnSUN1LUxUMzF3RRAB",
      "relativePublishTimeDescription": "2 years ago",
      "rating": 5,
      "text": {
        "text": "Definitely one of the best vegan options in DC. My favorite is the curry tofu wrap. Very good tofu texture! Although it's kinda spicy.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "Definitely one of the best vegan options in DC. My favorite is the curry tofu wrap. Very good tofu texture! Although it's kinda spicy.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Polina Pleshak",
        "uri": "https://www.google.com/maps/contrib/105199183323523768804/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjWgsxSnB1ZOnUbpfVWkALpzLtU_TtkK26uNR94YXnY1oGX5Wrqs=s128-c0x00000000-cc-rp-mo-ba3"
      },
      "publishTime": "2022-07-20T19:00:57Z"
    }
  },
  "businessAvailabilityAttributesJustification": {
    "takeout": false,
    "dineIn": false,
    "delivery": false
  }
}
```

