##Overview

The `` setting

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.


```
    MaxStackSize <number>
```

Where `<number>` is an integer defining how many units can be put in to the stack.

A default of `MaxStackSize 0` will be used if the setting is not defined.

##Example

##Notes

> Some definitions from the base game have a value of `-1`. Not sure if this has any special significance other than being equivalent to 0?

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

##See Also

* [`Properties`](Properties) [`ShelfObject`](ShelfObject)
* [`StackSprite`](StackSprite)
* [Stack (Object)]
* [Box (Object)]
* [Consumables](Consumables)
* [`.Contents`](obj.Contents)
* [`.Quantity`](obj.Quantity)