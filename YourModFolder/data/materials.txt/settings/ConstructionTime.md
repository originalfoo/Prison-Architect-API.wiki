##Overview

The `ConstructionTime` setting, amazingly, defines the construction time of the item you're defining. I know, shocking, isn't it?

##Syntax

This setting is used in `materials.txt` and must be within a [`BEGIN Object ...`](Objects) or [`BEGIN Material ...`](Materials) definition block. It can be used only once per definition block.


```
    ConstructionTime <time>
```

Where <time> is in game seconds, which are equivalent to prison minutes, but not real minutes which are equivalent to prison hours, but only on normal speed setting. Let's just cut to the chase and agree that time doesn't exist.

If the setting is omitted, a default of `-1` is used to indicate that the non-existent time is now flowing backwards.

##Example

```
    ConstructionTime 10
```

##Notes

The `ConstructionTime` setting required, along with various other settings depending on what you're defining (eg. `Price` in the case of entities), to make the defined item appear on the menus. More specifically, a value of `-1` will prevent your item from appearing on the menu, whereas a value of `0` or above will enable it to appear on the menu.

Entities, while requiring a non-negative `ConstructionTime` to appear on the "Staff" menu, will always spawn immediately ...because it would look weird if workmen had to construct new entities with a drill.

The `ConstructionTime` also seems to set the amount of time it takes to dismantle or dump something, it's 'DestructionTime'...

###[`data/`](data)[`scripts/`](scripts)

The setting is not exposed to the scripting environment, and further more the [`Object.Spawn()`](Object.Spawn\(\)) method completely skips the construction process.

##See Also

* [Constructing an apple pie from scratch](https://www.youtube.com/watch?v=zSgiXGELjbc)
* [`Object.Spawn()`](Object.Spawn\(\))