
# Result 8

## Structure

`Result8`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BusinessStatus` | `String` | Required | - | String getBusinessStatus() | setBusinessStatus(String businessStatus) |
| `Geometry` | [`Geometry2`](../../doc/models/geometry-2.md) | Required | - | Geometry2 getGeometry() | setGeometry(Geometry2 geometry) |
| `Icon` | `String` | Required | - | String getIcon() | setIcon(String icon) |
| `IconBackgroundColor` | `String` | Required | - | String getIconBackgroundColor() | setIconBackgroundColor(String iconBackgroundColor) |
| `IconMaskBaseUri` | `String` | Required | - | String getIconMaskBaseUri() | setIconMaskBaseUri(String iconMaskBaseUri) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `OpeningHours` | [`OpeningHours2`](../../doc/models/opening-hours-2.md) | Required | - | OpeningHours2 getOpeningHours() | setOpeningHours(OpeningHours2 openingHours) |
| `Photos` | [`List<Photo>`](../../doc/models/photo.md) | Required | - | List<Photo> getPhotos() | setPhotos(List<Photo> photos) |
| `PlaceId` | `String` | Required | - | String getPlaceId() | setPlaceId(String placeId) |
| `PlusCode` | [`PlusCode2`](../../doc/models/plus-code-2.md) | Required | - | PlusCode2 getPlusCode() | setPlusCode(PlusCode2 plusCode) |
| `PriceLevel` | `Integer` | Optional | - | Integer getPriceLevel() | setPriceLevel(Integer priceLevel) |
| `Rating` | [`Result8Rating`](../../doc/models/containers/result-8-rating.md) | Required | This is a container for one-of cases. | Result8Rating getRating() | setRating(Result8Rating rating) |
| `Reference` | `String` | Required | - | String getReference() | setReference(String reference) |
| `Scope` | `String` | Required | - | String getScope() | setScope(String scope) |
| `Types` | `List<String>` | Required | - | List<String> getTypes() | setTypes(List<String> types) |
| `UserRatingsTotal` | `int` | Required | - | int getUserRatingsTotal() | setUserRatingsTotal(int userRatingsTotal) |
| `Vicinity` | `String` | Required | - | String getVicinity() | setVicinity(String vicinity) |

## Example (as JSON)

```json
{
  "business_status": "business_status4",
  "geometry": {
    "location": {
      "lat": -33.866489,
      "lng": 151.1958561
    },
    "viewport": {
      "northeast": {
        "lat": -33.8655112697085,
        "lng": 151.1971156302915
      },
      "southwest": {
        "lat": -33.86820923029149,
        "lng": 151.1944176697085
      }
    }
  },
  "icon": "icon6",
  "icon_background_color": "icon_background_color0",
  "icon_mask_base_uri": "icon_mask_base_uri4",
  "name": "name4",
  "opening_hours": {
    "open_now": false
  },
  "photos": [
    {
      "height": 3024,
      "html_attributions": [
        "<a href=\"https://maps.google.com/maps/contrib/117600448889234589608\">Cynthia Wei</a>"
      ],
      "photo_reference": "Aap_uEC6jqtpflLS8GxQqPHBjlcwBf2sri0ZErk9q1ciHGZ6Zx5HBiiiEsPEO3emtB1PGyWbBQhgPL2r9CshoVlJEG4xzB71QMhGBTqqeaCNk1quO3vTTiP50aM1kmOaBQ-DF1ER7zpu6BQOEtnusKMul0m4KA45wfE3h6Xh2IxjLNzx-IiX",
      "width": 4032
    }
  ],
  "place_id": "place_id2",
  "plus_code": {
    "compound_code": "45MW+C8 Pyrmont NSW, Australia",
    "global_code": "4RRH45MW+C8"
  },
  "rating": 110,
  "reference": "reference0",
  "scope": "scope8",
  "types": [
    "types3",
    "types4"
  ],
  "user_ratings_total": 48,
  "vicinity": "vicinity0",
  "price_level": 46
}
```

