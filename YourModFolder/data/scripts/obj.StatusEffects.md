##Overview

This property is only available on `Prisoner` entities and stores data about all their [status effects (wikia)](http://prison-architect.wikia.com/wiki/Status_Effects).

##Syntax

There are many status effects which will be discussed later, but the general syntax is:

```lua
-- get:
local effect = somePrisoner.StatusEffects.<effect> -- <number>

-- set:
somePrisoner.StatusEffects.<effect> = <number>
```

Where:

* `<effect>` is the name of a status effect (in lowercase)
* `<number>` is an integer of `0` or above
  * Seems to be amount of time the status effect will last for
  * Below a certain value (less than full bar on tooltip) the status effect seems diminished
  * Need further investigation to work out what value gets full bar on tooltip for each effect

##Example

```lua
somePrisoner.StatusEffects.surrendered = 100
```

##Status Effects

The list below shows the available status effects as of PA 1.0. Numbers indicate the `<number>` required for a full bar on the tooltip (further investigation required for the other status effects).

* **`angst`** – caused by prisoners ready for parole not getting a hearing, increases threat level (Angry)
* **`calming`** – caused by prisoner having completed a Spiritual Guidance reform program, will spread calm to nearby prisoners.
* **`drunk`** – caused by alcohol use, prisoner stumbles around and can be punished for intoxication
* **`goodfood`** – caused by eating good quantity/variety meals, decreases threat level (Well Fed)
* **`high`** – caused by drug use, prisoner is woozy and can be punished for intoxication
* **`overdosed`** – sometimes caused by drug use, prisoner is unconscious and dies when the effect ends if not cured by a doctor, guards will rush the prisoner to an infirmary
* **`suppressed`** (`1440`)– caused by armed guards and solitary, unhappy prisoners have less effect on threat level
* **`surrendered`** – caused by nearby gunfire from armed guards/soldiers, prisoner raises hands and will not move for the duration of the effect (armed guards never attack surrendered prisoners, soldiers do if the prisoner has been spotted before they surrender)
* **`tazed`** (`60`) – caused by tazers, prisoner is unable to move for the duration of the effect
* **`virus`** – caused by random event or proximity to infected prisoners, prisoner turns green and shows symptoms of a disease (Sick)
* **`virusdeadly`** – similar to `virus`, but symptoms will be fatal if not treated (Sick)
* **`withdrawal`** – caused by critical drug or alcohol needs, prisoner vomits and desperately seeks out the drug/alcohol they are addicted to. 
* **`wounded`** – caused by the workshop accident random event, prisoner loses health over time and may die if not treated (Bleeding)
* **`foodpoisoning`** – caused by an event of such at canteen if you enable Events for a new game. Prisoners will run for toilet and vomit. Doctors won't help them though.
* **`riledup`** – caused by an agitating radio program if you enable Events for a new game. [It is said](https://www.reddit.com/r/prisonarchitect/comments/4uuxz9/new_events_spoilers/) that there is a 5% chance of an extreme effect. Very difficult to verify.
* **`overheated`** – caused by anything hot such as fire, cooker, boiler.

And these below are obsolete:

* **`exposure`** – caused by harsh whether outdoors long time, will lead to death. Such death happens so often that the dev team decided to disable it for good.
* **`frigid`** – caused by cold shower in winter. No longer exists.


