
# Review 2

## Structure

`Review2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `RelativePublishTimeDescription` | `String` | Required | - | String getRelativePublishTimeDescription() | setRelativePublishTimeDescription(String relativePublishTimeDescription) |
| `Rating` | `int` | Required | - | int getRating() | setRating(int rating) |
| `Text` | [`DisplayName`](../../doc/models/display-name.md) | Required | - | DisplayName getText() | setText(DisplayName text) |
| `OriginalText` | [`DisplayName`](../../doc/models/display-name.md) | Required | - | DisplayName getOriginalText() | setOriginalText(DisplayName originalText) |
| `AuthorAttribution` | [`AuthorAttribution`](../../doc/models/author-attribution.md) | Required | - | AuthorAttribution getAuthorAttribution() | setAuthorAttribution(AuthorAttribution authorAttribution) |
| `PublishTime` | `String` | Required | - | String getPublishTime() | setPublishTime(String publishTime) |

## Example (as JSON)

```json
{
  "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/reviews/ChZDSUhNMG9nS0VJQ0FnSUN6MGJDbkp3EAE",
  "relativePublishTimeDescription": "2 months ago",
  "rating": 5,
  "text": {
    "text": "Absolutely beautiful and breathtaking views! Highly recommend purchasing tickets ahead of time, especially if you wish to go up to the summit. You can make a line to purchase tickets the day of but it is not guaranteed you’ll get one.\n\nI purchased tickets for the early morning and it was not crowded, I was able to take my time walking the area and when we went up to the summit, it was not crowded. I loved everything about my experience and highly recommend visiting!\n\nI also recommend returning at night to see it light up!",
    "languageCode": "en"
  },
  "originalText": {
    "text": "Absolutely beautiful and breathtaking views! Highly recommend purchasing tickets ahead of time, especially if you wish to go up to the summit. You can make a line to purchase tickets the day of but it is not guaranteed you’ll get one.\n\nI purchased tickets for the early morning and it was not crowded, I was able to take my time walking the area and when we went up to the summit, it was not crowded. I loved everything about my experience and highly recommend visiting!\n\nI also recommend returning at night to see it light up!",
    "languageCode": "en"
  },
  "authorAttribution": {
    "displayName": "Gabriela Franco",
    "uri": "https://www.google.com/maps/contrib/115358726865804377514/reviews",
    "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjW24BgVMbNYeBDTRqN0ItohZ3qpuoTFrqXScSmUHQYZ9hy7CO7r=s128-c0x00000000-cc-rp-mo-ba3"
  },
  "publishTime": "2024-06-02T19:33:43Z"
}
```

