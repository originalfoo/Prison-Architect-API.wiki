> [PA Bug #9969](http://bugs.introversion.co.uk/view.php?id=9969) - different primitive types when getting vs. setting

##Overview

The `.Misbehaviour` property is specific to `Prisoner` entities and defines how they are misbehaving.

##Syntax

```lua
-- get:
local misbehaviour = somePrisoner.Misbehaviour -- <string>

-- set:
somePrisoner.Misbehaviour = <number>
```

When getting the value, a string will be returned (needs more testing to find all applicable values), but when setting you have to use a number instead:

* `0` = `'None'` - No misbehaviour
* `1` = `'Spoiling'`
* `2` = `'Escaping'`
* `3` = `'Destroying'`
* `4` = ? A mix of fighting, spoiling, and destroying
* `5` = ? Same as 4?
* `6` = `'Rioting'`
* `7` = ? Hostage taking, but they don't actually do anything
* `8` = ? Prisoner puts hands up like fighting, but doesn't actually fight; Guards will attack them

##Example

```lua
-- start a riot

local find  = this.GetNearbyObjects
local range = 10

for prisoner in next, find( 'Prisoner', range ) do
  prisoner.Misbehaviour = 6
end
```

##Notes

##See Also

* [`data/`](data)[`scripts/`](scripts):
  * [`.Attacker`](obj.Attacker)
  * [`.AttackTimer`](obj.AttackTimer)
  * [`.BodyArmour`](obj.BodyArmour)
  * [`.BoilingPoint`](obj.BoilingPoint)
  * [`.Damage`](obj.Damage)
  * [`.Equipment`](obj.Equipment)
  * [`.Hostage`](obj.Hostage)
  * [`.TimeOfLastMisconduct`](obj.TimeOfLastMisconduct)
  * [`.ReloadTimer`](obj.ReloadTimer)
  * [`.StatusEffects`](obj.StatusEffects)
  * [`.WatchingFight`](obj.WatchingFight)
* [`data/`](data)[`materials.txt`](materials.txt):
  * [`AttackPower`](AttackPower)
  * [`Toughness`](Toughness)