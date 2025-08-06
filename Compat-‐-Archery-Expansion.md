```js
StartupEvents.registry("item", event => {
    event.create("bow_lapis", "bow").bow(bow => {
        if(Platform.isLoaded("archeryexp")){
            bow.AExpBow((aexpbow) => {
                //The bow would get default attributes defined by Archery Expasion if not specified.
                //You may use probejs to see all available methods.
                aexpbow.setSpecialProperties(true)
                aexpbow.setRecoil(0.5)
                aexpbow.addEffect("absorption", "absorption", 1, 100, false)
            })    
        }        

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
            arrow.postHurtEffect((livingEntity, arrow) => {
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