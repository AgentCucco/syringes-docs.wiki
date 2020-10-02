## Intro
This is a list of examples for every type of syringe the mod supports, for more examples, check the main.lua of the mod.

## Positive
```lua
M_SYR.TOT_SYR.DPSBoost = M_SYR.GetSyringeIdByName("DPS Boost")

M_SYR.EFF_TAB[M_SYR.TOT_SYR.DPSBoost] = {
    ID = M_SYR.TOT_SYR.DPSBoost,
    Type = M_SYR.TYPES.Positive,
    Name = "DPS Boost",
    Description = "DPS Boost",
    EIDDescription = "\1 x1.7 Damage #\1 x0.7 Tear Delay",
    Duration = 1800,
    Counterpart = M_SYR.TOT_SYR.DPSDampener,
    Weight = 1,
    
    Effect = {
        [1] = {
            Function = function(_, player)
                local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.DPSBoost]
                if not player:GetData().SyringeEffects[self.ID] then return end
                
                player.Damage = player.Damage * 1.7
            end,
            Callback = ModCallbacks.MC_EVALUATE_CACHE,
            Arg1 = CacheFlag.CACHE_DAMAGE,
        },
        [2] = {
            Function = function(_, player)
                local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.DPSBoost]
                if not player:GetData().SyringeEffects[self.ID] then return end
                
                player.MaxFireDelay = math.ceil(player.MaxFireDelay * 0.7)
            end,
            Callback = ModCallbacks.MC_EVALUATE_CACHE,
            Arg1 = CacheFlag.CACHE_FIREDELAY,
        },
    },
    
    OnUse = function(idx)
        -- Initialize the syringe.
        local player = M_SYR.GetPlayerUsingActive()
        player:AnimateHappy()
        Sfx:Play(SoundEffect.SOUND_POWERUP_SPEWER, 1, 0, false, 1)
        
        player:AddCacheFlags(CacheFlag.CACHE_DAMAGE | CacheFlag.CACHE_FIREDELAY)
        player:EvaluateItems()
    end,
    
    Post = function(player)
        player:AddCacheFlags(CacheFlag.CACHE_DAMAGE | CacheFlag.CACHE_FIREDELAY)
        player:EvaluateItems()
    end,
}
```

## Negative
```lua
M_SYR.TOT_SYR.Diuretic = M_SYR.GetSyringeIdByName("Diuretic")

M_SYR.EFF_TAB[M_SYR.TOT_SYR.Diuretic] = {
    ID = M_SYR.TOT_SYR.Diuretic,
    Type = M_SYR.TYPES.Negative,
    Name = "Diuretic",
    Description = "Diuretic",
    EIDDescription = "\2 50% of tears fired will not spawn",
    Duration = 1200,
    Counterpart = M_SYR.TOT_SYR.Electrolytes,
    Weight = 1,
    
    Effect = {
        [1] = {
            Function = function(_, tear)
                if (not tear.Parent) or (tear.Parent.Type ~= EntityType.ENTITY_PLAYER) then return end
            
                local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.Diuretic]
                
                if tear.Parent:GetData().SyringeEffects[self.ID] and ModRNG:RandomFloat() > 0.5 then
                    tear:Remove()
                end
            end,
            Callback = ModCallbacks.MC_POST_FIRE_TEAR,
        },
    },
    
    OnUse = function(idx)
        -- Initialize the syringe.
        local player = M_SYR.GetPlayerUsingActive()
        player:AnimateSad()
        Sfx:Play(SoundEffect.SOUND_THUMBS_DOWN, 1, 0, false, 1)
    end,
}
```

## Neutral
```lua
M_SYR.TOT_SYR.VampiricBlood = M_SYR.GetSyringeIdByName("Vampiric Blood")

M_SYR.EFF_TAB[M_SYR.TOT_SYR.VampiricBlood] = {
    ID = M_SYR.TOT_SYR.VampiricBlood,
    Type = M_SYR.TYPES.Neutral,
    Name = "Vampiric Blood",
    Description = "Vampiric Blood",
    EIDDescription = "\1 Every kill restores 1/2 a red heart #\2 You lose 1/2 red heart every 10 seconds",
    Duration = 2400,
    Weight = 1,
    
    Effect = {
        [1] = {
            Function = function(_, player)
                local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.VampiricBlood]
                local Timer = player:GetData().SyringeEffects[self.ID]
                if not Timer then return end
                
                --= Every 10 seconds, deal damage.
                if Timer % 300 == 0 then
                    --= If the player has more than 1hp before womb, or 2 hp after womb.
                    if (game:GetLevel():GetStage() < LevelStage.STAGE4_1 and player:GetHearts() > 1) or player:GetHearts() > 2 then
                        player:TakeDamage(1, DamageFlag.DAMAGE_RED_HEARTS, EntityRef(player), 0)
                    end
                end
            end,
            Callback = ModCallbacks.MC_POST_PEFFECT_UPDATE,
        },
        [2] = {
            Function = function(_, entity)
                local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.VampiricBlood]
                
                for p = 0, game:GetNumPlayers() - 1 do
                    local player = Isaac.GetPlayer(p)
                    
                    if player:GetData().SyringeEffects[self.ID] then
                        player:AddHearts(1)
                        Sfx:Play(SoundEffect.SOUND_VAMP_GULP, 1, 0, false, 1)
                        Isaac.Spawn(EntityType.ENTITY_EFFECT, EffectVariant.HEART, 0, player.Position - Vector(0, 60 * player.SpriteScale.Y), Vector(0 ,0), player)
                    end
                end
            end,
            Callback = ModCallbacks.MC_POST_NPC_DEATH,
        },
    },
    
    OnUse = function(idx)
        -- Initialize the syringe.
        local player = M_SYR.GetPlayerUsingActive()
        local pData = player:GetData()
        player:AnimateCard(idx, "UseItem")
        pData.HoldingSyringe = idx
        M_SYR.PlayNeutral(pData.SyringePIdx, idx)
        Sfx:Play(SoundEffect.SOUND_THUMBSUP, 1, 0, false, 1)
    end,
}
```

