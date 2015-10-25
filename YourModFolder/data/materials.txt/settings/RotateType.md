> Further investigation required

##Overview

The `RotateType` setting defines how a sprite is rendered when the defined item is rotated on the map.

> Note: If you are using `.spritebank` see ...?

##Syntax

The optional setting is used in `materials.txt` and must be within a [`BEGIN Sprite ... *`](Sprite \(sprites.png\)) block within your [`BEGIN Object ...`](Objects) definition block. The setting can be used only once per `Sprite` block.

```
    BEGIN Sprite
        x <x> y <y> w <w> h <h>
        RotateType <mode>
    END
```

Where:
* `<x>` and `<y>` define the top-left corner of the south-facing sprite
 * ...but in `<mode>` `5` or `6` they define top-left corner of toolbar sprite
* `<w>` and `<h>` define the bottom-right corner of the south-facing sprite
 * ...but in `<mode>` `5` or `6` they define bottom-right corner of toolbar sprite
* `<mode>` determines the number of sprites in the set, and how they are used in relation to the south, west, north and east rotations

In most cases you don't need to draw sprites for every direction - the game can mirror or rotate where needed to 'fill in the gaps' depending on the `RotateType` being used.

The available values for `<mode>` are:

* `0` - south-facing sprite only
* `1` - south-, north- and west-facing sprites
* `2` - south- and west-facing sprites
* `3` - same as `1` but without tilted rotation
* `4` - same as `0` but without auto-rotation
* `5` - same as `6` but `5` isn't currently used
* `6` - west-, south-, east- and north-facing sprites, with sprite-sized gaps between them, and a toolbar sprite at the end

If the setting is omitted, a default of `RotateType 0` is used.

##Examples

The setting must be put inside a `Sprite` block:

```
    BEGIN Sprite
        x 1 y 1 w 1 h 1
        RotateType 4
    END
```

In the following examples, we will focus on what the actual sprite images look like inside the `sprites.png` file, and what the results are when placed on the map in the 4 available rotations.

#### RotateType 0

A single south-facing sprite is defined:
* `x`,`y` defines the top-left corner of the sprite
* `w`,`h` defines the bottom-left corner of the sprite

![RotateType 0 Sprite](./YourModFolder/data/materials.txt/settings/RotateType0Sprite.png)

Each time the object is rotated on the map, the south-facing sprite is rotated through 90°:

![RotateType 0 Rotations](./YourModFolder/data/materials.txt/settings/RotateType0Rotations.png)

`RotateType 1`:

pic

`RotateType 2`:

pic

`RotateType 3`:

pic

#### RotateType 4

A single south-facing sprite is defined:
* `x`,`y` defines the top-left corner of the sprite
* `w`,`h` defines the bottom-left corner of the sprite

![RotateType 0 Sprite](./YourModFolder/data/materials.txt/settings/RotateType4Sprite.png)

The south-facing sprite is re-used, without auto-rotation, regardless of how the object is rotated on the map:

![RotateType 0 Rotations](./YourModFolder/data/materials.txt/settings/RotateType4Rotations.png)

`RotateType 6`:

pic
##Notes

`RotateType` is a sub-setting of `Sprite`. In order for `RotateType` to work property, the `x`, `y`, `w` and `h` properties of the parent `Sprite` must be correctly defined as illustrated above.

In-game, the default placement of all objects is south-facing. The player can change rotation whilst placing by pressing the `R` key to cycle through the four available rotations: South (default), west, north and east.

The south-facing sprite is also used as the default `ToolbarSprite`, except when using `RotateType` `5` or `6` which defines their own toolbar sprite in the last position. The `ToolbarSprite` setting in `materials.txt` can be used to directly specify a toolbar sprite.

> `RotateType 6`, which includes a `ToolbarSprite` could potentially offer a way to define room icons via `sprites.png`? (untested)

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`Sprite ... *`](Sprite \(sprites.png\))
    * [`Marker ... *`](Marker)
  * [`SpriteScale`](SpriteScale)
  * [`SpriteVariants`](Sprite)
  * [`ToolbarSprite`](ToolbarSprite)
* [`data/`](data)[`scripts/`](scripts):
  * [`.Or`](obj.Or)
  * [`.SubType`](obj.SubType)