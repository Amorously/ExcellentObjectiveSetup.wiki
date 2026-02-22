# Template
```jsonc
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      "DimensionIndex": "Reality",
      "Layer": "MainLayer",
      "LocalIndex": "Zone_0",
      "InstanceIndex": 4294967295,
      "EventsOnHSUActivation": [],
      "ItemFromStart": 0,
      "ItemAfterActivation": 0,
      "RequireItemAfterActivationInExitScan": false,
      "TakeOutItemAfterActivation": true,
      "ChainedPuzzleOnActivation": 0,
      "ChainedPuzzleStartPosition": {
        "x": 0,
        "y": 0,
        "z": 0
      },
      "EventsOnActivationScanSolved": []
    }
  ]
}
```

# Data
**MainLevelLayout** 
ID of your LevelLayout for the main objective, required. One file per layout.
- Type: uint

## Definitions
**DimensionIndex**
Part of the global index... the dimension of the HSUActivator.
- Type: eDimensionIndex (enum)

**Layer**
Part of the global index... the layer of the HSUActivator.
- Type: LG_LayerType (enum)

**LocalIndex**
Part of the global index... the zone of the HSUActivator.
- Type: eLocalZoneIndex (enum)

**InstanceIndex**
Generally speaking, there is only one HSUActivator in a zone, one machine is randomly selected from the group. There's no "specific" HSUActivator; this field should usually be set to 0.\
Starts at 0. By default it is 4294967295 to indicate that there are no instances.
- Type: uint
- Default: 4294967295

**EventsOnHSUActivation**
List of warden events to execute when the item is inserted.
- Type: List<WardenObjectiveEventData>

**ItemFromStart**
PersistentID from ItemDB of the item that will be inserted. You will have to spawn the item yourself somewhere in the level. The types of items that are acceptable depend on the HSUActivator.
- Type: uint

**ItemAfterActivation**
PersistentID from ItemDB of the item that will be extracted.
- Type: uint

**RequireItemAfterActivationInExitScan**
If set to true, register the extracted item to be required in the exit scan.
- Type: bool
- Default: false

**TakeOutItemAfterActivation**
Allow players to pick up the ItemAfterActivation.
- Type: bool
- Default: true

**ChainedPuzzleOnActivation**
PersistentID from ChainedPuzzleDB on inserting item. Solving the chained puzzle is required to extract item from the HSUActivator.
- Type: uint

**ChainedPuzzleStartPosition**
If not zero, then spawn the chained puzzle at the specified coordinate.
- Type: Vector3

**EventsOnActivationScanSolved**
List of warden events to execute when the activation scan is completed.
- Type: List<WardenObjectiveEventData>
