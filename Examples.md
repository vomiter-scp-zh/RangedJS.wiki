Redstone Powered Bow
```
Unable to pull when the player is not adjacent to redstone powered block. Natively infinite arrow. Speed and base damage increases with signal level of adjacent blocks.
```

```javascript
function getTotalSignal(/**@type {Internal.Player} */player){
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
 * @param {Internal.BowUseContext} event 
 */
global.bowRedPullEvent = (event) => {
    const {player} = event
    const signal = getTotalSignal(player)
    if(signal < 15) event.cancel()
    else event.setResult("allow") //make it pullable even if there's no arrow in inventory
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
    $Direction = Java.loadClass("net.minecraft.core.Direction")
    const {player, arrow} = event;
    const signal = getTotalSignal(player)
    arrow.setDeltaMovement(arrow.deltaMovement.scale(signal / 15))
    arrow.setBaseDamage(arrow.baseDamage * signal / 15)
 }

StartupEvents.registry("item", event => {
    event.create("bow_red", "bow").bow(bow => {
        bow.modifyBow(attributes => {
            attributes
            .infinity()
            .arrowSpeed(1)
            .baseDamage(1)
        })
        .pull(event => global.bowRedPullEvent(event))
        .pullTick(event => global.bowRedPullTickEvent(event))
        .release(event => global.bowRedReleaseEvent(event))
    })
    .maxDamage(1000)
})
```