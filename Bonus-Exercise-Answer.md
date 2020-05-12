To view the answer in the module builder, go to https://synthetichealth.github.io/module-builder/ and click "Paste JSON, then paste the following contents and click "Load":

``` JSON
{
  "name": "Bonus_Exercise_Module",
  "remarks": [
    "A blank module"
  ],
  "states": {
    "Initial": {
      "type": "Initial",
      "direct_transition": "Age_Guard"
    },
    "Terminal": {
      "type": "Terminal"
    },
    "Age_Guard": {
      "type": "Guard",
      "allow": {
        "condition_type": "Age",
        "operator": ">",
        "quantity": 40,
        "unit": "years"
      },
      "distributed_transition": [
        {
          "transition": "Encounter",
          "distribution": 0.95
        },
        {
          "transition": "Terminal",
          "distribution": 0.05
        }
      ]
    },
    "Encounter": {
      "type": "Encounter",
      "encounter_class": "ambulatory",
      "reason": "",
      "codes": [
        {
          "system": "SNOMED-CT",
          "code": 439740005,
          "display": "Postoperative follow-up visit (procedure)"
        }
      ],
      "direct_transition": "Medication"
    },
    "Medication": {
      "type": "MedicationOrder",
      "codes": [
        {
          "system": "RxNorm",
          "code": 746030,
          "display": "RxNorm Code"
        }
      ],
      "direct_transition": "Delay_Encounter"
    },
    "Delay_Encounter": {
      "type": "Delay",
      "exact": {
        "quantity": 2,
        "unit": "hours"
      },
      "direct_transition": "End_Encounter"
    },
    "End_Encounter": {
      "type": "EncounterEnd",
      "direct_transition": "Terminal"
    }
  }
}
```