> This page relates to the [`sprites.png`](sprites.png)-related setting.
>
> If you were looking for the [`.spritebank`](filename.spritebank)-related setting, see [Sprite](Sprite).

##Overview

The `Sprite` setting is used to define what something will look like on the map (and also in menus, depending on the type of thing being defined).

##Syntax

This optional setting is almost always used in `materials.txt` and must be within a definition block. It can be used multiple times per definition block.

```
    BEGIN Sprite
        x <x> y <y> w <w> h <h>
        RotateType <mode>
        BEGIN Marker
            x <mY> y <mX>
            orientation.x <orX> orientation.y <orY>
            Index <idx>
        END
    END
```

Where:

* `<x>` and `<y>` are offset counts in `32px` steps from the top-left of the file `(0, 0)`, which define the top-left of the south-facing part of your sprite `(<x>, <y>)` in your `sprites.png`
* `<w>` and `<h>` are offset counts in `32px` steps from `(<x>, <y>)` that define the bottom-right of the south-facing part of your sprite `(<x>+<w>, <y>+<h>)` in your `sprites.png`
* `RotateType` is optional, for more details see [`RotateType`](RotateType)
* `Marker` block is optional, for more details see [`Marker`](Marker)

##Example

```
    BEGIN Sprite
        x 0 y 0 w 4 h 3
        RotateType 4
        BEGIN Marker
            x 2.140625 y 2.9375
            orientation.x 0 orientation.y -1
            Index 0
        END
    END
    BEGIN Sprite
        x 0 y 3 w 4 h 3
        RotateType 4
        BEGIN Marker
            x 2.140625 y 2.9375
            orientation.x 0 orientation.y -1
            Index 0
        END
    END
```

##Notes

> If you define sprites as shown above, but don't have a [`sprites.png`](sprites.png) file in your mod, the game will use `objects.png` (or `people.png` for `y` values over `63`). This helps avoid the need to ever touch the [`objects.spritebank`](objects.spritebank) file should you wish to use sprites from the base game. Just remember that when doing this the `x`,`y` co-ordinates are offset by `1` compared to positions defined in the `objects.spritebank`.

Depending on the type of thing you are defining, there may be restrictions on which format of sprite definition you can use. For example, `Room` definitions can only use the `.spritebank` format.

For detailed information, see:

* [`.spritebank`](.spritebank) - the old way of doing things
* [`sprites.png`](sprites.png) - the new way, which is better but still has some issues

And for detailed information on the sub-settings see:

* [`Marker`](Marker) - positions of 'slots' on the object
* [`RotateType`](RotateType) - defines how object rotation affects the sprite

###[`data/`](data)[`scripts/`](scripts)

You can get and set the currently active `Sprite` index for an object using the [`.SubType`](obj.SubType) property.

You can get and set the current rotation of your object using the [`.Or`](obj.Or) property. This interacts with `RotateType` sub-setting to choose which part of the `Sprite` is being rendered.

You can access the slots on your object with the [`.Slot0..7`](obj.Slot0..7) properties, their positions on screen are determined by an interaction of `Marker` and `RotateType` sub-settings.

##See Also

* [`Sprite`](Sprite)
* [`Marker`](Marker)
* [`RotateType`](RotateType)
* [`SpriteVariants`](SpriteVariants)
* [`ToolbarSprite`](ToolbarSprite)
* [`.Or`](obj.Or)
* [`.slot0..7`](obj.slot0..7)
* [`.SubType`](obj.SubType)