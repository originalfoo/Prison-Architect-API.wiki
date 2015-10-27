> This setting [might be deprecated](http://bugs.introversion.co.uk/view.php?id=10187), it's odd that it isn't required for all processors.

##Overview

The `Worker` setting defines which types of entity can use a particular [`Processor`](Processor).

##Syntax

The setting is used in `materials.txt` and must be used in a [`Workers ...`](Workers) block which itself must be within a [`BEGIN Object ...`](Objects) definition block. It can be used multiple times within each `Workers` block.

```
    BEGIN Workers
        Worker <entityId>
    END
```

Where `<entityId>` is the value of a [`Name`](Name) property from the applicable [Entity](Entities) definition block.

##Example

```
    BEGIN Workers
        Worker Prisoner
    END
```

##Notes

I literally have no idea what this setting does, as Prisoners seem to be the default workers for all processors, so why restate the obvious?

###[`data/`](data)[`scripts/`](scripts)

Meh.

##See Also

* [`Workers ...`](Workers)
* [`Properties`](Properties) [`Processor`](Processor)