## Exclusive Positive
```lua
M_SYR.TOT_SYR.GoldRush = M_SYR.GetSyringeIdByName("Gold Rush")

M_SYR.EFF_TAB[M_SYR.TOT_SYR.GoldRush] = {
    ID = M_SYR.TOT_SYR.GoldRush,
    Type = M_SYR.TYPES.Positive,
    Name = "Gold Rush",
    Description = "Gold Rush",
    EIDDescription = "\1 Enemies drop coins on death",
    Duration = 600,
    Counterpart = M_SYR.TOT_SYR.GreedGenes,
    Exclusive = true,
    
    Effect = {
        [1] = {
            Function = function(_, entity)
                if entity.SpawnerType ~= 0 then return end
                local DropRng = RNG()
                DropRng:SetSeed(entity.DropSeed, 35)
                
                for i = 1, math.ceil(entity.MaxHitPoints / 20) do
                    Isaac.Spawn(EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_COIN, 1, entity.Position, Vector(SyrMod.random(-5, 5, DropRng), SyrMod.random(-5, 5, DropRng)), entity)
                end
            end,
            Callback = ModCallbacks.MC_POST_NPC_DEATH,
        },
    },
    
    OnUse = function(idx)
        -- Initialize the syringe.
        local player = M_SYR.GetPlayerUsingActive()
        player:AnimateHappy()
        Sfx:Play(SoundEffect.SOUND_POWERUP_SPEWER, 1, 0, false, 1)
    end,
}
```

## Exclusive Negative
```lua
M_SYR.TOT_SYR.UltraDampener = M_SYR.GetSyringeIdByName("Ultra Dampener")

M_SYR.EFF_TAB[M_SYR.TOT_SYR.UltraDampener] = {
    ID = M_SYR.TOT_SYR.UltraDampener,
    Type = M_SYR.TYPES.Negative,
    Name = "Ultra Dampener",
    Description = "Ultra Dampener",
    EIDDescription = "\2 -0.25 Speed #\2 -3.5 Range #\2 x1.1 Tear Delay #\2 x0.7 Damage #\2 -3 Luck",
    Duration = 1200,
    Counterpart = M_SYR.TOT_SYR.UltraBoost,
    Exclusive = true,
    
    Effect = {
        [1] = {
            Function = function(_, player, cacheFlag)
                local self = M_SYR.EFF_TAB[M_SYR.TOT_SYR.UltraDampener]
                if not player:GetData().SyringeEffects[self.ID] then return end
                
                if cacheFlag == CacheFlag.CACHE_SPEED then
                    player.MoveSpeed = player.MoveSpeed - 0.25
                    
                elseif cacheFlag == CacheFlag.CACHE_RANGE then
                    player.TearHeight = player.TearHeight + 3.5
                    player.TearFallingSpeed = player.TearFallingSpeed - 0.35
                    
                elseif cacheFlag == CacheFlag.CACHE_FIREDELAY then
                    player.MaxFireDelay = math.ceil(player.MaxFireDelay * 1.1)
                    
                elseif cacheFlag == CacheFlag.CACHE_DAMAGE then
                    player.Damage = player.Damage * 0.7
                    
                elseif cacheFlag == CacheFlag.CACHE_LUCK then
                    player.Luck = player.Luck - 3
                end
            end,
            Callback = ModCallbacks.MC_EVALUATE_CACHE,
        },
    },
    
    OnUse = function(idx)
        -- Initialize the syringe.
        local player = M_SYR.GetPlayerUsingActive()
        local CurSyringe = M_SYR.CurrentIDPool[idx]
        local self = M_SYR.EFF_TAB[CurSyringe.Syringe]
        player:AnimateSad()
        Sfx:Play(SoundEffect.SOUND_THUMBS_DOWN, 1, 0, false, 1)
        
        player:AddCacheFlags(CacheFlag.CACHE_SPEED | CacheFlag.CACHE_RANGE | CacheFlag.CACHE_FIREDELAY | CacheFlag.CACHE_DAMAGE | CacheFlag.CACHE_LUCK)
        player:EvaluateItems()
        
        -- Reset the old good syringe.
        M_SYR.CurrentIDPool[idx].Syringe = self.Counterpart
        M_SYR.CurrentRunPool[CurSyringe.Index].Syringe = self.Counterpart
        
        local self2 = M_SYR.EFF_TAB[self.Counterpart]
        
        __eidEntityDescriptions["5.300." .. tostring(idx)] = {self2.Name, self2.EIDDescription}
    end,
    
    Post = function(player)
        player:AddCacheFlags(CacheFlag.CACHE_SPEED | CacheFlag.CACHE_RANGE | CacheFlag.CACHE_FIREDELAY | CacheFlag.CACHE_DAMAGE | CacheFlag.CACHE_LUCK)
        player:EvaluateItems()
    end,
}
```