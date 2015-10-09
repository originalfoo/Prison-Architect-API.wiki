## Getting Started

Most objects that appear on the map can be scripted, but first you have to tell PA that you want them scripted. To do this, add the following to your object definition in [materials.txt](materials.txt):

```
    Properties           Scripted
```

When your object is placed on the map, PA will see that it's scripted and look for it's script in the `mods/YourModFolder/data/scripts/` folder. The file name is your objects `Name` (from its definition in `materials.txt`) with a `.lua` extension.

For example, if your object's `Name` is `MyFirstObject`, PA will expect to find the script here: `mods/YourModFolder/data/scripts/MyFirstMod.lua`

Each time a scripted object is placed on the map, a new instance of it's script will be created in a sandboxed (isolated) Lua environment.

## Basic layout of scripts

```lua
-- Code outside of functions will run immediately when the script is loaded
-- This is useful for defining local variables:

local foo = 'bar' -- Create a local variable 'foo' and set it's value to "bar"

function Create()
   -- The game will run code here when your object has been fully constructed on the map
end

function Update( elapsedTime )
    -- Code here will be run every 'update' (dozens of times per second)
    -- It's strongly recommended to 'despam' this function (see later)
end
```

All top-level code (such as variable and function declarations) will be run straight away, but to do anything meaningful you'll have to use 'events'...

## Events

There are two 'events' that PA uses to trigger code in your script: `Create()` and `Update()`:

* `Create()` is used to to perform additional initialisation of your object, for example setting tooltips or maybe modifying its properties based on other objects in the vicinity.
* `Update()` is run repeatedly as long as your object exists on the map, and allows you to update it as the game progresses.

Using events is optional, but usually you'll find yourself using one or both of them (the scope for doing stuff without using any events is very limited).

### Create()

The `Create()` event is triggered only once when your object is first placed (and fully constructed by a worker if applicable) on the map. At this point, all top-level code will have already been executed and your object base state (determined from `materials.txt` and it's location on the map, etc.) will also have been fully initialised.

```lua
function Create() -- called once when your object is first placed on map

  -- your code here

end
```

### Update()

The `Update()` event is triggered dozens of times a second. Whatever your frame rate is (frames per second), that's how many times this event is being called. For every instance of your object on the map. So if you've got 100 objects, and 25 fps, that's a total of 2,500 calls to their `Update()` functions per second. Because of this you should almost always 'despam' the function - like this:

```lua
-- despam Update
local Now   = Game.Time
local Delay = 2 -- game seconds = prison minutes
local Ready = Now() + Delay

function Update( timeSinceLastUpdate ) -- called repeatedly, every frame
  if Now() > Ready then

    -- your code here

    Ready = Now() + Delay
  end
end
```

The `Delay` (update interval) is defined in terms of game seconds (where each second is equivalent to a prison minute). Try and make `Delay` as big as possible, as that will minimise CPU load and performance issues.

## Save-Load Cycle

When a savegame is loaded, all the scripting environments are reinitialised from scratch, almost as if your objects had only just been placed on the map. The notable difference is that the `Create()` event is not called.

To deal with restoring your script state, you can do some trickery with the `Update()` event - or more specifically the function that handles it. Here's an example:

```lua
-- despam Update
local Now   = Game.Time
local Delay = 2 -- game seconds = prison minutes
local Ready = Now() + Delay

function Create() -- called once when your object is first placed on map

  -- your code here

  -- replace Update() with RecurringUpdate()
  _G.Update = _G.RecurringUpdate
  _G.RecurringUpdate = nil
end

function Update() -- called once when savegame is loaded

  -- your code here

  -- replace Update() with RecurringUpdate()
  _G.Update = _G.RecurringUpdate
  _G.RecurringUpdate = nil
end

function RecurringUpdate() -- called repeatedly, every frame
  if Now() > Ready then

    -- your code here

    Ready = Now() + Delay
  end
end
```

The code sample above is a great template for your scripts:

* `Create()` is called only once, when your object is first placed on map
* `Update()` is called once, whenever a save game is loaded
* `RecurringUpdate()` is called repeatedly thereafter, and it's despammed to minimise performance impacts

## Additional Performance Tricks

Yes, performance is really that important.

The most common performance trick is to make local references to functions. An example of this is shown above where we create a local reference `Now` to the function `[Game.Time()](Game.Time\(\))` - although it's only a small performance improvement taken in isolation, the benefits soon stack up over time.

More advanced tricks include spreading update code over several frames (particularly important if your update code is quite bulky).

Here's a basic example:

```lua
-- despam variables here (removed for sake of brevity)

local FirstTask = true

function RecurringUpdate()
  if Now() > Ready then

    if FirstTask then

      -- first task code here

    else

      -- second task code here

    end

    FirstTask = not FirstTask -- toggle between tasks
    Ready = Now() + Delay
  end
end
```

And a more advanced example:

```lua
-- despam variables here (removed for sake of brevity)

local Tasks = {} -- forward reference
local NextTask = 1

function RecurringUpdate()
  if Now() > Ready then

    Tasks[ NextTask ]()

    if NextTask == #Tasks then
      NextTask = 1 -- back to start
    else
      NextTask = NextTask + 1
    end

    Ready = Now() + Delay
  end
end

Tasks[1] = function()
  -- code for task 1 here
end

Tasks[2] = function()
  -- code for task 2 here
end

-- etc...
```

Another nice trick is to have a variable despam `Delay` based on what happened in the last update. For example, your default `Delay` might be two seconds, but on some occasions you'll know for sure that a longer delay can be used. Building on the example above, we could implement that as follows:

```lua
-- despam variables here (removed for sake of brevity)

local Tasks = {} -- forward reference
local NextTask = 1

function RecurringUpdate()
  if Now() > Ready then

    Ready = Now() + ( Tasks[ NextTask ]() or Delay )

    -- faster version of next task determination code:
    NextTask = NextTask == #Tasks and 1 or ( NextTask + 1 )
  end
end

Tasks[1] = function()
  -- code for task 1 here

  return 15 -- wait 15 seconds before next task
end

Tasks[2] = function()
  -- code for task 2 here

  -- no return value means 'use default delay'
end
```