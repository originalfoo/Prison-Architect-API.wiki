##Overview

The `RenderPostOffset` setting determines the z-index of the second sprite associated with an object.

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Object ... *`](Objects) definition block. It can be used only once per definition block.


```
    RenderPostOffset <number>
```

Where `<number>` is an integer (positive or negative). This is added to the object's [`RenderDepth`](RenderDepth) setting to determine the z-index (render depth) of the second sprite.

##Example

```
    RenderPostOffset     2
```

##Scripting

Scripts cannot currently access this setting.
##Notes

To try and explain this setting, we'll refer to a base game object that uses it - the `ServingTable` static. It consists of two sprites:

* `ServingTable` - the actual table
* `ServingTableLid` - a glass lid that sits on top

Here are some pertinent settings from the definition of `ServingTable` in `materials.txt`:

* `RenderPostOffset` `2`
* [`RenderDepth`](RenderDepth) - not defined, defaults to `0`
* [`Sprite`](Sprite) `ServingTable` -- main sprite

You notice two things - the `ServingTableLid` and its render depth aren't defined.

The render depth is determined as follows:

```
ServingTableLid RenderDepth = ServingTable RenderDepth + RenderPostOffset
```

The z-indexes (render depths) are therefore:

* `2` - `ServingTableLid` sprite
* `1` - `Meal` and `FoodTray` consumables
* `0` - `ServingTable` sprite

And how is the second sprite defined to be `ServingTableLid`? We don't know - assumption is that it's hard-coded in game.

Also, we don't really know what the difference is between `RenderPostOffset` and `RenderPreOffset`.

> It's not yet known if you can use `RenderPostOffset` in conjunction with [`sprites.png`](sprites.png) format [`Sprite`](Sprite \(sprites.png\)) settings which allow you to define multiple sprites in the object's definition block.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`RenderDepth`](RenderDepth)
  * [`RenderPreOffset`](RenderPreOffset)
* Other sites:
  * [Discussion on official forums](http://forums.introversion.co.uk/viewtopic.php?f=88&t=55070)