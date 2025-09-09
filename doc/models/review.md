
# Review

## Structure

`Review`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthorName` | `String` | Required | - | String getAuthorName() | setAuthorName(String authorName) |
| `AuthorUrl` | `String` | Required | - | String getAuthorUrl() | setAuthorUrl(String authorUrl) |
| `Language` | `String` | Required | - | String getLanguage() | setLanguage(String language) |
| `ProfilePhotoUrl` | `String` | Required | - | String getProfilePhotoUrl() | setProfilePhotoUrl(String profilePhotoUrl) |
| `Rating` | `int` | Required | - | int getRating() | setRating(int rating) |
| `RelativeTimeDescription` | `String` | Required | - | String getRelativeTimeDescription() | setRelativeTimeDescription(String relativeTimeDescription) |
| `Text` | `String` | Required | - | String getText() | setText(String text) |
| `Time` | `int` | Required | - | int getTime() | setTime(int time) |

## Example (as JSON)

```json
{
  "author_name": "Luke Archibald",
  "author_url": "https://www.google.com/maps/contrib/113389359827989670652/reviews",
  "language": "en",
  "profile_photo_url": "https://lh3.googleusercontent.com/a-/AOh14GhGGmTmvtD34HiRgwHdXVJUTzVbxpsk5_JnNKM5MA=s128-c0x00000000-cc-rp-mo",
  "rating": 1,
  "relative_time_description": "a week ago",
  "text": "Called regarding paid advertising google pages to the top of its site of a scam furniture website misleading and taking peoples money without ever sending a product - explained the situation,  explained I'd spoken to an ombudsman regarding it.  Listed ticket numbers etc.\n\nThey left the advertisement running.",
  "time": 1652286798
}
```

