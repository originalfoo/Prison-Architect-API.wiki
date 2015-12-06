> Needs further investigation

##Overview

[![Objects](./ui/toolbar/Objects.png)](Objects) [![Utilities](./ui/toolbar/Utilities.png)](Utilities)

The `AttachToWall` setting is only applicable for Objects (and their derivatives) and defines whether the object, when placed, should be moved closer to adjacent walls or not.

##Syntax

The optional setting is used in `materials.txt` and must be within a `BEGIN Object ...` definition block. It can be used only once per definition block.

```
    AttachToWall true|false
```

If `true`, the object will be repositioned when placed next to a wall so that it looks like it's attached directly to the wall (no gap between object and wall). If `false`, it won't be repositioned.

A default of `AttachToWall false` is used if the setting is omitted.

##Example

```
    AttachToWall true
```

##Example Mods

* [Chad's Drinks Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=373758059) - takes account of this property in Lua script
* [Various Modification Mod 1.3](http://steamcommunity.com/sharedfiles/filedetails/?id=532088101) - fixes gaps between `Cooker` and walls, amongst other things.

##Notes

Sprite design is essential when using `AttachToWall true` - if there is a gap around the edge of the sprite, the results will generally be ugly.

> It's not particularly clear what happens when an object has `AttachToWall true` and is then placed with walls on opposite sides - which wall does it choose, if any?

When attaching to a wall, the game will automatically update the positions of [`Marker`](Marker) positions for [slots](obj.Slot0..7).

###[`data/`](data)[`scripts/`](scripts)

The scripting API doesn't expose the setting to scripts, however if you know an object uses `AttachToWall true` you can compensate as follows:

For a south-facing object, the `.Pos.x` gets offset by and the `.Pos.y` gets offset by . You can use these values, in conjunction with the `.Or` property and `.Walls` property (or maybe more reliable [`Object.GetMaterial()`](Object.GetMaterial\(\)) method), to offset any associated objects (eg. spawned objects) if required.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`BlockedBy`](BlockedBy) [`Wall`](Group#wall)
  * [`Group`](Group) [`Wall`](Group#wall)
  * [`Marker`](Marker)
  * [`NumSlots`](NumSlots)
  * [`Properties`](Properties) [`BuiltOnWall`](BuiltOnWall)
  * [`RotateType`](RotateType)
* [`data/`](data)[`scripts/`](scripts):
  * [`.Or`](obj.Or)
  * [`.Pos`](obj.Pos)
  * [`.Slot0..7`](obj.Slot0..7)
  * [`.Walls`](obj.Walls)
  * [`Object.GetMaterial()`](Object.GetMaterial\(\))