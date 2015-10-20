> Were you looking for [`.Equipment`](obj.Equipment) (scripting property) or a list of all [Equipments](Equipments) in the base game?

##Overview

The `Equipment` setting defines what equipment an [Entity](Entities) is carrying.

##Syntax

This optional setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.

```
    Equipment <id>
```

Where `<id>` is a reference to the a piece of `Equipment` defined elsewhere in `materials.txt`.

If not specified the entity defaults to having no equipment.

It can only be used in definitions which also include the [`Properties Entity`](Properties) setting.

##Example

```
    Equipment Shotgun
```

##Notes

If the entity becomes unconscious or is killed, they will drop the equipment on the floor at which point it can be picked up by another entity (usually a `Prisoner` or `Workman`).

###[`data/`](data)[`scripts/`](scripts)

The property is exposed in scripts as [`.Equipment`](obj.Equipment).

##See Also

* 