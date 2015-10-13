> Were you looking for [`materials.txt`](materials.txt): [`Properties`](Properties) [`Administrator`](Administrator)?

##Overview

The mandatory `Admin` setting indicates which member of your `Administration` staff should perform the research.

##Syntax

```
    Admin <entityId>
```

Where `<entityId>` is the id of a entity defined in [`materials.txt`](materials.txt).

> The entity definition in `materials.txt` must contain at least the following settings in its definition block (to make them a proper `Administrator`):
>
> * [`Name`](Name) `<entityId>`
> * [`Properties`](Properties) [`Entity`](Entity)
> * [`Properties`](Properties) [`Staff`](Staff)
> * [`Properties`](Properties) [`Administrator`](Administrator)
>
> For bonus points, give the fucker a `Clipboard`, because it's a major status symbol amongst administration staff and they will love you long time for it:
> 
> * [`Equipment`](Equipment) `Clipboard`

For a list of standard administration staff, see [Entities](entities).

##Example

```
    Admin Foreman
```

##Notes

In order to complete the research the player must not only spawn the specified entity, but they must also ensure it has an office. Only then, and while the entity is idle, will the research be performed.

##See Also

* [`Type`](Type \(research.txt\)) `Entity`
* [`materials.txt`](materials.txt):
  * [`Properties`](Properties) [`Entity`](Entity)
  * [`Properties`](Properties) [`Staff`](Staff)
  * [`Properties`](Properties) [`Administrator`](Administrator)
  * [`Equipment`](Equipment) `Clipboard` - don't forget the clipboard!
* [Entities](Entities)
* [`Office` (Room)](Office \(Room\))
* [`.Office`](obj.Office)