##Overview

The global `this` variable references a table with the properties (and some utility methods) of the object on the map that caused the script instance to be instantiated.

> For example, you create a new object called `FirstAidKit` in the `materials.txt` file and set it to be scripted. Whenever the user (or a script) places a `FirstAidKit` on the map, a new instance of the `scripts/FirstAidKit.lua` script will be made. Within that script instance, `this` refers to the specific `FirstAidKit` on the map that caused the script instance to be made.

## Methods

A small library of utility methods are available:

* [`this.ApplyVelocity()`](obj.ApplyVelocity\(\))
* [`this.ClearRouting()`](obj.ClearRouting\(\))
* [`this.CreateJob()`](obj.CreateJob\(\))
* [`this.Delete()`](obj.Delete\(\))
* [`this.GetNearbyObjects()`](obj.GetNearbyObjects\(\))
* [`this.LeaveMap()`](obj.LeaveMap\(\))
* [`this.NavigateTo()`](obj.NavigateTo\(\))
* [`this.Sound()`](obj.Sound\(\))

Variants of these methods (with the exception of `LeaveMap()`) for working with external objects can be found on the [`Object` global](Object).

## Properties

The properties available on `this` (or any other map object) depend on the definition of the object in `materials.txt`. For more information, see the list of [Game Objects](Game-Objects).

All currently known properties, from all known game objects, are listed in the sidebar.

### Getting and Setting

To get or set properties on the `this` table, reference them by name. For example:

```lua
-- getting
local x, y = this.Pos.x, this.Pos.y

-- setting
this.Pos.x, this.Pos.y = x + 1, y - 1
```

> To get and set properties on other objects, get a direct reference to them using either [`this.GetNearbyObjects()`](this.GetNearbyObjects\(\)) or [`Object.GetNearbyObjects()`](Object.GetNearbyObjects\(\)) and then get and set properties by directly referencing that object.

### Persistence

If you set the value of a property that doesn't currently exist, a new property will be created.

Custom properties that have primitive values of the following types will persist the save/load cycle:

* `boolean`
* `number`
* `string`

All other types, including `table` and `function`, will be ignored when saving a game.