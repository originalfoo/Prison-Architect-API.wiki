## Overview
You can use `prisoner.Gang.Id` to get the gang of the prisoner.

## Syntax
This value is always returned as a string, but set as a number.

```lua
-- get:
local gang = prisoner.Gang.Id

-- set:
prisoner.Gang.Id = 5
```

### Values:
* The Vipers - 5.00
* The Bone Breakers - 6.00
* The Jackals - 7.00

## Notes

* A prisoner's gang can only be assigned if they are already a member of a gang. Prisoners who are not in a gang cannot be assigned to one.