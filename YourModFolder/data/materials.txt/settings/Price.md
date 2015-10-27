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

In the case of [Materials](Materials), the `RequiredObject` of a material may also have a price; thus the price to the player for placing the material is the material cost plus the required object cost. An example is `PerimeterWall` which costs $150 per-tile with it's `RequiredObject` of `Brick` that costs $50 per unit; the total cost to the player is $200 per-tile.

When items are sold (via [`Exports` room](Exports \(Room\))) they generate a revenue equal to half their `Price`. For example, if something has a `Price` of `-50`$, then selling it would earn you `25`$.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`Properties`](Properties) [`Sellable`](Sellable)