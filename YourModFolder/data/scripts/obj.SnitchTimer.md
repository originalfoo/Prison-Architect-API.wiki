##Overview

Only found on [`Prisoner`](Prisoner \(Entity\)) entities that are "snitches".

##Syntax

```lua
--get:
local time = somePrisoner.SnitchTimer -- <value>

--set: (not tested)
somePrisoner.SnitchTimer = <value>
```

Where `<value>` is either:

* `nil` - the object is not a prisoner entity
* `0` - the object is a prisoner, but they are not a snitch?
* `<number>` - any other number indicates that they are a snitch

##Notes

It's not clear what the timer relates to or how it works. Current guess is that it will decrease over time and upon reaching `0` other prisoners will attempt to attack the snitch or something like that.

---

The timer only works (not nil) if the prisoner is already in danger as a snitch.

Setting it won't make a normal prisoner become a snitch.

-- Contributor: GrandSong

