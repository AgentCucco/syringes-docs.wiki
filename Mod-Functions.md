## Register a new Syringe.
```lua
M_SYR.GetSyringeIdByName(name):
```
* If the syringe already exists, returns the ID attached to it, if it doesn't, registers a new syringe.
* `name`: A string value, used to identify your syringe.
* **Example:**
```lua
M_SYR.TOT_SYR.SyringeName = M_SYR.GetSyringeIdByName("Syringe Name")
```

## Adding a syringe to Encyclopedia.
```lua
Encyclopedia.AddSyringe(itemTab)
```
* **`ItemTab`: 'table'. A table containing the main arguments for the item.**

List of arguments in `ItemTab`:
* [General Pocket item arguments](https://github.com/AgentCucco/encyclopedia-docs/wiki/Adding-Pocket-items)
* `ID`: 'number'. The ID of your syringe. (Registered with GetSyringeIDByName)

**Note: Make sure to ONLY call this function after adding your syringe to M_SYR.EFF_TAB, otherwise the mod will error.**

## Get the player using an item or card.
```lua
M_SYR.GetPlayerUsingActive(itemID)
```
* Will check which player is currently holding an item, card or pill in the air.
* `itemID`: If provided, it will only check which player is specifically holding that collectible.
* **Example:**
```lua
-- Syringe effect setup
    OnUse = function(idx)
        local player = M_SYR.GetPlayerUsingItem()
        player:AddHearts(2)
    end
-- Syringe effect setup end
```

## Play a Neutral syringe animation
```lua
M_SYR.PlayNeutral(pIndex, sIndex)
```
* Will play the player pickup animation for a syringe, commonly used when a Neural syringe is used.
* `pIndex`: Is the player index, to know which player called the function (pData.SyringePIdx).
* `sIndex`: The syringe color (card subtype).
* **Example:**
```lua
-- Syringe effect setup
    OnUse = function(idx)
        local player = M_SYR.GetPlayerUsingItem()
        M_SYR.PlayNeutral(player, idx)
        Sfx:Play(SoundEffect.SOUND_THUMBSUP, 1, 0, false, 1)
    end
-- Syringe effect setup end
```

## Check if the player has an active syringe effect
```lua
M_SYR.CheckForEffect(player, syrID)
```
* Returns `true` if the player has the specified syringe effect active, returns `nil` otherwise.
* `player`: The player that called the function.
* `syrID`: The syringe effect (syringe ID).
* **Example:**
```lua
-- Syringe effect setup
Function = function(_, player)
    local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.MySyringe]
    if not M_SYR.CheckForEffect(player, self.ID) then return end
    
    player.Damage = player.Damage * 1.5
end,
Callback = ModCallbacks.MC_EVALUATE_CACHE,
Arg1 = CacheFlag.CACHE_DAMAGE,
-- Syringe effect setup end
```

## Get the duration of an active syringe effect
```lua
M_SYR.GetDuration(player, syrID, getnil)
```
* Returns the current duration of a syringe effect, if the effect is depleted, returns 0.
* `player`: The player that called the function.
* `syrID`: The syringe effect (syringe ID).
* `getnil`: If provided, the function will return nil if the effect is depleted, instead of 0.
* **Example:**
```lua
-- Syringe effect setup
Function = function(_, player)
    local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.MySyringe]
    local Timer = M_SYR.GetDuration(player, self.ID, true)
    if not Timer then return end
    
    if Timer % 300 == 0 then
        player:TakeDamage(1, DamageFlag.DAMAGE_RED_HEARTS, EntityRef(player), 0)
    end
end,
Callback = ModCallbacks.MC_POST_PEFFECT_UPDATE,
-- Syringe effect setup end
```

## Change or set a duration for a syringe effect
```lua
M_SYR.SetDuration(player, syrID, duration)
```
* Sets a duration for a specified syringe.
* `player`: The player that called the function.
* `syrID`: The syringe effect (syringe id).
* `duration`: The duration you want to set the effect to (Only uses `integers`).
* **Example:**
```lua
-- Syringe effect setup
Function = function(_, pill)
    local player = M_SYR.GetPlayerUsingItem()
    local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.MySyringe]

    if pill == PillEffect.PILLEFFECT_BAD_TRIP then
        M_SYR.SetDuration(player, self.ID, math.floor(self.Duration - 150))
    else
        M_SYR.SetDuration(player, self.ID, math.floor(self.Duration + 300))
    end
end,
Callback = ModCallbacks.MC_USE_PILL,
-- Syringe effect setup end
```

## Change a syringe's description or name.
```lua
M_SYR.UpdateDescription(syrID, description, name)
```
* Sets a duration for a specified syringe.
* `syrID`: The syringe effect (syringe id).
* `description`: A string used to define the syringe description. Uses EID format.
* `name`: A string used to define the syringe name.
* **Example:**
```lua
-- Syringe effect setup
    OnUse = function(idx)
        -- Initialize the syringe.
        local player = M_SYR.GetPlayerUsingActive()
        local CurSyringe = M_SYR.CurrentIDPool[idx]
        local self = M_SYR.EFF_TAB[CurSyringe.Syringe]
        player:AnimateSad()
        Sfx:Play(SoundEffect.SOUND_THUMBS_DOWN, 1, 0, false, 1)
        
        player:AddCoins(-1)
        
        -- Reset the old good syringe.
        M_SYR.CurrentIDPool[idx].Syringe = self.Counterpart
        M_SYR.CurrentRunPool[CurSyringe.Index].Syringe = self.Counterpart
        
        local self2 = M_SYR.EFF_TAB[self.Counterpart]
        M_SYR.UpdateDescription(idx, self2.EIDDescription, self2.Name)
    end,
-- Syringe effect setup end
```