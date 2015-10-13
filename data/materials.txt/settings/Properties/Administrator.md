##Overview

The `Administrator` setting is only applicable to [Entities](Entities) and indicates that they require an [Office (Room)](Office \(Room\)) to work from.

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.


```
    Properties Administrator
```

##Example Mods

##Notes

`Administrator` entities usually have the following additional settings:

* [`Equipment`](Equipment) `Clipboard` - some sort of status symbol for prison staff
* [`Properties`](Properties) [`Entity`](Entity) - because administrators are people too!
* [`Properties`](Properties) [`Staff`](Staff) - give them staff keys

##[Scripting](Object Scripting Guide)

You can determine whether an `Administrator` is assigned an office via the [`.Office`](obj.Office) property. Unfortunately, that's about all you can do because the scripting API doesn't provide access to rooms yet :(

##See Also

* [`Properties`](Properties) [`Entity`](Entity)
* [`Properties`](Properties) [`Staff`](Staff)
* [Entities](Entities)
* [Office (Room)](Office \(Room\))
* Clipboard
* [`.Office`](obj.Office)