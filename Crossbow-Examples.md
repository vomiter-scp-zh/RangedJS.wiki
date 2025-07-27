```js
StartupEvents.registry("item", event => {
    event.create("crossbowblue", "crossbow").crossbow(crossbow => {
        crossbow
        .modifyCrossbow(attribute => {
            attribute
            .fullChargeTick(5)
            .infinity()
        })
    })

    event.create("crossbowred", "crossbow").crossbow(crossbow => {
        crossbow
        .modifyCrossbow(attribute => {
            attribute
            .fullChargeTick(10)
            .flamingArrow()
        })
    })

    event.create("crossbowyellow", "crossbow").crossbow(crossbow => {
        crossbow
        .modifyCrossbow(attribute => {
            attribute.arrowDamage(1000)
        })
        .onArrowHit(arrow => {
            arrow.hitBlock(ctx => {ctx.block.createEntity("lightning_bolt").spawn()})
        })
    })
})
```