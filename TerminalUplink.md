Setup normal and corrupted uplinks without a warden objective. Additionally, the correct uplink code words are reshuffled on checkpoint reload.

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
      "WardenObjectiveIndex": -1,
      "DisplayUplinkWarning": true,
      "SetupAsCorruptedUplink": false,
      "CorruptedUplinkReceiver": {
        "DimensionIndex": "Reality",
        "Layer": "MainLayer",
        "LocalIndex": "Zone_0",
        "InstanceIndex": 4294967295
      },
      "UseUplinkAddress": true,
      "UplinkAddressLogPosition": {
        "DimensionIndex": "Reality",
        "Layer": "MainLayer",
        "LocalIndex": "Zone_0",
        "InstanceIndex": 4294967295
      },
      "UseIPv6Addresses": false,
      "HyphanateCodeWordPrefixes": false,
      "UseHardCodeWordPrefixes": false,
      "CodeWordLength": "Four",
      "CandidateWordsCount": 6,
      "ChainedPuzzleToStartUplink": 0,
      "NumberOfVerificationRounds": 1,
      "DefaultTimeSettings": {
        "TimeToStartVerify": 5,
        "TimeToCompleteVerify": 6,
        "TimeToRestoreFromFail": 6
      },
      "RoundOverrides": [
        {
          "RoundIndex": -1,
          "ChainedPuzzleToEndRound": 0,
          "BuildChainedPuzzleOn": "SENDER",
          "OverrideTimeSettings": {
            "TimeToStartVerify": -1,
            "TimeToCompleteVerify": -1,
            "TimeToRestoreFromFail": -1
          },
          "EventsOnRound": []
        }
      ],
      "EventsOnCommence": [],
      "EventsOnComplete": []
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
Should correspond to the TerminalPlacements + SpecificTerminalSpawnDatas lists in LevelLayoutDB for the zone.\
Starts at 0. By default it is 4294967295 to indicate that there are no instances.
- Type: uint
- Default: 4294967295 (uint.MaxValue)

**WardenObjectiveIndex**\
The Xth terminal to be registered as a warden objective uplink terminal. Use this field for executing EventsOnRound and EventsOnComplete, only, for warden objective uplinks. Starts at 0.
- Type: int
- Default: -1

**DisplayUplinkWarning**\
If enabled, show the "WARNING! Breach detected!" text on the (sender) terminal.
- Type: bool
- Default: true

**SetupAsCorruptedUplink**\
If enabled, the uplink will be a corrupted uplink set on the specified receiver terminal in the CorruptedUplinkReceiver field.
- Type: bool
- Default: false

**UseUplinkAddress**\
If disabled, no uplink address will be required to initiate the uplink. Instead, the command "UPLINK_ESTABLISH" will be added to the terminal. If enabled, the uplink address will be generated in a log file on a specified terminal in the UplinkAddressLogPosition field. There is currently no way to diplay or retrieve the uplink address, otherwise. 
- Type: bool 
- Default: true

**UseIPv6Addresses**\
If enabled, an IPv6 uplink address will be generated instead of the vanilla IPv4 address.
- Type: bool
- Default: false

**HyphanateCodeWordPrefixes**\
If enabled, changes the formatting of the code word prefixes. For example:\
Normal: `X01:HOPE - Y04:SOCK`\
Hyphen: `X-01:HOPE | Y-04:SOCK`\
This will apply to all uplink rounds.
- Type: bool
- Default: false

**UseHardCodeWordPrefixes**\
Change the uplink code word prefixes from `[XYZ][0-9]` to `[ABCWXYZ][0-12]`. This will apply to all uplink rounds.
- Type: bool
- Default: false

**CodeWordLength**\
Use a different list of random words for the uplink code words. Configurable from three- to seven-letter-long words. This will apply to all uplink rounds. Note: the text wrapping on the hud and logs will dynamically change for five- to seven-letter-long words.
- Type: CodeWordLength (enum)
- Default: "Four"
- Accepted values: "Three", "Four", "Five", Six", "Seven"

**CandidateWordsCount**\
Increase the amount of candidate code words in the uplink; min 6, max 15. This will apply to all uplink rounds. Note: the text wrapping will dynamically change based on the code word length and candidate words count.
- Type: int
- Default: 6

**ChainedPuzzleToStartUplink**\
Chained puzzle ID to start the uplink.
- Type: uint

**NumberOfVerificationRounds**\
Number of uplink rounds. Min 1.
- Type: uint
- Default: 1 

**DefaultTimeSettings**\
Time settings used for all uplinks rounds unless individually overridden.

**RoundOverrides**\
List of overrides to apply to individual rounds.

**RoundIndex**\
Index of the uplink round to override. Starts at 0.
- Type: int
- Default: -1

**ChainedPuzzleToEndRound**\
If not 0, completing a chained puzzle will be required to progress to the next uplink round (if there is one).
- Type: uint
- Default: 0

**BuildChainedPuzzleOn**\
If the uplink is corrupted, you can set whether the ChainedPuzzleToEndRound starts on the sender or receiver terminal. Otherwise it is set on the normal uplink terminal.
- Type: UplinkTerminal (enum)
- Default: "SENDER"
- Accepted values:
  - "SENDER"
  - "RECEIVER"

**OverrideTimeSettings**\
Override time settings for this individual round.

**EventsOnRound**\
A list of warden events to execute at the current round. Note: the Trigger field in events is used here. OnStart (1) - execute at start of round; OnMid (2) - execute after inputting correct verification code.
- Type: List[WardenObjectiveEventData]

**EventsOnCommence**\
A list of warden events to execute when terminal uplink is started.
- Type: List[WardenObjectiveEventData]

**EventsOnComplete**\
A list of warden events to execute when terminal uplink is completed.
- Type: List[WardenObjectiveEventData]

# Localization Text
Completely optional. If you add these blocks to your TextDB, don't change the Name field. Make sure to assign a unique PersistentID for each block.
Otherwise, they will be internally generated but English-only.
```json
{
  "SkipLocalization": false,
  "MachineTranslation": false,
  "English": "Available uplink address for TERMINAL_{0}: {1}",
  "Description": "",
  "CharacterMetaData": 5,
  "French": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Italian": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "German": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Spanish": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Russian": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Portuguese_Brazil": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Polish": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Japanese": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Korean": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Chinese_Traditional": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Chinese_Simplified": {
    "Translation": "终端TERMINAL_{0}可用的UPLINK链路地址：{1}",
    "ShouldTranslate": false
  },
  "ExportVersion": 1,
  "ImportVersion": 1,
  "name": "InGame.UplinkTerminal.UplinkAddrLog", 
  "internalEnabled": true,
  "persistentID": 0 
},
{
  "SkipLocalization": false,
  "MachineTranslation": false,
  "English": "Uplink Verification: <color=orange>Security Scan</color> required to progress!!",
  "Description": "",
  "CharacterMetaData": 5,
    "French": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Italian": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "German": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Spanish": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Russian": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Portuguese_Brazil": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Polish": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Japanese": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Korean": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Chinese_Traditional": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Chinese_Simplified": {
    "Translation": "上行链路验证：需要完成<color=orange>安全扫描</color>!!",
    "ShouldTranslate": false
  },
  "ExportVersion": 1,
  "ImportVersion": 1,
  "name": "InGame.UplinkTerminal.ScanRequiredToProgress", 
  "internalEnabled": true,
  "persistentID": 0 
}
```
