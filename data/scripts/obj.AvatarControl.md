##Overview

In escape mode, this property of `Prisoner` and `Avatar` entity objects indicates whether the end-user has or can control them.

##Syntax

```lua
local userCanControl = entity.AvatarControl -- boolean

Prisoner.AvatarControl = [true|false] -- not tested
```

Values:

* `true` - the player has or can control the entity
* `false` - the player cannot control the entity
* `nil` - equivalent meaning to `false`

##Example

##Notes

The `Avatar` represents the entity that the user was initially playing as, and any `Prisoner` entities with the property will have been added to the players group (and can also be controlled by the player, even if the original `Avatar` entity is killed and removed from the map).

##See Also

* [`Avatar` (Entity)](Prisoner \(Avatar\))
* [`Prisoner` (Entity)](Prisoner \(Entity\))