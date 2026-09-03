Replace or add text and extra glitch effects to the security door interaction text.

# Template
```json
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      "DimensionIndex": "Reality",
      "Layer": "MainLayer",
      "LocalIndex": "Zone_0",
      "Prefix": "",
      "Postfix": "",
      "TextToReplace": "",
      "ActiveTextOverrideWhitelist": [],
      "GlitchMode": "None",
      "Style2Prefix": "",
      "Style2Postfix": "",
      "Style2Text": 841,
      "ActiveGlitchStatusWhitelist": []
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**DimensionIndex**\
Dimension of the security door.
- Type: eDimensionIndex (enum)
- Default: 0

**Layer**\
Main/Secondary/Overload layer that the security door leads into.
- Type: LG_LayerType (enum)
- Default 0

**LocalIndex**\
Zone index that the security door leads into.
- Type: eLocalZoneIndex (enum)
- Default: 0

**Prefix/Postfix**\
Text to insert before or after the current interaction text. Accepts both a string or TextDB id.
- Type: LocaleText

**TextToReplace**\
If set, replaces the current interaction text. Accepts both a string or TextDB id.
- Type: LocaleText

![](https://github.com/Inas-07/EOSExt_SecDoor/raw/main/PreviewImages/QQ%E6%88%AA%E5%9B%BE20240517172847.png)

**ActiveTextOverrideWhitelist / ActiveGlitchStatusWhitelist**\
Only apply the text overrides or glitch effect on the set door states. Note: not all of these door states may be applicable.
- Type: eDoorStatus[] (enum)
- Accepted values:
  - None
  - Closed
  - Closed_BrokenCantOpen
  - Closed_LockedWithKeyItem
  - Closed_LockedWithChainedPuzzle_Alarm
  - Closed_LockedWithChainedPuzzle
  - Closed_LockedWithPowerGenerator
  - Closed_LockedWithNoKey
  - ChainedPuzzleActivated
  - Unlocked
  - Open
  - Destroyed
  - GluedMax
  - TryOpenStuckInGlue
  - TryOpenStuckBroken
  - Closed_LockedWithBulkheadDC
  - Opening

**GlitchMode**\
Apply a glitch effect to the interaction text, when active. 
- Type: GlitchMode (enum)
- Default: "None"
- Accepted values:
  - "None": No active glitch effect.
  - "Style1": <br>![](https://github.com/Inas-07/EOSExt_SecDoor/raw/main/PreviewImages/QQ%E6%88%AA%E5%9B%BE20240517172857.png)
  - "Style2": Randomly replaces some characters in the text with hex for a frame.
