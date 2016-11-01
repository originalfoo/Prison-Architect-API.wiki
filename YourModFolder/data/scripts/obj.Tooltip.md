
An extra line of tooltip.

You can set its value any string.

If you want support multiple language, there are more things you need to learn.

```lua
obj.Tooltip = "mymod_hello"
```

The game program will search "mymod_hello" in "data\language\base-language.txt" and "fullgame.txt". If it exists, the display of the tooltip will be its translation.

When the game is saved, in the save file, the object will have Tootlip property accordingly.

```lua
prisoner.Tooltip = {"mymod_latest_boilingpoint", prisoner.BoilingPoint, "X"}
```

You can use a table (array) to pass parameters.

The translation of "mymod_latest_boilingpoint" can be "Lastest BoilingPoint: *X".

For example, when prisoner.BoilingPoint is 97, the display of tooltip will be "Lastest BoilingPoint: 97".

However, in the save file, only "mymod_latest_boilingpoint" will be saved. If you load the game, the tooltip will be "Lastest BoilingPoint: *X", with no actural parameter.

So, you will have to do some work to initialize with .Update() when loading the game.

-- Contributor: GrandSong

