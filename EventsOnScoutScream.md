Execute warden events when scouts in a specified zone scream. You can also prevent scout survival waves from spawning in these zones.

# Template
```json
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      "DimensionIndex": "Reality",
      "Layer": "MainLayer",
      "LocalIndex": "Zone_0",
      "SuppressVanillaScoutWave": false,
      "EventsOnScoutScream": []
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**DimensionIndex**\
Dimension of the scout.
- Type: eDimensionIndex (enum)
- Default: 0

**Layer**\
Main/Secondary/Overload layer of the scout.
- Type: LG_LayerType (enum)
- Default 0

**LocalIndex**\
Zone index of the scout.
- Type: eLocalZoneIndex (enum)
- Default: 0

**SuppressVanillaScoutWave**\
Prevents the scout survival waves from spawning. Affects all scouts in the specified zone. You could use this in conjunction with EventsOnScoutScream to change the scout survival wave settings for certain zones.
- Type: bool
- Default: false

**EventsOnScoutScream**\
List of warden events to execute *for each* scout scream in the specified zone.
- Type: List[WardenObjectiveEventData]