Additional miscellaneous features:
- Whitelist or blacklist specific gear for a level.
- Associate multiple individual generators as a generator cluster. 
- Execute warden events for certain terminal interactions, and change the random password list.

# Template
```json
{
  "MainLevelLayout": 0,
  "ExpeditionGears": {
    "Mode": "DISALLOW",
    "GearIds": [
      0
    ]
  },
  "GeneratorGroups": [
    {
      "Generators": [],
      "PlayEndSequenceOnGroupComplete": false,
      "EventsOnInsertCell": [
        []
      ]
    }
  ],
  "Terminals": [
    {
      "DimensionIndex": "Reality",
      "Layer": "MainLayer",
      "LocalIndex": "Zone_0",
      "InstanceIndex": 4294967295,
      "EventsOnApproach": [],
      "PasswordWordLength": "Four",
      "EventsOnPasswordInputSuccess": [],
      "EventsOnPasswordInputFailure": [],
      "LogFiles": []
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

## ExpeditionGears
Whitelist or blacklist certain gear for a level. 

**Mode**
- Type: Mode (enum)
- Default: "DISALLOW"
- Accepted values: "ALLOW", "DISALLOW"

**GearIds**\
List of persistent IDs of ArchetypeDB.
- Type: List[uint]

## GeneratorGroups
Associate multiple individual generators into group(s) and make these groups function like generator clusters. 

**Generators**\
List of individual generators to assign into a group. Note: you cannot reference generators that were spawned as part of a generator cluster. 
```json
"Generators": [ 
    {
        "DimensionIndex": 0,
        "LayerType": 0,
        "LocalIndex": 0,
        "InstanceIndex": 0
    }
]
```

<details>
  <summary>Dim/Layer/Zone/Instance Index (Expand)</summary>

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

</details>
  <br>

**PlayEndSequenceOnGroupComplete**\
Play the visual and sound effects from the generator cluster end sequence when all generators are powered.
- Type: bool
- Default: false

**EventsOnInsertCell**\
A <u>list of lists of warden events</u> to execute for each power cell inserted into a generator.
- Type: List[List[WardenObjectiveEventData]]

## Terminals
Note: these events are network-synced. 

<details>
  <summary>Dim/Layer/Zone/Instance Index (Expand)</summary>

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
Should correspond to the TerminalPlacements + SpecificTerminalSpawnDatas lists in LevelLayoutDB for the zone. Reactor terminals will always be the last index terminal the zone.\
Starts at 0. By default it is 4294967295 to indicate that there are no instances.
- Type: uint
- Default: 4294967295 (uint.MaxValue)

</details>
  <br>

**EventsOnApproach**\
List of warden events to execute on the first approach of the terminal.
- Type: List[WardenObjectiveEventData]

**PasswordWordLength**\
Use a different list of random words for the password. Configurable from three- to seven-letter-long words.
- Type: CodeWordLength (enum)
- Default: "Four"
- Accepted values: "Three", "Four", "Five", Six", "Seven"

**EventsOnPasswordInputSuccess**\
List of warden events to execute when the terminal password is inputted correctly.
- Type: List[WardenObjectiveEventData]

**EventsOnPasswordInputFailuure**\
List of warden events to execute when the terminal password is inputted incorrectly.
- Type: List[WardenObjectiveEventData]

**LogFiles**\
Execute warden events when a log file is read for the first time.

```json
"LogFiles": [
    {
        "FileName": "",
        "EventsOnFileRead": []
    }
]
```