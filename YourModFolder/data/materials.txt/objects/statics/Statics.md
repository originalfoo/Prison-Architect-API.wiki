todo

##Modding

###Menus

To make an object appear on the "Objects" menu, define the following settings in it's `materials.txt` definition block:

* [`Name`](Name) `<objectId>`
* [`Price`](Price) - `0` or above
* [`ConstructionTime`](ConstructionTime) - `0` or above

> Note: Adding [`Properties`](Properties) [`RoomSpecific`](RoomSpecific) will auto-hide the object on the "Objects" menu until the applicable room is visible near the centre of the map (applicable rooms define the object as `RequireObject` or `LikelyObject`). If there are no applicable rooms, the user will only be able to see it when they click the `+` button in the bottom-right corner of the menu to unhide all objects.