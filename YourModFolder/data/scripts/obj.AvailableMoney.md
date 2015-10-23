> This property requires further investigation

##Overview

[![Prisoner](./ui/menus/staff/Prisoner.png)](Prisoner \(Entity\))

This property defines the personal bank balance of a [`Prisoner` entity](Prisoner \(Entity\)).

![obj.AvailableMoney](./YourModFolder/data/scripts/obj.AvailableMoney.png)

##Syntax

```lua
-- get
local money = somePrisoner.AvailableMoney -- <number>

-- set
somePrisoner.AvailableMoney = <number> -- (not tested yet)
```

Where `<number>` is a number representing the non-country-specific dollar amount of money the prisoner has.

##Example

```lua
-- needs more testing
```

##Notes

This property is not available on other types of entity.

Not yet tested to see if setting the value works.

It's not currently possible to alter the prison bank balance directly, but you can kludge it by spawning an object with either a positive or negative price.

##See Also

* [`data/`](data) [`scripts/`](scripts):
  * [.`Needs.Recreation`](obj.Needs)
* [Statics](Statics):
  * [`ShopFront`](ShopFront \(Static\))
* [Rooms](Rooms):
  * [`Shop`](Shop \(Room\))