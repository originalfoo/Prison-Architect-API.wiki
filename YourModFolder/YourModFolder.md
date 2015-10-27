##Overview

Your mods' main folder should only contain:

* [`manifest.txt`](manifest.txt) - mod description, version, author, etc.
* [`thumbnail.png`](thumbnail.png) - preview thumbnail
* [`data/`](data) - everything else goes in this folder

Anything else in there will be ignored by the game, but will still uploaded to Steam if you share your mod to the Steam Workshop.

###Before you mod...

Please bear in mind that PA is, architecturally speaking, an unmitigated disaster suitable for case studies in how not to develop software. It is literally heaving with bugs and incomplete features. At the time of writing, there are literally [over 9000](http://bugs.introversion.co.uk/view_all_bug_page.php) outstanding bugs, omissions and other blocker issues.

If you mod PA, you will experience pain. Lots of pain. Lots and lots and lots of pain. You have been warned.

###Files

The two files provide the information shown on the "Mods" screen in-game, and also the Steam Workshop page should you share your mod online. For reference, here's what the end results could look like (click for bigger images):

[![ModScreen](./YourModFolder/ModsScreenThumb.png)](./YourModFolder/ModsScreen.png)
[![WorkshopList](./YourModFolder/WorkshopListThumb.png)](./YourModFolder/WorkshopList.png)
[![WorkshopPage](./YourModFolder/WorkshopPageThumb.png)](./YourModFolder/WorkshopPage.png)

It's essential that you have both of these files, otherwise you will look like a complete tit when you share your mod.

###Data folder

There should ideally only be one subfolder, [`data/`](data) - this folder contains all the sprites, sounds, settings, scripts and anything else required by your mod for it to work its magic. This wiki contains extensive information about the stuff that goes in that folder; just click the folder link for more information.

##Publishing your mod

Once you've developed and tested your mod, you can optionally share it to the Steam Workshop. For more information see [Publishing Your Mod](Publishing Your Mod).