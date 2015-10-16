##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) [![Entiteis](./ui/toolbar/Staff.png)](Entities) [![Objects](./ui/toolbar/Objects.png)](Objects) [![Ultilities](./ui/toolbar/Utilities.png)](Utilities)

The `Research` setting defines which research is required to enable whatever is being defined.

##Syntax

This optional setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.

```
    Research <researchId>
```

Where `<researchId>` is the [`Name`](Name \(research.txt\)) of a research task defined in [`research.txt`](research.txt).

##Example

```
    Research Finance
```

##Notes

The player must complete the specified research in order to unlock whatever it is that's being defined.

Research is performed by `Properties Administrator` [Entities](Entities) in their [`Office` (Room)](Office \(Room\)).

##See Also

* [`Properties`](Properties) [`Administrator`](Administrator)
* [`research.txt`](research.txt): [`Name`](Name \(research.txt\))
* [Entities](Entities)