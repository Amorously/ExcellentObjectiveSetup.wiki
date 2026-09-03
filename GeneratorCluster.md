Setup a generator cluster without a warden objective. Note: you will still have to spawn the gen cluster marker, yourself. You can use [AdditionalRundownAdvancements](https://thunderstore.io/c/gtfo/p/Amorously/AdditionalRundownAdvancements/) (ARA) to force these markers to spawn. 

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
      "NumberOfGenerators": 0,
      "EventsOnInsertCell": [
        []
      ],
      "EndSequenceChainedPuzzle": 0,
      "EventsOnEndSequenceChainedPuzzleComplete": []
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**DimensionIndex**\
Dimension of the generator cluster.
- Type: eDimensionIndex (enum)
- Default: 0

**Layer**\
Main/Secondary/Overload layer of the generator cluster.
- Type: LG_LayerType (enum)
- Default 0

**LocalIndex**\
Zone index of the generator cluster.
- Type: eLocalZoneIndex (enum)
- Default: 0

**InstanceIndex**\
Index of the gen cluster marker; there is typically only one functional gen cluster marker per zone, so this field should be set to 0.\
Starts at 0. By default it is 4294967295 to indicate that there are no instances.
- Type: uint
- Default: 4294967295 (uint.MaxValue)

**NumberOfGenerators**\
Number of generators to spawn on the gen cluster.
- Type: int

**EventsOnInsertCell**\
A <u>list of lists of warden events</u> to execute for each power cell inserted into a generator.
- Type: List[List[WardenObjectiveEventData]]

**EndSequenceChainedPuzzle**\
PersistentID for a chained puzzle to spawn for the end sequnece.
- Type: uint

**EventsOnEndSequenceChainedPuzzleComplete**\
List of warden events to execute when the end sequence chained puzzle is completed.
- Type: List[WardenObjectiveEventData]