
# Parking Options

## Structure

`ParkingOptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FreeParkingLot` | `boolean` | Required | - | boolean getFreeParkingLot() | setFreeParkingLot(boolean freeParkingLot) |
| `PaidParkingLot` | `boolean` | Required | - | boolean getPaidParkingLot() | setPaidParkingLot(boolean paidParkingLot) |
| `FreeStreetParking` | `boolean` | Required | - | boolean getFreeStreetParking() | setFreeStreetParking(boolean freeStreetParking) |
| `PaidStreetParking` | `boolean` | Required | - | boolean getPaidStreetParking() | setPaidStreetParking(boolean paidStreetParking) |
| `ValetParking` | `boolean` | Required | - | boolean getValetParking() | setValetParking(boolean valetParking) |
| `FreeGarageParking` | `boolean` | Required | - | boolean getFreeGarageParking() | setFreeGarageParking(boolean freeGarageParking) |
| `PaidGarageParking` | `boolean` | Required | - | boolean getPaidGarageParking() | setPaidGarageParking(boolean paidGarageParking) |

## Example (as JSON)

```json
{
  "freeParkingLot": false,
  "paidParkingLot": false,
  "freeStreetParking": false,
  "paidStreetParking": false,
  "valetParking": false,
  "freeGarageParking": false,
  "paidGarageParking": true
}
```

