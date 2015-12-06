##Overview

The [`data/`](data)`grants.lua` script defines all the grants available for your mod. It has it's own distinct scripting API library, accessed from the `Objective` and `Game` globals.

Note: You can view the base game's [`main.data/data/grants.lua`](https://github.com/aubergine10/Prison-Architect-API/blob/master/main/data/grants.lua) to see how the default grants are implemented.

##Modding

Start by creating an empty `data/grants.lua` file within your mod, then add in the script that defines your grants.

For example, if your mod is in a folder called `MyFirstMod`, then `grants.lua` would be located here:

```
MyFirstMod/data/grants.lua
```

##Script structure

When the script is loaded, the game will run the `CreateGrants()` function to 'install' the grants. This function will generally call a series of other functions, one for each grant that your script defines - this makes it much easier to see what grants are provided and how they are implemented.

```lua
function CreateGrants()
  MyFirstGrant()
  MySecondGrant()
end

function MyFirstGrant()
  -- grant script here
end

function MySecondGrant()
  -- grant script here
end
```

You don't need to worry about overwriting functions from the base game or other mods' `grants.lua` scripts, as your script will be run in its own environment separate from everything else. Just make sure that the `CreateGrants()` function exists as that is what the game will always call when it processes the file.

##Debugging

At the time of writing, there is no known way to open a debug console from a `grants.lua` script and as such you will have to do blind bug fixing (trial and error).