##Overview

The `Scripted` property indicates that an object has an associated Lua script.

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Object ...`](Objects) definition block. It can be used only once per definition block.


```
    Properties Scripted
```

##Notes

If the setting is used, there must be an associated script in the [`data/`](data)[`scripts/`](scripts) folder.

The filename is should be the [`<objectId>`](Objects) (with same capitalisation as you used in `materials.txt`, otherwise it will not work on Linux) with an extension of [`.lua`](Lua).

For example, if your object's `Name` in `materials.txt` is `MyFirstObject` then PA will expect to find the script here:

```
YourModFolder/data/scripts/MyFirstObject.lua
```

##See Also

* 