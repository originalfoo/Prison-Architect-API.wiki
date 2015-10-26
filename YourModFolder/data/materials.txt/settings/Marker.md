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
  * There are a maximum of eight slots, meaning a maximum `<slotNum>` of `7`.
* `<x>` and `<y>` define the position of the marker
  * The position is relative to your sprite origin
* `<oX>` and `<oY>` determine which way something will face when it's in the slot
  * http://chadsmods.rdkf.net/how-to-use-marker-orientation/
* You need to define the marker for each orientation (rotation) segment of your sprite
  * See Notes section below for an explanation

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

Sprites will often consist of multiple segments, one for each applicable rotation in relation to their [`RotateType`](RotateType) setting. When this is the case, you must define the markers for each of the segments as illustrated on the image below:

![MarkerSegments](./YourModFolder/data/materials.txt/settings/MarkerSegments.png)

> Note: Ignore the numbers on the image above; it's taken from a different part of the guide ([`objects.spritebank`](objects.spritebank)) which defines markers in a different way.

As you can see, each of the segments (parts of sprite for different rotations) has three markers (for slots `0`, `1` and `2`). When the object is rotated on the map, only the applicable markers will be used; those which are on the sprite segment used for that rotation.

Depending on the `RotateType` sprite segments for some rotations will be automatically generated from other sprite segments. In this case, the game will take the markers for the source sprite segment and automatically calculate the positions and orientations of the markers on the automatically generated sprite segment.

When defining markers for [Equipments](Equipments), the marker(s) define where hands will be placed when the equipment is held. Define two markers if the equipment is [`TwoHanded`](TwoHanded), otherwise define one marker. If no marker is defined for equipment, it will be held at the east/west (as applicable) edges of the sprite.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`NumSlots`](NumSlots)
  * [`RotateType`](RotateType)
  * [`Sprite`](Sprite \(sprites.png\))
  * [`TwoHanded`](TwoHanded)
* [`data/`](data)[`scripts/`](scripts):
  * [`.Slot0..7`](obj.Slot0..7)