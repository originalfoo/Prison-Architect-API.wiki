> This property needs further investigation

##Overview

This property is found on Garbage and Tree objects, and also Prisoner entities, and defines their age.

##Syntax

```lua
local age = obj.Age -- number

obj.Age = <number> -- not tested
```

Values:

* `<number>` - a number representing the age of the object (in game seconds = prison minutes)
* `nil` - the object does not have an age property

##Example

##Notes

Prisoners seem to be given an random starting age when they first arrive in the prison. In the case of Garbage and Trees, their age starts at `0` when they are first placed on the map.

The age of a tree is used to determine which [SubType](obj.SubType) (sprite) is used so that the trees will grow from a sapling to a mature tree over time. Testing is needed to determine what age ranges relate to each SubType.

##See Also

* [`obj.Garbage`](obj.Garbage)
* [`obj.Weight`](obj.Weight)
* [`Garbage` (Object)](Garbage \(Object\))
* [`Prisoner` (Entity)](Prisoner \(Entity\))
* [`Tree` (Object)](Tree \(Object\))
