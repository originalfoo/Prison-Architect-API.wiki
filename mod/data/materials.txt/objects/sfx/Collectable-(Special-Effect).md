##Overview

![Collectable](./ui/menus/objects/Collectable.png)

The `Collectable` is an object that randomly spawns in the centre of a map when starting a new prison.

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

`BEGIN Object`

* [`Name`](Name) `Collectable`
* [`RenderDepth`](RenderDepth) `1`
* [`Sprite`](Sprite) `GameBible`

`END`

##Notes

Clicking a `Collectable` will despawn, and a new page will be added to the "Game Bible" (which will open immediately to show the new page).

`Collectables` don't like being created:

* It does not seem possible to `Object.Spawn()` a `Collectable`
* If a save game which contains a `Collectable` is loaded, the `Collectable` will be despawned.

##See Also

* meh.