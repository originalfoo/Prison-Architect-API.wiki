## Overview

Vehicles are a category of [Objects](Objects) that define road vehicles. You would never have guessed that if it weren't for Captain Obvious stating the obvious, right?

## Modding

The following modding options are available...

### Menus & Menu Icons

Vehicles don't appear on menus in the base game, however with some fiddling you can get them on the menus.

For more details on the required settings for various menus, see [Menus](Menus). 

### Sprites

The `Sprite` of a vehicle defines what it looks like on the map. There are two approaches to defining sprites (keep reading before choosing one):

* [`Sprite` (using `objects.png`)](Sprite)
* [`Sprite` (using `sprites.png`)](Sprite \(sprites.png\))

If you're using a sprite that's _already part of the base game_, use the first approach (`objects.png`). All you'll need to do is refer to the existing sprite by its name.

_Note: Vehicle sprites in the base game are actually in `people.png`, which is silently merged with `objects.png` when the game loads. For more information on that weirdness, see [`objects.spritebank`](objects.spritebank)._

If you want to use a _custom sprite_, use the second approach (`sprites.png`). There's even an [online sprite editor](Chad's Sprite Editor) you can use.

### Vehicle Definitions

Add or replace vehicles using `BEGIN Object...` definition blocks within [`data/`](data)[`materials.txt`](materials.txt), and make sure to add the `Properties` `Vehicle` setting to denote that the object is a vehicle.

A list of known settings is shown below. Bullet points are just for aesthetics (don't include them in your definition). **Bold settings are mandatory**, the others are optional.

**`BEGIN Object`**

* **[`Name`](Name) `<vehicleId>`**
* **[`Height`](Height) `<number>`** - ideally between `4` and `8`
* [`MaxStackSize`](MaxStackSize) `-1`
* [`NumSlots`](NumSlots) `<number>`
* **[`Properties`](Properties) [`Vehicle`](Material)** - required to identify object as a vehicle
* [`RenderDepth`](RenderDepth) `2` (or lower; show contents) or `3` (or higher; hide contents)
* [`Sprite`](Sprite) [`<spriteId>`](objects.spritebank) - using [`objects.png`](objects.png)
* [`Sprite ... *`](Sprite \(sprites.png\)) - using [`sprites.png`](sprites.png)
  * `x <offset> y <offset>`
  * `w <offset> h <offset>`
  * [`RotateType`](RotateType) `4`
  * [`Marker ... *`](Marker)
* [`SpriteScale`](SpriteScale) `<number>`
* **[`Width`](Width) `2`** - or lower; above `2` will overlap vehicles in other lane

**`END`**

### Scripting

The vehicles themselves can be scripted, or you can interact with them via the script of some other object.

**[`data/`](data)[`scripts/`](scripts):**

The following [Object properties](Object properties) are specific to vehicles:

* [.Driver](obj.Driver)
* [.ProcessingRoom](obj.ProcessingRoom)
* [.Speed](obj.Speed)
* [.State](obj.State)

There may be some other specific properties depending on the specific vehicle, view the detailed information via the links in the sidebar. 

todo: grants.lua

todo: campaign scripting

## Notes

By default, vehicles will start at the northern most end of the road, drive down it until they are adjacent to the room they are processing, then wait until some process is complete, then drive off via the southern end of the road.

On an un-expanded map, the first (left) lane is at `x = 90` and the second (right) lane is at `x = 93`.

## See Also

* 