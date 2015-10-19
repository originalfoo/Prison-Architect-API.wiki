> Further investigation required

##Overview

The optional `MoveSpeedFactor` setting is a movement speed multiplier for [Entities](Entities).

##Syntax

This optional setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.

```
    MoveSpeedFactor <multiplier>
```

Where `<multiplier>` is a number. A value of `1.0` (default) will not affect speed. Values below `1.0` will reduce speed (eg. `0.5` means 50% of current speed), and values above `1.0` will increase speed (eg. `1.5` means 150% of current speed).

##Example

Half normal speed:

```
    MoveSpeedFactor 0.500000
```

##Notes

When used in an entity definition, it sets the default speed for the entity. When used on any other type of definition, the speed modifier is applied when the entity is carrying or walking on/through/under the equipment, object or material.

It is not clear what the default speed is for entities.

##See Also

* 