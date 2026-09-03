# EOS Warden Events
## Event Pipeline
1. Event is activated\
  a. Event data is sent to WardenObjectiveManager\
  b. Event may be intercepted by EOS or other plugins\
  c. Event data is redirected to WorldEventManager\
  d. Event may be intercepted by AWO
2. Validate Type
3. Wait for Delay\
  a. If EOS event, terminate active delayed event on checkpoint reload
4. Check Condition*
5. Display WardenIntel
6. Play dialogue event
7. Play sound event\
  a. Display SoundSubtitle, if there is a SoundID
8. Execute event

*<u>NOTE</u>: EOS events check Condition **AFTER** Delay. Vanilla events check Condition **BEFORE** Delay.

For terminal commands, [click here](https://gtfo-modding.gitbook.io/wiki/reference/nested-types/customterminalcommand#commandevents-list-wardenobjectiveeventdata-nested-type_) for more info. Note that the Trigger field affects the order of events executing in terminal commands and reactor startups. Some events do not support checkpoints, late joins, or host migration.

Unlike [AdvancedWardenObjective](https://thunderstore.io/c/gtfo/p/hirnukuono/AdvancedWardenObjective/) (AWO), EOS does not inject its own custom data into warden event blocks. This is why you may see some EOS events use fields such as WorldEventObjectFilter or FogTransitionDuration. Fields which execute warden events in EOS datablocks are compatible with AWO events, and vice versa. For executing EOS events in EventsOnTrigger fields, you have to nest them in an AWO [NestedEvent](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#nestedevent). 

## Additional Events
### SetTerminalCommand
Toggle terminal command visibility, similar to the vanilla [Type 21](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Quickstart-%E2%80%90-Warden-Events#setterminalcommand) event but without a world event object requirement. If Enabled is true the command is visible. If false it is hidden. The Count field is used here as an instance index.\
Should correspond to the TerminalPlacements + SpecificTerminalSpawnDatas lists in LevelLayoutDB for the zone. Reactor terminals will always be the last index terminal the zone.

```json
{
    "Type": 600,
    "DimensionIndex": 0,
    "Layer": 0,
    "LocalIndex": 0,
    "Count": 0,
    "Enabled": false,
    "TerminalCommand": "UniqueCommand1" 
}
```
<details>
  <summary>TerminalCommands (Expand)</summary>

```
None = 0,
Help = 1,
Commands = 2,
Cls = 3,
Exit = 4,
Open = 5,
Close = 6,
Activate = 7,
Deactivate = 8,
EmptyLine = 9,
InvalidCommand = 10,
DownloadData = 11,
ViewSecurityLog = 12,
Override = 13,
DisableAlarm = 14,
Locate = 15,
ActivateBeacon = 16,
Find = 17,
ShowList = 18,
Query = 19,
Ping = 20,
ReactorStartup = 21,
ReactorVerify = 22,
ReactorShutdown = 23,
WardenObjectiveSpecialCommand = 24,
TerminalUplinkConnect = 25,
TerminalUplinkVerify = 26,
TerminalUplinkConfirm = 27,
ListLogs = 28,
ReadLog = 29,
Start = 30,
TryUnlockingTerminal = 31,
WardenObjectiveGatherCommand = 32,
TerminalCorruptedUplinkConnect = 33,
TerminalCorruptedUplinkVerify = 34,
TimedConnectionSend = 35,
TimedConnectionVerify = 36,
UsedCommand = 37,
UniqueCommand1 = 38,
UniqueCommand2 = 39,
UniqueCommand3 = 40,
UniqueCommand4 = 41,
UniqueCommand5 = 42,
Info = 43,
MAX_COUNT = 44
```

</details>

### ToggleTerminalState
Individually toggle interactability of terminals, similar to the AWO [SetBlackoutEnabled](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(10k)#setblackoutenabled) event. If Enabled is true the terminal is active. If false it is inactive. The Count field is used here as an instance index.\
Should correspond to the TerminalPlacements + SpecificTerminalSpawnDatas lists in LevelLayoutDB for the zone. Reactor terminals will always be the last index terminal the zone.

```json
{
  "Type": 601,
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 0,
  "Count": 0,
  "Enabled": true 
}
```