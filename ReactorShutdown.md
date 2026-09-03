Setup reactor shutdowns in geomorphs with a `LG_WardenObjective_Reactor` component, <u>without</u> a warden objective.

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
      "ReactorTerminal": {
        "LocalLogFiles": [],
        "UniqueCommands": [
          {
            "Command": "",
            "CommandDesc": "",
            "PostCommandOutputs": [],
            "CommandEvents": [],
            "SpecialCommandRule": "Normal"
          }
        ],
        "PasswordData": {
          "PasswordProtected": false,
          "Password": "",
          "PasswordHintText": "Password Required.",
          "GeneratePassword": true,
          "PasswordPartCount": 1,
          "ShowPasswordLength": false,
          "ShowPasswordPartPositions": false,
          "PasswordWordLength": "Four",
          "TerminalZoneSelectionDatas": [
            [
              {
                "DimensionIndex": "Reality",
                "Layer": "MainLayer",
                "LocalIndex": "Zone_0",
                "SeedType": "SessionSeed",
                "TerminalIndex": 0,
                "StaticSeed": 0
              }
            ]
          ]
        }
      },
      "ChainedPuzzleToActive": 0,
      "EventsOnActive": [],
      "PutVerificationCodeOnTerminal": false,
      "VerificationCodeTerminal": {
        "DimensionIndex": "Reality",
        "Layer": "MainLayer",
        "LocalIndex": "Zone_0",
        "InstanceIndex": 4294967295
      },
      "CodeWordLength": "Four",
      "ChainedPuzzleOnVerification": 0,
      "EventsOnShutdownPuzzleStarts": [],
      "EventsOnComplete": []
    }
  ]
}
```

If you don't need to do anything in the ReactorTerminal or VerificationCodeTerminal fields, you can set them to `null` for convenience.\
For example: `"ReactorTerminal": null`

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**DimensionIndex**\
Dimension of the reactor.
- Type: eDimensionIndex (enum)
- Default: 0

**Layer**\
Main/Secondary/Overload layer of the reactor.
- Type: LG_LayerType (enum)
- Default 0

**LocalIndex**\
Zone index of the reactor.
- Type: eLocalZoneIndex (enum)
- Default: 0

**InstanceIndex**\
There is *almost always* only one reactor in a zone, so this field should be set to 0. (I believe you can only have one reactor tile per layer?)\
Starts at 0. By default it is 4294967295 to indicate that there are no instances.
- Type: uint
- Default: 4294967295 (uint.MaxValue)

**ReactorTerminal**\
You can use these nested fields to add log files, custom commands, or password-lock the reactor terminal. These are almost identical to how you would do them with a normal terminal. Refer to the [Modding Wiki](https://gtfo-modding.gitbook.io/wiki/reference/nested-types/terminalplacementdata) if you need more info. One difference, however, is that you can use other dimensions and layers for the password log terminal(s). Additionally, you can change the password word length with the PasswordWordLength field (see below).

**PasswordWordLength**\
Use a different list of random words for the password. Configurable from three- to seven-letter-long words.
- Type: CodeWordLength (enum)
- Default: "Four"
- Accepted values: "Three", "Four", "Five", Six", "Seven"

**ChainedPuzzleToActive**\
Similar to the warden objective, PersistentID of the chained puzzle for the reactor shutdown intro.
- Type: uint

**EventsOnActive**\
A list of warden events to execute on the reactor shutdown intro.
- Type: List[WardenObjectiveEventData]

**PutVerificationCodeOnTerminal**\
If true, put the verification code in a log file on a set terminal in the VerificationCodeTerminal field. This terminal can be set in other dimensions or layers. Otherwise, display the code on the hud as normal.
- Type: bool
- Default: false

**CodeWordLength**\
Use a different list of random words for the verification code. Configurable from three- to seven-letter-long words.
- Type: CodeWordLength (enum)
- Default: "Four"
- Accepted values: "Three", "Four", "Five", Six", "Seven"

**ChainedPuzzleOnVerification**\
Similar to the warden objective, PersistentID of the chained puzzle for the reactor shutdown alarm.
- Type: uint

**EventsOnShutdownPuzzleStarts**\
A list of warden events to execute when reactor shutdown alarm starts.
- Type: List[WardenObjectiveEventData].

**EventsOnComplete**\
A list of warden events to execute when reactor shutdown alarm finishes.
- Type: List[WardenObjectiveEventData]