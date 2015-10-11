##Overview

This property exists on all objects and defines how damaged they are.

##Syntax

```lua
local damage = obj.Damage

obj.Damage = <number>
```

Values:

* `<number>` - valid values are in the range `0` to `1`
* `nil` - sometimes used to indicate no damage (equivalent to value of `0`)

##Examples

```lua
function Update()
  if ( this.Damage or 0 ) >= 0.7 then
    -- my object is broken / my entity is unconscious
  else
    -- still functional / conscious
  end
end
```

##Notes

When attacking, the weapon (equipment) and traits will determine the amount of damage inflicted. When defending, `obj.BodyArmour` will reduce the amount of damage taken and `Toughness` will increase the amount of damage that can be sustained.

If an entity is carrying something, they will drop it should they become unconscious or die. It can then be picked up by other nearby prisoners (or workers when clearing up the aftermath).

Amount of damage caused by Fire (and rate at which fire spreads) is affected by what an object is `MadeOf`. Entities will usually flee from fires, and `Worker` entities in particular will not go anywhere that's "too dangerous" even if you instruct them to ([`obj.PlayerOrderPos`](obj.PlayerOrderPos) might potentially circumvent this behaviour).

**For entities:**

* Dead: >= 1
* Unconscious: >= 0.7
* Severely injured: ?
* Injured: > 0
* Healthy: <= 0

**For all other types of object:**

* Destroyed: >= 1 (object remains on map and must be dumped)
* Broken: >= 0.7 (object should stop working)
* Damaged: > 0
* Undamaged: <= 0

##See Also

* [`obj.Attacker`](obj.Attacker)
* [`obj.BodyArmour`](obj.BodyArmour)
* [`obj.BoilingPoint`](obj.BoilingPoint)
* [`obj.Carrying`](obj.Carrying)
* [`obj.Energy`](obj.Energy)
* [`obj.Equipment`](obj.Equipment)
* [`obj.StatusEffects`](obj.StatusEffects)
* [`obj.TargetObject`](obj.TargetObject)
* [`obj.Misbehaviour`](obj.Misbehaviour)