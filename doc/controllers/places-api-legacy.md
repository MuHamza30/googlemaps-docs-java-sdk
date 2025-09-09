# Places API Legacy

```java
PlacesAPILegacyController placesAPILegacyController = client.getPlacesAPILegacyController();
```

## Class Name

`PlacesAPILegacyController`

## Methods

* [Placedetails](../../doc/controllers/places-api-legacy.md#placedetails)
* [Findplacefromtext](../../doc/controllers/places-api-legacy.md#findplacefromtext)
* [Nearbysearch](../../doc/controllers/places-api-legacy.md#nearbysearch)
* [Textsearch](../../doc/controllers/places-api-legacy.md#textsearch)
* [Placephoto](../../doc/controllers/places-api-legacy.md#placephoto)


# Placedetails

The Places API is a service that returns information about places using HTTP requests. Places are defined within this API as establishments, geographic locations, or prominent points of interest.

```java
CompletableFuture<M200OK20> placedetailsAsync(
    final String placeId,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `placeId` | `String` | Query, Required | (Required) A textual identifier that uniquely identifies a place, returned from a [Place Search](https://developers.google.com/maps/documentation/places/web-service/search).<br>For more information about place IDs, see the [place ID overview](https://developers.google.com/maps/documentation/places/web-service/place-id). |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK20`](../../doc/models/m200-ok20.md)

## Example Usage

```java
String placeId = "ChIJLU7jZClu5kcR4PcOOO6p3I0";
String accept = "application/json";

placesAPILegacyController.placedetailsAsync(placeId, accept).thenAccept(result -> {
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
  "html_attributions": [],
  "result": {
    "address_components": [
      {
        "long_name": "48",
        "short_name": "48",
        "types": [
          "street_number"
        ]
      },
      {
        "long_name": "Pirrama Road",
        "short_name": "Pirrama Rd",
        "types": [
          "route"
        ]
      },
      {
        "long_name": "Pyrmont",
        "short_name": "Pyrmont",
        "types": [
          "locality",
          "political"
        ]
      },
      {
        "long_name": "City of Sydney",
        "short_name": "City of Sydney",
        "types": [
          "administrative_area_level_2",
          "political"
        ]
      },
      {
        "long_name": "New South Wales",
        "short_name": "NSW",
        "types": [
          "administrative_area_level_1",
          "political"
        ]
      },
      {
        "long_name": "Australia",
        "short_name": "AU",
        "types": [
          "country",
          "political"
        ]
      },
      {
        "long_name": "2009",
        "short_name": "2009",
        "types": [
          "postal_code"
        ]
      }
    ],
    "adr_address": "<span class=\"street-address\">48 Pirrama Rd</span>, <span class=\"locality\">Pyrmont</span> <span class=\"region\">NSW</span> <span class=\"postal-code\">2009</span>, <span class=\"country-name\">Australia</span>",
    "business_status": "OPERATIONAL",
    "formatted_address": "48 Pirrama Rd, Pyrmont NSW 2009, Australia",
    "formatted_phone_number": "(02) 9374 4000",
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
    "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/generic_business-71.png",
    "icon_background_color": "#7B9EB0",
    "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/generic_pinlet",
    "international_phone_number": "+61 2 9374 4000",
    "name": "Google Workplace 6",
    "opening_hours": {
      "open_now": false,
      "periods": [
        {
          "close": {
            "day": 1,
            "time": "1700"
          },
          "open": {
            "day": 1,
            "time": "0900"
          }
        },
        {
          "close": {
            "day": 2,
            "time": "1700"
          },
          "open": {
            "day": 2,
            "time": "0900"
          }
        },
        {
          "close": {
            "day": 3,
            "time": "1700"
          },
          "open": {
            "day": 3,
            "time": "0900"
          }
        },
        {
          "close": {
            "day": 4,
            "time": "1700"
          },
          "open": {
            "day": 4,
            "time": "0900"
          }
        },
        {
          "close": {
            "day": 5,
            "time": "1700"
          },
          "open": {
            "day": 5,
            "time": "0900"
          }
        }
      ],
      "weekday_text": [
        "Monday: 9:00 AM – 5:00 PM",
        "Tuesday: 9:00 AM – 5:00 PM",
        "Wednesday: 9:00 AM – 5:00 PM",
        "Thursday: 9:00 AM – 5:00 PM",
        "Friday: 9:00 AM – 5:00 PM",
        "Saturday: Closed",
        "Sunday: Closed"
      ]
    },
    "photos": [
      {
        "height": 3024,
        "html_attributions": [
          "<a href=\"https://maps.google.com/maps/contrib/117600448889234589608\">Cynthia Wei</a>"
        ],
        "photo_reference": "Aap_uEC6jqtpflLS8GxQqPHBjlcwBf2sri0ZErk9q1ciHGZ6Zx5HBiiiEsPEO3emtB1PGyWbBQhgPL2r9CshoVlJEG4xzB71QMhGBTqqeaCNk1quO3vTTiP50aM1kmOaBQ-DF1ER7zpu6BQOEtnusKMul0m4KA45wfE3h6Xh2IxjLNzx-IiX",
        "width": 4032
      },
      {
        "height": 3264,
        "html_attributions": [
          "<a href=\"https://maps.google.com/maps/contrib/102493344958625549078\">Heyang Li</a>"
        ],
        "photo_reference": "Aap_uECyRjHhOQgGaKTW6Z3ZfTEaDhNc44m0F6GrNSFIMffixwI5xqD35QhecdzVY-FUuDtVE1huu8-2HkxgI9Gwvy6W18fU-_E3UUkdSFBQqGK8_slKlT8BZZc66sTX53IEcTDrZfT-E5_YUBYBOm13yxOTOfWfEDABhaxCGC5Hu_XYh0fI",
        "width": 4912
      },
      {
        "height": 3036,
        "html_attributions": [
          "<a href=\"https://maps.google.com/maps/contrib/104829437842034782235\">Anna Linetsky</a>"
        ],
        "photo_reference": "Aap_uEAumTzSdhRHDutPAj6wVPSZZmBV-brI6TPFwI0tcQlbSR74z44mUPr4aXMQKck_AzHaKmbfR3P2c1qsu45i1RQPHrcpIXxrA78FmDjCdWYYZWUnFozdcmEj9OQ_V0G08adpKivMKZyeaQ1NuwRy9GhSopeKpzkzkFZG5vXMYPPSgpa1",
        "width": 4048
      },
      {
        "height": 4016,
        "html_attributions": [
          "<a href=\"https://maps.google.com/maps/contrib/107755640736541028674\">Jonah Dell</a>"
        ],
        "photo_reference": "Aap_uECC7cSbDkh-TdmXr6m5d5pgVXJmvXg8dF2jzhL0b0Ko4CtnVll6-tIvdz7vhbCsd3hl2u9EgZ4Y30FBxKmFcimfeYUgW2XJyv8JY5IYGuXsKkCLqpV3QH9dIGwoUv2uX0eosDsUsTN2DOlyOasUgVxcYqzIzEmrL5ofIssThQWZeozD",
        "width": 6016
      },
      {
        "height": 3024,
        "html_attributions": [
          "<a href=\"https://maps.google.com/maps/contrib/115886271727815775491\">Anthony Huynh</a>"
        ],
        "photo_reference": "Aap_uEDTdw58CglFmZZAR9iZ05x3y2oK9r5_dRqKWnbZKSS9gs6gp9AeBa1QDvBL6dzZyQAZfN8H2Eppu6y4NBaPOp-GkulZYiKRM7Yww8sUEv-8dmcq35Tx38pe4LEX2wIicFkQHedRgMc0FfV9aFtgosQ5ps5-HCjJSApg8eLGyuxxqPm9",
        "width": 4032
      },
      {
        "height": 3024,
        "html_attributions": [
          "<a href=\"https://maps.google.com/maps/contrib/102939237947063969663\">Jasen Baker</a>"
        ],
        "photo_reference": "Aap_uEAGqslqZPhZUk0T2Y6l7mkCYnY7JN9li4g5NkZsE0N4Cdy7_cZ-fZWyV02VhpQR4Ph4fLUL6_WTXrlGMXXzUJXUcSmSTs2d_Dzf3Q_A1y07Dm-vtv7pS3JXsWyrWETGIoT1pIj81PPdUc1vlR2i3GFMWAbx9rCC472ZJclY8JlvMg-x",
        "width": 4032
      },
      {
        "height": 3024,
        "html_attributions": [
          "<a href=\"https://maps.google.com/maps/contrib/100678816592586275978\">Jeremy Hsiao</a>"
        ],
        "photo_reference": "Aap_uEBaGxeN90YFjD-AUjxZqM44kpMcICKKBBhb0RQQS7DHHFaay8RRAwjWsAt8GEmmB5QnxrbQWHU3TwhVXXHP0m-YNp9Ds3ihpiFan0moNv4QB7kern5cfjWhhrWe8B0dz_vYvmPssJE24P-24YfWWHubOo0L2MjQyueZfDv57N_RvDZk",
        "width": 4032
      },
      {
        "height": 1515,
        "html_attributions": [
          "<a href=\"https://maps.google.com/maps/contrib/112343109286948028063\">Andrew W</a>"
        ],
        "photo_reference": "Aap_uEBDzJlmTeNUreMop6_hkC1HKTCRLyPs5fikJi58qCejtkWp5PIM6vzNN3HErkSWUwnamTr_WLyT7jXMAIdByR-hx8dG-OHjj5JxzmcPvuT_VeVLmdSbNPeIlpmp6EUcPOhaVrhEKojSd44QXkl0za29eZ0oj1KDOnAsGxmhanDFW7lI",
        "width": 2048
      },
      {
        "height": 3024,
        "html_attributions": [
          "<a href=\"https://maps.google.com/maps/contrib/100678816592586275978\">Jeremy Hsiao</a>"
        ],
        "photo_reference": "Aap_uEBvYFpzCDQzvQ0kdBxxB70lTkLbTM0yH3xF-BCHsb7DQ63cuWnutvwv8oVLDSbA14_kns3WVlEInTyy2elvmH5lzQteb6zzRu3exkwE65_55TgJqdLO7RYYiPFliWk4ocszn9nn5ELv5uP2BQmqr9QET5vwgxR-0eshyVmcdM42jb39",
        "width": 4032
      },
      {
        "height": 4032,
        "html_attributions": [
          "<a href=\"https://maps.google.com/maps/contrib/100678816592586275978\">Jeremy Hsiao</a>"
        ],
        "photo_reference": "Aap_uECQynuD_EnSnbz8sJQ6-B6uR-j2tuu4Z1tuGUjq8xnxFDk-W8OdeLzWBX8suNKTCsPlkzTqC22BXf_hX33XclGPL4SS9xnPmHcMrLoUl0H_xHYevFvT17Hgw5DZpSyVmLvDvxzzJ1rsZTh55QwopmAty083a1r1ZIfL32iXh_q8FUas",
        "width": 3024
      }
    ],
    "place_id": "ChIJN1t_tDeuEmsRUsoyG83frY4",
    "plus_code": {
      "compound_code": "45MW+C8 Pyrmont NSW, Australia",
      "global_code": "4RRH45MW+C8"
    },
    "rating": 4,
    "reference": "ChIJN1t_tDeuEmsRUsoyG83frY4",
    "reviews": [
      {
        "author_name": "Luke Archibald",
        "author_url": "https://www.google.com/maps/contrib/113389359827989670652/reviews",
        "language": "en",
        "profile_photo_url": "https://lh3.googleusercontent.com/a-/AOh14GhGGmTmvtD34HiRgwHdXVJUTzVbxpsk5_JnNKM5MA=s128-c0x00000000-cc-rp-mo",
        "rating": 1,
        "relative_time_description": "a week ago",
        "text": "Called regarding paid advertising google pages to the top of its site of a scam furniture website misleading and taking peoples money without ever sending a product - explained the situation,  explained I'd spoken to an ombudsman regarding it.  Listed ticket numbers etc.\n\nThey left the advertisement running.",
        "time": 1652286798
      },
      {
        "author_name": "Tevita Taufoou",
        "author_url": "https://www.google.com/maps/contrib/105937236918123663309/reviews",
        "language": "en",
        "profile_photo_url": "https://lh3.googleusercontent.com/a/AATXAJwZANdRSSg96QeZG--6BazG5uv_BJMIvpZGqwSz=s128-c0x00000000-cc-rp-mo",
        "rating": 1,
        "relative_time_description": "6 months ago",
        "text": "I need help.  Google Australia is taking my money. Money I don't have any I am having trouble sorting this issue out",
        "time": 1637215605
      },
      {
        "author_name": "Jordy Baker",
        "author_url": "https://www.google.com/maps/contrib/102582237417399865640/reviews",
        "language": "en",
        "profile_photo_url": "https://lh3.googleusercontent.com/a/AATXAJwgg1tM4aVA4nJCMjlfJtHtFZuxF475Vb6tT74S=s128-c0x00000000-cc-rp-mo",
        "rating": 1,
        "relative_time_description": "4 months ago",
        "text": "I have literally never been here in my life, I am 17 and they are taking money I don't have for no reason.\n\nThis is not ok. I have rent to pay and my own expenses to deal with and now this.",
        "time": 1641389490
      },
      {
        "author_name": "Prem Rathod",
        "author_url": "https://www.google.com/maps/contrib/115981614018592114142/reviews",
        "language": "en",
        "profile_photo_url": "https://lh3.googleusercontent.com/a/AATXAJyEQpqs4YvPPzMPG2dnnRTFPC4jxJfn8YXnm2gz=s128-c0x00000000-cc-rp-mo",
        "rating": 1,
        "relative_time_description": "4 months ago",
        "text": "Terrible service. all reviews are fake and irrelevant. This is about reviewing google as business not the building/staff etc.",
        "time": 1640159655
      },
      {
        "author_name": "Husuni Hamza",
        "author_url": "https://www.google.com/maps/contrib/102167316656574288776/reviews",
        "language": "en",
        "profile_photo_url": "https://lh3.googleusercontent.com/a/AATXAJwRkyvoSlgd06ahkF9XI9D39o6Zc_Oycm5EKuRg=s128-c0x00000000-cc-rp-mo",
        "rating": 5,
        "relative_time_description": "7 months ago",
        "text": "Nice site. Please I want to work with you. Am Alhassan Haruna, from Ghana. Contact me +233553851616",
        "time": 1633197305
      }
    ],
    "types": [
      "point_of_interest",
      "establishment"
    ],
    "url": "https://maps.google.com/?cid=10281119596374313554",
    "user_ratings_total": 939,
    "utc_offset": 600,
    "vicinity": "48 Pirrama Road, Pyrmont",
    "website": "http://google.com/"
  },
  "status": "OK"
}
```


# Findplacefromtext

A Find Place request takes a text input and returns a place. The input can be any kind of Places text data, such as a name, address, or phone number. The request must be a string. A Find Place request using non-string data such as a lat/lng coordinate or plus code generates an error.

<div class="note">Note: If you omit the fields parameter from a Find Place request, only the place_id for the result will be returned.</div>


```java
CompletableFuture<M200OK22> findplacefromtextAsync(
    final String input,
    final String inputtype,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `input` | `String` | Query, Required | (Required) The text string on which to search, for example: "restaurant" or "123 Main Street". This must be a place name, address, or category of establishments. Any other types of input can generate errors<br>and are not guaranteed to return valid results. The Places API will return candidate matches based on this string and order the results based on their perceived relevance. |
| `inputtype` | `String` | Query, Required | (Required) The type of input. This can be one of either `textquery` or `phonenumber`. Phone numbers must be in international format (prefixed by a plus sign ("+"), followed by the country code, then the phone number itself). See [E.164 ITU recommendation](https://en.wikipedia.org/wiki/E.164) for more information. |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK22`](../../doc/models/m200-ok22.md)

## Example Usage

```java
String input = "<string>";
String inputtype = "<string>";
String accept = "application/json";

placesAPILegacyController.findplacefromtextAsync(input, inputtype, accept).thenAccept(result -> {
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
  "candidates": [
    {
      "formatted_address": "140 George St, The Rocks NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8599358,
          "lng": 151.2090295
        },
        "viewport": {
          "northeast": {
            "lat": -33.85824377010728,
            "lng": 151.2104386798927
          },
          "southwest": {
            "lat": -33.86094342989272,
            "lng": 151.2077390201073
          }
        }
      },
      "name": "Museum of Contemporary Art Australia",
      "opening_hours": {
        "open_now": false
      },
      "rating": 4.4
    }
  ],
  "status": "OK"
}
```


# Nearbysearch

A Nearby Search lets you search for places within a specified area. You can refine your search request by supplying keywords or specifying the type of place you are searching for.

```java
CompletableFuture<M200OK24> nearbysearchAsync(
    final String location,
    final String name,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `String` | Query, Required | (Required) The point around which to retrieve place information. This must be specified as `latitude,longitude`. |
| `name` | `String` | Query, Required | Equivalent to `keyword`. Values in this field are combined with values in the `keyword` field and passed as part of the same search string. |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK24`](../../doc/models/m200-ok24.md)

## Example Usage

```java
String location = "40.71,-74.01";
String name = "restaurants";
String accept = "application/json";

placesAPILegacyController.nearbysearchAsync(location, name, accept).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Textsearch

The Google Places API Text Search Service is a web service that returns information about a set of places based on a string — for example "pizza in New York" or "shoe stores near Ottawa" or "123 Main Street". The service responds with a list of places matching the text string and any location bias that has been set.

The service is especially useful for making [ambiguous address](https://developers.google.com/maps/documentation/geocoding/best-practices) queries in an automated system, and non-address components of the string may match businesses as well as addresses. Examples of ambiguous address queries are incomplete addresses, poorly formatted addresses, or a request that includes non-address components such as business names.

The search response will include a list of places. You can send a Place Details request for more information about any of the places in the response.

```java
CompletableFuture<M200OK26> textsearchAsync(
    final String query,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `String` | Query, Required | (Required) The text string on which to search, for example: "restaurant" or "123 Main Street". This must a place name, address, or category of establishments. Any other types<br>of input can generate errors and are not guaranteed to return valid results. The Google Places service will return candidate matches based on this string and order<br>the results based on their perceived relevance. |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK26`](../../doc/models/m200-ok26.md)

## Example Usage

```java
String query = "<string>";
String accept = "application/json";

placesAPILegacyController.textsearchAsync(query, accept).thenAccept(result -> {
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
  "html_attributions": [],
  "next_page_token": "Aap_uEAHsgFErpxZrytW1mgKsefD327VCf0OgNF9vpXPwTOG6AGhEZpGgMgofSzgCahevXhneCe9M9H24SOuE4ZcaE0ZR01gVykQZ6EoDnlWEQvXBXe6z0sgF5MQo7qBb6uD4VHKDLhgR59Lb86BzTHJzTzbm61OAPvyInZoaQxK8-oEf2PShZT7XRJKoF5nISbwvU_-RomwGDVi27oj0fToIyV-Vj2ftJw8ZUPbdGGCbcDolQyAwj11Dy2aaeK4SGwg2mO5Akxa7fCze2RJ0GCAvXXp7omTFDy_47OXsFgDPfzluc7mEb5VlzlIMZ0eWQ8VeNigtv-XZZG0f3HSo81Yeq3QhXedJ5oNE1XCwyMly3YVgw_h3amOzAOuDigF1pgFnfGyzxD8vr2bfbPTNvA9l7IJ8Q",
  "results": [
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "1 Macquarie St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8592041,
          "lng": 151.2132635
        },
        "viewport": {
          "northeast": {
            "lat": -33.85786707010728,
            "lng": 151.2147093298927
          },
          "southwest": {
            "lat": -33.86056672989272,
            "lng": 151.2120096701072
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Aria Restaurant Sydney",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 4032,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/112033760018394328606\">Dohyun Kim</a>"
          ],
          "photo_reference": "Aap_uED7B83PoQ1wNgzYcFZEOw1P2DqNjlaqiXxo-r4F_NaR27uV2OiIvijkI6RYyfiiHYo9UqjnZkRtZaNTk4C6Ickh3k3stsSvBU0KfLtFow-oRujSYYChYwiYhVyP27omLzQQjafhJ2N3LJbjcMxSePKXsQzYCqmOLWg0E9mSExMJ4aM",
          "width": 3024
        }
      ],
      "place_id": "ChIJdxxU1WeuEmsR11c4fswX-Io",
      "plus_code": {
        "compound_code": "46R7+88 Sydney, New South Wales, Australia",
        "global_code": "4RRH46R7+88"
      },
      "price_level": 4,
      "rating": 4.5,
      "reference": "ChIJdxxU1WeuEmsR11c4fswX-Io",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 1681
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "15 Bligh St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8651396,
          "lng": 151.2104533
        },
        "viewport": {
          "northeast": {
            "lat": -33.86384167010728,
            "lng": 151.2118993298927
          },
          "southwest": {
            "lat": -33.86654132989272,
            "lng": 151.2091996701073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Restaurant Hubert",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 683,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/113719639442868633401\">Ashley Hughes</a>"
          ],
          "photo_reference": "Aap_uEB41WOb_Nl8I8py4D6uXoLHzVYtFZZcucYdYAN1FtzXBnAu59xXrxk5tekoktAbklwmHeSFfdnTCWgHRZ1C5Azp9AMCP9GRGV1f2Z1-5kjsVgnYPiq82JoueSUdCSQJFabyL0cagtcGaFKetVi7DmUIHDQknEPCh_cpCbdOMw4Bkq5q",
          "width": 1024
        }
      ],
      "place_id": "ChIJF5-RdGquEmsR5rN_H74uSqQ",
      "plus_code": {
        "compound_code": "46M6+W5 Sydney, New South Wales, Australia",
        "global_code": "4RRH46M6+W5"
      },
      "price_level": 3,
      "rating": 4.6,
      "reference": "ChIJF5-RdGquEmsR5rN_H74uSqQ",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 2393
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "529 Kent St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8751241,
          "lng": 151.2049722
        },
        "viewport": {
          "northeast": {
            "lat": -33.87375712010727,
            "lng": 151.2065098798927
          },
          "southwest": {
            "lat": -33.87645677989271,
            "lng": 151.2038102201073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Tetsuya's Restaurant",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 1536,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/104244205094808346734\">A Google User</a>"
          ],
          "photo_reference": "Aap_uEABxcDNSMAz51CRsIr5ejvKYb61EQ94XxZTVO_mGdB8OcnoywPCx8f9e6xeAJjPzCcW_2ds6GfObP5l1gkq9lily-rVi5z2x2Ue7CvLwKyquIJnrF6offeY79I-jeiL153aXMNcunfpA2ERTkzl8SX9jSh7T5wZ49oSKL-0F8fh8kVF",
          "width": 2304
        }
      ],
      "place_id": "ChIJxXSgfDyuEmsR3X5VXGjBkFg",
      "plus_code": {
        "compound_code": "46F3+XX Sydney, New South Wales, Australia",
        "global_code": "4RRH46F3+XX"
      },
      "price_level": 4,
      "rating": 4.6,
      "reference": "ChIJxXSgfDyuEmsR3X5VXGjBkFg",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 1127
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "98 Clarence St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8679688,
          "lng": 151.2053027
        },
        "viewport": {
          "northeast": {
            "lat": -33.86662567010728,
            "lng": 151.2065763298927
          },
          "southwest": {
            "lat": -33.86932532989272,
            "lng": 151.2038766701073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Bistro Papillon",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 2880,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/115283784392961129380\">kate Kwak</a>"
          ],
          "photo_reference": "Aap_uEDTgSYN79L90iMhL-g9lZX-52myIvxBj82nYBA2MTVnSNbuqBwnDBkjHuiLHMG_0e4na2UxV8EpxZCHoisxLHRTFkr8ahDCVhgK9cxhnEgSjmqIPAQh7n23JqfHAzSp-2ksgg9FaK2NYNyAfhC_MtSFUXyVd0aNLdEsj95pWuFWlRyi",
          "width": 2160
        }
      ],
      "place_id": "ChIJywXDWT-uEmsRxyuZ0Inwi04",
      "plus_code": {
        "compound_code": "46J4+R4 Sydney, New South Wales, Australia",
        "global_code": "4RRH46J4+R4"
      },
      "price_level": 3,
      "rating": 4.5,
      "reference": "ChIJywXDWT-uEmsRxyuZ0Inwi04",
      "types": [
        "meal_takeaway",
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 498
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "Ground Floor, 199 George St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8616781,
          "lng": 151.2077174
        },
        "viewport": {
          "northeast": {
            "lat": -33.86039142010728,
            "lng": 151.2091855798927
          },
          "southwest": {
            "lat": -33.86309107989273,
            "lng": 151.2064859201073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Mode Kitchen & Bar",
      "opening_hours": {
        "open_now": true
      },
      "photos": [
        {
          "height": 1536,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/104492734984758109746\">Mode Kitchen &amp; Bar</a>"
          ],
          "photo_reference": "Aap_uECCCAhdFqO1rCWXBXK2Ub1UloT6k5-VfS_J3HSNB_Znw1gEd78ltmokAt_g5kBa2dKrVKt_ob4rSJBvrREXUykDzRWChaXHIacM8KJix6J97T2P2WrzEP5FpNRsnfim8f4biVSNKSwmXGX_ZynFSmgBQOgDt1iVpdZ0IZ1beSPLHPL3",
          "width": 2048
        }
      ],
      "place_id": "ChIJL2r6S0KuEmsRxzk0sfWZYnU",
      "plus_code": {
        "compound_code": "46Q5+83 Sydney, New South Wales, Australia",
        "global_code": "4RRH46Q5+83"
      },
      "price_level": 2,
      "rating": 4.4,
      "reference": "ChIJL2r6S0KuEmsRxzk0sfWZYnU",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 217
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "Colonial Mutual Life Building, Angel Pl, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8671138,
          "lng": 151.2083642
        },
        "viewport": {
          "northeast": {
            "lat": -33.86574872010727,
            "lng": 151.2097876798927
          },
          "southwest": {
            "lat": -33.86844837989272,
            "lng": 151.2070880201072
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Long Chim Sydney",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 4480,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/106160289014902493250\">Long Chim Sydney</a>"
          ],
          "photo_reference": "Aap_uECawW_4NulE_MO_wdqh5WwoX9oIMSVnhkjv73J87-xfYE0zYMeUX23RY3F45RPyREWucZeF5KY8Ty_Vir3uQ01EglcwQq_unavJ5wM1CUpLamMyuY4ifMisnNJcbDywnvlKUqcW8WfAD6fPIxeSKxVjsl6E9h9keqyy73DRRm3FuqMd",
          "width": 6720
        }
      ],
      "place_id": "ChIJ98SIQkCuEmsRQAStwDCAshw",
      "plus_code": {
        "compound_code": "46M5+58 Sydney, New South Wales, Australia",
        "global_code": "4RRH46M5+58"
      },
      "price_level": 3,
      "rating": 4.1,
      "reference": "ChIJ98SIQkCuEmsRQAStwDCAshw",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 1234
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "17-19 Alberta St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8777986,
          "lng": 151.2105307
        },
        "viewport": {
          "northeast": {
            "lat": -33.87646642010727,
            "lng": 151.2119536298927
          },
          "southwest": {
            "lat": -33.87916607989272,
            "lng": 151.2092539701073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Alberto's Lounge",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 4000,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/117499940191355312122\">Kreeson Naraidoo</a>"
          ],
          "photo_reference": "Aap_uEAKwkOCpQ5q8I0mLRMpDLfSe1E6g7umIx6QSy3GrWO-w6Yk533jOo0kCHi1LinjLzbFoSRxNcyvTk0RXj502jGe6VU__UOPjEB6GetV3Dpwgs_xR0Rb52wlx4BFMz8QbsIWOZNzF9Nutk_gLjCPKWk-A_eWjxmQerT7ZWG3OKhDkd_K",
          "width": 6000
        }
      ],
      "place_id": "ChIJU_xO9hOvEmsRERZv-itx524",
      "plus_code": {
        "compound_code": "46C6+V6 Sydney, New South Wales, Australia",
        "global_code": "4RRH46C6+V6"
      },
      "rating": 4.6,
      "reference": "ChIJU_xO9hOvEmsRERZv-itx524",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 548
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "25 Bligh St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8654401,
          "lng": 151.2101016
        },
        "viewport": {
          "northeast": {
            "lat": -33.86417187010728,
            "lng": 151.2115775298928
          },
          "southwest": {
            "lat": -33.86687152989273,
            "lng": 151.2088778701073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Chophouse Sydney",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 3550,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/106047480665428753229\">A Google User</a>"
          ],
          "photo_reference": "Aap_uEAWMbQLzK8Hf4k2UHZZ9bmXF6U8ghWjT4d3r6a3g6Jj0s4i3mDumwH49NWyAZe_gT6Dzmne8UoMPGYBSXDb8sKCUCGQRyMViMEWJCFDuT4Jvjwa_7JXsyj0_VEm9nmua4Sy39K9uk8ZQEUTMCqEIPlYzxRo3VXUm0KkM4TrPnJ8eDG9",
          "width": 5325
        }
      ],
      "place_id": "ChIJZ-VZ30GuEmsRwLVCmEo-B2I",
      "plus_code": {
        "compound_code": "46M6+R2 Sydney, New South Wales, Australia",
        "global_code": "4RRH46M6+R2"
      },
      "price_level": 3,
      "rating": 4.3,
      "reference": "ChIJZ-VZ30GuEmsRwLVCmEo-B2I",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 1174
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "46-52 Meagher St, Chippendale NSW 2008, Australia",
      "geometry": {
        "location": {
          "lat": -33.8874605,
          "lng": 151.2008331
        },
        "viewport": {
          "northeast": {
            "lat": -33.88617642010727,
            "lng": 151.2021869298927
          },
          "southwest": {
            "lat": -33.88887607989272,
            "lng": 151.1994872701073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Ester Restaurant",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 4032,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/105059859896721262581\">Angela Tong</a>"
          ],
          "photo_reference": "Aap_uEDAVR2ZbxrkwY2XIKsAO_K54A3sLZof-Cc8vjyqKVRXhwoOU8OkOpSG8dFFjJqD0EungtPoFuOAVmrZDA5sdUqgekvLTneFEWvQntR4zE0s8fuaVZf6nnl4FUnAalKWOQwEakMlAFT-PvqHzXaXfvuMJ69euepMNMJCWUCUz9HlzSuB",
          "width": 3024
        }
      ],
      "place_id": "ChIJ7WdhetixEmsRzIf7Q-q6ocY",
      "plus_code": {
        "compound_code": "4672+28 Chippendale, New South Wales, Australia",
        "global_code": "4RRH4672+28"
      },
      "price_level": 3,
      "rating": 4.5,
      "reference": "ChIJ7WdhetixEmsRzIf7Q-q6ocY",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 956
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "27 O'Connell St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8652017,
          "lng": 151.2088233
        },
        "viewport": {
          "northeast": {
            "lat": -33.86401937010727,
            "lng": 151.2103577298927
          },
          "southwest": {
            "lat": -33.86671902989272,
            "lng": 151.2076580701073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Bentley Restaurant + Bar",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 3024,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/110444118100375330898\">A Google User</a>"
          ],
          "photo_reference": "Aap_uEC2sk8YPyjk7yBwj6pWLHMjQea6HkLgzw2VTgxaU9GAR4Z7cKZ-XDixUWpcmtpyKPJzYoVlSv92kxGTOgkAGZEyDdXGJWT5RgLZRi_HOGVtWBrwYqD5IusdvQ4fBZj2j3yDOyM5Rw-fZpl-MiiSjhubuvR0Ra_x5PbDjVvYb5lgN_Yp",
          "width": 3024
        }
      ],
      "place_id": "ChIJybJExkGuEmsRmpbxj1gH_-U",
      "plus_code": {
        "compound_code": "46M5+WG Sydney, New South Wales, Australia",
        "global_code": "4RRH46M5+WG"
      },
      "price_level": 4,
      "rating": 4.3,
      "reference": "ChIJybJExkGuEmsRmpbxj1gH_-U",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 606
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "56 Pirrama Rd, Pyrmont NSW 2009, Australia",
      "geometry": {
        "location": {
          "lat": -33.8668159,
          "lng": 151.1973855
        },
        "viewport": {
          "northeast": {
            "lat": -33.86555562010727,
            "lng": 151.1990430798927
          },
          "southwest": {
            "lat": -33.86825527989272,
            "lng": 151.1963434201073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "LuMi Dining",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 3456,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/111354624612472023397\">Qing-Ling Tran</a>"
          ],
          "photo_reference": "Aap_uEBWfjS-8EN9i6bl8cflsqTawfHBVe2X7ZZ0BlJC0ri_MMEn-9k7oLhCq5gdozyhx-trWhl_FdrUdUPWerEW_MRa6eLD4cmLL1ZdF418ZtYSOnR3H1aIbmQpGNF7ltXrzaWVFI1MKYzJoat4WnyUyDUPPGx5dynj_rC4ufTTFTLqV2jb",
          "width": 4608
        }
      ],
      "place_id": "ChIJDZzo5DeuEmsRsi1wzrIp6HY",
      "plus_code": {
        "compound_code": "45MW+7X Pyrmont, New South Wales, Australia",
        "global_code": "4RRH45MW+7X"
      },
      "price_level": 4,
      "rating": 4.6,
      "reference": "ChIJDZzo5DeuEmsRsi1wzrIp6HY",
      "types": [
        "bar",
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 648
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "39 Lime St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.867806,
          "lng": 151.2017201
        },
        "viewport": {
          "northeast": {
            "lat": -33.86646482010728,
            "lng": 151.2031808298927
          },
          "southwest": {
            "lat": -33.86916447989272,
            "lng": 151.2004811701072
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "The Malaya",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 885,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/112797482079521405927\">The Malaya</a>"
          ],
          "photo_reference": "Aap_uEALKL4StbrRJxvVFBPP4bFq7exqB3GLs_qDheVF_MQD9mIq4XG2QeXc1WimxybYSkdl2sj1e9xXzR_ZTTaHC13faCQxY4t2BM2HMJ20sCZZoE2TKDRIwuQ4B7AxnMypKBTUXtkHTtsMJPI8nTIIKoa5b8rM9Pf3HnUacPUg0kKmlfqj",
          "width": 884
        }
      ],
      "place_id": "ChIJ4U8HhjiuEmsRyevJVTxWbFo",
      "plus_code": {
        "compound_code": "46J2+VM Sydney, New South Wales, Australia",
        "global_code": "4RRH46J2+VM"
      },
      "price_level": 3,
      "rating": 4.5,
      "reference": "ChIJ4U8HhjiuEmsRyevJVTxWbFo",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 1344
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "60 Carrington St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8668185,
          "lng": 151.2064637
        },
        "viewport": {
          "northeast": {
            "lat": -33.86546022010727,
            "lng": 151.2076971798927
          },
          "southwest": {
            "lat": -33.86815987989272,
            "lng": 151.2049975201073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Bopp & Tone",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 1179,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/103398240624630529212\">Md. Kurban Ali</a>"
          ],
          "photo_reference": "Aap_uEDb3R6906_imHTfBq-WvDVaUYWYletbwXZ_lk_pUmdZ6e_ldeX-kmVg470dN7kL0V7fmRlLwblKhEHpcwU9ryWE97boU0u021G9IybZSA7dzM07eUfMNbdBYAU9SJzUihkkKYHXRaGjUQah8hsQHRzoMe0fU6SUD5VJgdOiCfAg3jzA",
          "width": 1772
        }
      ],
      "place_id": "ChIJfTxskB6vEmsRXPSIwVlleUA",
      "plus_code": {
        "compound_code": "46M4+7H Sydney, New South Wales, Australia",
        "global_code": "4RRH46M4+7H"
      },
      "price_level": 1,
      "rating": 4.7,
      "reference": "ChIJfTxskB6vEmsRXPSIwVlleUA",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 689
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "17 Bligh St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8653056,
          "lng": 151.2103593
        },
        "viewport": {
          "northeast": {
            "lat": -33.86401087010728,
            "lng": 151.2117942798927
          },
          "southwest": {
            "lat": -33.86671052989272,
            "lng": 151.2090946201073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Balcón by Tapavino",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 2359,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/116762976445257331541\">A Google User</a>"
          ],
          "photo_reference": "Aap_uECptqTTZFSmP9ZQ6gZpwBUHd1oPYdpYimtZu0hPlQYsy2dwEirrOnIvzj-bytjVTXPps_462XYekZHVXtXcd68S4HVKcxGOODVskziJFnxqP-gR7ToqWHusnfVmzjeEip_ofrJwIRC9rIeQNfdDdY5bR3EHHg-RBifLT78Hgy_9AmDR",
          "width": 4192
        }
      ],
      "place_id": "ChIJTxj0dGquEmsR-6tLuaGJl_M",
      "plus_code": {
        "compound_code": "46M6+V4 Sydney, New South Wales, Australia",
        "global_code": "4RRH46M6+V4"
      },
      "price_level": 3,
      "rating": 4.4,
      "reference": "ChIJTxj0dGquEmsR-6tLuaGJl_M",
      "types": [
        "bar",
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 615
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "Shop 100/412/414 George St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8694151,
          "lng": 151.2071166
        },
        "viewport": {
          "northeast": {
            "lat": -33.86806547010728,
            "lng": 151.2084946798927
          },
          "southwest": {
            "lat": -33.87076512989272,
            "lng": 151.2057950201073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "The Restaurant Pendolino",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 1365,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/115568244243208638832\">The Restaurant Pendolino</a>"
          ],
          "photo_reference": "Aap_uEDQIyh5y5AoYrcKQewc9VRhruEl5uP9RoCAvSNblDjgl4_noqxRu533JpHJ05JsHmFFGBstVK6VI3liXUT25hItj4XPWmgt82fAWtho-Ug0Y9L7csf2i2xdb28SK4NsyqHA4Vf-J6o2jxPDRu-UM_lPP_wrkCzHdl4owDtXSFB0Yv4T",
          "width": 2048
        }
      ],
      "place_id": "ChIJL1zhdD-uEmsRgDPXKOx1JyU",
      "plus_code": {
        "compound_code": "46J4+6R Sydney, New South Wales, Australia",
        "global_code": "4RRH46J4+6R"
      },
      "price_level": 3,
      "rating": 4.6,
      "reference": "ChIJL1zhdD-uEmsRgDPXKOx1JyU",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 505
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "4 Ash St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8669418,
          "lng": 151.2075261
        },
        "viewport": {
          "northeast": {
            "lat": -33.86557222010728,
            "lng": 151.2089249298927
          },
          "southwest": {
            "lat": -33.86827187989272,
            "lng": 151.2062252701072
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Mercado",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 3183,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/108000506056576855925\">Mercado</a>"
          ],
          "photo_reference": "Aap_uEA5WUv48wnMuPFig77wsLUcSSckmhgYcvkn3U0C6_VusopaQQYWMpWpi8r_mbwxDST8Y3eKHeqzSOTOy-6Xals5vXGxKM9QG8QloLN9zlk5FpfjCmRiXWFj2hGh5RTXumuBoq2WY5HmKgLXVK3Wa-59thWtv1o6bLJawqM1dad3rPIn",
          "width": 4774
        }
      ],
      "place_id": "ChIJCXaGXkCuEmsR_O_xTuWrmT8",
      "plus_code": {
        "compound_code": "46M5+62 Sydney, New South Wales, Australia",
        "global_code": "4RRH46M5+62"
      },
      "price_level": 3,
      "rating": 4.4,
      "reference": "ChIJCXaGXkCuEmsR_O_xTuWrmT8",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 572
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "1 Angel Pl, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8670308,
          "lng": 151.208067
        },
        "viewport": {
          "northeast": {
            "lat": -33.86563237010727,
            "lng": 151.2094688798927
          },
          "southwest": {
            "lat": -33.86833202989272,
            "lng": 151.2067692201073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Ragazzi Wine and Pasta",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 1000,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/105392127649390940296\">A Google User</a>"
          ],
          "photo_reference": "Aap_uEDfY4kMWk39O1mGg8-nYtl970y3-sr7ex3F5EUu9aL-FL5MGigK4uWf45YFO1a2rF3uaUQ2VTT9W5GjpaTlljko5Brrm5h3XOkS5uPvuYba_mK_K_mx0Byz2WbXh9-7r9jlz075DJMiG7rs42aw26bwffF4aYZpBoQfxipXEMc4_92i",
          "width": 1500
        }
      ],
      "place_id": "ChIJTRnbxc6vEmsRnUOl_URYSvs",
      "plus_code": {
        "compound_code": "46M5+56 Sydney, New South Wales, Australia",
        "global_code": "4RRH46M5+56"
      },
      "rating": 4.4,
      "reference": "ChIJTRnbxc6vEmsRnUOl_URYSvs",
      "types": [
        "restaurant",
        "bar",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 433
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "5 Kensington St, Chippendale NSW 2008, Australia",
      "geometry": {
        "location": {
          "lat": -33.8848073,
          "lng": 151.2015895
        },
        "viewport": {
          "northeast": {
            "lat": -33.88340327010728,
            "lng": 151.2029597798927
          },
          "southwest": {
            "lat": -33.88610292989272,
            "lng": 151.2002601201073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Automata Restaurant",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 3024,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/106155344778912457393\">IS L</a>"
          ],
          "photo_reference": "Aap_uEDo7q_kvvgqOXdvRb0Uu2Fa3V_UYYFeBq7V9xTwn4353OI9jzFxrCoJk63NUbUZPd4BFbK0dPXNjBZ_-5f9b-8Dh6IKkgW0ynExs4rsfjA5YxqkYKc2WKCAElKKrR8N7G0PfV-y4CqdYc9syC3bzC571VFna2ZUudx_ljlrHXL4jnOW",
          "width": 4032
        }
      ],
      "place_id": "ChIJhfcGASeuEmsRmj19JwYiqUo",
      "plus_code": {
        "compound_code": "4682+3J Chippendale, New South Wales, Australia",
        "global_code": "4RRH4682+3J"
      },
      "price_level": 3,
      "rating": 4.4,
      "reference": "ChIJhfcGASeuEmsRmj19JwYiqUo",
      "types": [
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 474
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "Bennelong Point, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8567498,
          "lng": 151.2152535
        },
        "viewport": {
          "northeast": {
            "lat": -33.85569109999999,
            "lng": 151.21607855
          },
          "southwest": {
            "lat": -33.8599259,
            "lng": 151.21277835
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Bennelong",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 3840,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/112111459665476218482\">A Google User</a>"
          ],
          "photo_reference": "Aap_uEDHg9QjKCjtzVDOOJtqOEHSp2iQ8rykuMNdHDFuviyfbJP9XfxM6x2TdxZYuu4kfSrn79o5DroGRG6NQR5pa3OVlFBVVfD88uUKBlhxnOlq4GqRbgk8W1xT0TxL7fjlKPPqa3hA0ZrweoOknLRDxv8zCKpPZu0gdlJfoKAG_VAnbUv-",
          "width": 5760
        }
      ],
      "place_id": "ChIJQcmNYGauEmsR84D5HAJJUhw",
      "plus_code": {
        "compound_code": "46V8+84 Sydney, New South Wales, Australia",
        "global_code": "4RRH46V8+84"
      },
      "price_level": 4,
      "rating": 4.5,
      "reference": "ChIJQcmNYGauEmsR84D5HAJJUhw",
      "types": [
        "bar",
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 1230
    },
    {
      "business_status": "OPERATIONAL",
      "formatted_address": "123 Clarence St, Sydney NSW 2000, Australia",
      "geometry": {
        "location": {
          "lat": -33.8671505,
          "lng": 151.2049296
        },
        "viewport": {
          "northeast": {
            "lat": -33.86582657010727,
            "lng": 151.2063577298927
          },
          "southwest": {
            "lat": -33.86852622989272,
            "lng": 151.2036580701073
          }
        }
      },
      "icon": "https://maps.gstatic.com/mapfiles/place_api/icons/v1/png_71/restaurant-71.png",
      "icon_background_color": "#FF9E67",
      "icon_mask_base_uri": "https://maps.gstatic.com/mapfiles/place_api/icons/v2/restaurant_pinlet",
      "name": "Machiavelli",
      "opening_hours": {
        "open_now": false
      },
      "photos": [
        {
          "height": 605,
          "html_attributions": [
            "<a href=\"https://maps.google.com/maps/contrib/110393729963013157229\">Nikhil Kuchroo</a>"
          ],
          "photo_reference": "Aap_uEBKwIZhaQQgPdMT72V5LBm4ELL7a9SZOtIObjmvn_mYzY1fFq3lIHrzg8NRas-h4fhWdNfC8QC4qVrPUP6VpnIRheN9jdBteNRjWiFRyCSQFEDsW2JUU3h4kCTnf90Uw0KcWyXPACm9ZXq1Wp-m2Dkx4AbSYpo17chLhDCQlLBmSDjP",
          "width": 1280
        }
      ],
      "place_id": "ChIJgVcAr0CuEmsRJjJm03tgFtE",
      "plus_code": {
        "compound_code": "46M3+4X Sydney, New South Wales, Australia",
        "global_code": "4RRH46M3+4X"
      },
      "price_level": 3,
      "rating": 4.5,
      "reference": "ChIJgVcAr0CuEmsRJjJm03tgFtE",
      "types": [
        "meal_takeaway",
        "restaurant",
        "point_of_interest",
        "food",
        "establishment"
      ],
      "user_ratings_total": 529
    }
  ],
  "status": "OK"
}
```


# Placephoto

The Place Photo service, part of the Places API, is a read- only API that allows you to add high quality photographic content to your application. The Place Photo service gives you access to the millions of photos stored in the Places database. When you get place information using a Place Details request, photo references will be returned for relevant photographic content. Find Place, Nearby Search, and Text Search requests also return a single photo reference per place, when relevant. Using the Photo service you can then access the referenced photos and resize the image to the optimal size for your application.

Photos returned by the Photo service are sourced from a variety of locations, including business owners and user contributed photos. In most cases, these photos can be used without attribution, or will have the required attribution included as a part of the image. However, if the returned photo element includes a value in the html_attributions field, you will have to include the additional attribution in your application wherever you display the image.

```java
CompletableFuture<DynamicResponse> placephotoAsync(
    final String photoReference,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `photoReference` | `String` | Query, Required | (Required) A string identifier that uniquely identifies a photo. Photo references are returned from either a Place Search or Place Details request. |
| `accept` | `String` | Header, Required | - |

## Response Type

`DynamicResponse`

## Example Usage

```java
String photoReference = "<string>";
String accept = "image/*";

placesAPILegacyController.placephotoAsync(photoReference, accept).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

