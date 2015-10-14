##Overview

The `SpriteType` setting is only applicable to [Materials](Materials) and is a vital part of the process used to define the sprites for the material.

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Material ...`](Materials) definition block. The setting can be used only once per definition block.

```
    SpriteType <mode>
```

Where `<mode>` defines how the sprite is constructed (more detail in examples later):

* **`SingleSprite`** - a single sprite is used for every tile of the material
* **`RandomList`** - a list of sprites are defined, and one is chosen at random for each tile
* **`RandomArea`** - two sprite blocks define a region from within which a random sprite will be chosen for each tile
* **`AlignedArea`** - similar to `RandomArea` but chooses sprites in directional sequence aligned to map origin
* **`Linked`** - similar to `Connected` but you define every sprite in the sequence as a separate sprite block
* **`Connected`** - used for walls, a sequence of sprites covering all combinations of adjacent wall are arranged in a pre-defined layout; a single sprite block then defines the top-left corner

Defaults to `SingleSprite`.

##Examples

**`SingleSprite`**

Single `Sprite0` block is used to define top-left corner of the sprite, and that sprite is then used for all map tiles painted with the material.

As with all sprite-related images, `tileset.png` is arranged in 32 x 32 pixel tiles. The `x,y` in the `tileset.png` is therefore `32 * x, 32 * y` of the values defined in the sprite block.

Taken from `RoadCrossing` definition (which incorrectly stated `NumSprites 2` lol, fixed that):

```
    SpriteType SingleSprite
    NumSprites 1  
    SoftEdged -1 
    BEGIN Sprite0  x 15  y 16  END
```

**`RandomList`**

Two or more sprite blocks are defined, each depicting the top-left corner of a sprite in the `tileset.png`. The game then chooses a random sprite from the available sprite blocks.

None of the materials that come with the game use this `SpriteType`, but here's what it would look like if they did:

```
    SpriteType RandomList  
    NumSprites 2  
    BEGIN Sprite0  x 0  y 6  END
    BEGIN Sprite1  x 5  y 2  END
```

> It's similar to how `SpriteVariants` setting works in [`Object`](Objects) definition blocks.

**`RandomArea`**

This is the most commonly used `SpriteType` in the base game.

A group of sprites are arranged in to a rectangular area within the `tileset.png`, and the game will choose a random sprite from within that area for each tile painted with the material.

Two sprite blocks are defined:

* The first, `Sprite0`, specifies the top-left corner of the area
* The second, `Sprite1`, specifies the width (`x` value) and height (`y` value) of the area

Taken from `WoodenFloor` material:

```
    SpriteType RandomArea  
    NumSprites 2  
    BEGIN Sprite0  x 0  y 6  END
    BEGIN Sprite1  x 5  y 2  END
```

**`AlignedArea`**

This works in much the same way as `RandomArea`, but instead of choosing sprites at random from within the area they are chosen based on map location.

Imagine that the defined area was copy-and-pasted over the whole map, so that each successive paste was directly adjacent to the edge of the previous paste, until the whole map is covered in the material. For any given `x,y` co-ordinate on the map, it would relate to an `x,y` co-ordinate within the pasted area.

That's essentially what this `SpriteType` does - it works out which sprite to choose from within the area based on the `x,y` map location that the material is being put in. This means that whenever two patches of the same material are side by side, they will align perfectly with each other.

Taken from `FancyTiles` material, the sprite blocks define an area in `tileset.png` just like they did in `RandomArea`:

```
    SpriteType AlignedArea  
    NumSprites 2  
    BEGIN Sprite0  x 20  y 8  END
    BEGIN Sprite1  x 2   y 2  END
```

**`Linked`**

You'll have to understand how `Connected` works before you can understand how `Linked` works.

This mode requires you to list 18 sprites (`Sprite0` to `Sprite17`, resulting in `NumSprites 18`). If you took the sprite area from `Connected` and then defined each tile individually from left to right, top to bottom, you'd get the stuff needed for `Linked` type.

For an example, see `ConcreteWall` in [`materials.txt`](https://github.com/aubergine10/Prison-Architect-API/blob/master/main/data/materials.txt).

Should the walls change later in the game, the affected area on the map will be automatically updated to ensure the correct sprites are being use for the new wall layout.

**`Connected`**

A single sprite block, `Sprite0`, defines the top-left corner of a 7 x 4 region in the `tileset.png` file.

Within that area, there is a sprite tile for every possible combination of adjacent wall layout. You'll have to refer to the image below (look for the brick walls) to see what each tile in the area needs to contain.

Taken from `BrickWall` material:

```
    SpriteType Connected  
    NumSprites 1
    BEGIN Sprite0  x 8  y 8  END
```

Should the walls change later in the game, the affected area on the map will be automatically updated to ensure the correct sprites are being use for the new wall layout.

##Notes

For reference, here is what the `tileset.png` file looks like (resized to fit on page; [click here for full-size image](https://raw.githubusercontent.com/aubergine10/Prison-Architect-API/master/main/data/tileset.png)):

![tileset.png](https://raw.githubusercontent.com/aubergine10/Prison-Architect-API/master/main/data/tileset.png)

##See Also

* [`NumSprites`](NumSprites)
* [`SoftEdged`](SoftEdged)
* [`Sprite0..N ... *`](SpriteN)
* [`SpriteOverlayScale`](SpriteOverlayScale)
* [`tileset.png`](tileset.png)