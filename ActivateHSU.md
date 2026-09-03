Setup HSU activators in geos with the `LG_WardenObjective_HSUActivator_Room` component without a warden objective. For example, the R4C1 datasphere nFrame, R5B3 unsealer, etc.

# Template

```json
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
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**DimensionIndex**\
Dimension of the HSUActivator room.
- Type: eDimensionIndex (enum)
- Default: 0

**Layer**\
Main/Secondary/Overload layer of the HSUActivator room.
- Type: LG_LayerType (enum)
- Default 0

**LocalIndex**\
Zone index of the HSUActivator room.
- Type: eLocalZoneIndex (enum)
- Default: 0

**InstanceIndex**\
Generally speaking, there should usually only be one HSUActivator "room" in a zone. One `LG_HSUActivator_Core` is randomly selected from the room. This field should be set to 0 since it corresponds to the room and not one of the "cores".\
Starts at 0, per zone. By default it is 4294967295 to indicate that there are no instances.
- Type: uint
- Default: 4294967295 (uint.MaxValue)

**EventsOnHSUActivation**\
List of warden events to execute when the item is inserted.
- Type: List[WardenObjectiveEventData]

**ItemFromStart**\
PersistentID from ItemDB of the item that will be inserted. You will have to spawn this item yourself somewhere in the level. The types of items that are accepted depend on the HSUActivator.
- Type: uint

**ItemAfterActivation**\
PersistentID from ItemDB of the item that will be extracted.
- Type: uint

**RequireItemAfterActivationInExitScan**\
If set to true, register the extracted item to be required in the exit scan.
- Type: bool
- Default: false

**TakeOutItemAfterActivation**\
Allow players to pick up the ItemAfterActivation.
- Type: bool
- Default: true

**ChainedPuzzleOnActivation**\
PersistentID from ChainedPuzzleDB on inserting item. Having a chained puzzle is required to extract an item from the HSUActivator. If the item does not need to be removed then the chained puzzle is not required. 
- Type: uint

**ChainedPuzzleStartPosition**\
If not zero, then start the chained puzzle at the specified coordinate. Otherwise, the chained puzzle spawns centered on the HSUActivator.
- Type: Vector3

**EventsOnActivationScanSolved**\
List of warden events to execute when the activation scan is completed.
- Type: List[WardenObjectiveEventData]