
# Place 2

## Structure

`Place2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Id` | `String` | Required | - | String getId() | setId(String id) |
| `Types` | `List<String>` | Required | - | List<String> getTypes() | setTypes(List<String> types) |
| `NationalPhoneNumber` | `String` | Optional | - | String getNationalPhoneNumber() | setNationalPhoneNumber(String nationalPhoneNumber) |
| `InternationalPhoneNumber` | `String` | Optional | - | String getInternationalPhoneNumber() | setInternationalPhoneNumber(String internationalPhoneNumber) |
| `FormattedAddress` | `String` | Required | - | String getFormattedAddress() | setFormattedAddress(String formattedAddress) |
| `AddressComponents` | [`List<AddressComponent6>`](../../doc/models/address-component-6.md) | Required | - | List<AddressComponent6> getAddressComponents() | setAddressComponents(List<AddressComponent6> addressComponents) |
| `PlusCode` | [`PlusCode8`](../../doc/models/plus-code-8.md) | Required | - | PlusCode8 getPlusCode() | setPlusCode(PlusCode8 plusCode) |
| `Location` | [`Location`](../../doc/models/location.md) | Required | - | Location getLocation() | setLocation(Location location) |
| `Viewport` | [`Bounds`](../../doc/models/bounds.md) | Required | - | Bounds getViewport() | setViewport(Bounds viewport) |
| `Rating` | `double` | Required | - | double getRating() | setRating(double rating) |
| `GoogleMapsUri` | `String` | Required | - | String getGoogleMapsUri() | setGoogleMapsUri(String googleMapsUri) |
| `WebsiteUri` | `String` | Required | - | String getWebsiteUri() | setWebsiteUri(String websiteUri) |
| `RegularOpeningHours` | [`RegularOpeningHours`](../../doc/models/regular-opening-hours.md) | Required | - | RegularOpeningHours getRegularOpeningHours() | setRegularOpeningHours(RegularOpeningHours regularOpeningHours) |
| `UtcOffsetMinutes` | `int` | Required | - | int getUtcOffsetMinutes() | setUtcOffsetMinutes(int utcOffsetMinutes) |
| `AdrFormatAddress` | `String` | Required | - | String getAdrFormatAddress() | setAdrFormatAddress(String adrFormatAddress) |
| `BusinessStatus` | `String` | Required | - | String getBusinessStatus() | setBusinessStatus(String businessStatus) |
| `PriceLevel` | `String` | Optional | - | String getPriceLevel() | setPriceLevel(String priceLevel) |
| `UserRatingCount` | `int` | Required | - | int getUserRatingCount() | setUserRatingCount(int userRatingCount) |
| `IconMaskBaseUri` | `String` | Required | - | String getIconMaskBaseUri() | setIconMaskBaseUri(String iconMaskBaseUri) |
| `IconBackgroundColor` | `String` | Required | - | String getIconBackgroundColor() | setIconBackgroundColor(String iconBackgroundColor) |
| `DisplayName` | [`DisplayName`](../../doc/models/display-name.md) | Required | - | DisplayName getDisplayName() | setDisplayName(DisplayName displayName) |
| `PrimaryTypeDisplayName` | [`DisplayName`](../../doc/models/display-name.md) | Optional | - | DisplayName getPrimaryTypeDisplayName() | setPrimaryTypeDisplayName(DisplayName primaryTypeDisplayName) |
| `Takeout` | `boolean` | Required | - | boolean getTakeout() | setTakeout(boolean takeout) |
| `Delivery` | `boolean` | Required | - | boolean getDelivery() | setDelivery(boolean delivery) |
| `DineIn` | `Boolean` | Optional | - | Boolean getDineIn() | setDineIn(Boolean dineIn) |
| `CurbsidePickup` | `Boolean` | Optional | - | Boolean getCurbsidePickup() | setCurbsidePickup(Boolean curbsidePickup) |
| `ServesBreakfast` | `Boolean` | Optional | - | Boolean getServesBreakfast() | setServesBreakfast(Boolean servesBreakfast) |
| `ServesLunch` | `Boolean` | Optional | - | Boolean getServesLunch() | setServesLunch(Boolean servesLunch) |
| `ServesDinner` | `boolean` | Required | - | boolean getServesDinner() | setServesDinner(boolean servesDinner) |
| `ServesBrunch` | `Boolean` | Optional | - | Boolean getServesBrunch() | setServesBrunch(Boolean servesBrunch) |
| `ServesVegetarianFood` | `boolean` | Required | - | boolean getServesVegetarianFood() | setServesVegetarianFood(boolean servesVegetarianFood) |
| `CurrentOpeningHours` | [`CurrentOpeningHours4`](../../doc/models/current-opening-hours-4.md) | Required | - | CurrentOpeningHours4 getCurrentOpeningHours() | setCurrentOpeningHours(CurrentOpeningHours4 currentOpeningHours) |
| `PrimaryType` | `String` | Optional | - | String getPrimaryType() | setPrimaryType(String primaryType) |
| `ShortFormattedAddress` | `String` | Required | - | String getShortFormattedAddress() | setShortFormattedAddress(String shortFormattedAddress) |
| `EditorialSummary` | [`DisplayName`](../../doc/models/display-name.md) | Optional | - | DisplayName getEditorialSummary() | setEditorialSummary(DisplayName editorialSummary) |
| `Reviews` | [`List<Review2>`](../../doc/models/review-2.md) | Required | - | List<Review2> getReviews() | setReviews(List<Review2> reviews) |
| `Photos` | [`List<Photo6>`](../../doc/models/photo-6.md) | Required | - | List<Photo6> getPhotos() | setPhotos(List<Photo6> photos) |
| `OutdoorSeating` | `Boolean` | Optional | - | Boolean getOutdoorSeating() | setOutdoorSeating(Boolean outdoorSeating) |
| `LiveMusic` | `Boolean` | Optional | - | Boolean getLiveMusic() | setLiveMusic(Boolean liveMusic) |
| `MenuForChildren` | `Boolean` | Optional | - | Boolean getMenuForChildren() | setMenuForChildren(Boolean menuForChildren) |
| `ServesDessert` | `boolean` | Required | - | boolean getServesDessert() | setServesDessert(boolean servesDessert) |
| `ServesCoffee` | `Boolean` | Optional | - | Boolean getServesCoffee() | setServesCoffee(Boolean servesCoffee) |
| `GoodForChildren` | `Boolean` | Optional | - | Boolean getGoodForChildren() | setGoodForChildren(Boolean goodForChildren) |
| `Restroom` | `Boolean` | Optional | - | Boolean getRestroom() | setRestroom(Boolean restroom) |
| `GoodForGroups` | `Boolean` | Optional | - | Boolean getGoodForGroups() | setGoodForGroups(Boolean goodForGroups) |
| `GoodForWatchingSports` | `Boolean` | Optional | - | Boolean getGoodForWatchingSports() | setGoodForWatchingSports(Boolean goodForWatchingSports) |
| `PaymentOptions` | [`PaymentOptions2`](../../doc/models/payment-options-2.md) | Required | - | PaymentOptions2 getPaymentOptions() | setPaymentOptions(PaymentOptions2 paymentOptions) |
| `ParkingOptions` | [`ParkingOptions2`](../../doc/models/parking-options-2.md) | Optional | - | ParkingOptions2 getParkingOptions() | setParkingOptions(ParkingOptions2 parkingOptions) |
| `AccessibilityOptions` | [`AccessibilityOptions2`](../../doc/models/accessibility-options-2.md) | Optional | - | AccessibilityOptions2 getAccessibilityOptions() | setAccessibilityOptions(AccessibilityOptions2 accessibilityOptions) |
| `GenerativeSummary` | [`GenerativeSummary2`](../../doc/models/generative-summary-2.md) | Optional | - | GenerativeSummary2 getGenerativeSummary() | setGenerativeSummary(GenerativeSummary2 generativeSummary) |
| `Reservable` | `Boolean` | Optional | - | Boolean getReservable() | setReservable(Boolean reservable) |
| `ServesBeer` | `Boolean` | Optional | - | Boolean getServesBeer() | setServesBeer(Boolean servesBeer) |
| `ServesWine` | `Boolean` | Optional | - | Boolean getServesWine() | setServesWine(Boolean servesWine) |
| `ServesCocktails` | `Boolean` | Optional | - | Boolean getServesCocktails() | setServesCocktails(Boolean servesCocktails) |
| `CurrentSecondaryOpeningHours` | [`List<CurrentSecondaryOpeningHour>`](../../doc/models/current-secondary-opening-hour.md) | Optional | - | List<CurrentSecondaryOpeningHour> getCurrentSecondaryOpeningHours() | setCurrentSecondaryOpeningHours(List<CurrentSecondaryOpeningHour> currentSecondaryOpeningHours) |
| `RegularSecondaryOpeningHours` | [`List<RegularSecondaryOpeningHour>`](../../doc/models/regular-secondary-opening-hour.md) | Optional | - | List<RegularSecondaryOpeningHour> getRegularSecondaryOpeningHours() | setRegularSecondaryOpeningHours(List<RegularSecondaryOpeningHour> regularSecondaryOpeningHours) |
| `AllowsDogs` | `Boolean` | Optional | - | Boolean getAllowsDogs() | setAllowsDogs(Boolean allowsDogs) |

