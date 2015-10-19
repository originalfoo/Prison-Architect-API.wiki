> This setting needs further investigation.

##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials) [![Materials](./ui/toolbar/Materials.png)](Materials)

The `SpriteOverlayScale` setting is only applicable to [Materials](Materials) and I have literally no idea what it does.

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Material...`](Materials) definition block. The setting can be used only once per definition block.

```
    SpriteOverlayScale <number>
```

Where `<number>` is probably important. Defaults to `0`.

##Example

> Could do with some pics to illustrate

Taken from `Dirt` material:

```
    SpriteOverlayScale 5
```

##Example Mods

##Notes

I'm not entirely sure what this does.

##See Also

* [`SoftEdged`](SoftEdged)
* [`NumSprites`](NumSprites)
* [`Sprite0..N ... *`](SpriteN)
* [`SpriteType`](SpriteType)