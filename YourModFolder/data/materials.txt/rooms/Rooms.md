##Overview

![Rooms](./ui/toolbar/Rooms.png)

Rooms are used to designate areas of your prison for a specific purpose.

A list of all rooms in the base game can be found in the sidebar.

[![Intake](./ui/menus/rooms/Intake.png)](Intake \(Room\)) 
[![HoldingCell](./ui/menus/rooms/HoldingCell.png)](HoldingCell \(Room\)) 
[![Shower](./ui/menus/rooms/Shower.png)](Shower \(Room\)) 
[![Cell](./ui/menus/rooms/Cell.png)](Cell \(Room\)) 
[![SuperiorCell](./ui/menus/rooms/SuperiorCell.png)](SuperiorCell \(Room\)) 
[![Solitary](./ui/menus/rooms/Solitary.png)](Solitary \(Room\)) 
[![ParoleRoom](./ui/menus/rooms/ParoleRoom.png)](ParoleRoom \(Room\)) 
[![Execution](./ui/menus/rooms/Execution.png)](Execution \(Room\)) 
[![Morgue](./ui/menus/rooms/Morgue.png)](Morgue \(Room\)) 
[![Chapel](./ui/menus/rooms/Chapel.png)](Chapel \(Room\)) 
[![Classroom](./ui/menus/rooms/Classroom.png)](Classroom \(Room\)) 
[![CommonRoom](./ui/menus/rooms/CommonRoom.png)](CommonRoom \(Room\)) 
[![Library](./ui/menus/rooms/Library.png)](Library \(Room\)) 
[![MailRoom](./ui/menus/rooms/MailRoom.png)](MailRoom \(Room\)) 
[![Shop](./ui/menus/rooms/Shop.png)](Shop \(Room\)) 
[![Visitation](./ui/menus/rooms/Visitation.png)](Visitation \(Room\)) 
[![Yard](./ui/menus/rooms/Yard.png)](Yard \(Room\)) 
[![Canteen](./ui/menus/rooms/Canteen.png)](Canteen \(Room\)) 
[![Kitchen](./ui/menus/rooms/Kitchen.png)](Kitchen \(Room\)) 
[![MedicalWard](./ui/menus/rooms/MedicalWard.png)](MedicalWard \(Room\)) 
[![Morgue](./ui/menus/rooms/Morgue.png)](Morgue \(Room\)) 
[![CleaningCupboard](./ui/menus/rooms/CleaningCupboard.png)](CleaningCupboard \(Room\)) 
[![Laundry](./ui/menus/rooms/Laundry.png)](Laundry \(Room\)) 
[![Storage](./ui/menus/rooms/Storage.png)](Storage \(Room\)) 
[![Deliveries](./ui/menus/rooms/Deliveries.png)](Deliveries \(Room\)) 
[![Exports](./ui/menus/rooms/Exports.png)](Exports \(Room\)) 
[![Garbage](./ui/menus/rooms/Garbage.png)](Garbage \(Room\)) 
[![Forestry](./ui/menus/rooms/Forestry.png)](Forestry \(Room\)) 
[![Workshop](./ui/menus/rooms/Workshop.png)](Workshop \(Room\)) 
[![Office](./ui/menus/rooms/Office.png)](Office \(Room\)) 
[![Staffroom](./ui/menus/rooms/Staffroom.png)](Staffroom \(Room\)) 
[![Security](./ui/menus/rooms/Security.png)](Security \(Room\)) 
[![Armoury](./ui/menus/rooms/Armoury.png)](Armoury \(Room\)) 
[![Kennel](./ui/menus/rooms/Kennel.png)](Kennel \(Room\)) 

##Modding

The following modding options are available...

###Menus

All rooms defined in `materials.txt` are automatically added to the "Rooms" menu.

If a room requires [`Research`](Research) to unlock, it will be disabled (not usable) until that research is completed (Execution room is completely hidden until "Death Row" is completed).

Stuff on other menus is defined elsewhere, see [Menus](Menus) for details.

**Menu Icons**

To add or update room icons, use [`data/`](data)[`ui.png`](ui.png)

If adding icons:

1. Put [`Sprite`](Sprite) `Room<roomId>` in the room definition (see next section)
  * `<roomId>` is the [`Name`](Name) of your room specified in its definition
2. Define a sprite called `Room<roomId>` in [`data/`](data)[`interface.spritebank`](interface.spritebank)

_It is currently not possible to use `sprites.png` for room menu icons._

###Sprites

_Rooms don't have sprites._

Their area is automatically filled with a checkerboard pattern, and the room name is then overlaid on top. Both these things are hard-coded in the base game.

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
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`<objectId>`](Objects) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`AdjacentObject`](AdjacentObject) `Id` [`<objectId>`](Objects) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`<objectId>`](Objects) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`<equipmentId>`](Equipments) `END`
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