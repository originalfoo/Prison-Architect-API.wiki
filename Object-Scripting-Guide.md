## Getting Started

Most objects that appear on the map can be scripted, but first you have to tell PA that you want them scripted. To do this, add the following to your object definition in [materials.txt](materials.txt):

```
    Properties           Scripted
```

When your object is placed on the map, PA will see that it's scripted and look for it's script in the `mods/YourModFolder/data/scripts/` folder. The file name is your objects `Name` (from its definition in `materials.txt`) with a `.lua` extension.

For example, if your object's `Name` is `MyFirstObject`, PA will expect to find the script here: `mods/YourModFolder/data/scripts/MyFirstMod.lua`