##Overview

The `objects.spritebank` file is the [`.spritebank`](filename.spritebank) (read that page if you haven't already) that defines the sprites and markers **in both [`objects.png`](objects.png) and [`people.png`](people.png)**...

###Wait, what?

It looks like they ran out of space in the `objects.png` and decided to spill over in to `people.png`. Why couldn't they just have made a `people.spritebank`? ...because all vanilla [Objects](Objects) and [Equipment](Equipment) in `materials.txt` are hard-coded to reference named sprites in `objects.spritebank`. The solution they chose was to just quietly merge the two files when the game loads, like this...

![CrazyShit](./YourModFolder/data/objects.spritebank.png)

(Thanks to Trixi for working this out!)

###Sprites

The sprites are defined as with any other [`.spritebank`](filename.spritebank) file, the main difference being:

* Any `y` value below `64` is referring to something in `objects.png`
* Any `y` value of `64` or above is referring to something in `people.png`

###Markers

The `objects.spritebank` is currently the only `.spritebank` file that defines actual markers. They look something like this:

```
BEGIN Markers    
    Size                 215  
    BEGIN "[i 0]"      x 0.9375000  y 16.09375  orientation.x 0.0000000  orientation.y 0.0000000  Index 0  END
    BEGIN "[i 1]"      x 2.968750  y 16.12500  orientation.x 0.0000000  orientation.y 0.0000000  Index 1  END

# ... massive long list of markers ....

    BEGIN "[i 213]"    x 31.81250  y 111.1563  orientation.x 0.0000000  orientation.y 0.0000000  Index 1  END
    BEGIN "[i 214]"    x 43.71875  y 26.68750  orientation.x 0.0000000  orientation.y 0.0000000  Index 1  END
END
```

The syntax can be summarised as:

```
BEGIN Markers
  Size <numMarkers>
  BEGIN "[i <num>]" x <x> y <y> orientation.x <oX> orientation.y <oY> Index <slot> END
  ...
END
```

Let's start by covering the basics:

* Each marker in the `.spritebank` goes in its own `BEGIN..END` block...
  * that block must be within the `BEGIN Markers ...` block
* Each marker has an id number in the form `"[i <num>]"`...
  * the first marker has a `<num>` of `0`
  * `<num>` then increments by `1` for each successive marker
* `<numMarkers>` is the total number of markers in the file
  * `<numMarkers>` = `largest <num>` + `1`
  * so, if you have `"[i 214]"` markers, you'd put `Size 215`
* The `<x>` and `<y>` define the markers's position within the merged file, in 32px increments, from the top-left corner of _`objects.png`_
* `<oX>`, `<oY>` and `<slot>` work just the same as their counterparts in the [`Marker`](Marker) block of `materials.txt`

###Linking Markers to Sprites

At first glance, there is nothing in a `.spritebank` file that associates a _marker_ with a _sprite_. There is also nothing in `materials.txt` that links the sprite and marker. So how does the game know which marker relates to a given sprite? The unusually large `x` and `y` positions of markers in a `.spritebank` gives away the secret. Here's how it works...

* Each **sprite** defined in the file covers a specific region of the merged image file (illustrated at top of this page) - defined by it's `x`, `y`, `w` and `h` settings.
* Each **marker** defines as specific `x` and `y` coordinate in the merged image file - not an offset from the sprite, but an offset from the top-left of the _`objects.png`_ file.
* If the **marker** position falls within the area of a **sprite**, then it is associated with that sprite.

> This is notably different to markers that relate to a [`sprites.png`](sprites.png) sprite: The [`BEGIN Marker ... *`](Marker) block is defined within the [`BEGIN Sprite ... *`](Sprite \(sprites.png\)) block to clearly associate it with the sprite, which must in turn be in a [`BEGIN Object...`](Objects) definition block to clearly associate the sprite with the object. Also, the markers' `x` and `y` values are offsets from the top-left corner of the sprite (except in the case of `RotateType` `5` or `6` in which case I have no fucking clue how it works).

As if all this isn't complicated enough, you also need to define the markers for each rotation segment of the sprite; the game won't automatically reposition slot markers for the different sprite segments. The only time it will automatically reposition is when it automatically flips or rotates a sprite segment (this depends on the [`RotateType`](RotateType) used).

Thanks to [Meppi](http://forums.introversion.co.uk/viewtopic.php?f=88&t=55643), we can actually show you where all the markers are (the number on each marker is it's `i` number from `objects.spritebank`) - click images for full size:

[![Markers - objects.png](./YourModFolder/data/marker_objects.jpg)](./YourModFolder/data/marker_objects.jpg)
[![Markers - people.png](./YourModFolder/data/marker_people.jpg)](./YourModFolder/data/marker_people.jpg)