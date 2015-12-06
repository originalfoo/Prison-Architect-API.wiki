stub


##Needs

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