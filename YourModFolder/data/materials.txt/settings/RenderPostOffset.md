##Overview

The `RenderPostOffset` setting determines the z-index of the second sprite associated with an object.

##Syntax

This optional setting is used in `materials.txt` and must be within a `BEGIN Object ...` definition block. It can be used only once per definition block.


```
    RenderPostOffset <number>
```

Where `<number>` is an integer (positive or negative). This is added to the object's [`RenderDepth`](RenderDepth) setting to determine the z-index (render depth) of the second sprite.

##Example

```
    RenderPostOffset     3
```

##Scripting

Scripts cannot currently access this setting.
##Notes

To try and explain this setting, we'll refer to a base game object that uses it - the `DogCrate` static.

Here are some pertinent settings form the definition of `DogCrate` in `materials.txt`:

* `RenderPostOffset` `3`
* [`Sprite`](Sprite) `DogCrate` -- main sprite

You'll notice that it doesn't define a `RenderDepth` setting, so the z-index of the main sprite will default to `0`.

Now, the second sprite, which you'll notice also isn't defined (we'll discuss that later) can't use the same z-index. Why? Because a `Dog` needs to be able to get inside the crate (above the main sprite, and below the second sprite).

To define the z-index of the second sprite, the `DogCrateTop` (it's lid), `RenderPostOffset` is used. Think of it as '_an offset from the RenderDepth of main sprite_'. You get this:

```
Second Sprite RenderDepth = Main Sprite RenderDepth + RenderPostOffset
```

Our main sprite has a render depth of `0`, so that means that the second sprite has a render depth of `3`. The `Dog` has a render depth of `2`, so it appears above the `DogCrate` and below the `DogCrateTop`.

We should probably talk about how that second sprite is defined, yes? Well, truth is we're not really sure. We can see the definitions in [`objects.spritebank`](objects.spritebank) are:

```
BEGIN "[i 87]" Name DogCrate         x 36  y 52  w 2  h 4  RotateType 1  TopAligned false  END
BEGIN "[i 88]" Name DogCrateToolbar  x 36  y 57  w 2  h 2  RotateType 0  TopAligned false  END
BEGIN "[i 89]" Name DogCrateTop      x 36  y 56  w 2  h 4  RotateType 1  TopAligned false  END
```

What we think happens is that the game looks for the main sprite `DogCrate` and then because of `RenderPostOffset` it knows that their is a second sprite that comes after ("post") the main sprite. But that gives us `DogCrateToolbar`! What we think happens is that the game keeps searching until it finds a sprite that has the same `x`, `y` and `RotateType` as the main sprite, in which case it would find `DogCrateTop`. Alternatively it could be hard-coded in to the base game.

If the second sprite is defined earlier in the file, you'll notice that [`RenderPreOffset`](RenderPreOffset) is used instead.

> It's not yet known if you can use `RenderPostOffset` in conjunction with [`sprites.png`](sprites.png) format [`Sprite`](Sprite \(sprites.png\)) settings which allow you to define multiple sprites in the object's definition block.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`RenderDepth`](RenderDepth)
  * [`RenderPreOffset`](RenderPreOffset)
* Other sites:
  * [Discussion on official forums](http://forums.introversion.co.uk/viewtopic.php?f=88&t=55070)