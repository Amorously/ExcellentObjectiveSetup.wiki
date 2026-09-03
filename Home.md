# Quickstart Guide
Welcome to the ExcellentObjectiveSetup wiki! EOS allows you to setup and add custom objectives without using warden objectives. This mod is a branching fork of Inas07's [ExtraObjectiveSetup](https://thunderstore.io/c/gtfo/p/Inas07/ExtraObjectiveSetup/). See the Thunderstore page for more details. If you have not used MTFO or mods with custom datablocks before, click here!

# Custom Files
ExcellentObjectiveSetup datablocks are backwards compatible and share the same directory with ExtraObjectiveSetup (with the exception of color fields). EOS is split up into different modules. Each subfolder corresponds to a different module; you should create one file per level. After launching the game once, EOS will generate a template file for each module. DO NOT save any data in the template files. They will be wiped clean and regenerated after another game launch. 

On-the-fly edits (aka LiveEdit) is supported, you simply need to redrop into a level to see the changes. For some modules they will update mid-level. 

The following is a list of the modules. For additional documentation on these modules and their fields, see their individual pages.

# Modules
## EOS Warden Events
List of EOS warden events.

## ActivateSmallHSU
Setup HSU activators without a warden objective.

## DimensionWarp
Customizable warp events.

## EventsOnBossDeath
Execute warden events on enemy deaths.

## EventsOnScoutScream
Execute warden events on scout screams, and block scout waves.

## ExtraExpeditionSettings
Miscellaneous features.

## GeneratorCluster
Setup generator clusters without a warden objective.

## IndividualGenerator
Override and reposition generators, and execute warden events on cell insertion.

## NavigationalSpline
Create custom scan splines without chained puzzles.

## ObjectiveCounter
Create custom counters, flag enums, and references which execute warden events.

## PersistentEMP
Define regions of a layout which are under a constant EMP effect.

## ReactorShutdown
Setup reactor shutdowns without a warden objective.

## ReactorStartup
Override and customize reactor startup warden objectives.

## SecDoorIntText
Replace or add text and glitch effects to security door interaction text.

## SecuritySensor
Setup custom security sensors which execute warden events without Unity. 

## TerminalPosition
Reposition terminals.

## TerminalUplink
Setup normal and corrupted uplinks without a warden objective.

## ThermalSight
Override shader settings for thermal sights.