> This page is about markers for sprites in a custom [`sprites.png`](sprites.png). If you are using sprites from `objects.png` or `people.png`, you have to define the markers in [`objects.spritebank`](objects.spritebank) instead.

##Overview

The `Marker` setting determines the position of a slot or hand in relation to the object or equipment you're defining, and, in the case of a slot, which way items will face when in the slot. 

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Sprite ... *`](Sprite \(sprites.png\)) block which in turn must be within a [`BEGIN Object ...`](Objects) or [`BEGIN Equipment ...`](Equipments) definition block. It can be used multiple times, once for each slot marker required.

```
        BEGIN Marker
            Index <slotNum>
            x <x>  y <y>
            orientation.x <oX>  orientation.y <oY>
        END
```

Where:

* `<slotNum>` defines which slot the marker relates to
  * `0` is the first slot, `1` is the second, etc...
* `<x>` and `<y>` define the position of the marker
  * The position is relative to your sprite origin
* `<oX>` and `<oY>` determine which way something will face when it's in the slot
  * http://chadsmods.rdkf.net/how-to-use-marker-orientation/
* All of this is in relation to the south-facing sprite segment
  * You don't need to re-define markers for each rotation segment
  * The game will automatically translate the markers based on [`RotateType`](RotateType) setting

##Example

```
    BEGIN Sprite

        ...sprite settings...

        BEGIN Marker
            Index           0
            x               2.140625
            y               2.9375
            orientation.x   0
            orientation.y   -1
        END
        BEGIN Marker
            Index           1
            x               1.050000
            y               1.00000
            orientation.x   0
            orientation.y   0
        END
        BEGIN Marker
            Index           2
            x               2.550000
            y               1.00000
            orientation.x   0
            orientation.y   0
        END
        BEGIN Marker
            Index           3
            x               3.480000
            y               1.00000
            orientation.x   0
            orientation.y   0
        END
    END
```

##Notes

When defining markers for [Equipments](Equipments) you should define a single marker if the equipment is one-handed, or two markers if the equipment is [`TwoHanded`](TwoHanded). The marker(s) define where hands will be placed when the equipment is held.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`NumSlots`](NumSlots)
  * [`RotateType`](RotateType)
  * [`Sprite`](Sprite \(sprites.png\))
  * [`TwoHanded`](TwoHanded)
* [`data/`](data)[`scripts/`](scripts):
  * [`.Slot0..7`](obj.Slot0..7)