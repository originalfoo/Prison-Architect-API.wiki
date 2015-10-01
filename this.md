The global `this` variable is a table containing the properties of the object that caused the script instance to be instantiated.

> For example, you create a new object called `FirstAidKit` in the `materials.txt` file and set it to be scripted. Whenever the user (or a script) places a `FirstAidKit` on the map, a new instance of the `scripts/FirstAidKit.lua` script will be made. Within that script instance, `this` refers to the specific `FirstAidKit` on the map that caused the script instance to be made.

## Properties

The properties available on `this` depend on the type of object that the script instance is associated with. For more information, see the list of [Standard Game Objects](Standard-Game-Objects.md).

## Methods

The following methods are available:

* [`this.ApplyVelocity()`](this.ApplyVelocity.md)
* [`this.ClearRouting()`](this.ClearRouting.md)
* [`this.CreateJob()`](this.CreateJob.md)
* [`this.Delete()`](this.Delete.md)
* [`this.GetNearbyObjects()`](this.GetNearbyObjects.md)
* [`this.NavigateTo()`](this.NavigateTo.md)
* [`this.Sound()`](this.Sound.md)