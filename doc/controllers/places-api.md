# Places API

```java
PlacesAPIController placesAPIController = client.getPlacesAPIController();
```

## Class Name

`PlacesAPIController`

## Methods

* [Postautocomplete](../../doc/controllers/places-api.md#postautocomplete)
* [Getplacedetails](../../doc/controllers/places-api.md#getplacedetails)
* [Postnearbysearch](../../doc/controllers/places-api.md#postnearbysearch)
* [Posttextsearch](../../doc/controllers/places-api.md#posttextsearch)
* [Getplacephoto](../../doc/controllers/places-api.md#getplacephoto)
* [Aggregate Preview](../../doc/controllers/places-api.md#aggregate-preview)


# Postautocomplete

The Autocomplete service is a web service that returns place predictions and query predictions in response to an HTTP request. In the request, specify a text search string and geographic bounds that controls the search area.

The Autocomplete service can match on full words and substrings of the input, resolving place names, addresses, and [plus codes](https://plus.codes/). Applications can therefore send queries as the user types, to provide on-the-fly place and query predictions.

The response from the Autocomplete (New) API can contain two types of predictions:

- **Place predictions**: Places, such as businesses, addresses and points of interest, based on the specified input text string and search area. Place predictions are returned by default.

- **Query predictions**: Query strings matching the input text string and search area. Query predictions are not returned by default. Use the `includeQueryPredictions` request parameter to add query predictions to the response.

For example, you call the API using as input a string that contains a partial user input, "Sicilian piz", with the search area limited to San Francisco, CA. The response then contains a list of **place predictions** that match the search string and search area, such as the restaurant named "Sicilian Pizza Kitchen", along with details about the place.

The returned **place predictions** are designed to be presented to the user to aid them in selecting the desired place. You can make a [Place Details](https://developers.google.com/maps/documentation/places/web-service/place-details) request to get more information about any of the returned place predictions.

The response can also contain a list of **query predictions** that match the search string and search area, such as "Sicilian Pizza & Pasta". Each query prediction in the response includes the `text` field containing a recommended text search string. Use that string as an input to [Text Search ](https://developers.google.com/maps/documentation/places/web-service/text-search) to perform a more detailed search.

```java
CompletableFuture<M200OK28> postautocompleteAsync(
    final String xGoogApiKey,
    final Autocompleterequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGoogApiKey` | `String` | Header, Required | - |
| `body` | [`Autocompleterequest`](../../doc/models/autocompleterequest.md) | Body, Required | - |

## Response Type

[`M200OK28`](../../doc/models/m200-ok28.md)

## Example Usage

```java
String xGoogApiKey = "{{GMP API Key}}";
Autocompleterequest body = new Autocompleterequest.Builder(
    "<string>"
)
.build();

placesAPIController.postautocompleteAsync(xGoogApiKey, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "suggestions": [
    {
      "queryPrediction": {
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
    },
    {
      "queryPrediction": {
        "text": {
          "text": "Pizza Hut",
          "matches": [
            {
              "endOffset": 5
            }
          ]
        },
        "structuredFormat": {
          "mainText": {
            "text": "Pizza Hut",
            "matches": [
              {
                "endOffset": 5
              }
            ]
          }
        }
      }
    },
    {
      "placePrediction": {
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
    },
    {
      "placePrediction": {
        "place": "places/ChIJbVC9k7VZwokRi9nskwGPPM8",
        "placeId": "ChIJbVC9k7VZwokRi9nskwGPPM8",
        "text": {
          "text": "Pizza Art, West 46th Street, New York, NY, USA",
          "matches": [
            {
              "endOffset": 5
            }
          ]
        },
        "structuredFormat": {
          "mainText": {
            "text": "Pizza Art",
            "matches": [
              {
                "endOffset": 5
              }
            ]
          },
          "secondaryText": {
            "text": "West 46th Street, New York, NY, USA"
          }
        },
        "types": [
          "food",
          "restaurant",
          "pizza_restaurant",
          "establishment",
          "point_of_interest"
        ]
      }
    },
    {
      "placePrediction": {
        "place": "places/ChIJ52tvBGhZwokROhzPBm3wPrU",
        "placeId": "ChIJ52tvBGhZwokROhzPBm3wPrU",
        "text": {
          "text": "Pizza Loves Sauce, East Houston Street, New York, NY, USA",
          "matches": [
            {
              "endOffset": 5
            }
          ]
        },
        "structuredFormat": {
          "mainText": {
            "text": "Pizza Loves Sauce",
            "matches": [
              {
                "endOffset": 5
              }
            ]
          },
          "secondaryText": {
            "text": "East Houston Street, New York, NY, USA"
          }
        },
        "types": [
          "food",
          "restaurant",
          "pizza_restaurant",
          "establishment",
          "point_of_interest"
        ]
      }
    }
  ]
}
```


# Getplacedetails

Once you have a [place ID](https://developers.google.com/maps/documentation/places/web-service/place-id), you can request more details about a particular establishment or point of interest by initiating a [Place Details](https://developers.google.com/maps/documentation/places/web-service/reference/rest/v1/places/get) request. A Place Details request returns more comprehensive information about the indicated place such as its complete address, phone number, user rating and reviews.

There are many ways to obtain a place ID. You can use:

- [Text Search](https://developers.google.com/maps/documentation/places/web-service/text-search) or [Nearby Search](https://developers.google.com/maps/documentation/places/web-service/nearby-search)

- [Geocoding API](https://developers.google.com/maps/documentation/geocoding)

- [Routes API](https://developers.google.com/maps/documentation/routes)

- [Address Validation API](https://developers.google.com/maps/documentation/address-validation)

- [Place Autocomplete](https://developers.google.com/maps/documentation/places/web-service/autocomplete)

```java
CompletableFuture<M200OK30> getplacedetailsAsync(
    final String xGoogApiKey,
    final String xGoogFieldMask,
    final ContentTypeEnum contentType)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGoogApiKey` | `String` | Header, Required | - |
| `xGoogFieldMask` | `String` | Header, Required | Specify the list of fields to return in the response by creating a response field mask. Pass the response field mask to the method by using the URL parameter $fields or fields, or by using the HTTP header X-Goog-FieldMask. There is no default list of returned fields in the response. If you omit the field mask, the method returns an error.<br><br>Field masking is a good design practice to ensure that you don't request unnecessary data, which helps to avoid unnecessary processing time and billing charges.<br><br>Specify a comma-separated list of place data types to return. For example, to retrieve the display name and the address of the place.<br><br>X-Goog-FieldMask: displayName,formattedAddress<br>Note: Spaces are not allowed anywhere in the field list.<br>Use * to retrieve all fields.<br><br>X-Goog-FieldMask: *<br>Wildcard "*" selects all fields. However, while that wildcard is fine to use in development, Google discourage the use of the wildcard (*) response field mask in production because of the large amount of data that can be returned.<br>Further guidance for using iconMaskBaseUri and iconBackgroundColor can be found in Place Icons section.<br>Specify one or more of the following fields:<br><br>The following fields trigger the Place Details (IDs Only) SKU:<br><br>id, name*, photos<br><br>* The name field contains the place resource name in the form: places/PLACE_ID. Use displayName to access the text name of the place.<br><br>The following fields trigger the Place Details (Location Only) SKU:<br><br>addressComponents, adrFormatAddress, formattedAddress, location, plusCode, shortFormattedAddress, types, viewport<br><br>The following fields trigger the Place Details (Basic) SKU:<br><br>accessibilityOptions, businessStatus, displayName, googleMapsUri, iconBackgroundColor, iconMaskBaseUri, primaryType, primaryTypeDisplayName, subDestinations, utcOffsetMinutes<br><br>The following fields trigger the Place Details (Advanced) SKU:<br><br>currentOpeningHours, currentSecondaryOpeningHours, internationalPhoneNumber, nationalPhoneNumber, priceLevel, rating, regularOpeningHours, regularSecondaryOpeningHours, userRatingCount, websiteUri<br><br>The following fields trigger the Place Details (Preferred) SKU:<br><br>allowsDogs, curbsidePickup, delivery, dineIn, editorialSummary, evChargeOptions, fuelOptions, goodForChildren, goodForGroups, goodForWatchingSports, liveMusic, menuForChildren, parkingOptions, paymentOptions, outdoorSeating, reservable, restroom, reviews, servesBeer, servesBreakfast, servesBrunch, servesCocktails, servesCoffee, servesDesserts, servesDinner, servesLunch, servesVegetarianFood, servesWine, takeout |
| `contentType` | [`ContentTypeEnum`](../../doc/models/content-type-enum.md) | Header, Required | - |

## Response Type

[`M200OK30`](../../doc/models/m200-ok30.md)

## Example Usage

```java
String xGoogApiKey = "{{GMP API Key}}";
String xGoogFieldMask = "*";
ContentTypeEnum contentType = ContentTypeEnum.ENUM_APPLICATIONJSON;

placesAPIController.getplacedetailsAsync(xGoogApiKey, xGoogFieldMask, contentType).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0",
  "id": "ChIJLU7jZClu5kcR4PcOOO6p3I0",
  "types": [
    "historical_landmark",
    "tourist_attraction",
    "point_of_interest",
    "establishment"
  ],
  "formattedAddress": "Av. Gustave Eiffel, 75007 Paris, France",
  "addressComponents": [
    {
      "longText": "Avenue Gustave Eiffel",
      "shortText": "Av. Gustave Eiffel",
      "types": [
        "route"
      ],
      "languageCode": "fr"
    },
    {
      "longText": "Paris",
      "shortText": "Paris",
      "types": [
        "locality",
        "political"
      ],
      "languageCode": "fr"
    },
    {
      "longText": "Département de Paris",
      "shortText": "Département de Paris",
      "types": [
        "administrative_area_level_2",
        "political"
      ],
      "languageCode": "fr"
    },
    {
      "longText": "Île-de-France",
      "shortText": "IDF",
      "types": [
        "administrative_area_level_1",
        "political"
      ],
      "languageCode": "fr"
    },
    {
      "longText": "France",
      "shortText": "FR",
      "types": [
        "country",
        "political"
      ],
      "languageCode": "en"
    },
    {
      "longText": "75007",
      "shortText": "75007",
      "types": [
        "postal_code"
      ],
      "languageCode": "en-US"
    }
  ],
  "plusCode": {
    "globalCode": "8FW4V75V+8Q",
    "compoundCode": "V75V+8Q Paris, France"
  },
  "location": {
    "latitude": 48.858370099999995,
    "longitude": 2.2944812999999997
  },
  "viewport": {
    "low": {
      "latitude": 48.8566814197085,
      "longitude": 2.2934150999999985
    },
    "high": {
      "latitude": 48.8593793802915,
      "longitude": 2.296314600000002
    }
  },
  "rating": 4.7,
  "googleMapsUri": "https://maps.google.com/?cid=10222232094831998944",
  "websiteUri": "https://www.toureiffel.paris/fr",
  "regularOpeningHours": {
    "openNow": true,
    "periods": [
      {
        "open": {
          "day": 0,
          "hour": 9,
          "minute": 0
        },
        "close": {
          "day": 1,
          "hour": 0,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 1,
          "hour": 9,
          "minute": 0
        },
        "close": {
          "day": 2,
          "hour": 0,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 2,
          "hour": 9,
          "minute": 0
        },
        "close": {
          "day": 3,
          "hour": 0,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 3,
          "hour": 9,
          "minute": 0
        },
        "close": {
          "day": 4,
          "hour": 0,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 4,
          "hour": 9,
          "minute": 0
        },
        "close": {
          "day": 5,
          "hour": 0,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 5,
          "hour": 9,
          "minute": 0
        },
        "close": {
          "day": 6,
          "hour": 0,
          "minute": 0
        }
      },
      {
        "open": {
          "day": 6,
          "hour": 9,
          "minute": 0
        },
        "close": {
          "day": 0,
          "hour": 0,
          "minute": 0
        }
      }
    ],
    "weekdayDescriptions": [
      "Monday: 9:00 AM – 12:00 AM",
      "Tuesday: 9:00 AM – 12:00 AM",
      "Wednesday: 9:00 AM – 12:00 AM",
      "Thursday: 9:00 AM – 12:00 AM",
      "Friday: 9:00 AM – 12:00 AM",
      "Saturday: 9:00 AM – 12:00 AM",
      "Sunday: 9:00 AM – 12:00 AM"
    ]
  },
  "utcOffsetMinutes": 120,
  "adrFormatAddress": "<span class=\"street-address\">Av. Gustave Eiffel</span>, <span class=\"postal-code\">75007</span> <span class=\"locality\">Paris</span>, <span class=\"country-name\">France</span>",
  "businessStatus": "OPERATIONAL",
  "userRatingCount": 395055,
  "iconMaskBaseUri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/generic_pinlet",
  "iconBackgroundColor": "#13B5C7",
  "displayName": {
    "text": "Eiffel Tower",
    "languageCode": "en"
  },
  "primaryTypeDisplayName": {
    "text": "Historical landmark",
    "languageCode": "en"
  },
  "currentOpeningHours": {
    "openNow": true,
    "periods": [
      {
        "open": {
          "day": 0,
          "hour": 9,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 25
          }
        },
        "close": {
          "day": 1,
          "hour": 0,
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
          "day": 1,
          "hour": 9,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 26
          }
        },
        "close": {
          "day": 1,
          "hour": 23,
          "minute": 59,
          "truncated": true,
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
          "hour": 9,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 20
          }
        },
        "close": {
          "day": 3,
          "hour": 0,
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
          "day": 3,
          "hour": 9,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 21
          }
        },
        "close": {
          "day": 4,
          "hour": 0,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 22
          }
        }
      },
      {
        "open": {
          "day": 4,
          "hour": 9,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 22
          }
        },
        "close": {
          "day": 5,
          "hour": 0,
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
          "hour": 9,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 23
          }
        },
        "close": {
          "day": 6,
          "hour": 0,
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
          "hour": 9,
          "minute": 0,
          "date": {
            "year": 2024,
            "month": 8,
            "day": 24
          }
        },
        "close": {
          "day": 0,
          "hour": 0,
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
      "Monday: 9:00 AM – 12:00 AM",
      "Tuesday: 9:00 AM – 12:00 AM",
      "Wednesday: 9:00 AM – 12:00 AM",
      "Thursday: 9:00 AM – 12:00 AM",
      "Friday: 9:00 AM – 12:00 AM",
      "Saturday: 9:00 AM – 12:00 AM",
      "Sunday: 9:00 AM – 12:00 AM"
    ]
  },
  "primaryType": "historical_landmark",
  "shortFormattedAddress": "Eiffel Tower, Av. Gustave Eiffel, Paris",
  "editorialSummary": {
    "text": "Gustave Eiffel's iconic, wrought-iron 1889 tower, with steps and elevators to observation decks.",
    "languageCode": "en"
  },
  "reviews": [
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
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/reviews/ChZDSUhNMG9nS0VJQ0FnSUNMcnZtSFF3EAE",
      "relativePublishTimeDescription": "2 months ago",
      "rating": 5,
      "text": {
        "text": "I absolutely love the twinkling Eiffel Tower and would go back again and again just to see it at night. It's such an amazing piece of architecture. The views from the top were breathtaking. We had champagne at the top, which added to our excitement, though it was very expensive. We also took a boat cruise, and the views of the Eiffel Tower from the river were amazing. Overall, experiencing the Eiffel Tower firsthand was a highlight of my trip to Paris, capturing both the city's grandeur and its timeless charm.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "I absolutely love the twinkling Eiffel Tower and would go back again and again just to see it at night. It's such an amazing piece of architecture. The views from the top were breathtaking. We had champagne at the top, which added to our excitement, though it was very expensive. We also took a boat cruise, and the views of the Eiffel Tower from the river were amazing. Overall, experiencing the Eiffel Tower firsthand was a highlight of my trip to Paris, capturing both the city's grandeur and its timeless charm.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Highway Video",
        "uri": "https://www.google.com/maps/contrib/114783197435768198244/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjX2mICa0MZavJG1Dhic8xW_SnPTyzR5KFSHZByhzy0mCGUa2T0=s128-c0x00000000-cc-rp-mo-ba6"
      },
      "publishTime": "2024-06-19T08:35:18Z"
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/reviews/ChZDSUhNMG9nS0VJQ0FnSUNiaDdXNExnEAE",
      "relativePublishTimeDescription": "3 weeks ago",
      "rating": 5,
      "text": {
        "text": "I visited the Eiffel Tower to watch beach volleyball during the Paris 2024 Olympics. The vibes were absolutely fantastic, filled with excitement and energy. The view from the Eiffel Tower is incredible, offering stunning panoramic sights of Paris. The combination of the sports event and the iconic location made the experience unforgettable. Love it!",
        "languageCode": "en"
      },
      "originalText": {
        "text": "I visited the Eiffel Tower to watch beach volleyball during the Paris 2024 Olympics. The vibes were absolutely fantastic, filled with excitement and energy. The view from the Eiffel Tower is incredible, offering stunning panoramic sights of Paris. The combination of the sports event and the iconic location made the experience unforgettable. Love it!",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Sukhum Cheff Truengtrachitkul",
        "uri": "https://www.google.com/maps/contrib/106198363291758062631/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjWHdXO1pIrvuy3AXKqoPuGY0FfTXgdIY8aMcvRWYjz5kQvs45_Gbw=s128-c0x00000000-cc-rp-mo-ba8"
      },
      "publishTime": "2024-07-30T12:41:51Z"
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/reviews/ChdDSUhNMG9nS0VJQ0FnSURyenVyWmhBRRAB",
      "relativePublishTimeDescription": "a month ago",
      "rating": 5,
      "text": {
        "text": "This iconic landmark of Paris, France, absolutely leaves a breathtaking memory, like a dream come true. I have been admiring this tower since childhood through books and television, and now here I am.\n\nIf you want to take a great picture, I suggest walking further from the tower so you can capture its entirety beautifully.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "This iconic landmark of Paris, France, absolutely leaves a breathtaking memory, like a dream come true. I have been admiring this tower since childhood through books and television, and now here I am.\n\nIf you want to take a great picture, I suggest walking further from the tower so you can capture its entirety beautifully.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Aaron Sutanto",
        "uri": "https://www.google.com/maps/contrib/106649253728903107652/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a/ACg8ocKRQWyW9TuF6ns2cfnae6ymrIaKDeP040L7Jp0CGWQ3n1XSfA=s128-c0x00000000-cc-rp-mo-ba5"
      },
      "publishTime": "2024-07-17T14:51:08Z"
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/reviews/ChdDSUhNMG9nS0VJQ0FnSURMaF9tdnZBRRAB",
      "relativePublishTimeDescription": "a month ago",
      "rating": 5,
      "text": {
        "text": "Seeing this has been a dream for a long time. It's as beautiful as shown on so many TV shows and movies.\n\nDidn't go up it but wanted to get a photo.\n\nLots of people around and be aware of folks trying to sell stuff or take your photos.",
        "languageCode": "en"
      },
      "originalText": {
        "text": "Seeing this has been a dream for a long time. It's as beautiful as shown on so many TV shows and movies.\n\nDidn't go up it but wanted to get a photo.\n\nLots of people around and be aware of folks trying to sell stuff or take your photos.",
        "languageCode": "en"
      },
      "authorAttribution": {
        "displayName": "Jeremy Godfrey",
        "uri": "https://www.google.com/maps/contrib/109302687683473925624/reviews",
        "photoUri": "https://lh3.googleusercontent.com/a-/ALV-UjVDBxICYEG8irm1KorGlRT3QDOBN2p75bMiPkW9qJcD2SNsKrYB=s128-c0x00000000-cc-rp-mo-ba5"
      },
      "publishTime": "2024-07-01T15:17:26Z"
    }
  ],
  "photos": [
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/photos/AelY_CsYGVqaCtKHfxk2f26fTk-c73lqQ8V6rEu_TzNAtGca0DpVk6BAlz2RtSYTQWo75tbC8sh5PwOIuGxLlppegHMVFnVpSt7sPSAVDteGUxKf4kn82nuDNLkojDuegmgHcpTw7Lbn-VtPQEdEb_loMzRBet3FfuFBlXYa",
      "widthPx": 3000,
      "heightPx": 4000,
      "authorAttributions": [
        {
          "displayName": "MD ASRAFUL ISLAM",
          "uri": "//maps.google.com/maps/contrib/100339369331653004307",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjXARST4aNbT05-sH9lGixhPea1WfAvQv_mcvdeCI0E3NkzO1npdkw=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/photos/AelY_CuyggVEQhtQwYJzsMxEpLJA74JMhNfmsoAcMbfatwnfyLKJ7yu_M3KqdbRKFh9UCLC92DV0rlKvLizgGStp4aG4NiooRBh6KCGfX5228fnptDTLnAq4FFOvmc2rlh8wnRnSBLnZhRO8BZ8PP7xZ4Nj0XkCU_JbzpdHo",
      "widthPx": 991,
      "heightPx": 718,
      "authorAttributions": [
        {
          "displayName": "Atharva Diwate",
          "uri": "//maps.google.com/maps/contrib/102041512887696065554",
          "photoUri": "//lh3.googleusercontent.com/a/ACg8ocLndLIHbaDadKNLSdSzRib_gLqPhcUXrYzDVZ5dHEUYHeiUmA=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/photos/AelY_CtpNVpa6mQ1I4sW2bswgxc-ps5jSTvH_bc2pU4uiUfH1Cj3XOtbN5EWaw9IiN3AAFAElb-f6ioD6RKC8Ag10yNdDesnLzsM9WaoaKFubczQch3w2IKp-ge2JvLdwP_viUsxaEOdh1vCr-ZWjsc9kdbSxLlFal2M4cFw",
      "widthPx": 4800,
      "heightPx": 2553,
      "authorAttributions": [
        {
          "displayName": "Liquid Rime",
          "uri": "//maps.google.com/maps/contrib/115977769875500985369",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjWHK2zGCZ6GIVmju0cuK-A2trE7jTlZZMBMKMYByrgZ3hx-XIsbVw=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/photos/AelY_CutaVwrI_etNiVCyJ9qqwwHO53nFSVPJ2CCMpXbeCxVB4yLO7G8LrRT9lyi9uqaTxW6cuz2rPKcUh3gwucj_4a7am9T83xSfBPZNhzGhqeWQAHOq4uY2CCQUCjxkwwrHutrOwbCjHZktMlNMThfhybx_fHyNNugN0Qv",
      "widthPx": 3600,
      "heightPx": 4800,
      "authorAttributions": [
        {
          "displayName": "Lucas Domingues",
          "uri": "//maps.google.com/maps/contrib/101325938964753308214",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjXm1TQ2YrlvGNqPB6iGa-memoF42rha8kkfB8jcDMt9W6gIr5sbDw=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/photos/AelY_CvgK3XX0wzzh6VXgzYVvXeT-dkU7VAxwKMnt_N7ULGj9Wd5LC-gxmNDOj7NL4GVJqY_lbufup5RN_QCZHapfiJPJJY9EPP7RScPO0HAk2wWbcoX4qW0lHkCHOZ9QNTVu7BRgKWh2aCO0w-fwb3ZXGF-vq_EmXrmjETc",
      "widthPx": 4800,
      "heightPx": 3600,
      "authorAttributions": [
        {
          "displayName": "Nicholai Corbie",
          "uri": "//maps.google.com/maps/contrib/111122274267414579459",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjWyWwGz-G-fxcaDvFlERkSEK70bIOq7jsIH6zpoSOcFgSu__vYu1g=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/photos/AelY_CtLIzEznSLXGzbWXDvgzB88wNOXZQNSz_6p2PFFBPMGsoqFSNBlJnqlc1PnPulQwNmD_Sm_xH-ZMKFqVKKzwcfbfOdQHUWRKxBfEEe8LPvY5M_GG_9Il6frBGchrov-7LenghpTz28TNzWikdLegGFqsgKuYzaV2HD5",
      "widthPx": 4032,
      "heightPx": 3024,
      "authorAttributions": [
        {
          "displayName": "Apekshit Sharma",
          "uri": "//maps.google.com/maps/contrib/110342941236971536896",
          "photoUri": "//lh3.googleusercontent.com/a/ACg8ocJaSogybu_bnAK4_FvlTHdNLpFEXfBJSMi5MyFPi7vNSy8QfMTi=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/photos/AelY_CtA2MMMOPr6NFJz8ltkEk7FP4mTEpMY4uqVxqWr8VD7nSbvi1Rvw-DemxZMz5L3M_42r9iUBb_5QlCWJoFJFEn10U_cBRGa3gTP6cQWGLYiGIZHrIZYDUhyyU7wSHcvyZQLbra1bDSddpSvnwxNmxB-03wgVP-EKtXE",
      "widthPx": 2048,
      "heightPx": 1536,
      "authorAttributions": [
        {
          "displayName": "Nayanjyoti Kalita",
          "uri": "//maps.google.com/maps/contrib/102019899646541331815",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjWBEfg2tDT4fEZKizfPfoCT5IBruGahHDOUFAc1Q4n6zWOylH1pQw=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/photos/AelY_CsvbJeC2BUc_cVP70iiZ8MlLyAj2Yo8aP9sCWIgMVEmQlV6xR4sDcMVUNO8onQaPZ1siZG7JmY0vQ6PnzqIFv3uXn6qe30cQbBfIqa1MlTQwsaLCm8Y-9Xw-DLYIsGEjfHPzojMykDoBKIyNL9v6TNY87KY9QrMSRoO",
      "widthPx": 4032,
      "heightPx": 2268,
      "authorAttributions": [
        {
          "displayName": "Hagen Metzler",
          "uri": "//maps.google.com/maps/contrib/101760247291040695816",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjXBLKcRzOInbyM7Qwx5wckBnrWhHOG46VytlzMKoqZb-NZ7Z_9T=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/photos/AelY_CvHOMkkNldC1GDt7csRzk2CHEhRL2kJKdpwT7MoNvKESVb1qIiR42x15bfFvc-hA0sVYkq31GS06WShOKU_ULmHXN7U06edf1hMYcy4pE9eruzbRdYV5j0JS3fT2P94qtjvNR7KEALGTgh3ybGJu8xQtFnhFPi1p9GJ",
      "widthPx": 4800,
      "heightPx": 3200,
      "authorAttributions": [
        {
          "displayName": "Fred Booker",
          "uri": "//maps.google.com/maps/contrib/115485660678768601234",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjW1hE7JYCY7nsQQFhykoTDtGGz6Asby8WFUlDERda9KEmhccWQ=s100-p-k-no-mo"
        }
      ]
    },
    {
      "name": "places/ChIJLU7jZClu5kcR4PcOOO6p3I0/photos/AelY_CtUj8NrNZ9_QP3ZTlBiIzmtcKBUKnwZ6vhzmxLlc2Cdszg5g3niOeB6jHWF3cRrbkFU_5RfhayP60jXsJZ-G9s3mkm98awCOIllcGQ0iTAuJ0HRV9OHsficl_m3qM1GjHzN7Wtg7uZWwJmR3qM0XzpKUxOooABjUAeF",
      "widthPx": 1440,
      "heightPx": 1800,
      "authorAttributions": [
        {
          "displayName": "Sir Baron Critique",
          "uri": "//maps.google.com/maps/contrib/118109119077073007806",
          "photoUri": "//lh3.googleusercontent.com/a-/ALV-UjVtSsMdkfXbCuXmSjAoQyMo4y4qhu9AbT75L8u1iv4Tcvd4OaXC=s100-p-k-no-mo"
        }
      ]
    }
  ],
  "goodForChildren": true,
  "accessibilityOptions": {
    "wheelchairAccessibleParking": true,
    "wheelchairAccessibleEntrance": true,
    "wheelchairAccessibleRestroom": true
  }
}
```


# Postnearbysearch

A [Nearby Search](https://developers.google.com/maps/documentation/places/web-service/reference/rest/v1/places/searchNearby) request takes one or more place types, and returns a list of matching places within the specified area. A field mask specifying one or more data types is required. Nearby Search (New) only supports POST requests.

```java
CompletableFuture<M200OK32> postnearbysearchAsync(
    final String xGoogApiKey,
    final String xGoogFieldMask,
    final String body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGoogApiKey` | `String` | Header, Required | - |
| `xGoogFieldMask` | `String` | Header, Required | - |
| `body` | `String` | Body, Required | - |

## Response Type

[`M200OK32`](../../doc/models/m200-ok32.md)

## Example Usage

```java
String xGoogApiKey = "{{GMP API Key}}";
String xGoogFieldMask = "*";
String body = "{\n    \"locationRestriction\": {\n        \"circle\": {\n            \"center\": {\n                \"latitude\": {{latitude}},\n                \"longitude\": {{longitude}}\n            },\n            \"radius\": 500.0\n        }\n    }\n    // \"includedTypes\": [],\n    // \"excludedTypes\": [],\n    // \"includedPrimaryTypes\": [],\n    // \"excludedPrimaryTypes\": [],\n    // \"languageCode\": <string>,\n    // \"maxResultCount\": <integer>,\n    // \"rankPreference\": <string>,\n    // \"regionCode\": <string>,\n}";

placesAPIController.postnearbysearchAsync(xGoogApiKey, xGoogFieldMask, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Posttextsearch

A [Text Search](https://developers.google.com/maps/documentation/places/web-service/reference/rest/v1/places/searchText) returns information about a set of places based on a string — for example "pizza in New York" or "shoe stores near Ottawa" or "123 Main Street". The service responds with a list of places matching the text string and any location bias that has been set.

The service is especially useful for making [ambiguous address queries](https://developers.google.com/maps/documentation/geocoding/best-practices) in an automated system, and non-address components of the string may match businesses as well as addresses. Examples of ambiguous address queries are poorly-formatted addresses or requests that include non-address components such as business names. Requests like the first two examples in the following table may return zero results unless a location — such as region, location restriction, or location bias — is set.

| "10 High Street, UK" or "123 Main Street, US" | Multiple "High Street"s in the UK; multiple "Main Street"s in the US. Query doesn't return desirable results unless a location restriction is set. |  
| "ChainRestaurant New York" | Multiple "ChainRestaurant" locations in New York; no street address or even street name. |  
| "10 High Street, Escher UK" or "123 Main Street, Pleasanton US" | Only one "High Street" in the UK city of Escher; only one "Main Street" in the US city of Pleasanton CA. |  
| "UniqueRestaurantName New York" | Only one establishment with this name in New York; no street address needed to differentiate. |  
| "pizza restaurants in New York" | This query contains its location restriction, and "pizza restaurants" is a well-defined place type. It returns multiple results. |  
| "+1 514-670-8700" | This query contains a phone number. It returns multiple results for places associated with that phone number.

**Note:** For best results when searching on a phone number, include the country code followed by a space, and set the [<code>regionCode</code>](https://developers.google.com/maps/documentation/places/web-service/text-search#regioncode) parameter to correspond to the country code. |

```java
CompletableFuture<M200OK34> posttextsearchAsync(
    final String xGoogFieldMask,
    final String xGoogApiKey,
    final Textsearchrequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGoogFieldMask` | `String` | Header, Required | - |
| `xGoogApiKey` | `String` | Header, Required | - |
| `body` | [`Textsearchrequest`](../../doc/models/textsearchrequest.md) | Body, Required | - |

## Response Type

[`M200OK34`](../../doc/models/m200-ok34.md)

## Example Usage

```java
String xGoogFieldMask = "*";
String xGoogApiKey = "{{GMP API Key}}";
Textsearchrequest body = new Textsearchrequest.Builder(
    "Spicy Vegetarian Food in Washington, DC"
)
.build();

placesAPIController.posttextsearchAsync(xGoogFieldMask, xGoogApiKey, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Getplacephoto

The [Place Photo](https://developers.google.com/maps/documentation/places/web-service/reference/rest/v1/places.photos/getMedia) service is a read-only API that allows you to add high quality photographic content to your application. The Place Photo service gives you access to the millions of photos stored in the Places database.

When you get place information using a Place Details, Nearby Search, or Text Search request, you can also request photo resources for relevant photographic content. Using the Photo service, you can then access the referenced photos and resize the image to the optimal size for your application.

```java
CompletableFuture<String> getplacephotoAsync(
    final int maxHeightPx,
    final int maxWidthPx,
    final String photoId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `maxHeightPx` | `int` | Query, Required | Specifies the maximum desired height in pixels, of the image.<br><br>If the image is smaller than the values specified, the original image will be returned. If the image is larger in either dimension, it will be scaled to match the smaller of the two dimensions, restricted to its original aspect ratio. Both the maxheight and maxwidth properties accept an integer between 1 and 4800.<br><br>You must specify either maxHeightPx, or maxWidthPx, or both. |
| `maxWidthPx` | `int` | Query, Required | Specifies the maximum desired width, in pixels, of the image.<br><br>If the image is smaller than the values specified, the original image will be returned. If the image is larger in either dimension, it will be scaled to match the smaller of the two dimensions, restricted to its original aspect ratio. Both the maxheight and maxwidth properties accept an integer between 1 and 4800.<br><br>You must specify either maxHeightPx, or maxWidthPx, or both. |
| `photoId` | `String` | Template, Required | - |

## Response Type

`String`

## Example Usage

```java
int maxHeightPx = 300;
int maxWidthPx = 400;
String photoId = "photoId8";

placesAPIController.getplacephotoAsync(maxHeightPx, maxWidthPx, photoId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response

```
"A photo of the Eiffel Tower will be return on clicking \"Try\"."
```


# Aggregate Preview

The [Places Aggregate](https://developers.google.com/maps/documentation/places-aggregate/reference/rest/v1/TopLevel/computeInsights) API call lets you retrieve insights about areas using a variety of filter such as: area, place type, operating status, price level and ratings. Currently "count" and "places" insights are supported. With "count" insights you can answer questions such as "How many restaurant are located in California that are operational, are inexpensive and have an average rating of at least 4 stars" (see `insight` enum for more details). With "places" insights, you can determine which places match the requested filter. Clients can then use those place resource names to fetch more details about each individual place using the Places API.

For more information, please consult the documentation here: [https://developers.google.com/maps/documentation/places-aggregate/reference/rest/v1/TopLevel/computeInsights](https://developers.google.com/maps/documentation/places-aggregate/reference/rest/v1/TopLevel/computeInsights)

```java
CompletableFuture<Void> aggregatePreviewAsync(
    final String xGoogApiKey,
    final AggregatePreviewRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xGoogApiKey` | `String` | Header, Required | - |
| `body` | [`AggregatePreviewRequest`](../../doc/models/aggregate-preview-request.md) | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
String xGoogApiKey = "{{GMP API Key}}";
AggregatePreviewRequest body = new AggregatePreviewRequest.Builder(
    Arrays.asList(
        "INSIGHT_COUNT",
        "INSIGHT_PLACES"
    ),
    new Filter.Builder(
        ApiHelper.deserialize("{}"),
        ApiHelper.deserialize("{}"),
        Arrays.asList(

        ),
        Arrays.asList(

        ),
        ApiHelper.deserialize("{}")
    )
    .build()
)
.build();

placesAPIController.aggregatePreviewAsync(xGoogApiKey, body).thenAccept(result -> {
    // TODO success callback handler
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

