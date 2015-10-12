##Overview

The `Price` setting defines the cost or revenue associated with whatever is being defined.

##Syntax

This optional setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.

```
    Price <value>
```

Where `<value>` is a number representing the _non-country-specific-and-definitely-not-US-dollars_ dollar cost (negative number) or revenue (positive number) that will be applied to the bank account when the item is spawned.

If not specified, the `Price` defaults to `0`.

##Example

Cost $10 to spawn:

```
    Price -10
```

Earn $5 when spawned:

```
    Price 5
```

##Notes

In the case of [Entities](Entities), setting a `Price` causes them to appear on the "Staff" menu which in turn allows users to place them in-game.

##See Also

* 