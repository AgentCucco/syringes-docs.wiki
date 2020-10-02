```lua
MOD_SYRINGES.TOT_SYR.SyringeName = MOD_SYRINGES.GetSyringeIdByName("Syringe Name")
```
Registering a new syringe is as simple as registering a new item when modding normally.

* `MOD_SYRINGES.GetSyringeIdByName(str)` works similar to how the vanilla functions work, it takes a string, and if that string doesn't exist in the database, it creates a new entry.