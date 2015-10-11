> Setting the value of this property can crash the game

##Overview

In escape mode, this property of `Prisoner` and `Avatar` entity objects indicates whether the end-user has or can control them. This is only possible in escape mode, it does not work in sandbox mode (thanks to Dubpub for testing).

##Syntax

```lua
local userCanControl = entity.AvatarControl -- boolean
```

Values:

* `true` - the player has or can control the entity
* `false` - the player cannot control the entity
* `nil` - equivalent meaning to `false`

Setting the value of this property generally has no effect, other than sometimes crashing the game (eg. if you try setting it on a `Warden` object). As such it should be treated as a read-only property.

##Example

```
-- find player-controllable prisoners

local prisoners = this.GetNearbyObjects( 'Prisoner', 100000 )

local controllable = {} -- to store the list

for prisoner in next, prisoners do
  if prisoner.AvatarControl then
    controllable[ #controllable + 1 ] = prisoner
  end
end
```

##Notes

The `Avatar` represents the entity that the user was initially playing as, and any `Prisoner` entities with the property will have been added to the players group (and can also be controlled by the player, even if the original `Avatar` entity is killed and removed from the map).

##See Also

* [`Avatar` (Entity)](Prisoner \(Avatar\))
* [`Prisoner` (Entity)](Prisoner \(Entity\))