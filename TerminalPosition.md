Rudimentary module to reposition terminals.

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
      "ReassignSpawnNode": true
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**DimensionIndex**\
Dimension of the terminal.
- Type: eDimensionIndex (enum)
- Default: 0

**Layer**\
Main/Secondary/Overload layer of the terminal.
- Type: LG_LayerType (enum)
- Default 0

**LocalIndex**\
Zone index of the terminal.
- Type: eLocalZoneIndex (enum)
- Default: 0

**InstanceIndex**\
Should correspond to the TerminalPlacements + SpecificTerminalSpawnDatas lists in LevelLayoutDB for the zone. Reactor terminals cannot be repositioned.\
Starts at 0. By default it is 4294967295 to indicate that there are no instances.
- Type: uint
- Default: 4294967295 (uint.MaxValue)

**Position/Rotation**\
If not zero, override the location of the terminal. 
- Type: Vector3

**RepositionCover**\
If the terminal spawned with a cover, reposition the cover as well. Example: the mining or service cover.
- Type: bool
- Default: false

**HideCover**\
If the terminal spawned with a cover, disable the cover GameObjects.
- Type: bool
- Default: false

**ReassignSpawnNode**\
If true, if the terminal is positioned outside of its original spawn area, set the parent transform and spawn node to the area at the new position. This will make the terminal become visible and not cull while in its new area. Listing, querying, and pinging the terminal will properly reflect the new area and position. (You can move the terminal into another zone, but it is not recommended.)\
Note: if the terminal spawned with a cover, the cover GameObjects will *not* be reassigned to the new area (will be culled). 
- Type: bool
- Default: true