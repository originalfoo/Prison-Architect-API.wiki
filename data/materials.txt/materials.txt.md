## Overview

Materials.txt is one of the most commonly modded files in PA. It defines almost everything that you're likely to see on the map.

> Note: You can view the base game's [`main.dat/data/materials.txt`](https://github.com/aubergine10/PrisonArchitectAPI/blob/master/main/data/materials.txt) for reference.
>
> If you add a `/data/materials.txt` file to your mod, it won't replace the original file. Instead it will add to it.
>
> If you one of your definitions has the same [`Name`](Name) as something in the game's `materials.txt` file, your definition of that item will overwrite the original. This allows you to change the things defined in the game from within your mod.

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

There are several types of definition block in this file as listed below. In addition, various [`Properties`](Properties) within the definition blocks give rise to several distinct subcategories, each with their own pattern of settings and features.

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