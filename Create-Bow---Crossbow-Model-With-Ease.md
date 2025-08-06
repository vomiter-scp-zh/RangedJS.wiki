# Bow

Creating a bow model can be tedious sometimes. So the mod provides an easier method to create one. For example, if you created a bow with id `kubejs:bow_red`, you just need to put `bow_red.png`, `bow_red_pulling_0.png`, `bow_red_pulling_1.png`, `bow_red_pulling_2.png` into `kuebjs/assets/kubejs/textures/item/`, and use this script in client scripts. The script will create a vanilla-like bow model for you.

```js
ClientEvents.highPriorityAssets(event => {
    event.easyBowModel("kubejs:bow_red")
})

```

# Crossbow
For crossbow with id `kubejs:crossbowred`, the textures need to be `crossbowred_standby.png`, `crossbowred_pulling_0.png`, `crossbowred_pulling_1.png`, `crossbowred_pulling_2.png`, `crossbowred_pulling_arrow.png`, `crossbowred_pulling_firework.png` in corresponding folder.
```js
ClientEvents.highPriorityAssets(event => {
    event.easyCrossbowModel("kubejs:crossbowred")
})
```