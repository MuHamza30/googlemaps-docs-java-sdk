
# Localized Values 1

## Structure

`LocalizedValues1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Distance` | [`SecondaryText`](../../doc/models/secondary-text.md) | Required | - | SecondaryText getDistance() | setDistance(SecondaryText distance) |
| `Duration` | [`SecondaryText`](../../doc/models/secondary-text.md) | Required | - | SecondaryText getDuration() | setDuration(SecondaryText duration) |
| `StaticDuration` | [`SecondaryText`](../../doc/models/secondary-text.md) | Required | - | SecondaryText getStaticDuration() | setStaticDuration(SecondaryText staticDuration) |

## Example (as JSON)

```json
{
  "distance": {
    "text": "225 mi"
  },
  "duration": {
    "text": "3 hours 54 mins"
  },
  "staticDuration": {
    "text": "3 hours 54 mins"
  }
}
```

