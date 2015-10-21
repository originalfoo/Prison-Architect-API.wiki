> [PA MotherBug 9631](http://bugs.introversion.co.uk/view.php?id=9631) - don't use this setting on [Doors](Doors)!

[![Utilities](./ui/toolbar/Utilities.png)](Utilities) 

##Overview

The `Wired` setting indicates that an [Object](Objects) can have wired connections, allowing it to transmit data to other `Wired` objects.

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.


```
    Properties Wired
```

##Example Mods

* [Circuit Isolator](http://steamcommunity.com/sharedfiles/filedetails/?id=528388013) - uses wired connections to switch between power circuits
* [Road Sensors](http://steamcommunity.com/sharedfiles/filedetails/?id=485302724) - uses wired connections to open road gates

##Notes

Some categories of [Object](Objects), such as [Entities](Entities) and [Vehicles](Vehicles), probably won't behave as expected if you make them `Wired` (need to do more testing). [Doors](Doors) in particular definitely do not like being `Wired` and will fail in spectacular ways.

If you are creating a custom `Wired` object, it will be useless without some scripting...

###[`data/`](data)[`scripts/`](scripts)

The scripting API does not currently support properties relating to wired connections other than [`.Triggered`](obj.Triggered) which allows you to determine the triggered state of incoming connections or send a trigger to outgoing connections. The fact that both are done via the same property is somewhat depressing.

##See Also

* [Wireable](Wireable)
* [`.Connections`](obj.Connections)
* [`.Triggered`](obj.Triggered)
* [`.Wired`](obj.Wired)