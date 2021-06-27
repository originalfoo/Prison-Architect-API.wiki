## Overview

The `ToolbarSprite` setting defines which named sprite to show on a toolbar or menu button. It is hard-coded to use sprites defined in [`objects.spritebank`](objects.spritebank).

## Syntax

This optional setting is used in `materials.txt` and must be within a definition block (see Notes section below for more details). It can be used only once per definition block.


```
    ToolbarSprite <spriteId>
```

Where `<spriteId>` is the name of a sprite defined in [`objects.spritebank`](objects.spritebank).

If not defined, the first `Sprite` defined will be used. If no `Sprite` is defined, the button will be blank, sometimes with a blue blueprint background.

### Example

```
    ToolbarSprite Warden
```

## Scripting

**[`data/`](data)[`scripts/`](scripts):**

* [`.SubType`](obj.SubType)

## Notes

This setting is useful if you want to quickly reuse a sprite that's already defined by the base game in [`objects.spritebank`](objects.spritebank) (which covers all sprites from both [`objects.png`](objects.png) and [`people.png`](people.png)).

Some definition blocks are hard-coded to use sprites from other files:

* [Rooms](Rooms) take their toolbar sprites from [`interface.spritebank`](interface.spritebank) which describes [`ui.png`](ui.png).
* [Materials](Materials) take their toolbar sprites from [`tileset.png`](tileset.png) by defining their locations directly within the [`BEGIN Material ... *`](Materials) definition block.

_It is not currently possible set `ToolbarSprite` to use a sprite from [`sprites.png`](sprites.png)._

If you want to use a sprite from `sprites.png`, use the [`Sprite` setting](Sprite \(sprites.png\)) instead. The first defined `Sprite` will be used for the toolbar icon (except in the case of things like Rooms and Materials; as mentioned above they are hard-coded to use specific base game files).

Through scripting, you can set the `.SubType` property of an object at runtime to change which sprite it uses on the map. This means, for example, you can define two sprites for an object - the first will be used in the toolbar (and also when placing the object on the map), and then switch to the second sprite once the object is fully constructed (by changing `.SubType` within the [`Create() event`](Create\(\))).

## See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`Sprite` (`sprites.png`)](Sprite \(sprites.png\))
  * [`Sprite` (`objects.spritebank`)](Sprite)
* [`data/`](data)[`objects.spritebank`](objects.spritebank)
* [`data/`](data)[`sprites.png`](sprites.png)