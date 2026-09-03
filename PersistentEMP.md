Define regions of the level which are under a constant EMP effect, if active. PersistentEMPs are initially disabled on elevator land. Compatible with the AWO [SetLightDataInZone](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#setlightdatainzone) event.

# Template
```json
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      "pEMPIndex": 0,
      "Position": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
      },
      "Range": 0.0,
      "ItemToDisable": {
        "BioTracker": true,
        "PlayerHUD": true,
        "PlayerFlash": true,
        "EnvLight": true,
        "GunSight": true,
        "Sentry": true,
        "Map": true
      }
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**pEMPIndex**\
Non-negative index used as an identifier in events, required.
- Type: uint

**Position**\
The EMP effect is a sphere centered at the Position field.
- Type: Vector3
- Default: Vector3.zero

**Range**\
The EMP effect is a sphere with its radius defined by the Range field. Should be non-zero.
- Type: float
- Default: 0.0

**ItemToDisable**\
Toggle the types of items affected by the EMP effect. 

# Events
## Instant_Shock
Trigger a temporary EMP effect centered at Position for the set Duration. It is a sphere with a radius of the FogTransitionDuration field. All possible ItemsToDisable will be affected.

```json
{
  "Type": 300,
  "Duration": 0.0, 
  "Position": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "FogTransitionDuration": 0.0 
}
```

## Toggle_PEMP_State
Enable or disable PersistentEMP definitions using the Enabled field. The Count field corresponds to the pEMPIndex field in the definition.

```json
{
  "Type": 301, 
  "Count": 0,
  "Enabled": true
}
```