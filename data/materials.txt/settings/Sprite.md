##Overview

The `Sprite` setting is used to define what something will look like on the map (and also in menus, depending on the type of thing being defined).

> There are different formats of this setting (see below). This page serves as a brief overview, and links to more detailed documentation for each format.

##Syntax

This mandatory setting is used in `materials.txt` and must be within a definition block.

**`.spritebank` format:**

If referring to a `.spritebank`, which is the old and problematic way of doing things, it can be used only once per object definition (multiple sprites can be defined in the `.spritebank` file if needed):

```
    Sprite <id>
```

Where `<id>` is the `Name` of a sprite defined in the relevant `.spritebank` file.

**`sprites.png` format:**

If referring to a `sprites.png`, which is the new and less-problematic way of doing things, it can be used multiple times, once per sprite being defined:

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
* `<w>` and `<h>` are offset counts in `32px` steps from `(<x>, <y>)` that define the bottom-left of the south-facing part of your sprite `(<x>+<w>, <y>+<h>)` in your `sprites.png`
* `RotateType` is optional, for more details see [`RotateType`](RotateType)
* `Marker` block is optional, for more details see [`Marker`](Marker)

##Examples

**.spritebank example:**

```
    Sprite Janitor
```

**`sprites.png` example:**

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

Depending on the type of thing you are defining, there may be restrictions on which format of sprite definition you can use. For example, `Room` definitions can only use the `.spritebank` format.

The `.spritebank` format is notoriously troublesome to work with, because you have to duplicate the whole file from the base game in to your mod, and then make the desired changes. This means that only one mod at a time can update the `.spritebank` (if multiple mods try, only the last one will succeed as it will overwrite the previous one, and so on). It also means that if a new release of the game comes out, with an updated `.spritebank`, your mod will _not_ incorporate those changes without a manual update from you.

For detailed information, see:

* [`.spritebank`](.spritebank) - the old way of doing things
* [`sprites.png`](sprites.png) - the new way, which is better but still has some issues

And for detailed information on the sub-settings see:

* [`Marker`](Marker) - positions of 'slots' on the object
* [`RotateType`](RotateType) - defines how object rotation affects the sprite

##[Scripting](Object Scripting Guide)

You can get and set the currently active `Sprite` index for an object using the [`.SubType`](obj.SubType) property.

You can get and set the current rotation of your object using the [`.Or`](obj.Or) property. This interacts with `RotateType` sub-setting to choose which part of the `Sprite` is being rendered.

You can access the slots on your object with the [`.Slot0..7`](obj.Slot0..7) properties, their positions on screen are determined by an interaction of `Marker` and `RotateType` sub-settings.

##See Also

* [`Marker`](Marker)
* [`RotateType`](RotateType)
* [`SpriteVariants`](SpriteVariants)
* [`ToolbarSprite`](ToolbarSprite)
* [`.Or`](obj.Or)
* [`.slot0..7`](obj.slot0..7)
* [`.SubType`](obj.SubType)