## Overview

Materials.txt is one of the most commonly modded files in PA. It defines almost everything that you're likely to see on the map.

> Note: You can [view the latest materials.txt here](https://github.com/aubergine10/PrisonArchitectAPI/blob/master/main/data/materials.txt).

##[`data/`](data)[`materials.txt`](materials.txt) Blocks & Categories

There are several types of definition block in this file as listed below. In addition, through various [`Properties`](Properties) settings within the definition blocks, several distinct sub-categories of definition are avaiable, each with their own pattern of settings and features.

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