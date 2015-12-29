##Overview

The `.Sound()` function can be used to play a sound, centered on the object.

##Syntax

```lua
someObj.Sound( <SoundGroup>, <SoundId> )
```

Where:

* `<SoundGroup>` is the name of an `OBJECT` defined in `sounds.txt`
* `<SoundId>` is the name of an `EVENT` defined in `sounds.txt` for the given `SoundGroup`

##Example

```lua
-- Plays the sound that the game uses for placing a Toilet
someObj.Sound( "Toilet", "Place")
```

##Notes

`sounds.txt` also contains definitions for something called `SAMPLEGROUP`, but I have not yet experimented with these.

##See Also

* [`data/sounds.txt`](sounds.txt)