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
* `w`,`h` defines the distance from the top-left corner to the bottom right corner

![RotateType 0 Sprite](./YourModFolder/data/materials.txt/settings/RotateType0Sprite.png)

Each time the object is rotated on the map, the south-facing sprite is rotated through 90°:

![RotateType 0 Rotations](./YourModFolder/data/materials.txt/settings/RotateType0Rotations.png)

#### RotateType 1

In `materials.txt` a single south-facing sprite is defined:
* `x`,`y` defines the top-left corner of the south-facing sprite
* `w`,`h` defines the distance from the top-left corner to the bottom right corner of the south-facing sprite

In `sprites.png` three sprites are drawn. The sprites must be drawn in the correct order, and represent the south, north and west facing sprites respectively. For non-square sprites, the west facing sprite is assumed to have a width and height that is reversed with respect to that of the south facing sprite defined in `materials.txt`. Furthermore, it is assumed that the west facing sprite will have it's bottom most edge in-line with respect to the south and north facing sprites.

pic

Each time the object is rotated on the map, the sprites defined for south, north and west are used for their respective rotations, the east facing sprite is automatically generated as a mirror image of the west facing sprite.

pic

#### RotateType 2

In `materials.txt` a single south-facing sprite is defined:
* `x`,`y` defines the top-left corner of the south-facing sprite
* `w`,`h` defines the distance from the top-left corner to the bottom right corner of the south-facing sprite

In `sprites.png` two sprites are drawn. The sprites must be drawn in the correct order, and represent the south and west facing sprites respectively. For non-square sprites, the west facing sprite is assumed to have a width and height that is reversed with respect to that of the south facing sprite defined in `materials.txt`. Furthermore, it is assumed that the west facing sprite will have it's bottom most edge in-line with respect to the south and north facing sprites.

pic

Each time the object is rotated on the map, the south facing sprite is used for both the south and north rotations. The west facing sprite is used for the west rotation, and the east facing sprite is automatically generated as a mirror image of the west facing sprite.

pic

#### RotateType 3

In `materials.txt` a single south-facing sprite is defined:
* `x`,`y` defines the top-left corner of the south-facing sprite
* `w`,`h` defines the distance from the top-left corner to the bottom right corner of the south-facing sprite

In `sprites.png` three sprites are drawn. The sprites must be drawn in the correct order, and represent the south, north and west facing sprites respectively. For non-square sprites, the west facing sprite is assumed to have the same width and height as the south facing sprite defined in `materials.txt`, this differs from rotate type 1. As usual, it is assumed that the west facing sprite will have it's bottom most edge in-line with respect to the south and north facing sprites.

pic

Each time the object is rotated on the map, the sprites defined for south, north and west are used for their respective rotations, the east facing sprite is automatically generated as a mirror image of the west facing sprite.

pic

#### RotateType 4

A single south-facing sprite is defined:
* `x`,`y` defines the top-left corner of the sprite
* `w`,`h` defines the bottom-left corner of the sprite

![RotateType 0 Sprite](./YourModFolder/data/materials.txt/settings/RotateType4Sprite.png)

The south-facing sprite is re-used, without auto-rotation, regardless of how the object is rotated on the map:

![RotateType 0 Rotations](./YourModFolder/data/materials.txt/settings/RotateType4Rotations.png)

#### RotateType 6

In `materials.txt` a single toolbar sprite is defined:
* `x`,`y` defines the top-left corner of the toolbar sprite
* `w`,`h` defines the distance from the top-left corner to the bottom right corner of the toolbar sprite

In `sprites.png` five sprites are drawn. The sprites must be drawn in the correct order, and represent the south, north, west and east facing sprites respectively, followed by a toolbar sprite. Note that, unlike all other rotation types, the coordinates and dimensions defined in `materials.txt` represent the toolbar sprite drawn after each of the other sprites, _not_ the south facing sprite, which is drawn first. It is assumed that the south, north, west and east facing sprites will all contain empty space equal to the width of the toolbar sprite defined in `materials.txt` in between each other. The toolbar sprite is the only one of the five that is placed directly alongside another sprite.

pic

Each time the object is rotated on the map, the sprites defined for south, north, east and west are used for their respective rotations. The toolbar sprite is used to represent the object in the appropriate [Menu](Menus).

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