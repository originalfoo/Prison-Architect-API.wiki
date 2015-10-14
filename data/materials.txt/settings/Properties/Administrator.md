> Were you looking for [`research.txt`](research.txt): [`Admin`](Admin \(research.txt\))?

[![Entities](./ui/toolbar/Staff.png)](Entities)

##Overview

The `Administrator` setting is only applicable to [Entities](Entities) and indicates that they require an [`Office` (Room)](Office \(Room\)) to work from, and are capable of performing [research](research.txt).

##Syntax

The setting is used in `materials.txt` and must be within a [`BEGIN Object ...`](Object) definition block which also contains `Properties` `Entity`. It can be used only once per definition block.


```
    Properties Administrator
```

##Example Mods

##Notes

`Administrator` entities usually have the following additional settings:

* [`Equipment`](Equipment) `Clipboard` - some sort of status symbol for admin staff
* [`Properties`](Properties) [`Entity`](Entity) - because administrators are people too!
* [`Properties`](Properties) [`Staff`](Staff) - give them staff keys

They are able to perform research, if specified in [`research.txt`](research.txt): [`Admin`](Admin \(research.txt\)), but only if they have their own [`Office` (Room)](Office \(Room\)).

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

You can determine whether an `Administrator` is assigned an office via the [`.Office`](obj.Office) property. Unfortunately, that's about all you can do because the scripting API doesn't provide access to rooms yet :(

You can determine whether they have a `Clipboard` via the [`.Equipment`](obj.Equipment) property, or maybe the [`.Carrying`](obj.Carrying) property.

You might be able to work out if they are researching by looking at their [`.Tooltip`](obj.Tooltip) property.

##See Also

* [`Properties`](Properties) [`Entity`](Entity)
* [`Properties`](Properties) [`Staff`](Staff)
* [Entities](Entities):
  * [`Accountant`](Accountant \(Entity\))
  * [`Chief`](Chief \(Entity\))
  * [`Foreman`](Foreman \(Entity\))
  * [`Lawyer`](Lawyer \(Entity\))
  * [`Psychologist`](Psychologist \(Entity\))
  * [`Warden`](Warden \(Entity\))
* [`Office` (Room)](Office \(Room\))
* Clipboard
* [`research.txt`](research.txt): [`Admin`](Admin \(research.txt\))
* [`.Office`](obj.Office)