## Overview

Materials.txt is one of the most commonly modded files in PA. It defines almost everything that you're likely to see on the map.

While it's not possible to tweak existing definitions, you can overwrite them simply by creating a new definition with the same [`Name`](Name) as the old one in your mods' `materials.txt` file which causes the old definition with the same `Name` to be completely overwritten.

To add something new, simply give it a unique `Name` that's not used by any other object.

> Note: You can view the base game's [`main.dat/data/materials.txt](https://github.com/aubergine10/PrisonArchitectAPI/blob/master/main/data/materials.txt) for reference.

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
* [`BEGIN Object ...`](Objects)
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