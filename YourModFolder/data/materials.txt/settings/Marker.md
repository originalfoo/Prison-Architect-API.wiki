> This page is about markers for sprites in a custom [`sprites.png`](sprites.png). If you are using sprites from `objects.png` or `people.png`, you have to define the markers in [`objects.spritebank`](objects.spritebank) instead.

##Overview

The `Marker` setting determines the position of a slot in relation to the object you're defining, and also which way something will face when placed in the slot. 

##Syntax

This optional setting is used in `materials.txt` and must be within a `BEGIN Sprite ...` block which in turn must be within a `BEGIN Object ...` definition block.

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

##Notes

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`NumSlots`](NumSlots)
  * [`Sprite`](Sprite \(sprites.png\))
* [`data/`](data)[`scripts/`](scripts):
  * [`.Slot0..7`](obj.Slot0..7)