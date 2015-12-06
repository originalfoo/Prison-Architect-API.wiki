##Overview

This property only applies to [`Prisoner`](Prisoner \(Entity\)) entities and indicates whether they have a library book in their cell (as far as I can tell).

##Syntax

```lua
-- get:
local cellBook = somePrisoner.BookInCell

-- set:
somePrisoner.BookInCell = [true|false] -- does not work
```

##Example

Set literacy need to `0` for any prisoner that has book in cell:

```lua
local prisoners = this.GetNearbyObjects( 'Prisoner', 5000 )

for prisoner in next, prisoners do
  if prisoner.BookInCell then
    prisoner.Needs.Literacy = 0
  end
end
```

##Notes

I'm not 100% sure that "book" is a library book, it could mean something completely different, such as when a prisoner is first assigned a cell, or being escorted to a cell, or shackled in their cell waiting for transfer to solitary. If you find out, please let us know via the Issues tab above.

##See Also

* [`data/`](data)[`scrips/`](scripts):
  * to do
* [`data/`](data)[`materials.txt`](materials.txt):
  * [Entities](Entities):
    * [`Prisoner`](Prisoner \(Entity\))
  * [Rooms](Rooms):
    * [`Library`](Library \(Room\))
  * [Consumables](Consumables):
    * [`LibraryBookUnsorted`](LibraryBookUnsorted \(Consumable\))
    * [`LibraryBookSorted`](LibraryBookSorted \(Consumable\))