##Overview

The `Wired` setting indicates that an [Object](Objects) can have wired connections, allowing it to transmit data to other `Wired` objects.

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.


```
    Properties Wired
```

##Notes

##[Scripting](Object Scripting Guide)

The scripting API does not currently support properties relating to wired connections other than [`.Triggered`](obj.Triggered) which allows you to determine the triggered state of incoming connections or send a trigger to outgoing connections. The fact that both are done via the same property is somewhat depressing.

##See Also

* [Wireable](Wireable)
* [`.Connections`](obj.Connections)
* [`.Triggered`](obj.Triggered)
* [`.Wired`](obj.Wired)