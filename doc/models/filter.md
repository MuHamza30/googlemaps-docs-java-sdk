
# Filter

## Structure

`Filter`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LocationFilter` | `Object` | Required | - | Object getLocationFilter() | setLocationFilter(Object locationFilter) |
| `TypeFilter` | `Object` | Required | - | Object getTypeFilter() | setTypeFilter(Object typeFilter) |
| `OperatingStatus` | `List<String>` | Required | - | List<String> getOperatingStatus() | setOperatingStatus(List<String> operatingStatus) |
| `PriceLevels` | `List<String>` | Required | - | List<String> getPriceLevels() | setPriceLevels(List<String> priceLevels) |
| `RatingFilter` | `Object` | Required | - | Object getRatingFilter() | setRatingFilter(Object ratingFilter) |

## Example (as JSON)

```json
{
  "locationFilter": {},
  "typeFilter": {},
  "operatingStatus": [],
  "priceLevels": [],
  "ratingFilter": {}
}
```

