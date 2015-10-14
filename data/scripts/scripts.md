## Getting Started

Most objects that appear on the map can be scripted, but first you have to tell PA that you want them scripted. To do this, add the following to your object definition in [materials.txt](materials.txt):

```
    Properties           Scripted
```

When your object is placed on the map, PA will see that it's scripted and look for it's script in the `mods/YourModFolder/data/scripts/` folder. The file name is your objects `Name` (from its definition in `materials.txt`) with a `.lua` extension.

For example, if your object's `Name` in `materials.txt` is `MyFirstObject`, PA will expect to find the script here: `mods/YourModFolder/data/scripts/MyFirstObject.lua`

Each time a scripted object is placed on the map, a new instance of it's script will be created in a sandboxed (isolated) Lua environment.

## Script Structure

```lua
-- Code outside of functions runs immediately after script loaded
-- This is useful for defining local variables:

local foo = 'bar' -- create local variable 'foo', set it's value to "bar"

function Create()
   -- code runs here after object is fully constructed on map
end

function Update( elapsedTime )
    -- Code here will be run every 'update' (dozens of times per second)
    -- It's strongly recommended to 'despam' this function
end
```

All top-level code (such as variable and function declarations) will be run straight away, but to do anything meaningful on an ongoing basis you'll have to use [Object Events](Object Events).