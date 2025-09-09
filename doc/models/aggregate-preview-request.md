
# Aggregate Preview Request

## Structure

`AggregatePreviewRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Insights` | `List<String>` | Required | - | List<String> getInsights() | setInsights(List<String> insights) |
| `Filter` | [`Filter`](../../doc/models/filter.md) | Required | - | Filter getFilter() | setFilter(Filter filter) |

## Example (as JSON)

```json
{
  "insights": [
    "INSIGHT_COUNT",
    "INSIGHT_PLACES"
  ],
  "filter": {
    "locationFilter": {},
    "typeFilter": {},
    "operatingStatus": [],
    "priceLevels": [],
    "ratingFilter": {}
  }
}
```

