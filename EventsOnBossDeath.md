Execute warden events when certain enemies or a set amount of enemies are killed in a zone.

# Template 
```json
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      "DimensionIndex": "Reality",
      "Layer": "MainLayer",
      "LocalIndex": "Zone_0",
      "ApplyToHibernate": true,
      "ApplyToHibernateCount": 2147483647,
      "ApplyToWave": false,
      "ApplyToWaveCount": 2147483647,
      "BossIDs": [
        29,
        36,
        37
      ],
      "EventsOnBossDeath": []
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**DimensionIndex**\
Spawn dimension of the enemy.
- Type: eDimensionIndex (enum)
- Default: 0

**Layer**\
Spawn main/secondary/overload layer of the enemy.
- Type: LG_LayerType (enum)
- Default 0

**LocalIndex**\
Spawn zone index of the enemy.
- Type: eLocalZoneIndex (enum)
- Default: 0

**ApplyToHibernate**\
Execute warden events on death if the enemy was spawned hibernating. 
- Type: bool
- Default: true

**ApplyToHibernateCount**\
The maximum number of enemies to apply events on death to. By default it is 2147483647 to indicate that this will apply to an *unlimited* number of enemies.
- Type: int
- Default: 2147483647

**ApplyToWave**\
Execute warden events on death if the enemy was spawned active, such as in a survival wave. 
- Type: bool
- Default: false

**ApplyToWaveCount**\
The maximum number of enemies to apply events on death to. By default it is 2147483647 to indicate that this will apply to an *unlimited* number of enemies.
- Type: int
- Default: 2147483647

**BossIDs**\
List of EnemyDB IDs to apply death events to.
- Type: List[uint]
- Default: 29, 36, 37

**EventsOnBossDeath**\
List of warden events to execute when the enemy dies.
- Type: List[WardenObjectiveEventData]