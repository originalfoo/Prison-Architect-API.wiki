##Overview

[![Entities](./ui/toolbar/Staff.png)](Entities) ![Warden](./ui/toolbar/menus/staff/Warden.gif)

The Warden entity is vital in sandbox games as it enables other key staff entities to be hired. Depending on the Warden chosen, a status effect will be applied to the whole prison (see Notes below).

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

The entity is defined in [`materials.txt`](materials.txt):

`BEGIN Object`

* [`Name`](Name) `Warden`
* [`Price`](Price) `-1000`
* [`RenderDepth`](RenderDepth) `2`
* [`ViewRange`](ViewRange) `3`
* [`Toughness`](Toughness) `5`
* [`BlockedBy`](BlockedBy) `Wall`
* [`BlockedBy`](BlockedBy) `StaticObject`
* [`BlockedBy`](BlockedBy) `UtilityStation`
* [`Research`](Research) `Warden`
* [`Sprite`](Sprite) `Warden`
* [`Properties`](Properties) `Entity`
* [`Properties`](Properties) `Administrator`
* [`Properties`](Properties) `Staff`
* [`Equipment`](Equipment) `Clipboard`

`END`

##Notes

Since PA 1.0 release it's possible to 'choose your warden'. Each of the available wardens has a trait with a prison-wide effect:

* **The Warden:** This is the default warden from the Alpha releases, he has no effect on the prison
* **The Lobbyist:** Through his connections, he ensures that less troublesome prisoners come to your prison
* **Rita:** Authoritarian who boosts suppression and nerfs fearless and stoic traits
* **J.W. Perriwinkle:** An old soldier who trains dogs how to fully discover tunnels
* **Saphara Acknova:** Your prison gets a cut from all contraband sales, and any prisoner found with contraband will be fined for additional profits
* **The Pacifist:** Calms your prisoners, reducing anger levels in the prison

###[`data/`](data)[`scripts/`](scripts)

Note: Scripts should be able to determine which warden type is active via the SubType property. It's not yet known which SubType relates to which warden, and it's not yet known whether changing SubType will change the prison-wide status effect.

The following properties seem to apply to the entity:

* - [`Age`](obj.Age) - not sure?
* [`AnimateRotation`](obj.AnimateRotation)
* [`AnimateVelocity`](obj.AnimateVelocity)
* [`Attacker`](obj.Attacker)
* [`BodyArmour`](obj.BodyArmour)
* [`Carried`](obj.Carried)
* [`CarrierId`](obj.CarrierId)
* [`Carrying`](obj.Carrying)
* [`Damage`](obj.Damage)
* [`Dest`](obj.Dest)
* [`Energy`](obj.Energy)
* [`Equipment`](obj.Equipment)
* - [`FollowerId`](obj.FollowerId) - not sure?
* [`Id`](obj.Id)
* [`JobId`](obj.JobId)
* [`Name`](obj.Name)
* [`Office`](obj.Office)
* [`Or`](obj.Or)
* [`PlayerOrderPos`](obj.PlayerOrderPos)
* [`Pos`](obj.Pos)
* [`RestState`](obj.RestState)
* - [`Slot0..7`](obj.Slot0..7) - unreliable, may crash game if used
* - [`Station`](obj.Station) - not sure?
* [`SubType`](obj.SubType)
* - [`TargetObject`](obj.TargetObject) - not sure?
* [`Tooltip`](obj.Tooltip)
* [`Type`](obj.Type)
* [`Vel`](obj.Vel)
* [`Walls`](obj.Walls)
* - [`WorldObject`](obj.WorldObject) - doesn't seem to do anything

##See Also

* [`Avatar (Entity)`](Avatar \(Entity\))
* Staff Entities