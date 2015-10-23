##Overview

The `RenderDepth` setting determines which layer the object will be rendered in when it appears on the map.

##Syntax

This optional setting is used in `materials.txt` and must be within a definition block. It can be only used once per definition block.

```
    RenderDepth <layer>
```

Where `<layer>` is a number:

* `0` - Terrain (eg. grass)
* `1` - Floor (eg. pressure pads)
* `2` - Entities (eg. all entities & vehicles, most objects & utilities)
* `3` - Ceiling (eg. lights, cctv)
* `4` - Airspace (rarely used)

If not specified, a default `RenderDepth` of `2` is used. (need to confirm)

##Example

Almost everything uses layer `2`:

```
    RenderDepth 2 
```

##Notes

`RenderDepth 2` is where the prisoners and most other things are; anything lower is under them, anything higher is above them.

Anything on `RenderDepth 2` or below will generate a shadow; anything above wont.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`RenderPreOffset`](RenderPreOffset)
  * [`RenderPostOffset`](RenderPostOffset)