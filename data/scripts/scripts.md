## Getting Started

All [Objects](Objects) defined in `materials.txt` can be scripted, but first you have to tell PA that you want them scripted; to do this, add [`Properties`](Properties) [`Scripted`](Scripted) to your `BEGIN Object ...` definition block in [`materials.txt`](materials.txt):

```
    Properties           Scripted
```

Next, you need to create the script file. It should be in the following folder within your mod:

```
YourModFolder/data/scripts/
```

The filename is should be the [`<objectId>`](Objects) (with same capitalisation as you used in `materials.txt`, otherwise it will not work on Linux) with an extension of [`.lua`](Lua).

For example, if your object's `Name` in `materials.txt` is `MyFirstObject` then PA will expect to find the script here:

```
YourModFolder/data/scripts/MyFirstObject.lua
```

Each time a scripted object is placed on the map, a new instance of it's script will be created in a sandboxed (isolated) Lua environment.

## [`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

A brief outline of the structure of a script file is shown below:

```lua
-- Code outside of functions runs immediately after script loaded

-- This is useful for defining local variables:
local foo = 'bar' -- Create local variable 'foo', set it's value to "bar"

function Create() -- event
   -- Code here runs after object is fully constructed on map
end

function Update( elapsedTime ) -- event
    -- Code here will be run every 'update' (dozens of times per second)
    -- It's strongly recommended to 'despam' this function
end
```

All top-level code (such as variable and function declarations) will be run straight away, but to do anything meaningful on an ongoing basis you'll have to use [Object Events](Object Events).