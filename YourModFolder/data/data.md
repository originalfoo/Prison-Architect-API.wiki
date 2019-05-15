## Overview

The `data/` folder is where the real content of a mod lives.

## Modding

If your mod is in an folder called `MyFirstMod` then the `data/` folder will be at the following location:

```
MyFirstMod/data
```

For a summary of things that can go in the folder, see the sidebar.

### How does it work?

When you put a file in the `data/` folder, or one of its subfolders, it will either _update_ or _replace_ the file of the same name and path in [`main.dat`](main.dat).

_Note: You can view the base game's [`main.dat/data/`](https://github.com/aubergine10/Prison-Architect-API/tree/master/main/data) for reference._

These files will _update_ their `main.dat` counterparts (and also any files of same name added by other mods loaded prior to your mod):

* most `.txt` files
* [`sprites.png`](sprites.png)

These files will _replace_ their `main.dat` counterparts:

* `biographies.txt`
* `dsp-effects.txt`
* `.png` files (except [`sprites.png`](sprites.png))
* `.bmp` files
* [`.spritebank`](filename.spritebank) files
* `.prison` files
* [`.lua` files](lua) (except [`grants.lua`](grants.lua))

Any files that don't have a main.dat counterpart will be added (but it might be ignored if it's something that the game isn't expecting).