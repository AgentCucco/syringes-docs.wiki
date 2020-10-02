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
        [1] = {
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
* Exclusive: If you want your syringe to not be found by normal means. Usually used for unique counterparts.

Those are the main arguments used to register a new syringe effect, however there's 3 other arguments that dictate the internal workings of your syringe.

* Effect: Is a table of contents, every index represents a callback.
  * ```lua
    
		[1] = {
			Function = function()
				-- Runs while the effect is active
			end,
			Callback = callback,
			Arg1 = value,
		},
```