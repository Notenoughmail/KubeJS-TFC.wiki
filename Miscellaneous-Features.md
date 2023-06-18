This page is for features which don't fit into/warrant another page

- [Limiting Containers](<#limiting-containers>)
- [Editing Existing Recipes](<#editing-existing-recipes>)
- [New Recipe Filters](<new-recipe-filters>)

---

# Limiting Containers
TFC has an item size feature which it uses to limit which items can go into its containers. KubeJS TFC allows you to somewhat replicate this for other mod's containers, with some limitations:
- It will only be able to apply to a container which registers a MenuType
- It only applies to player interactions
- It only applies upon *closing* a menu

The basic functionality of this is based off of a 1.12 [addon](https://github.com/DoubleDoorDevelopment/OversizedItemInStorageArea) that did much the same. It is licensed under the [BSD License](https://www.curseforge.com/minecraft/mc-mods/oversized-item-in-storage-area/comments#license)

Upon a player closing a limited container any items that are (1) in the limited slots and (2) greater than the provided size will be removed from the container and spawned in world around the player

## Usage
This is available through a new startup event, `tfc.limit_container_size`, with a single method, `limitContainerSize`, available
- 1st argument: A string, the registry name of a menu
  - A full list of available menus can be found by running the command `/kubejs dump_registry minecraft:menu` in-game
- 2nd argument: A string, the maximum size of items allowed in the declared slots
  - Valid values: 
    - tiny
    - very_small
    - small
    - normal
    - large
    - very_large
    - huge
- *optional 3rd argument*: An integer array, representing the specific range of indexes of the container's slots which should be limited, defaults to all slots in the container
  - This will accept any multiple of 2 number of integers (i.e. {0, 2} or {1, 3, 5, 7})

## Examples
```js
onEvent('tfc.limit_container_size', event => {
    // Limits the hopper to only have normal or smaller item sizes
    event.limitContainerSize('minecraft:hopper', 'normal')
    // Limits shulker boxes to very small or smaller items for slots 0 through 8 and 18 through 26
    event.limitContainerSize('minecraft:shulker_box', 'very_small', 0, 8, 18, 26)
})
```

---

# Editing Existing Recipes
By in the `recipes` event KubeJS has `replaceInput` and `replaceOutput` methods which allow the user to edit the inputs and outputs of existing recipes, unfortunately these do not apply to many of TFC's recipes due to the methods only applying to vanilla itemstacks. Thus KubeJS TFC provides several methods to modify the fluid and block inputs and fluid, item stack provider, and extra item outputs. A table for compatibility between recipe types and replace method is available in the collapsible below

<details><summary>Replace Method Table</summary>

|  | replaceInput | replaceOutput | tfcReplaceFluidInput | tfcReplaceFluidOutput | tfcReplaceBlockInput | tfcReplaceItemStackProvider | tfcReplaceExtraItem |
|---|---|---|---|---|---|---|---|
| Alloying | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Anvil Welding | inputs | ❌ | ❌ | ❌ | ❌ | output | ❌ |
| Anvil Working | input | ❌ | ❌ | ❌ | ❌ | output | ❌ |
| Barrel Instant Fluid | ❌ | ❌ | input fluids | output fluid | ❌ | ❌ | ❌ |
| Barrel Instant | input item | ❌ | input fluid | output fluid (if present) | ❌ | output item (if present) | ❌ |
| Barrel Sealed | input item | ❌ | input fluid | output fluid (if present) | ❌ | output item (if present) | ❌ |
| Blast Furnace | input catalyst | ❌ | input fluid | output fluid | ❌ | ❌ | ❌ |
| Bloomery | item catalyst | ❌ | input fluid | ❌ | ❌ | output item | ❌ |
| Casting | mold item | ❌ | input fluid | ❌ | ❌ | output item | ❌ |
| Chiseling | chisel items (if present) | ❌ | ❌ | ❌ | block input | extra drop (if present) | ❌ |
| Collapse/Landslide | ❌ | ❌ | ❌ | ❌ | block input | ❌ | ❌ |
| Heating | input item | ❌ | ❌ | output fluid ( if present) | ❌ | output item (if present) | ❌ |
| Knapping | ❌ | output item | ❌ | ❌ | ❌ | ❌ | ❌ |
| Loom | input item | ❌ | ❌ | ❌ | ❌ | output item | ❌ |
| Simple Pot | input item | output items | input fluid | output fluid | ❌ | ❌ | ❌ |
| Quern | input item | ❌ | ❌ | ❌ | ❌ | output item | ❌ |
| Rock Knapping | input item | output item | ❌ | ❌ | ❌ | ❌ | ❌ |
| Scraping | input item | ❌ | ❌ | ❌ | ❌ | output item | ❌ |
| Adv. Crafting | input item(s) | ❌ | ❌ | ❌ | ❌ | output item | ❌ |
| Damage Inputs Crafting | unknown | unknown | ❌ | ❌ | ❌ | unknown | ❌ |
| Extra Products Crafting | unkown | unknown | ❌ | ❌ | ❌ | unknown | extra output items |
| Drying | input item | ❌ | ❌ | ❌ | ❌ | output item | ❌ |
| Smoking | input item | ❌ | ❌ | ❌ | ❌ | output item | ❌ |
| Mixing Bowl | input items (if present) | output item (if present) | input fluid (if present) | output fluid (if present) | ❌ | ❌ | ❌ |
| Pumpkin Knapping | ❌ | output item | ❌ | ❌ | ❌ | ❌ | ❌ |
| Oven | input item | ❌ | ❌ | ❌ | ❌ | output item | ❌ |
| Vat | input item (if present) | ❌ | input fluid (if present) | output fluid (if present) | ❌ | output item (if present) | ❌ |
| Auto Quern | input item | output item | ❌ | ❌ | ❌ | ❌ | ❌ |
| Extruding Machine | input item | ❌ | ❌ | ❌ | ❌ | output item | ❌ |
| Rolling Machine | input item | ❌ | ❌ | ❌ | ❌ | output item | ❌ |

</details>

## Replacing Fluid Inputs
- *optional 1st argument*: A recipe filter, defaults to ALWAYS_TRUE
- 2nd argument: A [fluid stack ingredient](<wrappers#fluid-stack-ingredient>), the fluid ingredient to be replaced
- 3rd argument: A fluid stack ingredient, the fluid ingredient to replace with
- *optional 4th argument*: A boolean, determines if the match should be exact, defaults to false

### Example
```js
onEvent('recipes', event => {
    event.tfcReplaceFluidInput('minecraft:water', 'minecraft:lava')
})
```

## Replacing Fluid Outputs
- *optional 1st argument*: A recipe filter, defaults to ALWAYS_TRUE
- 2nd argument: A fluid stack, the fluid output to be replaced
- 3rd argument: A fluid stack, the fluid stack to replace with
- *optional 4th argument*: A boolean, determines if the match should be exact, defaults to false

### Example
```js
onEvent('recipes', event => {
    event.tfcReplaceFluidOutput('tfc:blue_dye', 'minecraft:water')
})
```

## Replacing Block Inputs
- *optional 1st argument*: A recipe filter, defaults to ALWAYS_TRUE
- 2nd argument: A [block ingredient](<wrappers#block-ingredient>), the block ingredient to be replaced
- 3rd argument: A block ingredient, the block ingredient to replace with
- *optional 4th argument*: A boolean, determines if the match should be exact, defaults to false

### Example
```js
onEvent('recipes', event => {
    event.tfcReplaceBlockInput(/tfc:rock\/cobble\/.+/, 'minecraft:cobblestone')
})
```

## Replacing Item Stack Providers
- *optional 1st argument*: A recipe filter, defaults to ALWAYS_TRUE
- 2nd argument: An [item stack provider](<wrappers#item-stack-provider>), the item provider to be replaced
- 3rd argument: A item stack provider, the item provider to replace with
- *optional 4th argument*: A boolean, determines if the match should be exact, defaults to false

Keep in mind it is unlikely this method will be able to replace items tack providers which use the `copy_input` modifier

### Example
```js
onEvent('recipes', event => {
    event.tfcReplaceItemStackProvider('tfc:raw_iron_bloom', 'minecraft:iron_ingot')
})
```

## Replacing Extra Outputs
Used for the extra outputs of extra products shaped/shapeless crafting

- *optional 1st argument*: A recipe filter, defaults to ALWAYS_TRUE
- 2nd argument: An item ingredient, the item to be replaced
- 3rd argument: An item stack, the item to be replaced with
- *optional 4th argument*: A boolean, determines if the match should be exact, defaults to false

### Example
```js
onEvent('recipes', event => {
    event.tfcReplaceExtraItem('tfc:straw', 'minecraft:music_disc_stal')
})
```

---

# New Recipe Filters
Recipe filters filter recipes based on certain properties they have, the tfc specific ones are built through the `TFCRecipeFilter` object

## Block Ingredient Filter
- 1st argument: A block ingredient, the block ingredient input to look for in recipes
- *optional 2nd argument*: A boolean, determines if the filter should be exact, defaults to false

```js
TFCRecipeFilter.blockIngredient('tfc:rock/cobblestone/andesite')
```

## Fluid Output Filter
- 1st argument: A fluid stack, the fluid output to look for in recipes
- *optional 2nd argument*: A boolean, determines if the filter should be exact, defaults to false

```js
TFCRecipeFilter.fluidOutput('tfc:salt_water')
```

## Fluid Input Filter
- 1st argument: A [fluid stack ingredient](<wrappers#fluid-stack-ingredient>), the fluid ingredient to look for in recipes
- *optional 2nd argument*: A boolean, determines if the filter should be exact, defaults to false

```js
TFCRecipeFilter.fluidInput('#tfc:milks')
```

## Item Provider Filter
- 1st argument: A [item stack provider](<wrappers#item-stack-provider>), the item stack provider to look for in recipes
- *optional 2nd argument*: A boolean, determines if the filter should be exact, defaults to false

```js
TFCRecipeFilter.itemProvider('tfc:metal/chain/bismuth_bronze',)
```

## Extra Item Filter
- 1st argument: An item , the item to look for in recipes
- *optional 2nd argument*: A boolean, determines if the filter should be exact, defaults to false

```js
TFCRecipeFilter.extraItem('tfc:straw')
```