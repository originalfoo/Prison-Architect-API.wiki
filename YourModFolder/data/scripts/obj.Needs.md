##Overview

This property is found on [`Prisoner`](Prisoner \(Entity\)) entities and can be used to determine which of their "Needs" are currently unmet.

##Syntax

The property contains a table with each applicable need as a sub-property:

```lua
-- get:
local someNeed = somePrisoner.Needs.<someNeed> -- nil or <number>

-- set:
somePrisoner.Needs.<someNeed> = <number>
```

Where:

* `<someNeed>` = string name for a Need (see "Needs" section below for a list)
* `<number>` is an integer >= `0`
  * `0` means the need is fully satisfied
  * any higher value means the need is outstanding

###Needs

A list of common needs is shown below (based on PA 1.0, does not yet include some new needs added in Update 1):

* **`.Needs.Alcohol`**
* **`.Needs.Bowels`**
* **`.Needs.Bladder`**
* **`.Needs.Clothing`**
* **`.Needs.Comfort`**
* **`.Needs.Drugs`**
* **`.Needs.Environment`**
* **`.Needs.Exercise`**
* **`.Needs.Family`**
* **`.Needs.Food`**
* **`.Needs.Freedom`**
* **`.Needs.Hygiene`**
* **`.Needs.Literacy`**
* **`.Needs.Privacy`**
* **`.Needs.Recreation`**
* **`.Needs.Safety`**
* **`.Needs.Sleep`**
* **`.Needs.Spirituality`**

Note that the `.Needs.Alcohol` and `.Needs.Drugs` needs will be `nil` if the prisoner does not have the required traits. Trying to set the values of the needs in such a scenario will cause an error. To work round this you can do something like:

```lua
if somePrisoner.Needs.Alcohol then
  -- need exists so we can get/set it
end

-- it's equivalent to doing this (nil equates to false)
if somePrisoner.Needs.Alcohol ~= nil then
  -- ...
end
```

It's also possible to add custom Needs via [`data/`](data)[`needs.txt`](needs.txt).

##Example

todo

##Notes

todo

##See Also

todo