> Were you looking for [`.Type`](type) (object scripting)?

##Overview

The `Type` setting indicates what the player will get when they complete the research task.

##Syntax

```
    Type Entity|Ability
```

Where:

* `Entity` means they'll get a new member of staff (see notes)
* `Ability` means they'll get new goodies such as rooms, objects or utilities

##Example

For an entity:

```
    Type Entity
```

For an ability:

```
    Type Ability
```

##Notes

When using `Type Entity`, any entities that are unlocked will get a counter on their icon in the "Staff" menu, so it seems this setting will limit (or just count?) the number of the unlocked entities on the map.

The `Type Ability` option does not add a counter to any unlocked entities (need to confirm).

##See Also

* [`Sprite`](Sprite \(research.txt\))
* [`materials.txt`](materials.txt) - where entities and abilities are defined
* [Entities](Entities)