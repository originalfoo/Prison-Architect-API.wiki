> This entity needs further investigation

##Overview

Represents the player's character in escape mode games.

##Definition

The Avatar entity is defined in [`materials.txt`](materials.txt).

* [`Name`](Name) `Avatar`
* [`Toughness`](Toughness) `100.000`
* [`RenderDepth`](RenderDepth) `2`
* [`ViewRange`](ViewRange) `12`
* [`Sprite`](Sprite) `Sonny` 
* [`Properties`](Properties) `Entity`

##Notes

This unique entity represents the end-user when they are playing the game as a prisoner rather than a [Warden](Warden \(Entity\)). Unlike all other entities, which are essentially NPCs, the `Avatar` is directly controlled by the player.

> The avatar is greatly enhanced (in terms of user control and features) in the v1.0 release. Prior to that (in the alpha releases) the avatar was heavily nerfed.

There are three scenarios which cause this entity to appear on the map:

* **Sandbox failure conditions** - warden screws up and gets arrested for corporate crimes
* **Escape mode** - player starts game as a prisoner and tries to escape
* **Spawned by script** - scripts can spawn an avatar (currently untested)

While the `Avatar` defaults to using the `Sonny` sprite, the user can change to any other sprite via the "Names in the game" screen (big list of prisoners).

##[Scripting](Object Scripting Guide)

`Avatar` entities have the same properties and methods as a [`Prisoner`](Prisoner \(Entity\)) entity.

##See Also

* [`Warden` (Entity)](Warden \(Entity\))
* [`Prisoner` (Entity)](Prisoner \(Entity\))