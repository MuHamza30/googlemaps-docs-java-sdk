
# Place

## Structure

`Place`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Id` | `String` | Required | - | String getId() | setId(String id) |
| `Types` | `List<String>` | Required | - | List<String> getTypes() | setTypes(List<String> types) |
| `FormattedAddress` | `String` | Required | - | String getFormattedAddress() | setFormattedAddress(String formattedAddress) |
| `AddressComponents` | [`List<AddressComponent6>`](../../doc/models/address-component-6.md) | Required | - | List<AddressComponent6> getAddressComponents() | setAddressComponents(List<AddressComponent6> addressComponents) |
| `PlusCode` | [`PlusCode8`](../../doc/models/plus-code-8.md) | Required | - | PlusCode8 getPlusCode() | setPlusCode(PlusCode8 plusCode) |
| `Location` | [`Location`](../../doc/models/location.md) | Required | - | Location getLocation() | setLocation(Location location) |
| `Viewport` | [`Bounds`](../../doc/models/bounds.md) | Required | - | Bounds getViewport() | setViewport(Bounds viewport) |
| `Rating` | [`PlaceRating`](../../doc/models/containers/place-rating.md) | Required | This is a container for one-of cases. | PlaceRating getRating() | setRating(PlaceRating rating) |
| `GoogleMapsUri` | `String` | Required | - | String getGoogleMapsUri() | setGoogleMapsUri(String googleMapsUri) |
| `WebsiteUri` | `String` | Optional | - | String getWebsiteUri() | setWebsiteUri(String websiteUri) |
| `UtcOffsetMinutes` | `int` | Required | - | int getUtcOffsetMinutes() | setUtcOffsetMinutes(int utcOffsetMinutes) |
| `AdrFormatAddress` | `String` | Required | - | String getAdrFormatAddress() | setAdrFormatAddress(String adrFormatAddress) |
| `BusinessStatus` | `String` | Required | - | String getBusinessStatus() | setBusinessStatus(String businessStatus) |
| `UserRatingCount` | `int` | Required | - | int getUserRatingCount() | setUserRatingCount(int userRatingCount) |
| `IconMaskBaseUri` | `String` | Required | - | String getIconMaskBaseUri() | setIconMaskBaseUri(String iconMaskBaseUri) |
| `IconBackgroundColor` | `String` | Required | - | String getIconBackgroundColor() | setIconBackgroundColor(String iconBackgroundColor) |
| `DisplayName` | [`DisplayName`](../../doc/models/display-name.md) | Required | - | DisplayName getDisplayName() | setDisplayName(DisplayName displayName) |
| `ShortFormattedAddress` | `String` | Required | - | String getShortFormattedAddress() | setShortFormattedAddress(String shortFormattedAddress) |
| `EditorialSummary` | [`DisplayName`](../../doc/models/display-name.md) | Optional | - | DisplayName getEditorialSummary() | setEditorialSummary(DisplayName editorialSummary) |
| `Reviews` | [`List<Review2>`](../../doc/models/review-2.md) | Required | - | List<Review2> getReviews() | setReviews(List<Review2> reviews) |
| `Photos` | [`List<Photo6>`](../../doc/models/photo-6.md) | Required | - | List<Photo6> getPhotos() | setPhotos(List<Photo6> photos) |
| `GoodForChildren` | `Boolean` | Optional | - | Boolean getGoodForChildren() | setGoodForChildren(Boolean goodForChildren) |
| `AccessibilityOptions` | [`AccessibilityOptions2`](../../doc/models/accessibility-options-2.md) | Optional | - | AccessibilityOptions2 getAccessibilityOptions() | setAccessibilityOptions(AccessibilityOptions2 accessibilityOptions) |
| `NationalPhoneNumber` | `String` | Optional | - | String getNationalPhoneNumber() | setNationalPhoneNumber(String nationalPhoneNumber) |
| `InternationalPhoneNumber` | `String` | Optional | - | String getInternationalPhoneNumber() | setInternationalPhoneNumber(String internationalPhoneNumber) |
| `RegularOpeningHours` | [`RegularOpeningHours2`](../../doc/models/regular-opening-hours-2.md) | Optional | - | RegularOpeningHours2 getRegularOpeningHours() | setRegularOpeningHours(RegularOpeningHours2 regularOpeningHours) |
| `PrimaryTypeDisplayName` | [`DisplayName`](../../doc/models/display-name.md) | Optional | - | DisplayName getPrimaryTypeDisplayName() | setPrimaryTypeDisplayName(DisplayName primaryTypeDisplayName) |
| `CurrentOpeningHours` | [`CurrentOpeningHours2`](../../doc/models/current-opening-hours-2.md) | Optional | - | CurrentOpeningHours2 getCurrentOpeningHours() | setCurrentOpeningHours(CurrentOpeningHours2 currentOpeningHours) |
| `PrimaryType` | `String` | Optional | - | String getPrimaryType() | setPrimaryType(String primaryType) |
| `AllowsDogs` | `Boolean` | Optional | - | Boolean getAllowsDogs() | setAllowsDogs(Boolean allowsDogs) |
| `Restroom` | `Boolean` | Optional | - | Boolean getRestroom() | setRestroom(Boolean restroom) |
| `GenerativeSummary` | [`GenerativeSummary`](../../doc/models/generative-summary.md) | Optional | - | GenerativeSummary getGenerativeSummary() | setGenerativeSummary(GenerativeSummary generativeSummary) |
| `ParkingOptions` | [`ParkingOptions`](../../doc/models/parking-options.md) | Optional | - | ParkingOptions getParkingOptions() | setParkingOptions(ParkingOptions parkingOptions) |
| `PriceLevel` | `String` | Optional | - | String getPriceLevel() | setPriceLevel(String priceLevel) |
| `PaymentOptions` | [`PaymentOptions`](../../doc/models/payment-options.md) | Optional | - | PaymentOptions getPaymentOptions() | setPaymentOptions(PaymentOptions paymentOptions) |

## Example (as JSON)

```json
{
  "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU",
  "id": "ChIJmQJIxlVYwokRLgeuocVOGVU",
  "types": [
    "tourist_attraction",
    "point_of_interest",
    "establishment"
  ],
  "formattedAddress": "Manhattan, NY 10036, USA",
  "addressComponents": [
    {
      "longText": "Manhattan",
      "shortText": "Manhattan",
      "types": [
        "sublocality_level_1",
        "sublocality",
        "political"
      ],
      "languageCode": "en"
    },
    {
      "longText": "New York",
      "shortText": "New York",
      "types": [
        "locality",
        "political"
      ],
      "languageCode": "en"
    },
    {
      "longText": "New York County",
      "shortText": "New York County",
      "types": [
        "administrative_area_level_2",
        "political"
      ],
      "languageCode": "en"
    },
    {
      "longText": "New York",
      "shortText": "NY",
      "types": [
        "administrative_area_level_1",
        "political"
      ],
      "languageCode": "en"
    },
    {
      "longText": "United States",
      "shortText": "US",
      "types": [
        "country",
        "political"
      ],
      "languageCode": "en"
    },
    {
      "longText": "10036",
      "shortText": "10036",
      "types": [
        "postal_code"
      ],
      "languageCode": "en-US"
    }
  ],
  "plusCode": {
    "globalCode": "87G8Q257+5Q",
    "compoundCode": "Q257+5Q Manhattan, New York, NY, USA"
  },
  "location": {
    "latitude": 40.7579747,
    "longitude": -73.9855426
  },
  "viewport": {
    "low": {
      "latitude": 40.7565276,
      "longitude": -73.98689398029153
    },
    "high": {
      "latitude": 40.7595003,
      "longitude": -73.98419601970852
    }
  },
  "rating": 4.7,
  "googleMapsUri": "https://maps.google.com/?cid=6132018978369701678",
  "websiteUri": "https://www.timessquarenyc.org/",
  "utcOffsetMinutes": -240,
  "adrFormatAddress": "<span class=\"locality\">Manhattan</span>, <span class=\"region\">NY</span> <span class=\"postal-code\">10036</span>, <span class=\"country-name\">USA</span>",
  "businessStatus": "OPERATIONAL",
  "userRatingCount": 214825,
  "iconMaskBaseUri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/generic_pinlet",
  "iconBackgroundColor": "#7B9EB0",
  "displayName": {
    "text": "Times Square",
    "languageCode": "en"
  },
  "shortFormattedAddress": "Manhattan",
  "editorialSummary": {
    "text": "Bustling destination in the heart of the Theater District known for bright lights, shopping & shows.",
    "languageCode": "en"
  },
  "reviews": [
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/reviews/ChZDSUhNMG9nS0VJQ0FnSURiMGNyTlFBEAE",
      "relativePublishTimeDescription": "2 weeks ago",
      "rating": 4,
      "text": {
        "text": "One of my favorite places to be during evenings when it’s all bright and lit up with crowds cheering. I love watching those big bright screens with moving images. People walking around with their loved ones, some buying from the street vendors. I quietly enjoy people bargaining with those roadside vendors who are selling copies of branded women bags. It’s a fun place to be.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "One of my favorite places to be during evenings when it’s all bright and lit up with crowds cheering. I love watching those big bright screens with moving images. People walking around with their loved ones, some buying from the street vendors. I quietly enjoy people bargaining with those roadside vendors who are selling copies of branded women bags. It’s a fun place to be.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Ansa",
        "uri": "https://www.google.com/maps/contrib/109662204507855390086/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjU-_tCUb5UAs45Xof5uSG_vu8kp2eUo_UlsVO2Bj7bq71bJLI1M=s128-c0x00000000-cc-rp-mo-ba3"
      },
      "publishTime": "2024-08-06T13:06:40Z"
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/reviews/ChdDSUhNMG9nS0VJQ0FnSURiNzc2Um9nRRAB",
      "relativePublishTimeDescription": "a week ago",
      "rating": 5,
      "text": {
        "text": "We visited Times Square during the day, it's an incredible experience. Even under the bright daylight, the massive digital screens are mesmerizing, filling the area with vivid colors and dynamic advertisements that grab your attention from every angle.\n\nThe energy here is palpable, with crowds of people moving through the square, creating a lively and exciting atmosphere.\n\nThe red steps are a perfect spot to take it all in. From there, you can watch the world go by, surrounded by the iconic sights and sounds of this bustling hub. It's a great place to sit for a moment, snap some photos, and feel the pulse of New York City.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "We visited Times Square during the day, it's an incredible experience. Even under the bright daylight, the massive digital screens are mesmerizing, filling the area with vivid colors and dynamic advertisements that grab your attention from every angle.\n\nThe energy here is palpable, with crowds of people moving through the square, creating a lively and exciting atmosphere.\n\nThe red steps are a perfect spot to take it all in. From there, you can watch the world go by, surrounded by the iconic sights and sounds of this bustling hub. It's a great place to sit for a moment, snap some photos, and feel the pulse of New York City.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "J Mi-Maltha",
        "uri": "https://www.google.com/maps/contrib/104045444880005795392/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjXShp4jSjYMp92Q5YfabRdc6St6OCx41szD7jTQIf8mn20r6tj2PQ=s128-c0x00000000-cc-rp-mo-ba6"
      },
      "publishTime": "2024-08-10T20:42:34Z"
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/reviews/ChZDSUhNMG9nS0VJQ0FnSURibjlyVE53EAE",
      "relativePublishTimeDescription": "a week ago",
      "rating": 5,
      "text": {
        "text": "Walked to Times Square before 07:00 on Saturday morning and it was pleasant to have the space to move around. Went back in the late afternoon and it was packed, which has its own type of energy and experience. Either way, this is a must see if you’re on a trip in New York City. Lots to see and do on the Square, with the Hard Rock Café being a favourite of mine.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "Walked to Times Square before 07:00 on Saturday morning and it was pleasant to have the space to move around. Went back in the late afternoon and it was packed, which has its own type of energy and experience. Either way, this is a must see if you’re on a trip in New York City. Lots to see and do on the Square, with the Hard Rock Café being a favourite of mine.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Mathew Love",
        "uri": "https://www.google.com/maps/contrib/118311003711162868233/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjUo-fNq4lV-iEI7Ff9eu1lY_Zq59fkxtcs8p_et4u0iWqTMNzjh=s128-c0x00000000-cc-rp-mo-ba4"
      },
      "publishTime": "2024-08-10T22:18:57Z"
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/reviews/ChZDSUhNMG9nS0VJQ0FnSUM3ME5xX0FnEAE",
      "relativePublishTimeDescription": "a week ago",
      "rating": 2,
      "text": {
        "text": "Not sure what the hype is all about. Definitely not my type. The flashy billboards at night are eye-catching, but that’s pretty much about it. Insanely crowded at all times, making it difficult to walk. You might wanna visit once during your NYC trip for the “experience”.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "Not sure what the hype is all about. Definitely not my type. The flashy billboards at night are eye-catching, but that’s pretty much about it. Insanely crowded at all times, making it difficult to walk. You might wanna visit once during your NYC trip for the “experience”.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Aamodini S J",
        "uri": "https://www.google.com/maps/contrib/110129132374518233996/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjVt6K627NDzGlQXWZ8n5mtSJ0yjhGHcOa2GfoVQ8kUkMVAnvd09rA=s128-c0x00000000-cc-rp-mo-ba4"
      },
      "publishTime": "2024-08-11T15:17:06Z"
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/reviews/ChdDSUhNMG9nS0VJQ0FnSURieXJDNnlRRRAB",
      "relativePublishTimeDescription": "a week ago",
      "rating": 5,
      "text": {
        "text": "Always beautiful and great. Not for you if you don’t like big crowds but you can walk a few streets to get away from all the people but if you like it it’s great. There are nice shops and theaters and always street performers. I like it at night especially cause it has a different vibe.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "Always beautiful and great. Not for you if you don’t like big crowds but you can walk a few streets to get away from all the people but if you like it it’s great. There are nice shops and theaters and always street performers. I like it at night especially cause it has a different vibe.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Layla Ferrari",
        "uri": "https://www.google.com/maps/contrib/116650389283056144890/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjX4ptlZaXWP-e3x57p2O0xPEgLCGBCUL-U9_S9e0H-JQXvAYpY=s128-c0x00000000-cc-rp-mo-ba3"
      },
      "publishTime": "2024-08-08T03:20:33Z"
    }
  ],
  "photos": [
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/photos/AelY_CtnqEuuzU3KZA9JA6cDOP1gw8jeFs3bw3SYnFW2c25c2ATz3eFj0kt5kIzoXrj45os5pl3l5p0Cspu93iCdiALO6ZjjoO70fGkr6g8E6NAkxHJndEcebhpiIigeePXc77lhG7VyLEvfQDjh1n53lZvJz8vhGYfsEf2-",
      "widthPx": 3000,
      "heightPx": 4000,
      "authorAttributions": [
        {
          "displayName": "Feyzal Beyk",
          "uri": "//maps.google.com/maps/contrib/112698735986262334522",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjWJNHK2ZWaVCwkf-4afokfj8R8lWcKxKLoUFvnfuBxWsoG8CAOKnw=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/photos/AelY_CsxldnLbPJVqBFgpy0HXC01O_6IzJvn1RZEtahzqOfSp5mBUI37nJUBZh0R2nHLomCyjE6Htnx4-VLWsWx1BI4DRJrJ3KvbTzhbGFXUeDti_eey-xrn4wYK2c6pmFVZu38uChYoRndtz91wD1iPaIgYT4lwYrMuFaJv",
      "widthPx": 4032,
      "heightPx": 3024,
      "authorAttributions": [
        {
          "displayName": "Attitude Taekwondo",
          "uri": "//maps.google.com/maps/contrib/103213776085336801226",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjV1Os64PczhjmyWQ83NvoHXxGo7itj0STIpHIGGbJ0k6WA9XTAC=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/photos/AelY_Ct1cMhYzZFZs_ySPYeTYn9j9d6JUR8zZh6K3ybxVRI6INMwTg-Q0v8Tun6ErCN-uhnzRzvRxq7AIhYj2bWykOH5w03Z-3Mg6yvXxA1hXeoFa_bKoJRpavI8JEXnIUmIFpIwrMPo31bGROQRGYCRyOg1sVZKwAHe_K4p",
      "widthPx": 3600,
      "heightPx": 4800,
      "authorAttributions": [
        {
          "displayName": "Kumeil Bachooali",
          "uri": "//maps.google.com/maps/contrib/110594690293717081236",
          "photoUri": "//lh3.googleusercontent.com/a/ACg8ocKW85QiSe29yvy9WkIrTn5yFXh1bivkIsDH5mzJaJRSoXvpBQ=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/photos/AelY_CsruZBiE555IjcX2PgdoycKFghGarFAY9tL84ktZ-_5SWBSY7u-d9wg4Liq4zWJykCAgpXqoYJjd8s5JbNaM5IF-Fc052sKDLmh2bZhbXxida6vh-J3gOYR8cwrUr9ZYc51wUYZn4OSDMT4nxddDjUHKpi0j5Dg7r77",
      "widthPx": 577,
      "heightPx": 385,
      "authorAttributions": [
        {
          "displayName": "Kim Amne",
          "uri": "//maps.google.com/maps/contrib/117798658649305335403",
          "photoUri": "//lh3.googleusercontent.com/a/ACg8ocIL1Ivjai-5D2eceSTQvB9ndNZc_178PjojuXK_gMFQHHREGQ=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/photos/AelY_CuPCp22DLO9tSVfDxZMVt620O4fDXMufME0RkCOSKgDXXbOEiD8KWGhAl-8glC2-EBm3iQFS_htyteXe5eFIy9Yb7PX7HrVtiTUhkW51563tKMS1EgLHnYKzdM6S5gR3KwbFcgL3zV5rvUYkTihuZ3xl3FcMACB_BJs",
      "widthPx": 3024,
      "heightPx": 4032,
      "authorAttributions": [
        {
          "displayName": "Jolanda Hargett",
          "uri": "//maps.google.com/maps/contrib/101862629942990649672",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjXVGfE3anQcPnP-9Bdp3DmrNZqaFEh-TQN0IOqkIjrvM043a9M=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/photos/AelY_Cta1cPIVkJ4Bc3ryz8jeEk6gv1M6VCnve-tyQYwtuXfLPILTui7SUxfTRF8GAca_s0SkNr4CeYvYza6nm6J5Tk4OMPPJB_hc2TOPZ2tT09ZGJKn4DKZFHMXzJRfppsWVFywnSMNp7SVEAfvCvSG5MopWD1PiiAoAPAf",
      "widthPx": 3600,
      "heightPx": 4800,
      "authorAttributions": [
        {
          "displayName": "Constance Brown",
          "uri": "//maps.google.com/maps/contrib/113282394343188103370",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjVKeCjx--X9O_B77cg2YgU5L-dx-0ztA9wR9JyIMTBRrI5h9kAnfg=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/photos/AelY_Ct9LyHlDq5pGiiasYyYvETkSF9ET47aHKiaMUbN21k0sHzkFsxJs7EhPDES-F9oBVcy6jHtCjcpyl1raercptjY5JdLrOp_JRnh3G5eRxmkML8PxNJVx775cLCxg_NnE39FD0yst74op7aIFIts6XWJW9_qhZh05kda",
      "widthPx": 3024,
      "heightPx": 4032,
      "authorAttributions": [
        {
          "displayName": "Jérémy",
          "uri": "//maps.google.com/maps/contrib/112289309707347829289",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjW0dz5P77j_oU0q-G5cgk-Lc-UNeY6V3CZnUgnuQxo3B-Iixji3=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/photos/AelY_Ctwn-qYsjA9MY7KeClnY6sgZNP7UZUix1FOOOs0TkT55pUkUrirPXGuFtqX6xwJx98VTt6lT8uEwyUkodL1vdVnUwp8qNgIrkCcnyGJNDCoXPdaRzhkfq8T3-8MPXVvbqopjPOsZ-902Cvsq3sZWv4W9D-EfIX2O-Tp",
      "widthPx": 3468,
      "heightPx": 4624,
      "authorAttributions": [
        {
          "displayName": "Graeson S",
          "uri": "//maps.google.com/maps/contrib/100683923816960455350",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjU2r9RZVWzxD9ry6_EKXWVZXzhi8k58mQPSGDgl0IN4wVWOyQaA=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/photos/AelY_CtiI8fZQItSMem58Dv4iQXu-MNVOvV0BcVi-9hgh2Km8Y3tVmMJXWFqSXWdpjhq4p5tXItGiaV485p8JhjI7H7phhDV8nxyuW7YAQTyVx_jgHqhx6hix4gJsm0sdRJCTDibBnID7kPpgIt0ibXZtCJO0-GBS3ULzbyA",
      "widthPx": 2048,
      "heightPx": 1365,
      "authorAttributions": [
        {
          "displayName": "Gingo L",
          "uri": "//maps.google.com/maps/contrib/112174587161651737356",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjWiZS9hRW_WFYC6hF5H6aFS2CPgjvWLGOZJORZWa9WGCtkB-EzRaA=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJmQJIxlVYwokRLgeuocVOGVU/photos/AelY_Csu-227_6yQ8Etjn3j72u3tS6KjqTTtFl7JV11HqjCSgDweusGEf1NMrUiFMrk1Xtb8cP4mpwlLUGRFcmTLm8VAMt_mrRJ6PgA8oAFUf9ifPnOIrXVJ26_IJTk-xgs8ufsPos55FcUWL6anoSKM8XCbpOf87UHQgv_0",
      "widthPx": 3024,
      "heightPx": 4032,
      "authorAttributions": [
        {
          "displayName": "Mo Guerlain",
          "uri": "//maps.google.com/maps/contrib/112065738002801577601",
          "photoUri": "//lh3.googleusercontent.com/a/ACg8ocKCakLKJ6IUW1Ad50CFNgu9LTwdnEHm4b2J6GS_xWeAX4XTCA=s100-p-k-no-mo"
        }
      ]
    }
  ],
  "goodForChildren": true,
  "accessibilityOptions": {
    "wheelchairAccessibleParking": true,
    "wheelchairAccessibleEntrance": true,
    "wheelchairAccessibleSeating": true,
    "wheelchairAccessibleRestroom": false
  },
  "nationalPhoneNumber": "nationalPhoneNumber8"
}
```

