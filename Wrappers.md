KubeJS TFC has three wrappers present to help with writing TFC recipes
- [Block Ingredient](<#block-ingredient>)
- [Fluid Stack Ingredient](<#fluid-stack-ingredient>)
- [Item Stack Provider](<#item-stack-provider>)

Additionally, there are three available to help write TFC's [custom data](https://terrafirmacraft.github.io/Documentation/1.18.x/data/custom/) in JS
- [Drinkable Data](<#drinkable-data>)
- [Effect Data](<#effect-data>)
- [Food Item Data](<#food-item-data>)

# Block Ingredient
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/common-types/#block-ingredients)!

A block ingredient is made up of a list of strings representing a block, or if prepended with #, a block tag. 

`BlockIngredient` and `BlockIng` are interchangeable when declaring a block ingredient.

## Method
Block ingredients only have one method available:
### Of
This accepts a list of strings and creates a block ingredient
```js
// returns block ingredient which accepts either an oak log or a dark oak log
BlockIngredient.of(['minecraft:oak_log', 'minecraft:dark_oak_sapling'])
```

**Note:** Due to TFC's current implementation of their block ingredient parser, block ingredients cannot have multiple tags or mix tags and blocks

# Fluid Stack Ingredient
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/common-types/#fluid-stack-ingredients)!

A fluid stack ingredient is a list of strings representing a fluid, or if prepended with a #, a fluid tag and an integer representing the amount of fluid in mB. In most cases, KubeJS' native `Fluid` wrapper will be accepted where ever a fluid stack ingredient is required.

`FluidStackIngredient` and `FluidIngredient` are interchangeable when declaring a fluid stack ingredient.

## Methods
### Of
This accepts a list of strings and optionally an integer and creates a fluid stack ingredient
```js
// returns fluid stack ingredient which represents 1000mB of light blue dye
FluidStackIngredient.of('tfc:light_blue_dye')
// returns fluid stack ingredient which represents 20mB of lime or green dye
FluidIngredient.of(['tfc:lime_dye', 'tfc:green_dye'], 20)
```
### Water
Creates a fluid stack ingredient representing water, optionally add an integer to specify the amount in mB
```js
// returns a fluid stack ingredient representing 1000mB of water
FluidIngredient.water()
// returns a fluid stack ingredient representing 50mB of water
FluidIngredient.water(50)
```
### Forge Water
Creates a fluid stack ignredient representing the `forge:water` fluid tag, optionally add an integer to specify the amount in mB
```js
// returns a fluid stack ingredient representing 1000mB of forge:water
FludiStackIgnredient.forgeWater()
// returns a fluid stack ingredient representing 40mB of forge:water
FluidIngredient.forgeWater(40)
```

# Item Stack Provider
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/common-types/#item-stack-providers)!

Item stack providers are used for outputs of recipes, specifically for applying [modifiers](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/) to the output stack. If you don't care about modifiers, there is no need to specifically declare an item stack provider, `'5x minecraft:oak_log'` will work fine.

An item stack provider consists of an item stack and a list of modifiers which can be added onto using the provided methods.

`ItemStackProvider` and `ItemProvider` are interchangeable when declaring an item stack provider

## Methods
### Of
This accepts an item stack in json or string form, a modifier list in json array form, or an item stack in json or string form and a modifier list in string, json object, or json array form. If given only a json array it will provide a modifier list with no item stack, this is not recommended to do. If providing both an item stack and modifier list, the modifier list must be the second argument.
```js
// returns an item stack provider for one steak with the tfc:copy_food modifier applied
// These examples are equivalent
ItemStackProvider.of('minecraft:steak', {type:'tfc:copy_food'})
ItemStackProvider.of('minecraft:steak', 'tfc:copy_food')
ItemStackProvider.of('minecraft:steak').copyFood() // See below
ItemStackProvider.of('minecraft:steak').simpleModifier('tfc:copy_food')
ItemStackProvider.of('minecraft:steak').jsonModifier({type:'tfc:copy_food'})
```
If the provided modifier is just a string it will be added to the modifier list as an object representing `{ "type": string }`

### Convenience Methods
In addition to `of` there are several in-built methods to easily add [modifiers](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/#add-heat) without having to write json
#### empty()
Returns an empty item stack provider
#### addHeat(int)
Adds an [add heat](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/#add-heat) modifier with the provided integer.
#### addTrait(string)
Adds an [add trait](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/#add-trait) modifier with the [trait](https://terrafirmacraft.github.io/Documentation/1.18.x/data/common-types/#food-traits) defined by the provided string
#### removeTrait(string)
Adds a [remove trait](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/#remove-trait) modifier with the [trait](https://terrafirmacraft.github.io/Documentation/1.18.x/data/common-types/#food-traits) defined by the provided string
#### copyForgingBonus()
Adds a [copy forging bonus](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/#copy-forging-bonus) modifier
#### copyHeat()
Adds a [copy heat](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/#copy-heat) modifier
#### copyInput()
Adds a [copy input](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/#copy-input) modifier, recommended if using an empty item stack
#### dyeLeather(string)
Adds a `tfc:dye_leather` modifier with the color defined by the string provided, must match a dye color (red, cyan, etc.)
#### emptyBowl()
Adds an [empty bowl](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/#empty-bowl) modifier
#### addBait()
Adds an [add bait](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/#add-bait-to-rod) modifier
#### sandwich()
Adds a [sandwich](https://terrafirmacraft.github.io/Documentation/1.18.x/data/item-stack-modifiers/#sandwich) modifier
#### copyOldestFood()
Adds a `tfc:copy_oldest_food` modifier
#### simpleModifier(string)
Adds a modifier with the type defined by the provided string
#### jsonModifier(json element)
Adds a modifier defined by the provided json element
 
--

If [FirmaLife](https://www.curseforge.com/minecraft/mc-mods/firmalife) is installed the following are also available
#### burrito()
Adds a `firmalife:burrito` modifier
#### pie()
Adds a `firmalige:pie` modifier
#### pizza()
Adds a `firmalife:pizza` modifier
#### copyDynamicFood()
Adds a `firmalife:copy_dynamic_food` modifier
#### emptyPan()
Adds a `firmalife:empty_pan` modifier

---

# Drinkable Data
Drinkable data is used in the [addTFCDrinkable](<data#drinkables>) method, it exists to ease working with the optional values associated with drinkables.

## Methods
### of
This accepts a [fluid stack ingredient](<#fluid-stack-ingredient>) and defines the fluid ingredient of the drinkable. The amount will be ignored.

### consumeChance
This accepts a number, in the range [0, 1], and sets the chance a fluid block will be consumed, defaults to 0

### thirst
This accepts an integer, in the range [0, 100], and sets how much thirst is consumed per 25mB drank, defaults to 0

### intoxication
This accepts an integer and sets the number of ticks a player will be intoxicated for, per 25mB drank, defaults to 0

### effects
This accepts a list of [effect data](<#effect-data>)s and adds them to the `effects` array

## Example
```js
// Makes spring water drinakble with a 50% chance of being consumed, consuming 2 thirst, and giving the player the thirst and glowing effects
DrinkableData.of('tfc:spring_water').consumeChance(0.5).thirst(2).effects(Effectdata.type('minecraft:glowing').duration(10), 'tfc:thirst')
```

# Effect Data
Effect data is used in the `.effects` method of [drinkable data](<#drinkabale-data>), it exists to ease working with the optional values associated with effects.

## Methods
### type
This accepts a string and determines which potion effect will be applied to the player when drinking. A full list of available effects can be attained by running the command `/kubejs dump_registry minecraft:mob_effect` in-game

### duration
This accepts an integer and sets the number of ticks the effects will be apllied for, defaults to 20

### amplifier
This accepts an integer and sets the level of the effect applied, defaults to 0

### chance
This accepts a number, in the range [0, 1], and sets the chance the effect will be applied per 25mB drank, defaults to 1

## Example
```js
// Gives the player the jump boost effect for 200 ticks at level 3 1% of the time
Effectdata.type('minecraft:jump_boost').duration(200).amplifier(3).chance(0.01)

// If you're fine with the default values, just the name of the potion effect will work
// Equivalent to EffectData.type('minecraft:glowing')
'minecraft:glowing'
```

# Food Item Data
Food Item Data is used in the [addTFCFoodItem](<data#food-item>) method, it exists to ease working with the optional values associated with food items

## Methods
### of
This accepts an item ingredient and defines the ingredient which the food item data applies to

### hunger
This accepts an integer and defines how much hunger the ingredient restores, defaults to 4

The player's full hunger bar is equal to 20

### saturation
This accepts a number and defines how much saturation the ingredient restores, defaults to 0

### water
This accepts a number and defines how much water the ingredient restores, defaults to 0

The player's full water bar is equal to 100

### decayModifier
This accepts a number and defines how quickly the ingredient decays, defaults to 1

A higher value means a faster decay and shorter expiration time

### grain
This accepts a number and defines how much of the grain nutrient the ingredient provides, defaults to 0

### fruit
This accepts a number and defines how much of the fruit nutrient the ingredient provides, defaults to 0

### vegetables
This accepts a number and defines how much of the vegetables nutrient the ingredient provides, defaults to 0

### protein
This accepts a number and defines how much of the protein nutrient the ingredient provides, defaults to 0

### dairy
This accepts a number and defines how much of the dairy nutrient the ingredient provides, defaults to 0

## Example
```js
// Makes steak restore 6 hunger, 2 saturation, and 20 protein
FoodItemData.of('minecraft:cooked_beef').protein(20).saturation(2).hunger(6)
```