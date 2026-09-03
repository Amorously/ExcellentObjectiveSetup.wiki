Override reactor startup warden objectives and add extra features in geomorphs with a `LG_WardenObjective_Reactor` component.

Unlike most other EOS features, a vanilla reactor startup warden objective is <u>required</u> for this module to function.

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
      "EventsOnActive": [],
      "StartupOnDrop": false,
      "UseHardLogFilenameSuffix": false,
      "CodeWordLength": "Four",
      "Overrides": [
        {
          "WaveIndex": -1,
          "VerificationType": "NORMAL",
          "HideVerificationTimer": false,
          "ChangeVerifyZone": false,
          "VerifyZone": {
            "DimensionIndex": "Reality",
            "Layer": "MainLayer",
            "LocalIndex": "Zone_0",
            "InstanceIndex": 4294967295
          },
          "UseCustomVerifyText": false,
          "VerifySequenceText": ""
        }
      ]
    }
  ]
}
```

If you don't need to do anything in the ReactorTerminal or VerifyZone fields, you can set them to `null` for convenience.\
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
You can use these nested fields to add log files, custom commands, or password lock the reactor terminal. These are almost identical to how you would do them with a normal terminal. Refer to the [Modding Wiki](https://gtfo-modding.gitbook.io/wiki/reference/nested-types/terminalplacementdata) if you need more info. One difference, however, is that you can use other dimensions and layers for the password log terminal(s). Additionally, you can change the password word length with the PasswordWordLength field (see below).

**PasswordWordLength**\
Use a different list of random words for the password. Configurable from three- to seven-letter-long words.
- Type: CodeWordLength (enum)
- Default: "Four"
- Accepted values: "Three", "Four", "Five", Six", "Seven"

**EventsOnActive**\
A list of warden events to execute after the initial reactor startup chained puzzle.
- Type: List[WardenObjectiveEventData]

**StartupOnDrop**\
If true, the reactor startup will begin immediately after elevator land.
- Type: bool
- Default: false

**UseHardLogFilenameSuffix**\
Change the verification code log filename suffixes from `[XYZ][0-9]` to `[ABCWXYZ][0-12]`. This will affect all applicable reactor waves.
- Type: bool
- Default: false

**CodeWordLength**\
Use a different list of random words for the verification code. Configurable from three- to seven-letter-long words. This will apply to all reactor waves.
- Type: CodeWordLength (enum)
- Default: "Four"
- Accepted values: "Three", "Four", "Five", Six", "Seven"

**Overrides**\
List of overrides to apply to individual waves.

**WaveIndex**\
Index of the reactor wave to override. Starts at 0.
- Type: int
- Default: -1

**VerificationType**\
Change how the verification should be performed. 
- Type: EOSReactorVerificationType (enum)
- Default: "NORMAL"
- Accepted values:
  - "NORMAL": same as vanilla - either given for free on the hud or found on a log file.
  - "BY_SPECIAL_COMMAND": the verification is completed by inputting "REACTOR_COOLDOWN" as a terminal command.
  - "BY_WARDEN_EVENT": the verification can only completed by executing a 'CompleteCurrentVerify' event. 

**HideVerificationTimer**\
Hide the verification timer and progress bar. This could be useful when the verification time is set to a super long time. 
- Type: bool
- Default: false

**ChangeVerifyZone**\
Override the terminal that the verification log is on to be in another dimension or layer.
- Type: bool
- Default: false

**UseCustomVerifyText**\
Display custom text from the VerifySequenceText field on the hud, if set to true.
- Type: bool
- Default: false

**VerifySequenceText**\
Custom text to display on the hud. Accepts both a string or TextDB id.
- Type: LocaleText

# Events
## ReactorStartup
Begin a reactor startup in the layer.

```json
{
  "Type": 150,
  "Layer": 0
}
```

## CompleteCurrentVerify
Auto-complete the current reactor wave for the layer.

```json
{
  "Type": 151,
  "Layer": 0
}
```

# Localization Text
Completely optional. If you add these blocks to your TextDB, don't change the Name field. Make sure to assign a unique PersistentID for each block.\
Otherwise, they will be internally generated but English-only. 
```json
{
  "SkipLocalization": false,
  "English": "REACTOR COOLING REQUIRED ({0}/{1})\nMANUAL OVERRIDE REQUIRED. USE COMMAND <color=orange>REACTOR_COOLDOWN</color> AT {2}",
  "MaxCharacterLength": 0,
  "Description": "",
  "CharacterMetaData": 1,
  "Mood": 0,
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
    "Translation": "반응로 냉각이 요구 됨 ({0}/{1})\n수동 조작이 필요함. <color=orange>REACTOR_COOLDOWN</color> 명령어를 {2}에서 사용할 것",
    "ShouldTranslate": false
  },
  "Chinese_Traditional": {
    "Translation": "",
    "ShouldTranslate": false
  },
  "Chinese_Simplified": {
    "Translation": "反应堆冷却 ({0}/{1})\n需要手动执行。在{2}上使用命令<color=orange>REACTOR_COOLDOWN</color> ",
    "ShouldTranslate": false
  },
  "ExportVersion": 1,
  "ImportVersion": 1,
  "name": "InGame.WardenObjective_Reactor.MeltdownVerification",
  "internalEnabled": true,
  "persistentID": 0
},
{
  "SkipLocalization": false,
  "English": "MAIN TERMINAL",
  "MaxCharacterLength": 0,
  "Description": "",
  "CharacterMetaData": 1,
  "Mood": 0,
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
    "Translation": "主终端",
    "ShouldTranslate": false
  },
  "ExportVersion": 1,
  "ImportVersion": 1,
  "name": "InGame.WardenObjective_Reactor.MeltdownMainTerminalName",
  "internalEnabled": true,
  "persistentID": 0
},
{
  "SkipLocalization": false,
  "English": "Confirm Reactor Startup Cooling Protocol",
  "MaxCharacterLength": 0,
  "Description": "",
  "CharacterMetaData": 1,
  "Mood": 0,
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
    "Translation": "确认反应堆启动冷却协议",
    "ShouldTranslate": false
  },
  "ExportVersion": 1,
  "ImportVersion": 1,
  "name": "InGame.WardenObjective_Reactor.MeltdownCoolDown.CommandDesc",
  "internalEnabled": true,
  "persistentID": 0
},
{
  "SkipLocalization": false,
  "English": "<color=red>Reactor cooldown not ready, cannot initate cooldown</color>",
  "MaxCharacterLength": 0,
  "Description": "",
  "CharacterMetaData": 1,
  "Mood": 0,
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
    "Translation": "<color=red>非冷却时段，输入无效</color>",
    "ShouldTranslate": false
  },
  "ExportVersion": 1,
  "ImportVersion": 1,
  "name": "InGame.WardenObjective_Reactor.MeltdownCoolDown.Not_ReadyForVerification_Output",
  "internalEnabled": true,
  "persistentID": 0
},
{
  "SkipLocalization": false,
  "English": "<color=red>Incorrect terminal, cannot initate cooldown</color>",
  "MaxCharacterLength": 0,
  "Description": "",
  "CharacterMetaData": 1,
  "Mood": 0,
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
    "Translation": "<color=red>非指定终端，冷却指令无效</color>",
    "ShouldTranslate": false
  },
  "ExportVersion": 1,
  "ImportVersion": 1,
  "name": "InGame.WardenObjective_Reactor.MeltdownCoolDown.IncorrectTerminal_Output",
  "internalEnabled": true,
  "persistentID": 0
},
{
  "SkipLocalization": false,
  "English": "<color=orange>Reactor stage cooldown completed</color>",
  "MaxCharacterLength": 0,
  "Description": "",
  "CharacterMetaData": 1,
  "Mood": 0,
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
    "Translation": "<color=orange>已完成当前阶段反应堆冷却</color>",
    "ShouldTranslate": false
  },
  "ExportVersion": 1,
  "ImportVersion": 1,
  "name": "InGame.WardenObjective_Reactor.MeltdownCoolDown.CorrectTerminal_Output",
  "internalEnabled": true,
  "persistentID": 0
},
{
  "SkipLocalization": false,
  "English": "VERIFICATION ({0}/{1}).",
  "MaxCharacterLength": 0,
  "Description": " {0} and {1} are numbers representing the amount of enemy waves left to do.",
  "CharacterMetaData": 1,
  "Mood": 0,
  "French": {
    "Translation": "VÉRIFICATION ({0}/{1}).",
    "ShouldTranslate": false
  },
  "Italian": {
    "Translation": "VERIFICA ({0}/{1}).",
    "ShouldTranslate": false
  },
  "German": {
    "Translation": "VERIFIZIERUNG ({0}/{1}).",
    "ShouldTranslate": false
  },
  "Spanish": {
    "Translation": "VERIFICACIÓN ({0}/{1}).",
    "ShouldTranslate": false
  },
  "Russian": {
    "Translation": "ПРОВЕРКА ({0}/{1}).",
    "ShouldTranslate": false
  },
  "Portuguese_Brazil": {
    "Translation": "VERIFICAÇÃO ({0}/{1}).",
    "ShouldTranslate": false
  },
  "Polish": {
    "Translation": "WERYFIKACJA ({0}/{1}).",
    "ShouldTranslate": false
  },
  "Japanese": {
    "Translation": "認証 ({0}/{1})。",
    "ShouldTranslate": false
  },
  "Korean": {
    "Translation": "인증 ({0}/{1}).",
    "ShouldTranslate": false
  },
  "Chinese_Traditional": {
    "Translation": "驗證（{0}/{1}）",
    "ShouldTranslate": false
  },
  "Chinese_Simplified": {
    "Translation": "验证（{0}/{1}）",
    "ShouldTranslate": false
  },
  "ExportVersion": 1,
  "ImportVersion": 1,
  "name": "InGame.WardenObjective_Reactor.Verification.InfiniteWave",
  "internalEnabled": true,
  "persistentID": 0
},
{
  "SkipLocalization": false,
  "English": "SECURITY VERIFICATION REQUIRED. USE COMMAND <color=orange>REACTOR_VERIFY</color> AND FIND CODE ON <color=orange>{0}</color>.",
  "MaxCharacterLength": 0,
  "Description": "{0} is terminal serial.",
  "CharacterMetaData": 1,
  "Mood": 0,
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
    "Translation": "需要進行安全驗證。使用命令<color=orange>REACTOR_VERIFY</color>並在<color=orange>{0}</color>上找到驗證代碼。",
    "ShouldTranslate": false
  },
  "Chinese_Simplified": {
    "Translation": "需要进行安全验证。使用命令<color=orange>REACTOR_VERIFY</color>并在<color=orange>{0}</color>上找到验证代码。",
    "ShouldTranslate": false
  },
  "ExportVersion": 1,
  "ImportVersion": 1,
  "name": "InGame.ExtraObjectiveSetup_ReactorShutdown.SecurityVerificationRequired",
  "internalEnabled": true,
  "persistentID": 0,
}
```
