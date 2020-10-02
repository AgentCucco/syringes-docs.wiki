## Registering a new Effect.
```lua
MOD_SYRINGES.EFF_TAB[MOD_SYRINGES.TOT_SYR.SyringeName] = {
    ID = MOD_SYRINGES.TOT_SYR.SyringeName, -- 
    Type = MOD_SYRINGES.TYPES.Positive,
    Name = "Syringe Name",
    Description = "Syringe Name",
    EIDDescription = "\3 Does a funny effect",
    Duration = 1800,
    Counterpart = MOD_SYRINGES.TOT_SYR.DPSDampener,
    Weight = 1,
    Exclusive = true,
	
    Effect = {
        {
            Function = function()
                -- Runs while the effect is active
            end,
            Callback = callback,
            Arg1 = value,
        },
    },
	
    OnUse = function(idx)
        -- Initialize the syringe.
    end,
	
    Post = function(player)
        -- Runs after the effect is depleted.
    end,
}
```
In order to add your effect to the pool, and properly attach it to your syringe, you need to add it to the corresponding index of my Effect Table. this is done by writing `MOD_SYRINGES.EFF_TABLE[Index] = {}`, where Index equals your custom ID, as seen above.

* ID: The ID previously registered with GetSyringeIdByName().
* Type: The type of syringe you want it to be, there's 3 types.
  * Positive: Gives a buff to the player, will proc a Withdrawal effect.
  * Negative: Gives a debuff to the player, will be replaced by Dealers' Jacket.
  * Neutral: Gives both a buff and debuff to the player, will not be replaced by Dealers' Jacket and won't proc a Withdrawal effect.
* Name: The name you want your syringe to have when held on your inventory, or using External Item Descriptions.
* Description: The description you want your syringe to show when holding TAB.
* EIDDescription: The External Item Description's description you want your syringe to have (check EID's documentation to learn the format).
* Duration: Duration is written in frames, there's 30 frames per second. For example 1800 equals 60 seconds.
* Counterpart (optional): Used for the mod to know what positive or negative counterpart your syringe should have.
* Weight: The rarity of your syringe, how often do you want it to spawn. Default is 1.
* Exclusive (optional): If you want your syringe to not be found by normal means. Usually used for unique counterparts.

## Effect Functions
Those are the main arguments used to register a new syringe effect, however there's 3 other arguments that dictate the internal workings of your syringe.

* Effect: Is a table of contents, every index represents a callback.
  * ```lua
    Effect = {
        {
            Function = function(_, player) -- the blank space is necessary, for context [mod:function(player)] is the same as [mod.function(_, player)].
                -- This bit of code is useful if you want to make your mod True Co-op compatible.
                local self = MOD_SYRINGES.EFF_TAB[MOD_SYRINGES.TOT_SYR.SyringeName]
                if not player:GetData().SyringeEffects[self.ID] then return end

                -- The actual effect.
                player.Damage = player.Damage * 1.5
            end,
            Callback = ModCallbacks.MC_EVALUATE_CACHE,
            Arg1 = CacheFlag.CACHE_DAMAGE,
        },
        {
            Function = function(_, player, amount, flags, source)
                local self = MOD_SYRINGES.EFF_TAB[MOD_SYRINGES.TOT_SYR.SyringeName]
                if not player:GetData().SyringeEffects[self.ID] then return end

                if not source.Entity:IsBoss() then
                    return false
                end
            end,
            Callback = ModCallbacks.MC_ENTITY_TAKE_DMG,
            Arg1 = EntityType.ENTITY_PLAYER,
        },
    },
    ```
  * You can have as many functions as you want in your Effect table, but you need to write them like this, one for each subtable, and only one.
  * This argument is mandatory.
* OnUse: Unlike Effect, it's not a table, it's just a standalone function. This is usually used to initialize any variables your syringe needs, and also proc a sound.
  * ```lua
    OnUse = function(idx)
        -- Initialize the syringe.
        local player = MOD_SYRINGES.GetPlayerUsingActive()
        local pData = player:GetData()
        player:AnimateCard(idx, "UseItem") -- Used for Neutral syringes
        pData.HoldingSyringe = idx -- Used for Neutral syringes
        MOD_SYRINGES.PlayNeutral(pData.SyringePIdx, idx) -- Used for Neutral syringes
        Sfx:Play(SoundEffect.SOUND_THUMBSUP, 1, 0, false, 1)
    end,
    ```
  * This function always passes the Syringe Color as an argument.
  * This argument is mandatory.
* Post: Used for triggering an effect when the syringe timer runs out.
  * ```lua
    Post = function(player)
        player:AddCacheFlags(CacheFlag.CACHE_DAMAGE | CacheFlag.CACHE_FIREDELAY)
        player:EvaluateItems()
    end,
    ```
  * This function always passes the player as an argument, so no need to register them.
  * This argument is optional.