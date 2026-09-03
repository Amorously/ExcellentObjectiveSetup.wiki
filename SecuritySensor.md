Setup custom security sensors (R8D1, R8A2) which execute warden events when triggered, without needing to bake them into tiles as world event triggers in Unity. Sec sensors are initially enabled on elevator land.

# Template
```json
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      "Index": 4294967295,
      "SensorGroup": [
        {
          "Position": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          },
          "Radius": 2.3,
          "Color": "#EE1B0043",
          "Text": "S:_EC/uR_ITY S:/Ca_N",
          "TextColor": "#E2E6E5B5",
          "SensorType": "BASIC",
          "MovingSpeedMulti": 1.0,
          "MovingPosition": [
            {
              "x": 0.0,
              "y": 0.0,
              "z": 0.0
            }
          ]
        }
      ],
      "EventsOnTrigger": []
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**Index**\
Optional! If left at its default value of 4294967295, the index of each sensor group is based on its index in the definition list starting at 0. Otherwise, it is based on the unique value you set. Used in 'ToggleSensorGroup' events.
- Type: uint
- Default: 4294967295

**SensorGroup**\
These will completely rebuild themselves on LiveEdit!

**Position/Radius**\
Position and radius of the sec sensor cylinder graphic.

**Color**\
Color of the sec sensor.
- Type: Color
- Default: #EE1B0043

**Text**\
Text on the sec sensor. Accepts both a string or TextDB id.
- Type: LocaleText
- Default: "S:_EC/uR_ITY S:/Ca_N"

**TextColor**\
Color of the text on the sec sensor.
- Type: Color
- Default: #E2E6E5B5

**SensorType**\
Whether the sec sensor is stationary, or constantly moving through an area similar to a T scan.
- Type: SensorType (enum)
- Default: "BASIC"
- Accepted values: 
  - "BASIC"
  - "MOVEABLE"

**MovingSpeedMulti**\
If the sec sensor is MOVEABLE, changes how fast the sec sensor moves. 
- Type: float
- Default: 1.0

**MovingPosition**\
List of positions a MOVEABLE sec sensor will move to. You may want to make the positions loop so the sensor moves seemlessly. [CConsole](https://thunderstore.io/c/gtfo/p/GTFOModding/CConsole/) TScanHelper is a good tool to create paths.

**EventsOnTrigger**\
A list of warden events to execute when a new (human) player triggers a sec sensor.
- Type: List<WardenObjectiveEventData>

# Events
## ToggleSensorGroup
Toggle all sec sensors in a group with index of Count field using the Enabled field. False disables the group and true enables it.

```json
{
  "Type": 400, 
  "Count": 0,  
  "Enabled": false
}
```

## ToggleAllSensorGroups
Toggle every sec sensor group in the level using the Enabled field. False disables every group and true enables enables them.

```json
{
  "Type": 401, 
  "Enabled": false
}
```