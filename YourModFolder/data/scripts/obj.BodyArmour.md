> This property requires further investigation
>
> [PA Bug 9969](http://bugs.introversion.co.uk/view.php?id=9969) - different primitive types when setting/getting

##Overview

Note: English spelling of "Armour" (not "Armor").

This property defines what sort of armour is being worn by an [Entity](Entities).

##Syntax

```lua
-- get:
local armour = someEntity.BodyArmour -- <equipmentId>

-- set:
someEntity.BodyArmour = <number> -- Bug 9969
```

Where `<equipmentId>` is the [`Name`](Name) of the equipment being worn, or `None` if no body armour.

As of PA 1.0 (and earlier), when setting the value you have to use it's numeric index. For a list, see [`.Equipment`](obj.Equipment).

##Example

```lua
if someEntity.BodyArmour == 'StabVest' then
  -- someEntity is wearing a StabVest
end
```

##Notes

There is currently no way to know what 'defence' value a given piece of armour has. This is mainly due to the fact that the armour definition in `materials.txt` doesn't specify a value. Also, because there is no way to indicate that a piece of equipment is classed as body armour, any type of equipment 

##See Also

* [`data/`](data)[`scripts/`](scripts):
  * [`.Attacker`](obj.Attacker)
  * [`.AttackTimer`](obj.AttackTimer)
  * [`.Damage`](obj.Damage)
  * [`.Equipment`](obj.Equipment)
  * [`.Gang`](obj.Gang)
  * [`.Misbehaviour`](obj.Misbehaviour)
  * [`.ReloadTimer`](obj.ReloadTimer)
  * [`.TazerTrained`](obj.TazerTrained)
  * [`.WatchingFight`](obj.WatchingFight)
* [`data/`](data)[`materials.txt`](materials.txt):
  * [`Toughness`](Toughness)
* [Equipments](Equipments):
  * list to go here