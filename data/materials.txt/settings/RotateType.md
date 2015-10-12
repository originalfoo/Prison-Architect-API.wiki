> Further investigation required

##Overview

The `RotateType` setting defines how a sprite is rendered when the defined item is rotated on the map.

> Note: If you are using `.spritebank` see ...?

##Syntax

The setting is used in `materials.txt` and must be within a definition block.

```
        RotateType <mode>
```

Where `<mode>` defines the way in which sprites are defined and how they are rendered for various rotations. In most cases you don't need to draw sprites facing in every direction - usually the game can just horizontally or vertically mirror a sprite where needed to 'fill in the gaps'.

The available values for `<mode>` are:

* `0` - front-facing sprite only
* `1` - front-, back- and left-facing sprites
* `2` - front- and left-facing sprites
* `3` - same as `1` but without tilted rotation; front-, back- and left-facing sprites
* `4` - same as `0` but without auto-rotation; front-facing sprite only
* `5` - same as `6` but `5` isn't currently used
* `6` - left-, front-, right- and back-facing sprites, with sprite-sized gaps between them, and a `ToolbarSprite` at the end.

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

A single forward-facing sprite is defined:
* `x`,`y` defines the top-left corner of the sprite
* `w`,`h` defines the bottom-left corner of the sprite

![RotateType 0 Sprite](./data/materials.txt/settings/RotateType0Sprite.png)

Each time the object is rotated on the map, the sprite is rotated through 90°:

![RotateType 0 Rotations](./data/materials.txt/settings/RotateType0Rotations.png)

`RotateType 1`:

pic

`RotateType 2`:

pic

`RotateType 3`:

pic

#### RotateType 4

A single forward-facing sprite is defined:
* `x`,`y` defines the top-left corner of the sprite
* `w`,`h` defines the bottom-left corner of the sprite

![RotateType 0 Sprite](./data/materials.txt/settings/RotateType4Sprite.png)

Each time the object is rotated on the map, the same sprite is used (without rotation):

![RotateType 0 Rotations](./data/materials.txt/settings/RotateType4Rotations.png)

`RotateType 6`:

pic
##Notes

`RotateType` is a sub-setting of `Sprite`. In order for `RotateType` to work property, the `x`, `y`, `w` and `h` properties of the parent `Sprite` must be correctly defined as illustrated above.

In-game, the default placement of all objects is front-facing. The player can change rotation whilst placing by pressing the `R` key to cycle through the four available rotations: Front (default), Left, Back and Right.

The front-facing sprite is also used as the default `ToolbarSprite`, except when using `RotateType 6` which defines its own `ToolbarSprite` in the last position.

> `RotateType 6`, which includes a `ToolbarSprite` could potentially offer a way to define room icons via `sprites.png`? (untested)

##See Also

* [`Sprite`](Sprite)
* [`SpriteScale`](SpriteScale)
* [`SpriteVariants`](Sprite)
* [`ToolbarSprite`](ToolbarSprite)
* [`.Or`](obj.Or)
* [`.SubType`](obj.SubType)