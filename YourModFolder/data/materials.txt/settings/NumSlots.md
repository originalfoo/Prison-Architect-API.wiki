##Overview

The `NumSlots` setting tells the game how many slots it can use on your object (all slots remain accessible to scripts).

##Syntax

This optional setting is used in `materials.txt` and must be within a `BEGIN Object ...` definition block. It can be used only once per definition block.


```
    NumSlots <number>
```

Where `<number>` is an integer between `0` and `8`.

##Example

```
    NumSlots             4
```

##Scripting

* [.Slot0..7](obj.Slot0..7)
* [.CarrierId](obj.CarrierId)

##Notes

A slot is like a 'docking port' on your object that other objects can be connected to.

When an object is connected to a slot, it's map position and orientation will be set to the marker associated with the slot.

For example, a `FireEngine` has `6` slots. When a `Fireman` is put in a slot, he will be moved to the associated marker on the `FireEngine` and will face forwards (south) due to the orientation of that marker.

If the object that provides the slots moves, anything in the slots will move with it.

If the object is rotated (its orientation changed) then the game will update the markers (slot position and orientation) automatically.

Defining markers is different on where your sprites are coming from:

* Using base game sprites from `objects.png` or `people.png`? See [`objects.spritebank - Markers`](objects.spritebank#markers)
* Using custom `sprites.png`? See [`Marker`](Marker)

##See Also

* 