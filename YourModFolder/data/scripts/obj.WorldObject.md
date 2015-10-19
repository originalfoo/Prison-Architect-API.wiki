> This property requires further investigation

##Overview

If you want to find undocumented bits of scripting API on an object, this is the place to look. The `.WorldObject` property contains various metatables with getters and setters for the [Object Properties](Object Properties) and [Object Methods](Object Methods) available on the object.

The easiest way to browse the property and its contents is via the script debugger (select the object, then press F3 to open it) and then go to the explorer mode which lets you browse the objects' scripting environment, select `this` then `WorldObject` and poke around in there.

If you find anything that's not listed in the sidebar, please let us know - and remember to state which `<objectId>` (object type) it relates to.