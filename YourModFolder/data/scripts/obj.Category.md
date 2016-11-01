[![Prisoner](./ui/menus/staff/Prisoner.png)](Prisoner \(Entity\))

## Overview

Relates to Prisoner objects where it defines their security level category.

## Syntax
This value is always returned as a string, but set as a number.

```lua
-- get:
local category = prisoner.Category

-- set:
prisoner.Category = 2
```

###Values:

While getting the property:
* `Protected` - Prisoner is in protective custody
* `MinSec` - Prisoner is in minimum security
* `Normal` - Prisoner is in normal security
* `MaxSec` - Prisoner is in maximum security
* `SuperMax` - Prisoner is in super maximum security
* `DeathRow` - Prisoner is on death row

While setting the property:
* `1` - Prisoner is in minimum security
* `2` - Prisoner is in normal security
* `3` - Prisoner is in maximum security
* `4` - Prisoner is in super maximum security
* `6` - Prisoner is on death row

> numeric value used for setting a prisoner to protected custody is unknown

##Notes

Note that you can't alter clemency, etc., for DeathRow prisoners as that info is stored in the bio and currently the Lua API doesn't give access to the bio.