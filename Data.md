KubeJS TFC allows users to easily write some of TFC's [custom data](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/) types without having to directly write json files (or in their [scripts](https://wiki.latvian.dev/books/kubejs-legacy/page/datapack-load-events))

In the `server.datapack.first`. `server.datapack.last`, `server.datapack.low_priority`, or the `server.datapack.high_priority`[1] events there are now methods for adding
- [Damage Resistances](<#damage-resistances>)
- [Drinkables](<#drinkables>)
- [Fertilizers](<#fertilizers>)
- [Food Items](<#food-items>)
- [Fuels](<#fuels>)
- [Heats](<#heats>)
- [Item Sizes](<#item-sizes>)
- [Lamp Fuels](<#lamp-fuels>)
- [Metals](<#metals>)
- [Supports](<#supports>)
- [FirmaLife Greenhouses](<#greenhouses>)
- [Beneath Nether Fertilizers](<#nether-fertilizers>)

[1]: The difference between these is unclear, in testing I used `server.datapack.first` and things worked fine, so that is what is what will be used here

# Damage Resistances
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/#damage-resistances)!

TFC has two different types of damage resistance, item and entity

## Item Damage Resistance
- 1st argument: An item ingredient, which the resistances will apply to
- 2nd argument: A string which determines the resistances and their values
  - The format is `p=20, crushing=40`; the different types of damage *must* be separated by commas, negative values are allowed, and the types may be shortened to just their first letter:
    - piercing/p
    - slashing/s
    - crushing/c

### Example
```js
// Very high resistance against piercing, slightly weak against crushing
onEvent('server.datapack.first', event => {
    event.addTFCItemDamageResistance('minecraft:diamond_leggings', 'p=1000000, c=-50')
})
```

## Entity Damage Resistance
- 1st argument: An entity tag, which the resistances will apply to
- 2nd argument: A string which determines the resistances and their values
  - The format is `p=20, crushing=40`; the different types of damage *must* be separated by commas, negative values are allowed, and the types may be shortened to just their first letter:
    - piercing/p
    - slashing/s
    - crushing/c

### Example
```js
// Makes land prey slightly strong against crushing damage and weak towards piercing damage
onEvent('server.datapack.first', event => {
    event.addTFCEnttiyDamageResistance('tfc:land_prey', 'c=20, p=-3000')
})
```

# Drinkables
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/#drinkables)!

- 1st argument: A [drinakble data](<wrappers#drinkable-data>), see the associated page for modifying values. If the default values are fine, a [fluid stack ingredient](<wrappers#fluid-stack-ingredient>) or a string representing the registry name of a fluid will be accepted

## Example
```js
// Makes spring water drinkable, see the drinkable data page for specifics on what the modifiers do
onEvent('server.datapack.first', event => {
    event.addTFCDrinkable(DrinkableData.of('tfc:spring_water').consumeChance(0.5).thirst(2).effects(Effectdata.type('minecraft:glowing').duration(10), 'tfc:thirst'))
})
```

# Fertilizers
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/#fertilizers)!

- 1st argument: An item ingredient which the fertilizer values will apply to
- 2nd argument: A string which describes the fertilizer types and their values
  - The format is `n=0.2, p=0.5`; the different types *must* be separated by commas and the types may be shorted to their chemical symbol:
    - nitrogen/n
    - phosphorous/p
    - potassium/k

## Example
```js
// Make coarse dirt apply 50% of every fertilizer type
onEvent('server.datapack.first', event => {
    event.addTFCFertilizer('minecraft:coarse_dirt', 'n=0.5, p=0.5, k=0.5')
})
```

# Food Items
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/#food-items)!

- 1st argument: A [food item data](<wrappers#food-item-data>), see the associated page for modifying values. If the default values are fine, an item ingredient will be accepted

## Example
```js
// Makes vanilla steak a TFC food item, see the food item data page for specifics on what the modifiers do
onEvent('server.datapack.first', event => {
    event.addTFCFoodItem(FoodItemData.of('minecraft:cooked_beef').protein(20).saturation(2).hunger(6))
})
```

# Fuels
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/#fuels)!

- 1st argument: An item ingredient which the fuel values will apply to
- 2nd argument: A number representing the temperature, in degrees Celsius, at which the ingredient will burn for
- 3rd argument: An integer representing the duration, in ticks, the ingredient will burn for

## Example
```js
// Makes coal blocks burn at 1800℃ for 1200 ticks
onEvent('server.datapack.first', event => {
    event.addTFCFuel('minecraft:coal_block', 1800, 1200)
})
```

# Heats
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/#item-heats)!

- 1st argument: An item ingredient which the heat definition applies to
- 2nd argument: A number which specifies how fast the item heats up relative to others
- *optional 3rd argument*: A number which determines above which temperature(℃) the ingredient may be forged
- *optional 4th argument*: A number which determines above which temperature(℃) the ingredient may be welded

## Example
```js
// Gives netherite ingots a heat definition that makes them heat up slower than most materials and able to forge at 1450℃
onEvent('server.datapack.first', event => {
    event.addTFCHeat('minecraft:netherite_ingot', 3.05, 1450)
})
```

# Item Sizes
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/#item-sizes)! **Note: per the main page, this will not override blocks/items which specify their own weight/size**

- 1st argument: An item ingredient which the size and weight values will apply to
- 2nd arguemnt: A string which describes the weight and size values
  - The format is `s=small, w=light`; the types *must* be separated by commas and types the may be shorted to their first letter:
    - size/s
      - Allowed values: `tiny`, `very_small`, `small`, `normal`, `large`, `very_large`, `huge`
    - weight/w
      - Allowed values: `very_light`, `light`, `medium`, `heavy`, `very_heavy`

## Example
```js
// Makes dirt huge and heavy
onEvent('server.datapack.first', event => {
    event.addTFCItemSize('minecraft:dirt', 's=huge, w=heavy')
})
```

# Lamp Fuels
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/#lamp-fuels)!

- 1st argument: A [fluid stack ingredient](<wrappers#fluid-stack-ingredient>) which determines the fluids this lamp fuel applies to, the amount will be ignored
- 2nd argument: A [block ingredient](<wrappers#block-ingredient>) which determines which lamp blocks the fuel may be added to
- 3rd argument: An integer representing how fast the lamp burns fuel, in ticks per mB

## Example
```js
// Allows all tfc:alcohols to burn in all tfc:lamps for 300 ticks per mB
onEvent('server.datapack.first', event => {
    event.addTFCLampFuel('#tfc:alcohols', '#tfc:lamps', 300)
})
```

# Metals
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/#metals)!

- 1st argument: A string representing the registry name of a fluid which the metal definition will apply to
- 2nd argument: A number which determines the temperature(℃) at which the metal will melt at
- 3rd argument: A number which specifies how fast the metal heats up relative to others
- 4th argument: An item ingredient which defines the ingot items of the metal
- 5th argument: An item ingredient which defines the sheet items of the metal
- *optional 6th argument:*: An integer which determines the tier of the metal, defaults to 0

When you go to reference your metals, in alloy recipes or simply to add their textures, you will need to know the name of the metal, specifically the resource location. Using the terms from the textures subsection of the main page, \<the metal namespace\> will *always* be `kubejs_tfc` when using this method, and \<the metal name\> will be the fluid string with all non a-z0-9 characters replaced with underscores.

Using the example below, the metal will be `kubejs_tfc:minecraft_water`, and the texture location will be `kubejs_tfc:textures/block/metal/full/minecraft_water.png`

Alternatively put `settings.dataPackOutput = true` at the top of your script file and when entering the world or using `/reload` KubeJS will print the location of the virtual file, which can be used to determine the names as well, as well as its contents to the log

## Example
```js
// Makes water melt at 0℃, heat up slowly with iron ingots as the ingot item and gold ingots as the sheet item
onEvent('server.datapack.first', event => {
    event.addTFCMetal('minecraft:water', 0, 50, 'minecraft:iron_ingot', 'minecraft:gold_ingot')
})
```

# Supports
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/#supports)!

- 1st argument: A [block ingredient](<wrappers#block-ingredient>) which defines which blocks this support applies to
- 2nd argument: An integer representing the number of blocks up this support supports
- 3rd argument: An integer representing the number of blocks down this support supports
- 4th argument: An integer representing the number of blocks horizontally the support supports

## Example
```js
// Makes cobblestone walls support 1 above them, 1 below them, and three horizontally away from them
onEvent('server.datapack.first', event => {
    event.addTFCSupport('minecraft:cobblestone_wall', 1, 1, 3)
})
```

# Greenhouses
[FirmaLife](https://www.curseforge.com/minecraft/mc-mods/firmalife)'s greenhouses are data-driven

- 1st argument: A [block ingredient](<wrappers#block-ingredient>) which determines which blocks are part of this greenhouse
- 2nd argument: An integer representing the tier of the blocks defined

## Example
```js
// Makes green glass a tier 5 greenhouse block, the same as treated wood greenhouses
onEvent('server.datapack.first', event => {
    event.addFLGreenhouse('minecraft:green_glass', 5)
})
```

# Nether Fertilizers
[Beneath](https://github.com/eerussianguy/Beneath/tree/main) (an in-progress nether addon) adds a new set of fertilizer types for the nether

- 1st argument: An item ingredient which the nether fertilizer values will apply to
- 2nd argument: A string which describes the nether fertilizer types and their values
  - The format is `d=0.5, f=0.7`; the different types *must* be separated by commas and the types may be shorted to:
    - death/d
    - destruction/t
    - flame/f
    - decay/c
    - sorrow/s

## Example
```js
// Makes crimson fungus apply 70% flame and 20% death
onEvent('server.datapack.first', event => {
    event.addBeneathFertilizer('minecraft:crimson_fungus', 'f=0.7, d=0.2')
})
```