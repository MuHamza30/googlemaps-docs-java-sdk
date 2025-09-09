
# Usps Data

## Structure

`UspsData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StandardizedAddress` | [`StandardizedAddress`](../../doc/models/standardized-address.md) | Required | - | StandardizedAddress getStandardizedAddress() | setStandardizedAddress(StandardizedAddress standardizedAddress) |
| `DeliveryPointCode` | `String` | Required | - | String getDeliveryPointCode() | setDeliveryPointCode(String deliveryPointCode) |
| `DeliveryPointCheckDigit` | `String` | Required | - | String getDeliveryPointCheckDigit() | setDeliveryPointCheckDigit(String deliveryPointCheckDigit) |
| `DpvConfirmation` | `String` | Required | - | String getDpvConfirmation() | setDpvConfirmation(String dpvConfirmation) |
| `DpvFootnote` | `String` | Required | - | String getDpvFootnote() | setDpvFootnote(String dpvFootnote) |
| `DpvCmra` | `String` | Required | - | String getDpvCmra() | setDpvCmra(String dpvCmra) |
| `DpvVacant` | `String` | Required | - | String getDpvVacant() | setDpvVacant(String dpvVacant) |
| `DpvNoStat` | `String` | Required | - | String getDpvNoStat() | setDpvNoStat(String dpvNoStat) |
| `CarrierRouteIndicator` | `String` | Required | - | String getCarrierRouteIndicator() | setCarrierRouteIndicator(String carrierRouteIndicator) |
| `PostOfficeCity` | `String` | Required | - | String getPostOfficeCity() | setPostOfficeCity(String postOfficeCity) |
| `PostOfficeState` | `String` | Required | - | String getPostOfficeState() | setPostOfficeState(String postOfficeState) |
| `FipsCountyCode` | `String` | Required | - | String getFipsCountyCode() | setFipsCountyCode(String fipsCountyCode) |
| `County` | `String` | Required | - | String getCounty() | setCounty(String county) |
| `ElotNumber` | `String` | Required | - | String getElotNumber() | setElotNumber(String elotNumber) |
| `ElotFlag` | `String` | Required | - | String getElotFlag() | setElotFlag(String elotFlag) |
| `AddressRecordType` | `String` | Required | - | String getAddressRecordType() | setAddressRecordType(String addressRecordType) |
| `DpvNoStatReasonCode` | `int` | Required | - | int getDpvNoStatReasonCode() | setDpvNoStatReasonCode(int dpvNoStatReasonCode) |
| `DpvDrop` | `String` | Required | - | String getDpvDrop() | setDpvDrop(String dpvDrop) |
| `DpvThrowback` | `String` | Required | - | String getDpvThrowback() | setDpvThrowback(String dpvThrowback) |
| `DpvNonDeliveryDays` | `String` | Required | - | String getDpvNonDeliveryDays() | setDpvNonDeliveryDays(String dpvNonDeliveryDays) |
| `DpvNoSecureLocation` | `String` | Required | - | String getDpvNoSecureLocation() | setDpvNoSecureLocation(String dpvNoSecureLocation) |
| `DpvPbsa` | `String` | Required | - | String getDpvPbsa() | setDpvPbsa(String dpvPbsa) |
| `DpvDoorNotAccessible` | `String` | Required | - | String getDpvDoorNotAccessible() | setDpvDoorNotAccessible(String dpvDoorNotAccessible) |
| `DpvEnhancedDeliveryCode` | `String` | Required | - | String getDpvEnhancedDeliveryCode() | setDpvEnhancedDeliveryCode(String dpvEnhancedDeliveryCode) |

## Example (as JSON)

```json
{
  "standardizedAddress": {
    "firstAddressLine": "1600 AMPHITHEATRE PKWY",
    "cityStateZipAddressLine": "MOUNTAIN VIEW CA 94043-1351",
    "city": "MOUNTAIN VIEW",
    "state": "CA",
    "zipCode": "94043",
    "zipCodeExtension": "1351"
  },
  "deliveryPointCode": "00",
  "deliveryPointCheckDigit": "0",
  "dpvConfirmation": "Y",
  "dpvFootnote": "AABB",
  "dpvCmra": "N",
  "dpvVacant": "N",
  "dpvNoStat": "Y",
  "carrierRouteIndicator": "D",
  "postOfficeCity": "MOUNTAIN VIEW",
  "postOfficeState": "CA",
  "fipsCountyCode": "085",
  "county": "SANTA CLARA",
  "elotNumber": "0103",
  "elotFlag": "A",
  "addressRecordType": "S",
  "dpvNoStatReasonCode": 5,
  "dpvDrop": "N",
  "dpvThrowback": "N",
  "dpvNonDeliveryDays": "N",
  "dpvNoSecureLocation": "N",
  "dpvPbsa": "N",
  "dpvDoorNotAccessible": "N",
  "dpvEnhancedDeliveryCode": "Y"
}
```

