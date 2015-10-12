##Overview

The `RenderDepth` setting determines which layer the object will be rendered in when it appears on the map.

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can be only used once per definition block.

```
    RenderDepth <layer>
```

Where <layer> is a number:

* `0` - Terrain (eg. grass)
* `1` - Floor (eg. pressure pads)
* `2` - Clutter (eg. all entities, vehicles, and just about everything else)
* `3` - Ceiling (eg. lights, cctv)
* `4` - Airspace (rarely used)

If not specified, a default `RenderDepth` of `(need to check)` is used. (need to check)

##Example

Almost everything uses layer 2:

```
    RenderDepth 2 
```

##Notes

Layer 2 is where the prisoners are so anything lower is under them, anything higher is above them.

Anything on layer 2 or below will generate a shadow; anything above wont.

##See Also

* ?