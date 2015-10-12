##Overview

The `Research` setting defines which research is required to enable whatever is being defined.

##Syntax

This optional setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.

```
    Research <id>
```

Where `<id>` is the `Name` of a research task defined in `research.txt`.

##Example

```
    Research Finance
```

##Notes

The player must complete the specified research in order to unlock whatever it is that's being defined.

Research is performed by `Properties Staff` [Entities](Entities) in their [`Office` (Room)](Office \(Room\)).

##See Also

* 