KubeJS TFC provides the ability to make your own version of some of TFC's items and blocks

[Jump to items](<#custom-items>)

[Jump to blocks](<#custom-blocks>)

[Jump to tool/armor tiers](<#added-tiers>)

# Custom Items
- [Mold](<#mold>)
- [Chisel](<#chisel>)
- [Mace](<#mace>)
- [Propick](<#propick>)
- [Scythe](<#scythe>)
- [Hoe](<#hoe>)
- [Javelin](<#javelin>)

## Mold
Creates a new mold item.

This item requires two textures to function properly
- item/`name`: This is the base texture
- item/`name` + _overlay: This is the overlay texture, it defines where the contained fluid will be shown on the item's sprite

For the example below, the textures would be:
- kubejs/textures/item/my_mold.png
- kubejs/textures/item/my_mold_overlay.png

### Example
```js
event.create('my_mold', 'tfc_mold')
```

### Extra Methods
- `.capacity(int)`: Sets the capacity, in mB, of the mold. Defaults to 100
- `.fluidTagAccept(string)`: Determines which fluids are allowed in the mold. Defaults to `tfc:usable_in_ingot_mold`

## Chisel
Creates a new chisel item

**Note:** These will still need to be added to the `tfc:chisels` item tag

The chisel is a tiered item, so all the properties which apply to swords, axes, etc. apply

### Example
```js
event.create('my_chisel', 'tfc_chisel')
```

## Mace
Creates a new mace item

The mace is a tiered item, so all the properties which apply to swords, axes, etc. apply

### Example
```js
event.create('my_mace', 'tfc_mace')
```

## Propick
Creates a new propick item

The propick is a tiered item, so all the properties which apply to swords, axes, etc. apply

*Want a little more customization in your propick? Allow me to shill my other mod, [Precision Prospecting](https://www.curseforge.com/minecraft/mc-mods/precision-prospecting), and its [KubeJS integration](https://github.com/Notenoughmail/precision-prospecting/wiki/KubeJS-Integration)*

### Example
```js
event.create('my_propick', 'tfc_propick')
```

## Scythe
Creates a new scythe item

The scythe is a tiered item, so all the properties which apply to swords, axes, etc. apply

### Example
```js
event.create('my_scythe', 'tfc_scythe')
```

### Extra Method
- `.mineableBlocksTag(string)`: Determines which blocks the scythe breaks best. Defaults to `tfc:mineable_with_scythe`

## Hoe
Creates a new TFC hoe item

The hoe is a tiered item, so all the properties which apply to swords, axes, etc. apply

**Note:** while vanilla KubeJS does have a hoe builder, TFC has a unique hoe, which uses TFC's own durability check on, thus it's provided and recommended to use this for any custom hoes

### Example
```js
event.create('my_hoe', 'tfc_hoe')
```

## Javelin
This creates a new javelin item

The javelin is a tiered item, so all the properties which apply to swords, axes, etc. apply

This item requires two textures to function properly
- item/`name`: This is the textured used in hand
- entity/projectiles/`name` + _javelin: The texture of the javelin entity created when this javelin is throw

For the example below the textures would be
- kubejs/textures/item/my_javelin.png
- kubejs/textures/entity/projectiles/my_javelin_javelin.png

### Example
```js
event.create('my_javelin', 'tfc_javelin')
```

# Custom Blocks
- [Aqueduct](<#aqueduct>)

## Aqueduct
This creates a new aqueduct block

### Example
```js
event.create('my_aqueduct', 'tfc_aqueduct')
```

# Added Tiers
KubeJS TFC also adds predefined tool and armor tiers for your use
## Tool Tiers
- igneous_intrusive
- igneous_extrusive
- sedimentary
- metamorphic
- copper
- bronze
- bismuth_bronze
- black_bronze
- wrought_iron
- steel
- black_steel
- blue_steel
- red_steel

## Armor Tiers
- copper
- bismuth_bronze
- black_bronze
- bronze
- wrought_iron
- steel
- black_steel
- blue_steel
- red_steel