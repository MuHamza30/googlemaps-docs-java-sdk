# Autocomplete

The Place Autocomplete service is a web service that returns place predictions in response to an HTTP request. The request specifies a textual search string and optional geographic bounds. The service can be used to provide autocomplete functionality for text-based geographic searches, by returning places such as businesses, addresses and points of interest as a user types.

```java
AutocompleteController autocompleteController = client.getAutocompleteController();
```

## Class Name

`AutocompleteController`

## Methods

* [Queryautocomplete](../../doc/controllers/autocomplete.md#queryautocomplete)
* [Autocomplete](../../doc/controllers/autocomplete.md#autocomplete)


# Queryautocomplete

The Query Autocomplete service can be used to provide a query prediction for text-based geographic searches, by returning suggested queries as you type.

The Query Autocomplete service allows you to add on-the-fly geographic query predictions to your application. Instead of searching for a specific location, a user can type in a categorical search, such as "pizza near New York" and the service responds with a list of suggested queries matching the string. As the Query Autocomplete service can match on both full words and substrings, applications can send queries as the user types to provide on-the-fly predictions.

```java
CompletableFuture<M200OK16> queryautocompleteAsync(
    final String input,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `input` | `String` | Query, Required | (Required) The text string on which to search. The Place Autocomplete service will return candidate matches based on this string and order results based on their perceived relevance. |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK16`](../../doc/models/m200-ok16.md)

## Example Usage

```java
String input = "<string>";
String accept = "application/json";

autocompleteController.queryautocompleteAsync(input, accept).thenAccept(result -> {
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
  "predictions": [
    {
      "description": "pizza near Paris, France",
      "matched_substrings": [
        {
          "length": 5,
          "offset": 0
        },
        {
          "length": 3,
          "offset": 11
        }
      ],
      "structured_formatting": {
        "main_text": "pizza",
        "main_text_matched_substrings": [
          {
            "length": 5,
            "offset": 0
          }
        ],
        "secondary_text": "near Paris, France",
        "secondary_text_matched_substrings": [
          {
            "length": 3,
            "offset": 5
          }
        ]
      },
      "terms": [
        {
          "offset": 0,
          "value": "pizza"
        },
        {
          "offset": 6,
          "value": "near"
        },
        {
          "offset": 11,
          "value": "Paris"
        },
        {
          "offset": 18,
          "value": "France"
        }
      ]
    },
    {
      "description": "pizza near Pari Chowk, NRI City, Omega II, Noida, Uttar Pradesh, India",
      "matched_substrings": [
        {
          "length": 5,
          "offset": 0
        },
        {
          "length": 3,
          "offset": 11
        }
      ],
      "structured_formatting": {
        "main_text": "pizza",
        "main_text_matched_substrings": [
          {
            "length": 5,
            "offset": 0
          }
        ],
        "secondary_text": "near Pari Chowk, NRI City, Omega II, Noida, Uttar Pradesh, India",
        "secondary_text_matched_substrings": [
          {
            "length": 3,
            "offset": 5
          }
        ]
      },
      "terms": [
        {
          "offset": 0,
          "value": "pizza"
        },
        {
          "offset": 6,
          "value": "near"
        },
        {
          "offset": 11,
          "value": "Pari Chowk"
        },
        {
          "offset": 23,
          "value": "NRI City"
        },
        {
          "offset": 33,
          "value": "Omega II"
        },
        {
          "offset": 43,
          "value": "Noida"
        },
        {
          "offset": 50,
          "value": "Uttar Pradesh"
        },
        {
          "offset": 65,
          "value": "India"
        }
      ]
    },
    {
      "description": "pizza near Disneyland Park, Disneyland Drive, Anaheim, CA, USA",
      "matched_substrings": [
        {
          "length": 5,
          "offset": 0
        },
        {
          "length": 3,
          "offset": 22
        }
      ],
      "structured_formatting": {
        "main_text": "pizza",
        "main_text_matched_substrings": [
          {
            "length": 5,
            "offset": 0
          }
        ],
        "secondary_text": "near Disneyland Park, Disneyland Drive, Anaheim, CA, USA",
        "secondary_text_matched_substrings": [
          {
            "length": 3,
            "offset": 16
          }
        ]
      },
      "terms": [
        {
          "offset": 0,
          "value": "pizza"
        },
        {
          "offset": 6,
          "value": "near"
        },
        {
          "offset": 11,
          "value": "Disneyland Park"
        },
        {
          "offset": 28,
          "value": "Disneyland Drive"
        },
        {
          "offset": 46,
          "value": "Anaheim"
        },
        {
          "offset": 55,
          "value": "CA"
        },
        {
          "offset": 59,
          "value": "USA"
        }
      ]
    },
    {
      "description": "pizza near Cathédrale Notre-Dame de Paris, Parvis Notre-Dame - place Jean-Paul-II, Paris, France",
      "matched_substrings": [
        {
          "length": 5,
          "offset": 0
        },
        {
          "length": 3,
          "offset": 36
        }
      ],
      "structured_formatting": {
        "main_text": "pizza",
        "main_text_matched_substrings": [
          {
            "length": 5,
            "offset": 0
          }
        ],
        "secondary_text": "near Cathédrale Notre-Dame de Paris, Parvis Notre-Dame - place Jean-Paul-II, Paris, France",
        "secondary_text_matched_substrings": [
          {
            "length": 3,
            "offset": 30
          }
        ]
      },
      "terms": [
        {
          "offset": 0,
          "value": "pizza"
        },
        {
          "offset": 6,
          "value": "near"
        },
        {
          "offset": 11,
          "value": "Cathédrale Notre-Dame de Paris"
        },
        {
          "offset": 43,
          "value": "Parvis Notre-Dame - place Jean-Paul-II"
        },
        {
          "offset": 83,
          "value": "Paris"
        },
        {
          "offset": 90,
          "value": "France"
        }
      ]
    },
    {
      "description": "pizza near Paris Beauvais Airport, Route de l'Aéroport, Tillé, France",
      "matched_substrings": [
        {
          "length": 5,
          "offset": 0
        },
        {
          "length": 3,
          "offset": 11
        }
      ],
      "structured_formatting": {
        "main_text": "pizza",
        "main_text_matched_substrings": [
          {
            "length": 5,
            "offset": 0
          }
        ],
        "secondary_text": "near Paris Beauvais Airport, Route de l'Aéroport, Tillé, France",
        "secondary_text_matched_substrings": [
          {
            "length": 3,
            "offset": 5
          }
        ]
      },
      "terms": [
        {
          "offset": 0,
          "value": "pizza"
        },
        {
          "offset": 6,
          "value": "near"
        },
        {
          "offset": 11,
          "value": "Paris Beauvais Airport"
        },
        {
          "offset": 35,
          "value": "Route de l'Aéroport"
        },
        {
          "offset": 56,
          "value": "Tillé"
        },
        {
          "offset": 63,
          "value": "France"
        }
      ]
    }
  ],
  "status": "OK"
}
```


# Autocomplete

The Place Autocomplete service is a web service that returns place predictions in response to an HTTP request. The request specifies a textual search string and optional geographic bounds. The service can be used to provide autocomplete functionality for text-based geographic searches, by returning places such as businesses, addresses and points of interest as a user types.

<div class="note">Note: You can use Place Autocomplete even without a map. If you do show a map, it must be a Google map. When you display predictions from the Place Autocomplete service without a map, you must include the ['Powered by Google'](https://developers.google.com/maps/documentation/places/web-service/policies#logo_requirementshttps://developers.google.com/maps/documentation/places/web-service/policies#logo_requirements) logo.</div>
The Place Autocomplete service can match on full words and substrings, resolving place names, addresses, and plus codes. Applications can therefore send queries as the user types, to provide on-the-fly place predictions.

The returned predictions are designed to be presented to the user to aid them in selecting the desired place. You can send a [Place Details](https://developers.google.com/maps/documentation/places/web-service/details#PlaceDetailsRequests) request for more information about any of the places which are returned.

```java
CompletableFuture<M200OK18> autocompleteAsync(
    final String input,
    final String accept)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `input` | `String` | Query, Required | (Required) The text string on which to search. The Place Autocomplete service will return candidate matches based on this string and order results based on their perceived relevance. |
| `accept` | `String` | Header, Required | - |

## Response Type

[`M200OK18`](../../doc/models/m200-ok18.md)

## Example Usage

```java
String input = "<string>";
String accept = "application/json";

autocompleteController.autocompleteAsync(input, accept).thenAccept(result -> {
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
  "predictions": [
    {
      "description": "Paris, France",
      "matched_substrings": [
        {
          "length": 5,
          "offset": 0
        }
      ],
      "place_id": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
      "reference": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
      "structured_formatting": {
        "main_text": "Paris",
        "main_text_matched_substrings": [
          {
            "length": 5,
            "offset": 0
          }
        ],
        "secondary_text": "France"
      },
      "terms": [
        {
          "offset": 0,
          "value": "Paris"
        },
        {
          "offset": 7,
          "value": "France"
        }
      ],
      "types": [
        "locality",
        "political",
        "geocode"
      ]
    },
    {
      "description": "Paris, TX, USA",
      "matched_substrings": [
        {
          "length": 5,
          "offset": 0
        }
      ],
      "place_id": "ChIJmysnFgZYSoYRSfPTL2YJuck",
      "reference": "ChIJmysnFgZYSoYRSfPTL2YJuck",
      "structured_formatting": {
        "main_text": "Paris",
        "main_text_matched_substrings": [
          {
            "length": 5,
            "offset": 0
          }
        ],
        "secondary_text": "TX, USA"
      },
      "terms": [
        {
          "offset": 0,
          "value": "Paris"
        },
        {
          "offset": 7,
          "value": "TX"
        },
        {
          "offset": 11,
          "value": "USA"
        }
      ],
      "types": [
        "locality",
        "political",
        "geocode"
      ]
    },
    {
      "description": "Paris, TN, USA",
      "matched_substrings": [
        {
          "length": 5,
          "offset": 0
        }
      ],
      "place_id": "ChIJ4zHP-Sije4gRBDEsVxunOWg",
      "reference": "ChIJ4zHP-Sije4gRBDEsVxunOWg",
      "structured_formatting": {
        "main_text": "Paris",
        "main_text_matched_substrings": [
          {
            "length": 5,
            "offset": 0
          }
        ],
        "secondary_text": "TN, USA"
      },
      "terms": [
        {
          "offset": 0,
          "value": "Paris"
        },
        {
          "offset": 7,
          "value": "TN"
        },
        {
          "offset": 11,
          "value": "USA"
        }
      ],
      "types": [
        "locality",
        "political",
        "geocode"
      ]
    },
    {
      "description": "Paris, Brant, ON, Canada",
      "matched_substrings": [
        {
          "length": 5,
          "offset": 0
        }
      ],
      "place_id": "ChIJsamfQbVtLIgR-X18G75Hyi0",
      "reference": "ChIJsamfQbVtLIgR-X18G75Hyi0",
      "structured_formatting": {
        "main_text": "Paris",
        "main_text_matched_substrings": [
          {
            "length": 5,
            "offset": 0
          }
        ],
        "secondary_text": "Brant, ON, Canada"
      },
      "terms": [
        {
          "offset": 0,
          "value": "Paris"
        },
        {
          "offset": 7,
          "value": "Brant"
        },
        {
          "offset": 14,
          "value": "ON"
        },
        {
          "offset": 18,
          "value": "Canada"
        }
      ],
      "types": [
        "neighborhood",
        "political",
        "geocode"
      ]
    },
    {
      "description": "Paris, KY, USA",
      "matched_substrings": [
        {
          "length": 5,
          "offset": 0
        }
      ],
      "place_id": "ChIJsU7_xMfKQ4gReI89RJn0-RQ",
      "reference": "ChIJsU7_xMfKQ4gReI89RJn0-RQ",
      "structured_formatting": {
        "main_text": "Paris",
        "main_text_matched_substrings": [
          {
            "length": 5,
            "offset": 0
          }
        ],
        "secondary_text": "KY, USA"
      },
      "terms": [
        {
          "offset": 0,
          "value": "Paris"
        },
        {
          "offset": 7,
          "value": "KY"
        },
        {
          "offset": 11,
          "value": "USA"
        }
      ],
      "types": [
        "locality",
        "political",
        "geocode"
      ]
    }
  ],
  "status": "OK"
}
```

