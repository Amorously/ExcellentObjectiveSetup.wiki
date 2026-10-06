Create custom counters, flag enums, or unique references which execute warden events. You could use this module to help free up condition indexes. 

# Template
```json
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      "WorldEventObjectFilter": "",
      "StartingCount": 0,
      "MinCount": -2147483648,
      "MaxCount": 2147483647,
      "IncrementOnPlayerDowned": false,
      "OnReached": [
        {
          "Count": -1,
          "ExecuteOnce": false,
          "EventsOnReached": []
        }
      ]
    }
  ]
}
```

# Data
**MainLevelLayout**\
The ID of your LevelLayoutDataBlock for the main layer in reality, required.
- Type: uint

**WorldEventObjectFilter**\
Name of this objective counter definition, used as an identifier in events. Not actually a world event object.
- Type: string

**StartingCount**\
The 32 bit integer value the counter will start at. 
- Type: int
- Default: 0

**MinCount**\
The minimum value the counter can go to. If you try to decrease, set, or jump the counter to a value lower than MinCount, it will not go lower than MinCount and will execute any EventsOnReached for MinCount if ExecuteOnce is false.
- Type: int
- Default: -2147483648

**MaxCount**\
The maximum value the counter can go to. If you try to increase, set, or jump the counter to a value higher than MaxCount, it will not go higher than MaxCount and will execute any EventsOnReached for MaxCount if ExecuteOnce is false.
- Type: int
- Default: 2147483648

**IncrementOnPlayerDowned**\
If true, this counter will increase by 1 every time a player goes down.
- Type: bool
- Default: false

**OnReached**\
Events to execute when the counter reaches a certain value. If the counter is increased/decreased by a large amount with the 'ChangeCounter' event, all OnReached events will be executed sequentially. An OnReached block can be run multiple times potentially if the ExecuteOnce field is false. Note: you can have multiple OnReached blocks with the same Count field value.

**Count**\
Value to execute warden events when the counter reaches the specified value.
- Type: int

**ExecuteOnce**\
If set to true, this block's EventsOnReached will only be run once until reset on level redrop or checkpoint.\
Note: only 1024 ExecuteOnce entries can be network synced, per counter. Any over that limit will still be tracked but cannot sync.
- Type: bool
- Default: false

**EventsOnReached**\
A list of warden events to execute when the counter reaches this Count field value.
- Type: List[WardenObjectiveEventData]

# Events
## ChangeCounter
Increase or decrease the current value of the objective counter by the Count field. Each OnReached block from ±1 of the current value to the new value will be executed.

```json
{
   "Type": 500,
   "WorldEventObjectFilter": "",
   "Count": 0
}
```

## SetCounter
Change the current value of the objective counter to the value of the Count field. Only OnReached block(s) of the new value will be executed. Useful if you wish to reference to a complex list of events multiple times elsewhere. 

```json
{
   "Type": 501,
   "WorldEventObjectFilter": "",
   "Count": 0
}
```

## JumpCounter
Increase or decrease the current value of the objective counter by the Count field. However, only OnReached block(s) of the new value will be executed. Useful if you wish to create a flag enum.

```json
{
   "Type": 502,
   "WorldEventObjectFilter": "",
   "Count": 0
}
```