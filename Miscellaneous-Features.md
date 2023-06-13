This page is for features which don't fit into/warrant another page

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