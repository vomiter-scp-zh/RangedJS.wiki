```js
ItemEvents.modification(event => {
    const $CrossbowItem = Java.loadClass("net.minecraft.world.item.CrossbowItem")
    event.modify("crossbow", item => {if(item instanceof $CrossbowItem){
        item.crossbow(crossbow => {
            crossbow.modifyCrossbow(attribute => {
                attribute
                .arrowDamage(100)
                .flamingArrow()
                .fullChargeTick(5)
            })
        })
    }})
})
```

It also supports `onArrowHit` and `onUse` like bows.