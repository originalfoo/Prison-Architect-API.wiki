##Overview

![Rooms](./ui/toolbar/Rooms.png)

Rooms are used to designate areas of your prison for a specific purpose.

A list of all rooms in the base game can be found in the sidebar.

[![Intake](./ui/menus/rooms/Intake.png)](Intake \(Room\))

##Modding

The following modding options are available...

###Menus

All rooms defined in `materials.txt` are automatically added to the "Rooms" menu.

If a room requires [`Research`](Research) to unlock, it will be hidden from the menu until that research is completed.

Stuff on other menus is defined elsewhere, see [Menus](Menus) for details.

**Menu Icons**

To add or update room icons, use [`data/`](data)[`ui.png`](ui.png)

If adding icons:

1. Put [`Sprite`](Sprite) `Room<roomId>` in the room definition (see next section)
  * `<roomId>` is the [`Name`](Name) of your room specified in its definition
2. Define a sprite called `Room<roomId>` in [`data/`](data)[`interface.spritebank`](interface.spritebank)

_It is currently not possible to use `sprites.png` for room menu icons._

###`Room` Definitions

Add or replace rooms using `BEGIN Room...` definition blocks within [`data/`](data)[`materials.txt`](materials.txt)

A list of known settings is shown below (bullet points are just for aesthetics don't include them in your definition). **Bold settings are mandatory**

**`BEGIN Room`**

* **[`Name`](Name) `<roomId>`**
* [`Capturable`](Capturable) `true|false`
* `BEGIN` [`Requirement`](Requirement) `Type` [`MinimumSize`](MinimumSize) `x <tiles>` `y <tiles>` `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Enclosed`](Enclosed) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Secure`](Secure) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Indoor`](Indoor) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Outdoor`](Outdoor) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id <objectId>` `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`AdjacentObject`](AdjacentObject) `Id <objectId>` `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`<objectId>`](Objects) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`<equipmentId>`](Equipment) `END`
* [`Qualification`](Qualification) `<qualificationId>`
* [`Research`](Research) [`<researchId>`](research.txt)
* [`Workgroup`](Workgroup) `<id>`

**`END`**

###Scripting

It's not currently possible to script the actual rooms themselves.

**[`data/`](data)[`scripts/`](scripts)**

[Objects](Objects), regardless of category, sometimes provide information about rooms they are associated with. Room-specific information can be found via the links in the sidebar.

**todo: grants.lua**

**todo: campaign script**

##See Also

todo