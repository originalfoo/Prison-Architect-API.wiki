The global `this` variable references a table with the properties (and some utility functions) of the object on the map that caused the script instance to be instantiated.

> For example, you create a new object called `FirstAidKit` in the `materials.txt` file and set it to be scripted. Whenever the user (or a script) places a `FirstAidKit` on the map, a new instance of the `scripts/FirstAidKit.lua` script will be made. Within that script instance, `this` refers to the specific `FirstAidKit` on the map that caused the script instance to be made.

## Properties

The properties available on `this` depend on the type of object that the script instance is associated with. For more information, see the list of [Standard Game Objects](Standard-Game-Objects.md).

### Getting and Setting

To get or set properties on the `this` table, reference them by name. For example:

```lua
-- getting
local x, y = this.Pos.x, this.Pos.y

-- setting
this.Pos.x, this.Pos.y = x + 1, y - 1
```

> To get and set properties on other objects, you'll need to use [`Object.GetProperty()`](Object.GetProperty.md) and [`Object.SetProperty()`](Object.SetProperty.md).
>
> Alternatively you can get a direct reference to an object using either [`this.GetNearbyObjects()`](this.GetNearbyObjects.md) or [`Object.GetNearbyObjects()`](Object.GetNearbyObjects.md) and then get and set properties by directly referencing that object.

### Persistence

If you set the value of a property that doesn't currently exist, a new property will be created.

Custom properties that have primitive values of the following types will persist the save/load cycle:

* `boolean`
* `number`
* `string`

All other types, including `table` and `function`, will be ignored when saving a game.

## Methods

A small library of utility methods are available:

* [`this.ApplyVelocity()`](this.ApplyVelocity.md)
* [`this.ClearRouting()`](this.ClearRouting.md)
* [`this.CreateJob()`](this.CreateJob.md)
* [`this.Delete()`](this.Delete.md)
* [`this.GetNearbyObjects()`](this.GetNearbyObjects\(\))
* [`this.LeaveMap()`](this.LeaveMap.md)
* [`this.NavigateTo()`](this.NavigateTo.md)
* [`this.Sound()`](this.Sound.md)