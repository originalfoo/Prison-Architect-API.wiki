## Overview

The `manifest.txt` is the first file the game looks at when loading your mod. It also contains all the information that other users will look at if they use your mod or view it's page in Steam Workshop. As files go, this one is pretty important. Vital, actually... your mod won't work without it.

### Use a proper text editor!

Most text editors add all sorts of crap to the files they create, because they are document editors not plain-text editors. A list of decent editors to use is shown below (please add to the list!):

* [Sublime Text](http://www.sublimetext.com/) - $70, but infinite free trial period
* [Notepad++](https://notepad-plus-plus.org/)

## Syntax

The `manifest.txt` file has a very specific syntax as follows:

```
Name            "<name>"
Author          <username>
Description     "<description>"
Version         <version>
Date            dd/mm/yyyy  
URL             <url>
IsTranslation   true|false
FileID          <fileID>
SteamAuthor     <steamID>
```

Where:

* `<name>` is a short name/title of your mod
  * it must be enclosed in double-quotes
  * it will appear on Steam Workshop page when publishing
* `<username>` is your Steam username
* `<description>` is a chunk of text explaining what your mod does
  * it must be enclosed in double-quotes
  * keep it short! if it scrolls on the "Mods" page in-game, it's too long
  * it will appear on Steam Workshop page when publishing
* `<version>` is a number depicting the version of your mod
  * it must be in the format `1.000000`
  * yes, it often fails to work = bugs in game
* `dd/mm/yyyy` is the date of your mod, British-style
  * for example `05/06/2015` is 5th June 2015
* `<url>` is a URL to more info about your mod (optional)
* `IsTranslation` should be set to `true` or `false`
  * `true` = main purpose of your mod is language localisation
  * `false` = all other types of mod
* `<fileID>` is set automatically when publishing the mod
  * don't change it once set
* `<steamID>` is set automatically when publishing the mod
  * it's _not_ the same as `<username>`
  * don't change it once set

## Example

```
Name            "Circuit Isolator"  
Author          aubergine18  
Description     "Mod description goes here"  
Version         1.500000  
Date            02/10/2015  
URL             true  
IsTranslation   false  
```

## Notes

If your game crashes with `out_of_range` error on stat-up, your `Description` text is way too long. Make it shorter (you can always add a long description on the Steam Workshop page after [publishing your mod](Publishing Your Mod).

To add line breaks to your `Description`, use `\n` - for example:

```
Description    "This is the first line\nSecond line\n\nThird line"
```

Gives:

> This is the first line  
> Second line
>
> Third line

The `Description` will also be used on your Steam Workshop page when  [Publishing Your Mod](../Publishing-Your-Mod).