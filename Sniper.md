##Overview

These entities are members of security staff who keep `Prisoner` entities under control with lethal force from the comfort of there tower.

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

The `Sniper` entity is defined in [`materials.txt`](materials.txt).

* [`Name`](Name) `Sniper`
* [`MoveSpeedFactor`](MoveSpeedFactor) `0.500000`
* [`Toughness`](Toughness) `20.0000`
* [`Price`](Price) `-2000`
* [`RenderDepth`](RenderDepth) `2`
* [`ViewRange`](ViewRange) `12`
* [`BlockedBy`](BlockedBy) `Wall`
* [`BlockedBy`](BlockedBy) `StaticObject`
* [`BlockedBy`](BlockedBy) `UtilityStation`
* [`Sprite`](Sprite) `Sniper`
* [`SpriteVariants`](SpriteVariants) `4`
* [`Properties`](Properties) `Entity`
* [`Properties`](Properties) `Staff`
* [`Properties`](Properties) `Guard`
* [`Equipment`](Equipment) `Rifle`
* [`Research`](Research) `GuardTowers`

##Notes

Unlike other guards, Snipers cannot be assigned to patrols or deployed to rooms.

If there [`Equipment`](Equipment) in [`materials.txt`](materials.txt) is changed to be a value other then `Rifle`, the Sniper will rush to the armoury to attempt to get a new rifle; this dose not result in a new rifle being given because the weapon the armoury gives is the weapon stated in [`materials.txt`](materials.txt), so the sniper will be stuck in the armoury forever.

###[`data/`](data)[`scripts/`](scripts)

`Sniper` entities expose the following [Properties](Object Properties):

* Stub

They also expose the usual [Methods](Object Methods).

##Example Mods

* Stub

##See Also

* [`Dog` (Entity)](Dog-(Entity))
* [`Guard` (Entity)](Guard-(Entity))
* [`ArmedGuard` (Entity)](ArmedGuard-(Entity))
* [`DogHandler` (Entity)](DogHandler-(Entity))
* [`RiotGuard` (Entity)](RiotGuard-(Entity))
* [`Soldier` (Entity)](Soldier-(Entity))

-- Contributor: Jovx62