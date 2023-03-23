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
  - A string representing the registry name of the required metal;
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

- 1st argument: an [item stack provider](<wrappers#item-stack-provider>) representing the result of the recipe
- 2nd argument: A list of two item ingredients 

### Extra methods
- `.tier(int)`: Makes it so the tier of the anvil must be equal to or greater than the tier provided, defaults to -1
- `.combineForgingBonus()`: Sets the `combine_forging_bonus` property to `true`

### Example
```js
// weld together black bronze and bismuth bronze ingots to get two bronze ingots
event.recipes.tfc.welding('2x tfc:metal/ingot/bronze', ['tfc:metal/ingot/black_bronze', 'tfc:metal/ingot/bismuth_bronze']).tier(2)
```