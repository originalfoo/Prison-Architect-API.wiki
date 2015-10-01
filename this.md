The global `this` variable is a table containing the properties of the object that caused the script instance to be instantiated.

For example, you create a new object called `FirstAidKit` in the `materials.txt` file and set it to be scripted. Whenever the user (or a script) places a `FirstAidKit` on the map, a new instance of the `scripts/FirstAidKit.lua` script will be made. Within that script instance, `this` refers to the specific `FirstAidKit` on the map that caused the script instance to be made.

## Properties
