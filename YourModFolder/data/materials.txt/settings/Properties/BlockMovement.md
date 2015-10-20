> :warning: [PA Bug 10052](http://bugs.introversion.co.uk/view.php?id=10052) - the property prevents [Statics](Statics) from being dismantled or dumped

##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) 
[![Objects](./ui/toolbar/Objects.png)](Objects)

The `BlockMovement` property/setting prevents entities from walking across the material or object being defined.

##Syntax

The setting is used in `materials.txt` and must be within a `BEGIN Material ...` definition block (for [Materials](Materials)) or a `BEGIN Object ...` definition block (for [Objects](Objects)). It can be used only once per definition block.

For [Materials](Materials) (`BEGIN Material` definition block) use:

```
    BlockMovement true
```

For [Objects](Objects) (`BEGIN Object` definition block) use:

```
    Properties BlockMovement
```

It would be nice if material definitions used the [same approach](http://bugs.introversion.co.uk/view.php?id=10193) for consistency, but meh.

##Example Mods

##Notes

When used on [Materials](Materials), the property automatically adds the material to [`Group Wall`](Group).

When used on [Objects](Objects) can sometimes make it impossible for workers to dismantle or dump a [`StaticObject`](StaticObject).

###[`data/`](data)[`scripts/`](scripts)

The property isn't exposed to the scripting environment, however [`.NavigateTo()`](obj.NavigateTo\(\)) and [`.PlayerOrderPos`](obj.PlayerOrderPos) will respect the setting.

##See Also

* [`Properties`](Properties) [`DontAvoid`](DontAvoid)