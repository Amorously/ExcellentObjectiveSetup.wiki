Setup a custom scan spline without an active chained puzzle. Note: these nav splines are not network-synced.

# Template
```json
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      "WorldEventObjectFilter": "",
      "RevealSpeedMulti": 1.0,
      "Splines": [
        {
          "From": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          },
          "To": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          }
        }
      ]
    }
  ]
}
```

# Data
**WorldEventObjectFilter**\
Name of this nav spline definition, used as an identifier in events. Not actually a world event object.
- Type: string

**RevealSpeedMulti**\
How fast the nav spline moves from From to To fields' positions.
- Type: float
- Default: 1.0

**Splines**\
A list of nav splines to reveal or hide, you can have multiple nav splines in a group. Both the From and To fields must be a valid position on nav mesh!

# Events
## ToggleSplineState
Activate, instantly reveal, or deactivate nav spline groups based on the Count field:
- 0, activate
- 1, instantaneous full reveal
- 2, deactivate

```json
{
  "Type": 610,
  "WorldEventObjectFilter": "",  
  "Count": 0
}
```