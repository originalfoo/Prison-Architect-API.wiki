Heavily under construction.

## Image Files

* complaints.png
* objects.png
* people.png
* tileset.png
* ui.png

If you want to do more than just tinker with existing images, you'll need to learn about:

* Spritebanks
* Markers - defines where 'slots' (for workers and materials) appear on an object
* RotationTypes - defines how sprites work when objects are rotated

## Text Files

* biographies.txt
* events.txt - not sure if this can be modded yet
* [materials.txt](materials.txt) - used to define objects, vehicles, entities, just about everything you see on the map
* needs.txt
* production.txt
* reform_programs.txt
* research.txt
* sounds.txt - 
* base-language.txt - language localisation

## Scripting (Lua)

All scripting is done in a language called [Lua](http://www.lua.org/), which is very easy to learn and use. Here's some useful links to get you started:

Currently you can script objects (most things that appear on the map), grants and campaign scenarios:

<<<<<<< HEAD
* [`data/`](data)[`scripts/`](scripts)[`<objectId>.lua`](lua) - scripting of [Objects](Objects) defined in `materials.txt`
=======
* **[scripts](scripts)** - scripting of [Objects](Objects) defined in `materials.txt`
>>>>>>> origin/master
* Grants Scripting Guide
* Scenario Scripting Guide