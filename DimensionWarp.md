A rudimentary, customizable warp event definition.

# Template
```json
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      "WorldEventObjectFilter": "",
      "DimensionIndex": "Reality",
      "OnWarp": {
        "WarpTeam_WarpAllWarpableBigPickupItems": true,
        "WarpRange_WarpDeployedSentryOutsideRange": true,
        "WarpItemsInZone_OnlyWarpWarpable": true
      },
      "Locations": []
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**WorldEventObjectFilter**\
Name of this warp definition, used as an identifier in events. Not actually a world event object.
- Type: string

**DimensionIndex**\
Dimension to warp to/in.
- Type: eDimensionIndex (enum)
- Default: 0

**WarpTeam_WarpAllWarpableBigPickupItems**\
When executing 'WarpTeam' events, teleport all warpable objects as well.
- Type: bool 
- Default: true

**WarpRange_WarpDeployedSentryOutsideRange**\
When executing 'WarpRange' events, if a player's sentry is deployed outside of the specified range then return it to the player.
- Type: bool
- Default true

**WarpItemsInZone_OnlyWarpWarpable**\
When executing 'WarpItemsInZone' events, teleport only warpable items.
- Type: bool
- Default: true

**Locations**\
Each index in the list corresponds to the lobby join order from first to last. At least 1 position is required. 

```jsonc
"Locations": [
    { // warp location for 1st player (host)
        "Position": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0  
        },
        "LookDir": 0  // acceptable values (int): 0 (forward), 1 (backward), 2 (left), 3 (right)
    },    
    { // warp location for 2nd player... and so on
        // .........
    }
]
```

# Events
## WarpTeam
Warp the full team to the specified locations. Deployed sentries will be picked up. By enabling WarpTeam_WarpAllWarpableBigPickupItems, all warpable objects will be teleported.
```json
{
  "Type": 160, 
  "WorldEventObjectFilter": ""
}
```

## WarpRange
Teleport all players and warpable objects in the specified range. *Range* is a sphere centered at the Position field, with radius defined by the FogTransitionDuration field. By enabling WarpRange_WarpDeployedSentryOutsideRange, sentries deployed outside of this range will be returned to their player.
```json
{ 
    "Type": 161, 
    "WorldEventObjectFilter": "",
    "Position": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
    },
    "FogTransitionDuration": 0.0 
}
```

## WarpItemsInZone
Teleport all warpable objects in the specified zone. This event is often used in conjunction with the prior events.
```json
{ 
  "Type": 162,
  "WorldEventObjectFilter": "",
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0
}
```