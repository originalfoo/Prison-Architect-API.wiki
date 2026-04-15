> This property is not fully tested

##Overview

This property appers on Prisoners and entities with the `Guard` property, and denotes which object they are currently attacking.

##Syntax

```lua
local objId = prisoner.Target.Obj -- {i, u}

prisoner.TargetObj.i, prisoner.TargetObj.u = someObj.Id.i, someObj.Id.u -- not tested
```

##Example

##Notes

For Prisoners, the targeted object behaves like a beacon that attracts nearby guards who will then rush to its defence; they will go to the object first, and only then start engaging (fighting) the prisoner who is/was attacking it.

If the property becomes `-1` or `nil` (which can *sometimes* happen if the targeted object is destroyed, dismantled or dumped) any fight between the prisoner and responding guards will usually end.

For Guards, the targeted object indicate what prisoner the guard is atacking. Guards will not attack objects that are not prisoners and will not atack prisoners that are not misbehaving.

For both prisoners and guards it returns `-1` when the entity is not atacking anything. Setting it to `-1` dose work and forces the prisoner/guard to stop atacking until they get aggravated again. Setting it to the Id of an object dose work. 

```lua

if guard.TargetObject.u == -1 then
-- Guard is not atacking anyone
elseif guard.TargetObject.u ~= -1 then
--Guard is attacking someone
end
```


##See Also

* [`obj.Attacker`](obj.Attacker)
* [`obj.Damage`](obj.Damage)
* [`Prisoner` (Entity)](Prisoner \(Entity\))
* [`Guard` (Entity)](Prisoner \(Guard\))