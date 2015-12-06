##Overview

This method hides a grant from the grants list until all prerequisite conditions are met to enable the user to initialise the grant. Most commonly, this is used to hide grants until prerequisite research has been completed.

##Syntax

The function must be associated with a top-level [`.CreateGrant()`](Objective.CreateGrant\(\)).

```lua
Objective.HideWhileLocked()
```

##Example

```lua
Objective.CreateGrant( 'Grant_ShortTermInvestment', -5000, 16000 )
  Objective.SetPreRequisite( 'Unlocked', 'Finance', 0 )
  Objective.HiddenWhileLocked() -- hide until 'Finance' is researched
```

##Notes

##See Also

* [`Objective`](Objective \(Global\)):
  * [`.CreateGrant()`](Objective.CreateGrant\(\))
  * [`.SetPreRequisite()`](Objective.SetPreRequisite\(\))