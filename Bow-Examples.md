# A Bow That Only Uses Spectral Arrow
```js
StartupEvents.registry("item", event => {
    event.create("spectral_bow", "bow")
    .bow(bow => {
        bow.modifyBow(attribute => {
            attribute.ammo((itemStack) => {
                return itemStack.is(Items.SPECTRAL_ARROW);
            })
        })
    })
})
```

# A Bow That Is Powerful But Need More Time To Pull
```js
StartupEvents.registry("item", event => {
    event.create("bow_diamond", "bow").bow(bow => {
        bow
        .modifyBow(attribute => {
            attribute
            .arrowSpeed(8)
            .baseDamage(6)
            .fullChargeTick(40)
        })
    })
    .maxDamage(3000)
})
```

# A Bow That Kills Zombie And Skeleton And Can Instant Cure Villager
```js
StartupEvents.registry("item", event => {
    event.create("bow_golden", "bow").bow(bow => {
        bow
        .modifyBow(attribute => {
            attribute.flamingArrow()
        })
        .onArrowHit(arrow => {
            arrow.hitEntity(event => {
                const {entity} = event
                if(entity.type == "minecraft:zombie" || entity.type == "minecraft:skeleton"){
                    event.setDamage(event.damage * 3)
                }
                else if(entity.type == "minecraft:zombie_villager"){
                    event.setDamage(0)
                    entity.mergeNbt({"ConversionTime": 0})
                }
                else if(entity.type == "minecraft:villager"){
                    event.cancel()
                }
            })
            arrow.hitBlock(event => {
                if(event.block.id == "minecraft:tnt") event.cancel()
            })

        })
    })
    .maxDamage(10)
})
```

# A Bow That Takes Exp to Produce Arrow For you
It also causes explosion when hit something having experience drop.
```js
StartupEvents.registry("item", event => {
    event.create("bow_lapis", "bow").bow(bow => {
        bow
        .onUse(use => {
            use.pull(event => {
                const {player, bow} = event
                if(player.getProjectile(bow).empty && !player.abilities.instabuild && player.xp > 10){
                    player.setXp(player.xp - 10)
                    player.give("minecraft:arrow")
                }
            })
        })
        .onArrowHit(arrow => {
            arrow.postHurtEffect(livingEntity => {
                const {level, x, y, z, experienceReward} = livingEntity
                level.createExplosion(x, y + 1, z)
                .explosionMode("none")
                .strength(experienceReward / 2)
                .explode()
            })
        })
    })
    .maxDamage(1000)
})

```

# Redstone Powered Bow
Unable to pull when the player is not adjacent to redstone powered block. Natively infinite arrow. Speed and base damage increases with signal level of adjacent blocks.

```javascript
StartupEvents.registry("item", event => {
    event.create("bow_red", "bow").bow(bow => {
        bow
        .modifyBow(attributes => {
            attributes
            .infinity()
            .arrowSpeed(1)
            .baseDamage(1)
        })
        .onUse(use => {
            use
            .pull(event => global.bowRedPullEvent(event))
            .pullTick(event => global.bowRedPullTickEvent(event))
            .release(event => global.bowRedReleaseEvent(event))
        })
        .onArrowHit(arrow => {
            arrow.hitBlock(event => global.bowRedHitBlockEvent(event))
        })
    })
    .maxDamage(1000)
})

function getTotalSignal(/**@type {Internal.Player} */player){
    $Direction = Java.loadClass("net.minecraft.core.Direction")
    let signal = 0
    const {block, level} = player;
    [block, block.up].forEach(block => {
        $Direction.values().forEach(direction => {
            /**@type {BlockPos} */ const adjacentBlockPos = block[direction].pos
            signal += level.getSignal(adjacentBlockPos, direction.opposite)
        })    
    })
    return signal;
}

/**
 * 
 * @param {Internal.ProjectileHitBlockEventJS} event 
 */
global.bowRedHitBlockEvent = (event) => {
    const {arrow, block} = event
}

/**
 * 
 * @param {Internal.BowUseContext} event 
 */
global.bowRedPullEvent = (event) => {
    const {player} = event
    const signal = getTotalSignal(player)
    if(signal < 15) event.cancel()
    else event.setResult("allow")
}

/**
 * 
 * @param {Internal.BowUseContext} event 
 */
 global.bowRedPullTickEvent = (event) => {
    const {player} = event
    const signal = getTotalSignal(player)
    if(signal < 15) event.cancel()
 }

 /**
 * 
 * @param {Internal.BowReleaseContext} event 
 */
  global.bowRedReleaseEvent = (event) => {
    const {player, arrow} = event;
    const signal = getTotalSignal(player)
    arrow.setDeltaMovement(arrow.deltaMovement.scale(signal / 15))
    arrow.setBaseDamage(arrow.baseDamage * signal / 15)
 }
```