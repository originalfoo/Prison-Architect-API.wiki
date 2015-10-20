##Read first!

This wiki is heavily under construction. There are lots of broken links and empty/missing pages.

Currently we are completing about 20-30 pages of detailed documentation per day. Help us go faster by [Contributing](Contributing)!

You can search the wiki using the search box in the "Pages" sidebar.

You can find the bulk of modding documentation here: [`YourModFolder/`](YourModFolder) - in that part of the wiki the sidebars are customised to have context sensitive links.

***

Stuff below here is just my sort of personal to-do list for things that need doing so, uhm, ignore the rest of this page.

.

.

.

.

.

.

.

.

.

.

.

.

.

.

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

* [`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua) - scripting of [Objects](Objects) defined in `materials.txt`
* Grants Scripting Guide
* Scenario Scripting Guide