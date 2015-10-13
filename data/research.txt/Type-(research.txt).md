> Were you looking for [`.Type`](type) (object scripting)?

##Overview

The `Type` setting indicates what the player will get when they complete the research task.

##Syntax

```
    Type Entity|Ability
```

Where:

* `Entity` means they'll get a new member of staff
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

As far as I can tell, this setting is purely aesthetic (changes some UI stuff but nothing major).

##See Also

* [`Sprite`](Sprite \(research.txt\))
* [`materials.txt`](materials.txt) - where entities and abilities are defined