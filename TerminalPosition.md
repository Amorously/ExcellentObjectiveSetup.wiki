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
      "HideCover": false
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
If not zero, override the location of the terminal. (Note: if you try to reposition the terminal into a different area than the one that it spawned in, it will be culled and invisible. For now, make sure you only reposition the terminal within its current spawn area.)

**RepositionCover**\
If the terminal spawned with a cover, reposition the cover as well. Example: the mining or service cover.
- Type: bool
- Default: false

**HideCover**\
If the terminal spawned with a cover, disable the cover GameObjects.
- Type: bool
- Default: false