KubeJS TFC adds several JS events

- [Rock Settings](<World-Generation#rock-layers>)
- [Limiting Containers](<#limiting-containers>)
- [Select Climate Model](<#select-climate-model>)
- [Start Fire](<#start-fire>)
- [Prospect](<#prospect>)
- [Logging](<#logging>)
- [Animal Product](<#animal-product>)

ProbeJS is highly recommended when working with these

---

# Limiting Containers
This event goes in the `startup_scripts` folder.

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

# Select Climate Model
This event goes in the `startup_scripts` folder. It can be reloaded at any time.

TFC implements local temperature and rainfall, this is done through the use of climate models. Whenever a world is loading or selecting its climate model, this event is fired. It is only fired on the server.

## Methods
### getLevel()
Returns the level
### getModel()
Returns the climate model that applies to the level, defaults to BiomeBasedClimateModel. TFC sets the Overworld to use the OverworldCliamteModel.
### setModel(ClimateModel)
Sets the climate model to use for the associated level. The ability to make custom climate models is in the works

## Example
```js
onEvent('tfc.climate_model.select', event => {
    event.getLevel()
    event.getModel()
    event.setModel(event.getModel())
})
```

# Start Fire
This event goes in the `startup_scripts` folder. It can be reloaded at any time. It can be cancelled.

TFC uses this event for lighting fires or optionally light-able blocks. This event *should* be cancelled if it was handled here. If you want your items to act like Flint and Steel or Torches, add them to either the `tfc:starts_fires_with_items` tag or the `tfc:starts_fires_with_durability` tags.

## Methods
### getLevel()
Returns the level
### getBlock()
Returns a BlockContainerJS of the clicked position
### getTargetedFace()
Returns the block face that was clicked
### getItem()
Returns the ItemStackJS representing the item used
### getFireResult()
Returns the FireResult of the event. Defaults to FireResult.IF_FAILED.
- FireResult.IF_FAILED: Places a fire block if the event isn't cancelled
- FireResult.ALWAYS: Guarantee a fire block will place
- FireResult.NEVER: Ban a fire block from being placed
### setFireResult(FireResult)
Sets the event's FireResult
### isStrong()
Returns a boolean indicating if the vent is 'strong'. An event is strong for any of:
- The fire starting is the primary functionality
- Destructive fire starting behavior is desired (creating fire blocks, lighting log piles)
An event is not strong for any of:
- The fire starting may have been secondary behavior or a side effect (misclicks)
- Destructive fire starting behaviors should not be attempted
These are of course guild lines.
### getEntity()
Returns the EntityJS of the player that performed the fire start, may be null
### getServer()
Returns the ServerJS of the level, may be null

## Example
```js
onEvent('tfc.start_fire', event => {
    if (event.getBlock().getCanSeeLight() && event.getFireResult() === FireResult.IF_FAILED) {
         console.info(event.getFireResult())
         event.setFireResult(FireResult.ALWAYS)
         event.cancel()
    }
}) 
```

# Prospect
This event goes in the `startup_scripts` folder. It can be reloaded at any time.

Whenever a prospector's pick used this event is fired. It is purely informational and cannot change anything.

## Methods
### getEntity()
Returns the EntityJS of the player that prospected
### getPlayer()
Returns the PlayerJS of the player that prospected
### getMinecraftPlayer()
Returns the Player of the player that prospected
### getLevel()
Returns the LevelJS of the player that prospected
### getServer()
Returns the ServerJS of the level, may be null

## Example
```js
onEvent('tfc.prospect', event => {
    event.getPlayer().addItemCooldown(event.getPlayer().getInventory().get(event.getPlayer().getSelectedSlot()).getitem(), 2000)
})
```

# Logging
This event goes in the `startup_scripts` folder. It can be reloaded at any time. It can be cancelled.

This event is fired when a tree is about to be felled by an axe. Cancelling it will cause the block to be broken normally.

## Methods
### getlevel()
Returns the LevelAccessor of the event
### getPos()
Returns the BlockPos of the block
### getState()
Returns the BlockState of the broken block
### getAxe()
Returns an ItemStackJS representing the axe used

## Example
```js
onEvent('tfc.logging', event => {
    if (event.getAxe().hasTag('logging_deny_list')) {
         event.cancel()
    }
})
```

# Animal Product
This event goes in the `startup_scripts` folder. It can be reloaded at any time. It can be cancelled.

This event is fired whenever a sheep is sheared or a cow is milked, cancelling it will prevent the default behavior, which is controlled by each entity's implementation. This event does not control if an entity can give products, it is for the sole purpose of modifying/blocking what happens when products are made.

This event has a product, it may either be an ItemStackJS or a FluidStackJS, not both. Only the non-empty type will retain modifications, attempting to change the type will void the the original product.

## Methods
### getEntity()
Returns the EntityJS that the product comes from
### getPlayer()
Returns the PlayerJS that used the tool
### getLevel()
Returns the LevelJS of the event
### getBlock()
Returns the BlockContainerJS at the position of the animal
### getAnimalproperties()
Returns the TFCAnimalProperties of the animal
### getTool()
Returns the ItemStackJS of the held item, usually a bucket or shears
### getItemProduct()
Returns the ItemStackJS of the product, may be empty
### getFluidProduct()
Returns the FluidStackJS of the product, may be empty
### setItemProduct(ItemStackJS)
Sets the item product
### setFluidProduct(FluidStackJS)
Sets the fluid product
### getUses()
Returns the amount of wear the animal will take from this happening
### setuses(Integer)
Sets the amount of wear the animal will take from this happening
### getMinecraftPlayer()
Returns the Player of the player that used the tool, may be null
### getServer()
Returns the ServerJS of the level

## Example
```js
onEvent('tfc.animal_product', event => {
    if (event.getAnimalProperties().getGender() === AnimalGender.FEMALE) {
         event.cancel()
    }
})
```