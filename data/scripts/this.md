##Overview

The global `this` variable is a reference to the map object that is associated with an instance of a script (which was created when the object was placed/constructed on the map).

> For example, you define a new object called `FirstAidKit` in the `materials.txt` file and set `Properties Scripted`. Whenever the user (or a [script](Object.Spawn\(\))) places a `FirstAidKit` on the map, a new instance of the `scripts/FirstAidKit.lua` script will be made. Within that script instance, `this` refers to the specific `FirstAidKit` on the map that caused the script instance to be made.

It is used to get and set [Object Properties](Object Properties) and execute [Object Methods](Object Methods) on the referenced object (see sidebar).