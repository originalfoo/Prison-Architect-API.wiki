##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials) [![Materials](./ui/toolbar/Materials.png)](Materials)

The `SoftEdged` setting is only applicable to [Materials](Materials) and specifies whether sprites are rendered with soft, normal or sharp edges.

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Material...`](Materials) definition block. The setting can be used only once per definition block.

```
    SoftEdged <mode>
```

Where `<mode>` is one of the following:

* `-1` - sharp edges
* `0` - normal edges
* `1` - soft edges

Defaults to `0`.

##Example

SoftEdged -1
![SoftEdged -1](https://i.imgur.com/SLX4mRw.png)

SoftEdged 0
![SoftEdged 0](https://i.imgur.com/TJa6Zev.png)

##Example Mods

##Notes

Outdoor materials generally benefit from having soft edges, while indoor materials benefit from normal or sharp edges. Walls should always use sharp edges.

##See Also

* [`NumSprites`](NumSprites)
* [`Sprite0..N ... *`](SpriteN)
* [`SpriteType`](SpriteType)
* [`SpriteOverlayScale`](SpriteOverlayScale)