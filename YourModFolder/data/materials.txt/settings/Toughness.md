##Overview

The `Toughness` setting defines the hit points (HP) of whatever is being defined.

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Object ...`](Objects) definition block. It can be used only once per definition block.

```
    Toughness 5
```

##Example

```
    Toughness 5
```

##Notes

Items with a low `Toughness` are easier to destroy/kill. The list below should give an idea of the range of toughness values used in the game:

* `5` - Workman, Doctor, Teacher
* `10` - Sprinkler
* `15` - Call-ins, ArmedGuard, DogHandler
* `20` - Prisoner, Guard
* `30` - MedicalBed, DoorControlSystem, FenceGate
* `40` - StaffDoor, ElectricChair
* `50` - PowerStation, WaterPumpStation
* `60` - RiotGuard, Soldier
* `100` - RoadGate, JailDoor, JailDoorLarge
* `300` - SolitaryDoor, RemoteDoor, SecureDoor
* `500` - RoadBarrier

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`AttackPower`](AttackPower)
* [`data/`](data)[`scripts/`](scripts):
  * [`.Attacker`](obj.Attacker)
  * [`.AttackTimer`](obj.AttackTimer)
  * [`.BodyArmour`](obj.BodyArmour)
  * [`.Damage`](obj.Damage)
  * [`.Equipment`](obj.Equipment)
  * [`.Misbehaviour`](obj.Misbehaviour)
  * [`.ReloadTimer`](obj.ReloadTimer)
  * [`.StatusEffects`](obj.StatusEffects)
  * [`.WatchingFight`](obj.WatchingFight)