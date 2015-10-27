> This setting [might be deprecated](http://bugs.introversion.co.uk/view.php?id=10187), it's odd that it isn't required for all processors.

##Overview

The `Workers` block is used to define one or more [`Worker`](Worker) entity type IDs for a `Processor`.

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Object ...`](Objects) definition block. It can be used only once per definition block.


```
    BEGIN Workers
        Worker <entityId>
    END
```

For more information see [`Worker`](Worker).