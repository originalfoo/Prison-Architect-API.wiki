##Overview

The `Objective.CreateGrant()` method defines a new top-level grant, and can also be used to define sub-tasks within grants.

This page will focus on the top-level grants, for details about sub-tasks see [`Objective.SetParent()`](Objective.SetParent\(\)).

##Syntax

```lua
Objective.CreateGrant( 'Grant_<name>', <revenueStart>, <revenueEnd> )
```

Where:

* `<name>` (mandatory) is a string - the name of your grant (should always be prefixed with `Grant_`, eg. `Grant_WorldPeace`)
* `<revenueStart>` (mandatory?) is a number - the money earned when the user starts the grant (a negative value indicates a cost, `0` indicates no revenue change)
* `<revenueEnd>` (mandatory?) is a number - the money earned when the grant is completed (a negative value indicates a cost, `0` indicates no revenue change)

> When defining sub-tasks, the `<revenueStart>` and `<revenueEnd>` are usually both set to `0`. It's not yet tested what happens if you use other values in that context.

##Example

```lua
-- create a top-level grant 'Grant_WorldPeace'
-- earn $1000 when world peace is achieved
Objective.CreateGrant( 'Grant_WorldPeace', 0, 1000 )
```

##Notes

Grants are usually defined in custom global functions, for more details see [`grants.lua`](grants.lua#script-structure).

`Objective.CreateGrant()` appears to be a wrapper function for three other (possibly deprecated) methods:

```lua
-- this...
Objective.CreateGrant( 'Grant_<name>', <revenueStart>, <revenueEnd> )

-- is equivalent to this (as far as we can tell)...
Objective.Create( 'Grant_<name>' )
Objective.SetPayment( <revenueStart>, <revenueEnd> )
```

It's certainly better to use `Objective.CreateGrant()` approach.

##See Also

* [`Objective`](Objective \(Global\)):
  * [`.HiddenWhileLocked()`](Objective.HiddenWhileLocked\(\))
  * [`.SetParent()`](Objective.SetParent\(\))
  * [`.SetPreRequisite()`](Objective.SetPreRequisite\(\))