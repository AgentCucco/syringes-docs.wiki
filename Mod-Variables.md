This mod has some useful functions and variables you can (and should) access at all times.

```lua
EntityPlayer:GetData().SyringePIdx
```
* This variable determines the player index, used for true coop.
* This attribute is usually handled internally by the mod and should not be messed with.

```lua
M_SYR.PlayerSyringeEffects
```
* A table of contents, containing all of the syringe effects the player has active.
* The table is split into 4 subtables, one for each player.
* The effects are listed by Syringe ID (as a string), so you can access them by doing `M_SYR.PlayerSyringeEffects[player:GetData().SyringePIndex][tostring(SyringeID)]`
```lua
M_SYR.TYPES
```
* A table of contents, containing all of the different syringe type enumerations.
  * Positive = 1
  * Negative = 2
  * Neutral = 3
```lua
M_SYR.TOT_SYR
```
* A table of contents, containing all of the registered syringes by order of ID.
* Primary tool for adding modded syringes.
```lua
M_SYR.EFF_TAB
```
* A table of contents, containing all of the registered syringe effects, by order of ID.
* Primary tool for adding modded syringes.
```lua
M_SYR.SyringePool
```
* Determines the total syringe pool based off all the non-exclusive syringes in the mod.
* Goes in order of index, not ID. Every index has the ID of the syringe chosen.
* Only used internally by the mod, there's not much use for it for mods.
* !!! This table is read only, attempting to modify it might crash the game or break the mod.
```lua
M_SYR.CurrentRunPool
```
* Determines the syringe pool for your current run.
* Goes in order of index, not ID. From 1 to 13.
* Every entry has 3 attributes:
  * Color: The color attached to the syringe.
  * Syringe: The `M_SYR.EFF_TAB` entry attached to the syringe.
  * Known: Whether or not the syringe has been discovered.
* ! Modifying this table is not recommended, unless you are doing a Withdrawal syringe effect.
```lua
M_SYR.CurrentIDPool
```
* Determines de syringe pool for your current run, ordered by Syringe Colors.
* Goes in order of ID, not index.
* Useful for getting the syringe effect when only provided by the Syringe Color (card subtype).
* Each entry has 2 attributes:
  * Index: The index of the entry (to locate it in the CurrentRunPoolTable), goes from 1 to 13.
  * Syringe: The `M_SYR.EFF_TAB` entry attached to the syringe.
* ! Modifying this table is not recommended, unless you are doing a Withdrawal syringe effect.