## Example (as JSON)

```json
{
  "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho",
  "id": "ChIJkRSt_JG3t4kRlvCXTZ0C3ho",
  "types": [
    "vegan_restaurant",
    "fast_food_restaurant",
    "vegetarian_restaurant",
    "meal_takeaway",
    "american_restaurant",
    "store",
    "restaurant",
    "food",
    "point_of_interest",
    "establishment"
  ],
  "nationalPhoneNumber": "(202) 621-8057",
  "internationalPhoneNumber": "+1 202-621-8057",
  "formattedAddress": "712 7th St NW, Washington, DC 20001, USA",
  "addressComponents": [
    {
      "longText": "712",
      "shortText": "712",
      "types": [
        "street_number"
      ],
      "languageCode": "en-US"
    },
    {
      "longText": "7th Street Northwest",
      "shortText": "7th St NW",
      "types": [
        "route"
      ],
      "languageCode": "en"
    },
    {
      "longText": "Northwest Washington",
      "shortText": "Northwest Washington",
      "types": [
        "neighborhood",
        "political"
      ],
      "languageCode": "en"
    },
    {
      "longText": "Washington",
      "shortText": "Washington",
      "types": [
        "locality",
        "political"
      ],
      "languageCode": "en"
    },
    {
      "longText": "District of Columbia",
      "shortText": "DC",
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
      "longText": "20001",
      "shortText": "20001",
      "types": [
        "postal_code"
      ],
      "languageCode": "en-US"
    },
    {
      "longText": "3716",
      "shortText": "3716",
      "types": [
        "postal_code_suffix"
      ],
      "languageCode": "en-US"
    }
  ],
  "plusCode": {
    "globalCode": "87C4VXXH+H4",
    "compoundCode": "VXXH+H4 Washington, DC, USA"
  },
  "location": {
    "latitude": 38.8989583,
    "longitude": -77.02215489999999
  },
  "viewport": {
    "low": {
      "latitude": 38.8976123697085,
      "longitude": -77.0233922802915
    },
    "high": {
      "latitude": 38.9003103302915,
      "longitude": -77.0206943197085
    }
  },
  "rating": 4.6,
  "googleMapsUri": "https://maps.google.com/?cid=1935987764450816150",
  "websiteUri": "https://hipcityveg.com/",
  "regularOpeningHours": {
    "openNow": true,
    "periods": [
      {
        "open": {
          "day": 0,
          "hour": 10,
          "minute": 0
        },
        "close": {
          "day": 0,
          "hour": 21,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 1,
          "hour": 10,
          "minute": 0
        },
        "close": {
          "day": 1,
          "hour": 21,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 2,
          "hour": 10,
          "minute": 0
        },
        "close": {
          "day": 2,
          "hour": 21,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 3,
          "hour": 10,
          "minute": 0
        },
        "close": {
          "day": 3,
          "hour": 21,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 4,
          "hour": 10,
          "minute": 0
        },
        "close": {
          "day": 5,
          "hour": 2,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 5,
          "hour": 10,
          "minute": 0
        },
        "close": {
          "day": 6,
          "hour": 2,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 6,
          "hour": 10,
          "minute": 0
        },
        "close": {
          "day": 0,
          "hour": 2,
          "minute": 0
        }
      }
    ],
    "weekdayDescriptions": [
      "Monday: 10:00 AM – 9:00 PM",
      "Tuesday: 10:00 AM – 9:00 PM",
      "Wednesday: 10:00 AM – 9:00 PM",
      "Thursday: 10:00 AM – 2:00 AM",
      "Friday: 10:00 AM – 2:00 AM",
      "Saturday: 10:00 AM – 2:00 AM",
      "Sunday: 10:00 AM – 9:00 PM"
    ]
  },
  "utcOffsetMinutes": -240,
  "adrFormatAddress": "<span class=\"street-address\">712 7th St NW</span>, <span class=\"locality\">Washington</span>, <span class=\"region\">DC</span> <span class=\"postal-code\">20001-3716</span>, <span class=\"country-name\">USA</span>",
  "businessStatus": "OPERATIONAL",
  "priceLevel": "PRICE_LEVEL_MODERATE",
  "userRatingCount": 1882,
  "iconMaskBaseUri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
  "iconBackgroundColor": "#FF9E67",
  "displayName": {
    "text": "HipCityVeg",
    "languageCode": "en"
  },
  "primaryTypeDisplayName": {
    "text": "Vegan restaurant",
    "languageCode": "en"
  },
  "takeout": true,
  "delivery": true,
  "dineIn": true,
  "curbsidePickup": false,
  "servesBreakfast": false,
  "servesLunch": true,
  "servesDinner": true,
  "servesBrunch": false,
  "servesVegetarianFood": true,
  "currentOpeningHours": {
    "openNow": true,
    "periods": [
      {
        "open": {
          "day": 0,
          "hour": 10,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 25
          }
        },
        "close": {
          "day": 0,
          "hour": 21,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 25
          }
        }
      },
      {
        "open": {
          "day": 1,
          "hour": 10,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 26
          }
        },
        "close": {
          "day": 1,
          "hour": 21,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 26
          }
        }
      },
      {
        "open": {
          "day": 2,
          "hour": 10,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 20
          }
        },
        "close": {
          "day": 2,
          "hour": 21,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 20
          }
        }
      },
      {
        "open": {
          "day": 3,
          "hour": 10,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 21
          }
        },
        "close": {
          "day": 3,
          "hour": 21,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 21
          }
        }
      },
      {
        "open": {
          "day": 4,
          "hour": 10,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 22
          }
        },
        "close": {
          "day": 5,
          "hour": 2,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 23
          }
        }
      },
      {
        "open": {
          "day": 5,
          "hour": 10,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 23
          }
        },
        "close": {
          "day": 6,
          "hour": 2,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 24
          }
        }
      },
      {
        "open": {
          "day": 6,
          "hour": 10,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 24
          }
        },
        "close": {
          "day": 0,
          "hour": 2,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 25
          }
        }
      }
    ],
    "weekdayDescriptions": [
      "Monday: 10:00 AM – 9:00 PM",
      "Tuesday: 10:00 AM – 9:00 PM",
      "Wednesday: 10:00 AM – 9:00 PM",
      "Thursday: 10:00 AM – 2:00 AM",
      "Friday: 10:00 AM – 2:00 AM",
      "Saturday: 10:00 AM – 2:00 AM",
      "Sunday: 10:00 AM – 9:00 PM"
    ],
    "specialDays": [
      {
        "date": {
          "year": 74,
          "month": 42,
          "day": 250
        }
      },
      {
        "date": {
          "year": 74,
          "month": 42,
          "day": 250
        }
      }
    ]
  },
  "primaryType": "vegan_restaurant",
  "shortFormattedAddress": "712 7th St NW, Washington",
  "editorialSummary": {
    "text": "Vegan takes on burgers, chicken wraps, and shakes offered in a compact counter-serve setting.",
    "languageCode": "en"
  },
  "reviews": [
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChdDSUhNMG9nS0VJQ0FnSUNUckltdDRRRRAB",
      "relativePublishTimeDescription": "3 months ago",
      "rating": 5,
      "text": {
        "text": "HipCityVeg is a must-try for anyone seeking delicious and satisfying fast food. This spot is open until 2 am, offering creative takes on classic favorites. Everything on their menu, from burgers and sandwiches to fries and decadent desserts, is 100% vegan, but you won't miss the meat! Their Philly cheesesteak is a standout, with a flavorful filling that delivers a satisfying bite. Don't miss their crispy sweet potato fries for the perfect sweet and salty combo. Whether you're vegan or simply looking for a delicious and unique fast-food experience, HipCityVeg has something to satisfy your cravings.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "HipCityVeg is a must-try for anyone seeking delicious and satisfying fast food. This spot is open until 2 am, offering creative takes on classic favorites. Everything on their menu, from burgers and sandwiches to fries and decadent desserts, is 100% vegan, but you won't miss the meat! Their Philly cheesesteak is a standout, with a flavorful filling that delivers a satisfying bite. Don't miss their crispy sweet potato fries for the perfect sweet and salty combo. Whether you're vegan or simply looking for a delicious and unique fast-food experience, HipCityVeg has something to satisfy your cravings.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Vineeth Sudhir",
        "uri": "https://www.google.com/maps/contrib/118047174368825683041/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjVeIA2NA2_6eNfpnO8CQU82MisP2hspA9k8KVt1l-dDreN0LZezeQ=s128-c0x00000000-cc-rp-mo-ba3"
      },
      "publishTime": "2024-05-11T22:46:36Z"
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChZDSUhNMG9nS0VJQ0FnSUNMMDduUE5REAE",
      "relativePublishTimeDescription": "a month ago",
      "rating": 3,
      "text": {
        "text": "Stopped in for lunch and had the Supreme sandwich. It was pretty average compared to some of the other plant-based restaurants I've had in DC. The fries and kale lemonade were delicious, though! Would eat again, though and maybe try something different.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "Stopped in for lunch and had the Supreme sandwich. It was pretty average compared to some of the other plant-based restaurants I've had in DC. The fries and kale lemonade were delicious, though! Would eat again, though and maybe try something different.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Laura Thomaswick",
        "uri": "https://www.google.com/maps/contrib/106823598478195074584/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjXQbd9haJkz4BXFTuFs1i-M_JvwYhI0RNT6ErNnxpWKgX_qmBH_=s128-c0x00000000-cc-rp-mo-ba4"
      },
      "publishTime": "2024-06-22T22:43:57Z"
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChZDSUhNMG9nS0VJQ0FnSURENXFqUVNnEAE",
      "relativePublishTimeDescription": "4 months ago",
      "rating": 5,
      "text": {
        "text": "Very tasty vegan burgers, the Ziggy burger and the Oh, Maitake burger, thank you for the gluten-free option! I also liked the turmeric tangerine lemonade and green smoothie. Great spot, nice staff, thank you!",
        "languageCode": "en"
      },
      "originalText": {
        "text": "Very tasty vegan burgers, the Ziggy burger and the Oh, Maitake burger, thank you for the gluten-free option! I also liked the turmeric tangerine lemonade and green smoothie. Great spot, nice staff, thank you!",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Eva Komarkova",
        "uri": "https://www.google.com/maps/contrib/103234101016214153129/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a/ACg8ocJelpyHzSxDN1LZ5ETBHRyxlVRoyGWpzfvDp5KNjEoOOdGSqA=s128-c0x00000000-cc-rp-mo-ba6"
      },
      "publishTime": "2024-04-08T21:25:17Z"
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChdDSUhNMG9nS0VJQ0FnSURUaDllU3pBRRAB",
      "relativePublishTimeDescription": "2 months ago",
      "rating": 3,
      "text": {
        "text": "The protein portions are tiny in the salad and the snack wraps are also tiny therefore making the bang for the buck very low. The sauces are delicious though! The salad wasn’t bad it just needed more protein and some seeds or avocado (healthy fats) to make it more wholesome.\n\nJust these two things totaled $19 and there’s no indication that this stuff is organic. Plus, there are no reusables even for those dining in which gives a junky vibe.\n\nFor the price there are better options in the area unless you need a quick vegan kinda junk fix. And the music playlist has way too many pop-teenager breakup songs.\n\nI also had to wait a bit before anyone noticed I was ready to order.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "The protein portions are tiny in the salad and the snack wraps are also tiny therefore making the bang for the buck very low. The sauces are delicious though! The salad wasn’t bad it just needed more protein and some seeds or avocado (healthy fats) to make it more wholesome.\n\nJust these two things totaled $19 and there’s no indication that this stuff is organic. Plus, there are no reusables even for those dining in which gives a junky vibe.\n\nFor the price there are better options in the area unless you need a quick vegan kinda junk fix. And the music playlist has way too many pop-teenager breakup songs.\n\nI also had to wait a bit before anyone noticed I was ready to order.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Gabriella B. Teixeira",
        "uri": "https://www.google.com/maps/contrib/104326771130498904369/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjUYbqjhnt35crOihTC1ADo6TUka8jYWwJxhaiedt5Babmf1hjrX=s128-c0x00000000-cc-rp-mo-ba4"
      },
      "publishTime": "2024-05-28T19:42:46Z"
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChdDSUhNMG9nS0VJQ0FnSUNWZ0xfUXdBRRAB",
      "relativePublishTimeDescription": "8 months ago",
      "rating": 4,
      "text": {
        "text": "I stumbled across this place, looking for something good to eat downtown DC. And let's just say I am happy I did. I got the mushroom burger combo, and it was really good and came out in a speedy fashion. When I came in there's wasn't too many ppl in the side, but they kept coming and going while I enjoyed my food. $19 for a health choice meal wasn't bad at all. I was full and satisfied with my choice and order. The kale lemonade was really good it pared well with my meal. The cashier was somewhat insightful on the different ingredients in the food, and that was a bit helpful. Overall, I enjoyed myself the food the location and the atmosphere. If I am in DC anytime soon, I know where to get a vegan meal ‼️",
        "languageCode": "en"
      },
      "originalText": {
        "text": "I stumbled across this place, looking for something good to eat downtown DC. And let's just say I am happy I did. I got the mushroom burger combo, and it was really good and came out in a speedy fashion. When I came in there's wasn't too many ppl in the side, but they kept coming and going while I enjoyed my food. $19 for a health choice meal wasn't bad at all. I was full and satisfied with my choice and order. The kale lemonade was really good it pared well with my meal. The cashier was somewhat insightful on the different ingredients in the food, and that was a bit helpful. Overall, I enjoyed myself the food the location and the atmosphere. If I am in DC anytime soon, I know where to get a vegan meal ‼️",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Cakes Warren",
        "uri": "https://www.google.com/maps/contrib/112104418320890100934/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjV-hTLw_VfGK4nQ6dWuT4hbDjgZePTqZ4ZQFDsxzTuTyEd55SxylA=s128-c0x00000000-cc-rp-mo-ba5"
      },
      "publishTime": "2023-12-04T20:58:23Z"
    }
  ],
  "photos": [
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/photos/AelY_CuNQm7MGPC8xtQiktMDSzyq5P3NxXY_96GNaDKOk9wYNWykTFuiEPmuzgc6QbUcGK0sYqPrs5-q5BHcfE9r2AxDJ8E-j8YvzhAzyryRu2jB1TiKaOXAqdHyI5Rf3yhVgXbtAdgEPmJXI1QQbJ2bUn5UVgVENPH4To0I",
      "widthPx": 1305,
      "heightPx": 1600,
      "authorAttributions": [
        {
          "displayName": "Ellen Trost-Rekich",
          "uri": "//maps.google.com/maps/contrib/109361647953954175844",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjVu3VPUUWpw457zn-gvtF8Zd1QYWgiz5np_eeiM5rj896IaTyhg=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/photos/AelY_CvfD4683QTAmYDB6Vk6VceHTIsaHLycS_dTz0HLlI_hY-FhmSRuVB3fRV2VHnaDZVG7mwlHEKku7Fe5AWV-LvmcZT8eAgJFEeT80xoFCOAG66puxNWZJomvUs54PhWOPKRocpmYW93jUmpuwnyNnfJlt70jKhbBLLjr",
      "widthPx": 960,
      "heightPx": 642,
      "authorAttributions": [
        {
          "displayName": "HipCityVeg",
          "uri": "//maps.google.com/maps/contrib/112556176760040602556",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjV9vdEC6zXvvxAxppmJNdhsfd0ARfp_xofeeNGG5ORZWL1_sCg=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/photos/AelY_Cs0C-MAr754nehDzoap1tgEMffmy2kOHnVQ-sjnCL7bpZJH9S4M1PKFNiZJcz8dQstbYhx9qDDya6vmky7kBsTiMAGZFmspSC3TmLVlWgt3ieOGAoLayKU3AUAUeLidjtATgm0XV_gVPbXt5dqfmIEO-A7WcpbtangS",
      "widthPx": 4000,
      "heightPx": 3000,
      "authorAttributions": [
        {
          "displayName": "Colonel Cthulu",
          "uri": "//maps.google.com/maps/contrib/111185582489174696332",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjUqFK0asjeqG1PFCth2aHXNn6ExsfEkC8r_NKtOnSjQBnM2Yrzt=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/photos/AelY_CvlI3ly_4CzDp6f-cwaYDVeB54ssBdj116fLiX7q1iBIoNKUvHECHAr1VIdyluZAhMUD9ZqIggXqYSkvVc7JFKrwRvWQ892PXRnD0GXKPG_VVTuZkhuVTjXcdBmZ53DosEqpZ4Dw8wVuMuI-kyVQ-qN31wyQpL88BiN",
      "widthPx": 3000,
      "heightPx": 4000,
      "authorAttributions": [
        {
          "displayName": "Cakes Warren",
          "uri": "//maps.google.com/maps/contrib/112104418320890100934",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjV-hTLw_VfGK4nQ6dWuT4hbDjgZePTqZ4ZQFDsxzTuTyEd55SxylA=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/photos/AelY_CtUkYxbYd7km42OkZmmqXpZi9G59m6glA-JY2397WOL5ZK6VIbfXI3deHeVW38OPmvrxC12YKVV7_wLHuLk4UzdxDgU6Xxo4SDKuY2hve3Bh2H7daEctT4ndel_J2bqRM107hdm3dhMzbd0vd2kPYpwDg0vUs3tjxaa",
      "widthPx": 4080,
      "heightPx": 3060,
      "authorAttributions": [
        {
          "displayName": "Inon Jarlip",
          "uri": "//maps.google.com/maps/contrib/116608504817202052570",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjXMxJY7Y53i84k0ETRoqUSqU6_I9BXdGh5oXem4M2P5OI4BKv9VKA=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/photos/AelY_CtVjDCy4dPQkGRga4reGOYUldUOh8HsXzOxAZIPdpoMKKe-5T3WkiY_04d5AFLrjyiDgP4PUjPx7IllAQQHmvsM3yiPcw5mfDyxLNqRkWAaJz7-lPjKMzMCwvEgjRZ9ap1HPpYuZ08oTFQ6n7wko-Owj6d6Z6HgTlRj",
      "widthPx": 3000,
      "heightPx": 4000,
      "authorAttributions": [
        {
          "displayName": "Jordan Offutt",
          "uri": "//maps.google.com/maps/contrib/115306408648536994562",
          "photoUri": "//lh3.googleusercontent.com/a/ACg8ocJYE7919ObkSLYB5f-z2JaFeVA3GCAB6bRIZc1cCWZt45a2xA=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/photos/AelY_Ct7BolJy1g9-zxcm6mwvfbtihsyQLFmL6gouVQECo5Mv1O6KJAFujwnAoaXXtHMSQUwVb99qkGLwf7S73xgpbeLwlP1SkLDEKEgm4TmJSKzDCNQ-1qGO9aT7-YOB4xKX-i7L3zb_FlnA9_hHcHMHwyGzkdoATj_6wkZ",
      "widthPx": 3000,
      "heightPx": 4000,
      "authorAttributions": [
        {
          "displayName": "Vineeth Sudhir",
          "uri": "//maps.google.com/maps/contrib/118047174368825683041",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjVeIA2NA2_6eNfpnO8CQU82MisP2hspA9k8KVt1l-dDreN0LZezeQ=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/photos/AelY_CvHCX0DQCtZHn4xW54tw4bZ2s7Wz5tOBkJRpJtl7PGKmw8gX3NBRrMOsQItRPJKfSnRjZtwsILvf8jxr8mo7HsrXQ9yja5V9ivlWAcMpLP6N7d4ZxtbH_9TE6vB0JDJSZ3UlWm9hau79XLLzxT-NJRB6tv2oHPNHpE",
      "widthPx": 3000,
      "heightPx": 4000,
      "authorAttributions": [
        {
          "displayName": "Nikhil Karthikeyan",
          "uri": "//maps.google.com/maps/contrib/106093105615037443423",
          "photoUri": "//lh3.googleusercontent.com/a/ACg8ocImYj4HVwARi3gr9G8c66mpcl85nRBpQngFHIcCYv_n6Yih=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/photos/AelY_CvwH4uq_oNWELX-Nq6uxl_8iiCw-3XtysDCht8WTWcD9riJkytKkVFwTgFpa1Svw9st-urs585sZsQM1e7YtRwaWmbyege_qFxL0csYa8xfv_RfzkrpdfdUFeJCy3oKAnw38QJSAXrNGHwlA1W4XreLqJg51jztzNZ3",
      "widthPx": 4032,
      "heightPx": 2268,
      "authorAttributions": [
        {
          "displayName": "Iris Lazarus",
          "uri": "//maps.google.com/maps/contrib/114281125082059952592",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjVydNrnNxOL1mT_YP8peNjLobv6yw46vO5R3EYGoF47mwOzW2bv-g=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/photos/AelY_CuFlsdSaXz-pIeGrMqvJt7ilNT1XQhoL0Cc84W8ZDb12kvUb9z_8pBsqUxVj-B-B8wRqquDsUhmECGW-goHiMwC4rPxqoudba1nqbs1Dp7nl0q1Gh04AjxBhTD8YM7piULtyozbffFirxr5qUPn3bGjXfPH-AgrzBAW",
      "widthPx": 3000,
      "heightPx": 4000,
      "authorAttributions": [
        {
          "displayName": "Jordan Offutt",
          "uri": "//maps.google.com/maps/contrib/115306408648536994562",
          "photoUri": "//lh3.googleusercontent.com/a/ACg8ocJYE7919ObkSLYB5f-z2JaFeVA3GCAB6bRIZc1cCWZt45a2xA=s100-p-k-no-mo"
        }
      ]
    }
  ],
  "outdoorSeating": false,
  "liveMusic": false,
  "menuForChildren": true,
  "servesDessert": true,
  "servesCoffee": true,
  "goodForChildren": true,
  "restroom": true,
  "goodForGroups": false,
  "goodForWatchingSports": false,
  "paymentOptions": {
    "acceptsCreditCards": true,
    "acceptsDebitCards": true,
    "acceptsCashOnly": false,
    "acceptsNfc": true
  },
  "parkingOptions": {
    "paidStreetParking": true,
    "valetParking": false
  },
  "accessibilityOptions": {
    "wheelchairAccessibleParking": false,
    "wheelchairAccessibleEntrance": true,
    "wheelchairAccessibleRestroom": true,
    "wheelchairAccessibleSeating": true
  },
  "generativeSummary": {
    "overview": {
      "text": "Plant-based burgers, fries and shakes are on the menu at this popular vegan fast-food chain.",
      "languageCode": "en-US"
    },
    "description": {
      "text": "Trendy fast-casual restaurant in Penn Quarter specializing in vegan comfort food for lunch and dinner.\nThe plant-based menu features burgers, milkshakes, and salads. Highlights include the crispy hipcity ranch, the Philly cheesesteak, and the sweet potato fries. There are also gluten-free and organic options, as well as a kids' menu.\nPopular for solo dining, the venue has a casual atmosphere with counter service. People praise the staff.\nCustomers typically spend $10–20.",
      "languageCode": "en-US"
    },
    "references": {
      "reviews": [
        {
          "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChZDSUhNMG9nS0VJQ0FnSUNKdzc2SkpBEAE",
          "relativePublishTimeDescription": "a year ago",
          "rating": 5,
          "text": {
            "text": "Love HipCityVeg! The food is so good and this location has late hours. I don't need vegetarian food to taste like meat but their burgers do have a meaty quality to them. Their shakes are made with organic soy ice cream which is easier for me to digest than dairy so that's another plus.",
            "languageCode": "en"
          },
          "originalText": {
            "text": "Love HipCityVeg! The food is so good and this location has late hours. I don't need vegetarian food to taste like meat but their burgers do have a meaty quality to them. Their shakes are made with organic soy ice cream which is easier for me to digest than dairy so that's another plus.",
            "languageCode": "en"
          },
          "authorAttribution": {
            "displayName": "Jane L",
            "uri": "https://www.google.com/maps/contrib/100643054801855594415/reviews",
            "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjX7RqQdZEXX3WJmy3SJaTJIjon-HHIXMnOYNqOmmv3y4sqSPKlM0A=s128-c0x00000000-cc-rp-mo-ba6"
          },
          "publishTime": "2023-07-03T19:52:29Z"
        },
        {
          "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChZDSUhNMG9nS0VJQ0FnSUR4blB1VktBEAE",
          "relativePublishTimeDescription": "a year ago",
          "rating": 5,
          "text": {
            "text": "Terrific place to get good-tasting vegan food with very good service.  They have gone above and beyond with their flavorful food.",
            "languageCode": "en"
          },
          "originalText": {
            "text": "Terrific place to get good-tasting vegan food with very good service.  They have gone above and beyond with their flavorful food.",
            "languageCode": "en"
          },
          "authorAttribution": {
            "displayName": "Mark LoGiurato",
            "uri": "https://www.google.com/maps/contrib/116823789556768102113/reviews",
            "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjUxBY64_wC7TBCXlH972PcMDIc487I-s0yySpIwZ24S6aKw5K22pg=s128-c0x00000000-cc-rp-mo-ba8"
          },
          "publishTime": "2023-06-03T19:55:08Z"
        },
        {
          "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChZDSUhNMG9nS0VJQ0FnSURKcGVDS0pBEAE",
          "relativePublishTimeDescription": "a year ago",
          "rating": 5,
          "text": {
            "text": "Amazing Philly cheesesteak best I’ve ever had!!!! 5 Stars!!! 🌟🌟🌟🌟🌟",
            "languageCode": "en"
          },
          "originalText": {
            "text": "Amazing Philly cheesesteak best I’ve ever had!!!! 5 Stars!!! 🌟🌟🌟🌟🌟",
            "languageCode": "en"
          },
          "authorAttribution": {
            "displayName": "John Hill",
            "uri": "https://www.google.com/maps/contrib/105977489445231290675/reviews",
            "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjV51kTsvH475JPdUUX4hV8nyoRWUoiS5B4y2Q3pe-vIfb7PVFA4=s128-c0x00000000-cc-rp-mo"
          },
          "publishTime": "2023-07-20T19:03:52Z"
        },
        {
          "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChZDSUhNMG9nS0VJQ0FnSUNKMTRXcUd3EAE",
          "relativePublishTimeDescription": "a year ago",
          "rating": 5,
          "text": {
            "text": "I love the food here so much. There are no locations in the Midwest, so whenever I visit either Philly or DC I have to eat here. I'm vegetarian, have been for many years, and I will never get over the joy of finding places where I can eat anything on the menu. Pictured is the Crispy Hipcity Ranch and the seasonal Love Shake. Delicious!",
            "languageCode": "en"
          },
          "originalText": {
            "text": "I love the food here so much. There are no locations in the Midwest, so whenever I visit either Philly or DC I have to eat here. I'm vegetarian, have been for many years, and I will never get over the joy of finding places where I can eat anything on the menu. Pictured is the Crispy Hipcity Ranch and the seasonal Love Shake. Delicious!",
            "languageCode": "en"
          },
          "authorAttribution": {
            "displayName": "Kelly Funk",
            "uri": "https://www.google.com/maps/contrib/112881760969946468606/reviews",
            "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjWcmzSC9YAK34mtZxnpTznM-SvS-bEY6ST4oQ1aosbeQlOtpLM=s128-c0x00000000-cc-rp-mo-ba3"
          },
          "publishTime": "2023-07-06T21:47:28Z"
        },
        {
          "name": "places/ChIJkRSt_JG3t4kRlvCXTZ0C3ho/reviews/ChZDSUhNMG9nS0VJQ0FnSUNKeE1EYmZnEAE",
          "relativePublishTimeDescription": "a year ago",
          "rating": 5,
          "text": {
            "text": "I had the Philly and it is awesome! Love this place!!",
            "languageCode": "en"
          },
          "originalText": {
            "text": "I had the Philly and it is awesome! Love this place!!",
            "languageCode": "en"
          },
          "authorAttribution": {
            "displayName": "John E",
            "uri": "https://www.google.com/maps/contrib/104358539677121674301/reviews",
            "photoUri": "https://lh3.googleusercontent.com/a/ACg8ocI4RyQZrN4R2ncbFyMwF5Y5DupFJM40f-4O2GHOFOw0qA6Xjg=s128-c0x00000000-cc-rp-mo"
          },
          "publishTime": "2023-06-20T22:56:40Z"
        }
      ]
    }
  }
}
```

