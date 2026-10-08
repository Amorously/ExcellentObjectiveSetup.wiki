Allows you to insert a cell into any power generator, reposition, and execute warden events.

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
      "ForceAllowPowerCellInsertion": false,
      "EventsOnInsertCell": [],
      "Position": {
        "x": 0,
        "y": 0,
        "z": 0
      },
      "Rotation": {
        "x": 0,
        "y": 0,
        "z": 0
      },
      "RepositionCover": false,
      "HideCover": false,
      "ReassingSpawnNode": true
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**DimensionIndex**\
Dimension of the power generator.
- Type: eDimensionIndex (enum)
- Default: 0

**Layer**\
Main/Secondary/Overload layer of the power generator.
- Type: LG_LayerType (enum)
- Default 0

**LocalIndex**\
Zone index of the power generator.
- Type: eLocalZoneIndex (enum)
- Default: 0

**InstanceIndex**\
Should correspond to the PowerGeneratorPlacements list in LevelLayoutDB for the zone.\
Starts at 0. By default it is 4294967295 to indicate that there are no instances.
- Type: uint
- Default: 4294967295 (uint.MaxValue)

**ForceAllowPowerCellInsertion**\
Removes the front cover on the generator and allows cells to be inserted.
- Type: bool
- Default: false

**EventsOnInsertCell**\
A list of warden events to execute when a power cell inserted into the generator.
- Type: List[WardenObjectiveEventData]

**Position/Rotation**\
If not zero, override the location of the generator.
- Type: Vector3

**RepositionCover**\
If the generator spawned with a cover, reposition the cover as well. Example: the mining or service cover.
- Type: bool
- Default: false

**HideCover**\
If the generator spawned with a cover, disable the cover GameObjects.
- Type: bool
- Default: false

**ReassignSpawnNode**\
If true, if the generator is positioned outside of its original spawn area, set the parent transform and spawn node to the area at the new position. This will make the generator become visible and not cull while in its new area. Listing, querying, and pinging the generator will properly reflect the new area and position. (You can move the generator into another zone, but it is not recommended.)\
Note: if the generator spawned with a cover, the cover GameObjects will *not* be reassigned to the new area (will be culled). 
- Type: bool
- Default: true