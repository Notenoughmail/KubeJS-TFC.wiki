# Recipe Types
The following recipes are supported by KubeJS TFC
- [Alloy](#alloy)
- [Anvil Welding](#anvil-welding)
- [Anvil Working](#anvil-working)
- [Barrel Instant Fluid](#barrel-instant-fluid)
- [Barrel Instant](#barrel-instant)
- [Barrel Sealed](#barrel-sealed)
- [Blast Furnace](#blast-furnace)
- [Bloomery](#bloomery)
- [Casting](#casting)
- [Chiseling](#chiseling)
- [Collapse](#collapse)
- [Heating](#heating)
- [Knapping](#knapping)
- [Landslide/Collapse](#landslide-collapse)
- [Loom](#loom)
- [Simple Pot](#simple-pot)
- [Quern](#quern)
- [Rock Knapping](#rock-knapping)
- [Scraping](#Scraping)

KubeJS TFC also adds three type [wrappers](<wrappers>) for easier building of recipes, they will be linked in each recipe just like TFC's [Official Docs](https://terrafirmacraft.github.io/Documentation/1.18.x/data/recipes/#heating) do. In addition the appropriate recipe page will be link from each recipe.

## Alloy
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/recipes/#alloy)!

- 1st argument: A string representing the registry name of a metal
- 2nd argument: A list of contents, each containing three variables:
  - A string representing the registry name of the required metal
  - A number, in the range [0, 1], representing the minimum portion needed in the mixture
  - A number, in the range [0, 1], representing the maximum portion needed in the mixture

### Example
```js
// copper, rose gold, and black steel mix to become steel
event.recipes.tfc.alloy('tfc:steel', [
    ['tfc:copper', 0.2, 0.3],
    ['tfc:rose_gold', 0.4, 0.8],
    ['tfc:black_steel', 0.2, 0.5]
])
```

## Anvil Welding
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/recipes/#anvil-welding)

- 1st argument: An [item stack provider](<wrappers#item-stack-provider>) representing the result of the recipe
- 2nd argument: A list of two item ingredients 

### Extra Methods
- `.tier(int)`: Makes it so the recipe can only be performed on an anvil equal to or greater than the tier provided, defaults to -1
- `.combineForgingBonus()`: Sets the `combine_forging_bonus` property to `true`

### Example
```js
// weld together black bronze and bismuth bronze ingots to get two bronze ingots
event.recipes.tfc.welding('2x tfc:metal/ingot/bronze', ['tfc:metal/ingot/black_bronze', 'tfc:metal/ingot/bismuth_bronze']).tier(2)
```

## Anvil Working
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/recipes/#anvil-working)!

- 1st argument: An [item stack provider](<wrappers#item-stack-provider>) representing the result of the recipe
- 2nd argument: An item ingredient
- 3rd argument: An array of up to three forge rules, see the main page for a full list

### Extra Methods
- `.tier(int)`: Makes it so the recipe can only be performed on an anvil equal to or greater than the tier provided, defaults to -1
- `.applyBonus()`: Sets the `apply_forging_bonus` property to `true`

### Example
```js
// work a bismuth bronze rod into a bronze ingot with an added modifier of 4000 heat and applying a bonus
event.recipes.tfc.anvil(ItemStackProvider.of('tfc:metal/ingot/bronze', {type:'tfc:add_heat', temperature:4000)), 'tfc:metal/rod/bismuth_bronze', ['draw_not_last', 'shrink_any']).applyBonus()
```

## Barrel Instant Fluid
See the [main page](https://terrafirmacraft.github.io/Documentation/1.18.x/data/recipes/#barrel-instant-fluid)!

- 1st argument: The result fluid
- 2nd argument: A [fluid stack ingredient](<wrappers#fluid-stack-ingredient>)
- 3rd argument: A [fluid stack ingredient](<wrappers#fluid-stack-ingredient>)

### Extra Methods
- `.sound(string)`: A string, representing the registry name of a sound event, which is played when the recipe finishes, defaults to `minecraft:block.brewing_stand.brew`

### Example
```js
// combine 50mB of water and 5mB of zinc to make 50mB of milk
event.recipes.tfc.barrel_instant_fluid(Fluid.of('minecraft:milk', 50), FluidStackIngredient.water(50), Fluid.of('tfc:metal/zinc', 5))
```