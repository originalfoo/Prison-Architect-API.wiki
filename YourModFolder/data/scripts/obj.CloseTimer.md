##Overview

The `.CloseTimer` property is found on door objects while the door is closing.

##Syntax

```
--get
local timer = someDoor.CloseTimer -- nil | <number>

--set (not recommended)
someDoor.CloseTimer = <number>
```

Where `<number>` is a number representing the number of game seconds until the door is fully closed. The value will be `nil` if the door is not currently closing.

##Example

##Notes

##See Also

* [`data/`](data)[`scripts/`](scripts):
 * [`.CellId`](obj.CellId)
 * [`.CellIdTimer`](obj.CellIdTimer)
 * [`.Door`](obj.Door)
 * [`.Locked`](obj.Locked)
 * [`.Mode`](obj.Mode)
 * [`.Open`](obj.Open)
 * [`.OpenDir`](obj.OpenDir)
 * [`.OpenOnTrigger`](obj.OpenOnTrigger)
 * [`.OpenTimer`](obj.OpenTimer)
 * [`.RemotelyOpenable`](obj.RemotelyOpenable)