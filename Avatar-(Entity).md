##Overview

This entity object represents the end-user when they are playing the game as a prisoner rather than a [Warden](Warden \(Entity\)).

There are three scenarios which cause this entity to appear on the map:

* Failure conditions - warden screws up and gets arrested for corporate crimes
* Escape mode - player starts game as a prisoner and tries to escape
* Spawned by script - scripts can spawn an avatar (currently untested)

The avatar is greatly enhanced (in terms of user control and features) in the v1.0 release. Prior to that (in the alpha releases) the avatar was heavily nerfed.

##Definition

The Avatar entity is defined in [`materials.txt`](materials.txt).

```
# Taken from alpha 36:

BEGIN Object     
    Name                 Avatar  
    Toughness            100.000  
    RenderDepth          2  
    ViewRange            12
    Sprite               Sonny  
    Properties           Entity
END
```

##[Scripting](Object Scripting Guide)

Avatar objects have all the same properties as a [Prisoner](Prisoner \(Entity\)) object.

In addition, they have the following unique properties:

* _need to wait for 1.0 release to find out_