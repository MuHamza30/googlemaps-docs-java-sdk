
# Solar Potential

## Structure

`SolarPotential`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MaxArrayPanelsCount` | `int` | Required | - | int getMaxArrayPanelsCount() | setMaxArrayPanelsCount(int maxArrayPanelsCount) |
| `MaxArrayAreaMeters2` | `double` | Required | - | double getMaxArrayAreaMeters2() | setMaxArrayAreaMeters2(double maxArrayAreaMeters2) |
| `MaxSunshineHoursPerYear` | `double` | Required | - | double getMaxSunshineHoursPerYear() | setMaxSunshineHoursPerYear(double maxSunshineHoursPerYear) |
| `CarbonOffsetFactorKgPerMwh` | `double` | Required | - | double getCarbonOffsetFactorKgPerMwh() | setCarbonOffsetFactorKgPerMwh(double carbonOffsetFactorKgPerMwh) |
| `WholeRoofStats` | [`WholeRoofStats`](../../doc/models/whole-roof-stats.md) | Required | - | WholeRoofStats getWholeRoofStats() | setWholeRoofStats(WholeRoofStats wholeRoofStats) |
| `RoofSegmentStats` | [`List<RoofSegmentStat>`](../../doc/models/roof-segment-stat.md) | Required | - | List<RoofSegmentStat> getRoofSegmentStats() | setRoofSegmentStats(List<RoofSegmentStat> roofSegmentStats) |
| `SolarPanelConfigs` | [`List<SolarPanelConfig>`](../../doc/models/solar-panel-config.md) | Required | - | List<SolarPanelConfig> getSolarPanelConfigs() | setSolarPanelConfigs(List<SolarPanelConfig> solarPanelConfigs) |
| `FinancialAnalyses` | [`List<FinancialAnalysis>`](../../doc/models/financial-analysis.md) | Required | - | List<FinancialAnalysis> getFinancialAnalyses() | setFinancialAnalyses(List<FinancialAnalysis> financialAnalyses) |
| `PanelCapacityWatts` | `int` | Required | - | int getPanelCapacityWatts() | setPanelCapacityWatts(int panelCapacityWatts) |
| `PanelHeightMeters` | `double` | Required | - | double getPanelHeightMeters() | setPanelHeightMeters(double panelHeightMeters) |
| `PanelWidthMeters` | `double` | Required | - | double getPanelWidthMeters() | setPanelWidthMeters(double panelWidthMeters) |
| `PanelLifetimeYears` | `int` | Required | - | int getPanelLifetimeYears() | setPanelLifetimeYears(int panelLifetimeYears) |
| `BuildingStats` | [`WholeRoofStats`](../../doc/models/whole-roof-stats.md) | Required | - | WholeRoofStats getBuildingStats() | setBuildingStats(WholeRoofStats buildingStats) |
| `SolarPanels` | [`List<SolarPanel>`](../../doc/models/solar-panel.md) | Required | - | List<SolarPanel> getSolarPanels() | setSolarPanels(List<SolarPanel> solarPanels) |

## Example (as JSON)

```json
{
  "maxArrayPanelsCount": 70,
  "maxArrayAreaMeters2": 86.54,
  "maxSunshineHoursPerYear": 92.54,
  "carbonOffsetFactorKgPerMwh": 73.3,
  "wholeRoofStats": {
    "areaMeters2": 5409.6367,
    "sunshineQuantiles": [
      319.89764,
      638.455,
      746.8264,
      812.5826,
      864.35657,
      921.9141,
      977.22064,
      1031.4049,
      1069.7876,
      1166.144,
      1546.4452
    ],
    "groundAreaMeters2": 5277.29
  },
  "roofSegmentStats": [
    {
      "pitchDegrees": 100.96,
      "azimuthDegrees": 178,
      "stats": {
        "areaMeters2": 5409.6367,
        "sunshineQuantiles": [
          319.89764,
          638.455,
          746.8264,
          812.5826,
          864.35657,
          921.9141,
          977.22064,
          1031.4049,
          1069.7876,
          1166.144,
          1546.4452
        ],
        "groundAreaMeters2": 5277.29
      },
      "center": {
        "latitude": 37.422535,
        "longitude": -122.0847281
      },
      "boundingBox": {
        "sw": {
          "latitude": 40.7480842,
          "longitude": -73.9854016
        },
        "ne": {
          "latitude": 40.7484383,
          "longitude": -73.985073
        }
      },
      "planeHeightAtCenterMeters": 2.92
    }
  ],
  "solarPanelConfigs": [
    {
      "panelsCount": 186,
      "yearlyEnergyDcKwh": 58.0,
      "roofSegmentSummaries": [
        {
          "pitchDegrees": 89.76,
          "azimuthDegrees": 50,
          "panelsCount": 242,
          "yearlyEnergyDcKwh": 97.62,
          "segmentIndex": 180
        }
      ]
    }
  ],
  "financialAnalyses": [
    {
      "monthlyBill": {
        "currencyCode": "USD",
        "units": "20"
      },
      "panelConfigIndex": -1,
      "financialDetails": {
        "initialAcKwhPerYear": 245.5,
        "remainingLifetimeUtilityBill": {
          "currencyCode": "currencyCode6",
          "units": "units8"
        },
        "federalIncentive": {
          "currencyCode": "currencyCode6",
          "units": "units8"
        },
        "stateIncentive": {
          "currencyCode": "currencyCode2",
          "units": "units2"
        },
        "utilityIncentive": {
          "currencyCode": "currencyCode8",
          "units": "units6"
        },
        "lifetimeSrecTotal": {
          "currencyCode": "currencyCode0"
        },
        "costOfElectricityWithoutSolar": {
          "currencyCode": "currencyCode6",
          "units": "units8"
        },
        "netMeteringAllowed": false,
        "solarPercentage": 199.4,
        "percentageExportedToGrid": 118
      },
      "leasingSavings": {
        "leasesAllowed": false,
        "leasesSupported": false,
        "annualLeasingCost": {
          "currencyCode": "currencyCode6",
          "units": "units2",
          "nanos": 194
        },
        "savings": {
          "savingsYear1": {
            "currencyCode": "currencyCode8",
            "units": "units6"
          },
          "savingsYear20": {
            "currencyCode": "currencyCode6",
            "units": "units8"
          },
          "presentValueOfSavingsYear20": {
            "currencyCode": "currencyCode0",
            "units": "units4",
            "nanos": 244
          },
          "financiallyViable": false,
          "savingsLifetime": {
            "currencyCode": "currencyCode6",
            "units": "units8"
          },
          "presentValueOfSavingsLifetime": {
            "currencyCode": "currencyCode2",
            "units": "units2",
            "nanos": 134
          }
        }
      },
      "cashPurchaseSavings": {
        "outOfPocketCost": {
          "currencyCode": "currencyCode4",
          "units": "units0",
          "nanos": 138
        },
        "upfrontCost": {
          "currencyCode": "currencyCode6",
          "units": "units8"
        },
        "rebateValue": {
          "currencyCode": "currencyCode0",
          "units": "units4",
          "nanos": 68
        },
        "paybackYears": 79.16,
        "savings": {
          "savingsYear1": {
            "currencyCode": "currencyCode8",
            "units": "units6"
          },
          "savingsYear20": {
            "currencyCode": "currencyCode6",
            "units": "units8"
          },
          "presentValueOfSavingsYear20": {
            "currencyCode": "currencyCode0",
            "units": "units4",
            "nanos": 244
          },
          "financiallyViable": false,
          "savingsLifetime": {
            "currencyCode": "currencyCode6",
            "units": "units8"
          },
          "presentValueOfSavingsLifetime": {
            "currencyCode": "currencyCode2",
            "units": "units2",
            "nanos": 134
          }
        }
      },
      "financedPurchaseSavings": {
        "annualLoanPayment": {
          "currencyCode": "currencyCode4",
          "units": "units0",
          "nanos": 70
        },
        "rebateValue": {
          "currencyCode": "currencyCode0"
        },
        "loanInterestRate": 114.9,
        "savings": {
          "savingsYear1": {
            "currencyCode": "currencyCode8",
            "units": "units6"
          },
          "savingsYear20": {
            "currencyCode": "currencyCode6",
            "units": "units8"
          },
          "presentValueOfSavingsYear20": {
            "currencyCode": "currencyCode0",
            "units": "units4",
            "nanos": 244
          },
          "financiallyViable": false,
          "savingsLifetime": {
            "currencyCode": "currencyCode6",
            "units": "units8"
          },
          "presentValueOfSavingsLifetime": {
            "currencyCode": "currencyCode2",
            "units": "units2",
            "nanos": 134
          }
        }
      },
      "defaultBill": false
    }
  ],
  "panelCapacityWatts": 4,
  "panelHeightMeters": 2.38,
  "panelWidthMeters": 217.42,
  "panelLifetimeYears": 250,
  "buildingStats": {
    "areaMeters2": 5409.6367,
    "sunshineQuantiles": [
      319.89764,
      638.455,
      746.8264,
      812.5826,
      864.35657,
      921.9141,
      977.22064,
      1031.4049,
      1069.7876,
      1166.144,
      1546.4452
    ],
    "groundAreaMeters2": 5277.29
  },
  "solarPanels": [
    {
      "center": {
        "latitude": 40.7484044,
        "longitude": -73.9856702
      },
      "orientation": "LANDSCAPE",
      "yearlyEnergyDcKwh": 590.1452,
      "segmentIndex": 23
    }
  ]
}
```

