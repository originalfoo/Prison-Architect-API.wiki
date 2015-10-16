## Overview

Materials.txt is one of the most commonly modded files in PA. It defines almost everything that you're likely to see on the map.

Note: You can view the base game's [`main.dat/data/materials.txt`](https://github.com/aubergine10/PrisonArchitectAPI/blob/master/main/data/materials.txt) for reference.

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

If you want to add or update things that appear on the map, you'll need to create a `materials.txt` file within your mod.

For example, if your mod is in a folder called `MyFirstMod`, then `materials.txt` would be located here:

```
MyFirstMod/data/materials.txt
```

If you add a `/data/materials.txt` file to your mod, it won't replace the original file. Instead it will add to it.

If you one of your definitions has the same [`Name`](Name) as something in the game's `materials.txt` file, your definition of that item will overwrite the original. This allows you to change the things defined in the game from within your mod.

**What sort of things can I define?**

There are several types of definition block in this file as listed below. In addition, various [`Properties`](Properties) within them will create sub-types that have specific features (for example, an `Object` definition can be turned in to an `Entity` by adding the `Properties` `Entity` setting to it).

* [`BEGIN Callout ...`](Callouts)
* [`BEGIN Equipment ...`](Equipments)
  * Contraband:
    * [Luxury](Luxury) (`Properties` `Luxuries`)
    * [Narcotic](Narcotic) (`Properties` `Narcotics`)
  * [Tool](Tool) (`Properties` `Tool`)
  * [Weapon](Weapon) (`Properties` `Weapons`)
* [`BEGIN Material ...`](Materials)
* [`BEGIN Object ...`](Objects) -- all objects can be [scripted](scripts)
  * [Consumables](Consumables) (`Properties` `Material`)
  * [Cutscene Markers](Cutscene Markers) (`Properties` `CutsceneMarker`)
  * [Doors](Doors) (`Properties` `Door`)
  * [Entities](Entities) (`Properties` `Entity`)
  * [Trash](Trash) (`Properties` `Rubbish`)
  * [Statics](Statics) (`Properties` `StaticObject`)
  * [Utilities](Utilities) (`Properties` `Utility`)
    * [Wireables](Wireables) (`Properties` `Wired`)
  * [Vehicles](Vehicles) (`Properties` `Vehicle`)
* [`BEGIN Room ...`](Rooms)