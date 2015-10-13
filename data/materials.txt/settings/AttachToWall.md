> Needs further investigation

##Overview

The `AttachToWall` setting is only applicable for Objects (and their derivatives) and defines whether the object, when placed, should be moved closer to adjacent walls or not.

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.


```
    AttachToWall true|false
```

If `true`, the object will be repositioned when placed next to a wall

* 

##Example

##Example Mod

Chad's Drinks Mod - takes account of this property in Lua script

##Notes

Sprite design is essential when using `AttachToWall true` - if there is a gap around the edge of the sprite, the results will generally be ugly.



> It's not particularly clear what happens when an object has `AttachToWall true` and is then placed with walls on both sides - which wall does it choose, if any?

##[Scripting](Object Scripting Guide)

##See Also

* Marker
* NumSlots
* .Or
* .Pos
* .Slot0..7
* .Walls
