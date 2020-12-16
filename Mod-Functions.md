## Register a new Syringe.
```lua
M_SYR.GetSyringeIdByName(name):
```
* If the syringe already exists, returns the ID attached to it, if it doesn't, registers a new syringe.
* `name`: A string value, used to identify your syringe.
* **Example**
```lua
M_SYR.TOT_SYR.SyringeName = M_SYR.GetSyringeIdByName("Syringe Name")
```

## Get the player using an item or card.
```lua
M_SYR.GetPlayerUsingActive(itemID)
```
* Will check which player is currently holding an item, card or pill in the air.
* `itemID`: If provided, it will only check which player is specifically holding that collectible.
* **Example**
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
* **Example**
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
* `sIndex`: The syringe color (card subtype).
* **Example**
```lua
Effect = {
    [1] = {
        Function = function(_, player)
            local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.DPSBoost]
            if not M_SYR.CheckForEffect(player, self.ID) then return end
            
            player.Damage = player.Damage * 1.7
        end,
        Callback = ModCallbacks.MC_EVALUATE_CACHE,
        Arg1 = CacheFlag.CACHE_DAMAGE,
    },
},
```

## M_SYR.GetDuration(player, syrID, getnil)
```lua
M_SYR.CheckForEffect(player, syrID)
```
* Returns the current duration of a syringe effect, if the effect is depleted, returns 0.
* `player`: The player that called the function.
* `sIndex`: The syringe color (card subtype).
* `getnil`: If provided, the function will return nil if the effect is depleted, instead of 0.
* **Example**
```lua
Function = function(_, player)
    local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.HungryGoop]
    local Timer = M_SYR.GetDuration(player, self.ID, true)
    if not Timer then return end
    
    if Timer > 60 then
        player:SetColor(Color(0.33, 0.33, 0.33, 1, 0, 0, 0), 1, 0, false, true)
    else
        local Mult = 0.33 + (0.03 * (Timer % 10))
        player:SetColor(Color(Mult, Mult, Mult, 1, 0, 0, 0), 1, 0, false, true)
    end
end,
Callback = ModCallbacks.MC_POST_PEFFECT_UPDATE,
```